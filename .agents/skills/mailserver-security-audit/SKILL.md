---
name: mailserver-security-audit
description: Use when auditing a self-hosted mail platform (Mailcow-style Docker stacks, Postfix/Dovecot relays) for compromise or backdoors, deploying SSH login-notification emails with session-command summaries, recording SSH sessions to transcripts, investigating mail-credential stuffing campaigns, or migrating a mail platform off a compromised host. Covers the full lifecycle: SSH open-alert hook, auditd command recording with close-email fallback, session transcripts, host implant hunt, container-level audit, mail-plane access analysis, provider/hypervisor command channels, and evidence preservation.
---

# Mailserver Security Audit — From SSH Notifications to Session Audit

A complete lifecycle for self-hosted mail platforms: **detect** (SSH login email alerts + session
command summaries), **hunt** (layered backdoor sweep across host, containers, and mail-plane
data), **attribute** (login/fingerprint/IP correlation with operator confirmation loop), and
**decide** (remove in place vs rebuild from backups). Distilled from a real incident where a
root-level library implant survived one reboot, one upgrade, and one prior audit.

## When to use

- Auditing a self-hosted mail server (Mailcow/dockerized stacks, postfix/dovecot relays) for
  compromise, backdoors, or unauthorized access
- Deploying SSH login-notification emails and session-command summaries on a mail host
- Investigating mail-credential stuffing, suspicious SASL senders, or deferred-queue anomalies
- Preparing a mail-platform migration off a compromised host (cold-backup restore path)

Do **not** use for: designing the mail platform itself, general hardening from scratch, or
third-party SaaS mail (no host access).

## Core pattern

**Detection stack (three layers, each emails on its own trigger):**

| Layer | Trigger | Email contains |
|---|---|---|
| Open alert | PAM `pam_exec` on successful SSH session open | who, source IP, reverse DNS, auth method, key fingerprint, sshd PID |
| Close summary | PAM on session close (same hook) | every command the session ran (auditd execve list) |
| Transcript fallback | appended to close summary | last N lines of the session transcript — keeps the close email working even if auditd dies |

**Hunt model (the audit):** walk every layer where an access path, persistence, or data-exfil
can exist — host IoCs, login attribution, persistence triggers, loaded/trusted code, containers,
mail-plane data (admins, sieve redirects, SASL senders), and the hypervisor guest-agent channel
— then attribute every finding to a named owner or flag it.

**Decision rule:** detection narrows the problem; only a rebuild from pre-compromise backups
closes it. A removal is not a certification.

## Implementation notes

### 1. SSH open-alert email hook (PAM + local SMTP)

The mail host is the one machine that can deliver mail itself — submit to the local MTA
(`smtp://127.0.0.1:25` via `curl`, which speaks SMTP natively and is already installed). Mailcow
DKIM-signs, alias expansion fans out internally, SPF/DMARC pass. No external relay or
credentials.

Wiring: root-owned 0700 script in `/usr/local/sbin/`, one line appended to `/etc/pam.d/sshd`
(backup the file first):

```
session optional pam_exec.so quiet /usr/local/sbin/<hook-name>
```

Script behavior (fires on `PAM_TYPE=open_session` only):
- Snapshot the minimal PAM context, fork to a background subshell, exit immediately — a mail
  outage can never delay or break logins.
- Data to collect: UTC timestamp, user, source IP, reverse DNS (short-timeout `getent`), auth
  method + key fingerprint (pull the sshd `Accepted` journal line via the parent PID — the
  fingerprint is the most valuable field), sshd PID.
- Send with `curl --url 'smtp://127.0.0.1:25' --mail-from <BOUNCE_ALIAS> --mail-rcpt
  <SECURITY_ALIAS> --mail-rcpt <POSTMASTER_ALIAS> --upload-file <eml>`.
- Use an existing real mailbox as envelope sender (bounces land somewhere retrievable).

**Hardening the script (verified by injection test):**
- Strip ALL control characters from every PAM-provided field (`PAM_USER`, `PAM_RHOST` are
  attacker-influenced; a raw CRLF in the source IP field can inject a `Bcc:` header). Test with
  an embedded-CRLF injection attempt and assert zero injected headers.
- Debug escape hatch: an env var (root-settable) that writes the composed message to a file
  instead of sending — lets you verify header construction without delivering.
- `trap '' HUP` at the top: background mail work must survive sshd session teardown.

**Dedupe caveat:** if one mailbox sits on multiple aliases (e.g., on both the security alias and
postmaster), Mailcow's duplicate-detection sieve delivers exactly one copy and logs "discard
action" lines — correct behavior, not filtering.

**Silent-failure caveat:** fire-and-forget mail vanishes if the stack is down — pair the email
with a second channel (Telegram bot, log collector, webhook) for redundancy.

### 2. Close-summary email with executed commands (auditd)

Install auditd; add rules for every `execve` by root-login sessions only (low noise — daemons
and container users are excluded automatically by the loginuid match):

```
-a always,exit -F arch=b64 -S execve -F auid=0
-a always,exit -F arch=b32 -S execve -F auid=0
```
(in `/etc/audit/rules.d/`, loaded with `augenrules --load`; `pam_loginuid` is already in the
standard sshd PAM stack and sets loginuid on SSH sessions — verify with
`cat /proc/self/loginuid` inside a session.)

Extend the same hook script: on `PAM_TYPE=close_session`, read the open-time epoch from a
per-session marker file (`/run/<hook>/${PPID}.open` — keyed on the parent sshd PID, which is the
same process for open and close), extract the window's EXECVE commands from
`/var/log/audit/audit.log`, and email the summary. Known auditd limits: shell builtins (`echo`,
`cd`) generate no events; args containing spaces may render hex-encoded.

**Session transcripts as the always-works fallback:** deploy a ForceCommand session wrapper
that records interactive sessions and remote commands via `script(1)` into a root-only
directory, hands the transcript path to the PAM close hook, and appends the last N lines to the
close email. If auditd ever dies, the transcript section still documents the session.
Pass-through required for `scp`/`sftp`/`rsync` (detect via `SSH_ORIGINAL_COMMAND`; note the
sftp subsystem arrives as the sftp-server binary path *with a trailing space* — normalize before
matching). `-N` tunnel-only sessions break under recording wrappers — documented limitation.

### 3. The backdoor hunt (host layer)

Full battery — every layer where an access path, persistence, or trigger can exist:

```bash
# family IoCs (start here if a sibling host is compromised; baseline the SAME distro)
ls -la /usr/lib/x86_64-linux-gnu/libkeyutils.so.1*; readlink -f /usr/lib/x86_64-linux-gnu/libkeyutils.so.1
dpkg -V libkeyutils1; find / -xdev -perm -4000 -type f 2>/dev/null | sort   # FULL raw list, never allowlist-filtered
# auth paths
sshd -T | grep -iE '^(port|permitrootlogin|passwordauthentication)'          # EFFECTIVE config — drop-ins override
passwd -S root; awk -F: '$3==0 {print $1}' /etc/passwd
find / -name "authorized_keys*" -not -path "/proc/*" -not -path "/var/lib/docker/*" 2>/dev/null
grep -rn "pam_exec\|pam_python\|pam_sql" /etc/pam.d/
# persistence triggers
for u in $(cut -f1 -d: /etc/passwd); do c=$(crontab -l -u "$u" 2>/dev/null | grep -v '^#'); [ -n "$c" ] && echo "$u: $c"; done
ls /etc/cron.d/ /etc/systemd/system/*.service /etc/systemd/system/*.timer /etc/systemd/system/*.socket 2>/dev/null
cat /etc/ld.so.preload 2>&1
```

Timestamp forensics: `stat -c "mtime=%y ctime=%z birth=%w %n" <file>` — mtime is trivially
forged; birth/ctime are kernel-set unless the clock was shifted (rule that out: dense continuous
journal entries, no clock-change events, continuous boot list). Correlate every suspect file's
birth time with the package-manager history log — a birth inside an upgrade window = package
artifact; zero package activity at that timestamp = intrusion artifact.

Package-verification limits: a root attacker can poison package metadata — cross-check with
package-history correlation, and never rely on a single clean `dpkg -V` for certification.

### 4. Container-level audit (dockerized mail stacks)

```bash
for c in $(docker ps --format '{{.Names}}'); do
  docker diff $c | grep -E '^C /(bin|sbin|etc|usr|lib|opt)/' | grep -vE '/(log|spool|tmp|run|cache)/'
  docker top $c | awk 'NR>1 {print $11, $12}' | grep -iE 'xmrig|minerd|/tmp|/dev/shm|bash -i'
done
```

Definitive content check for any flagged file: compare md5 against the pristine image (create a
container from the same image sha and copy the file out). In-container IoC sweep: implant files,
executable files in tmp dirs, authorized_keys. Webshell scan: recently modified scripts in
volumes.

### 5. Mail-plane access audit

- **Admin accounts**: query the platform DB (admin table) — every active admin attributed to a
  named owner; deactivated admins still listed = confirm and remove.
- **Login events**: platform's own log table (UI/API logins with source IPs) — map every source
  IP to a named owner; flag unknown.
- **SASL/IMAP senders and logins**: aggregate per account × source IP from MTA/IMAP logs —
  infrastructure relays should come only from operator-owned servers; flag personal mailboxes
  sending from unexpected IPs.
- **Queue**: inspect deferred messages — legitimate notifications vs spam backlog.
- **Sieve/forward rules**: grep mail volumes for redirects to external domains — the classic
  mail-platform persistence.
- **Credential stuffing campaigns**: brute-force attempts against *specific usernames* (vs
  generic) = a compiled target list; verify none of those mailboxes exist and never create them.

### 6. Guest-agent channel (hypervisor → VM)

Guest agents (qemu-ga, vmtoolsd, spice) are root command channels from the hypervisor: the host
layer can `guest-exec` arbitrary commands inside the VM — invisible to SSH logs, auth records,
wtmp, and network monitoring; the only trace is the agent's own journal.

```bash
journalctl -u qemu-guest-agent -u qemu-ga --no-pager | grep 'guest-exec called'
```

Map every command to date + purpose (anti-abuse sweeps, provisioning checks, retire flows are
typical provider-side automation). Retire/decommission flows stop the agent themselves — an
"inactive" agent with a retire-shaped journal is a flag, not a clean state. Masking the unit
denies the channel (trade-offs: provider panel loses graceful shutdown/reporting). The agent
cannot run in a powered-off VM — powering off is a complete channel denial.

## Pitfalls

- **Allowlist-filtered sweeps**: the one unowned file always falls into the "expected" bucket.
  Diff full raw output.
- **Plausible narrative is not verification**: "that's the security collector", "the provider
  runs that agent", "it's just lint-staged" — verify by reading the executable and its journal.
  Names are chosen because they sound benign.
- **Operator tooling is a persistence path**: EDR agents, backup scripts, monitoring relays,
  provider lifecycle automation — audit with the same rigor as unknown binaries.
- **`dpkg -V` clean ≠ clean**: root attackers can poison package metadata; cross-check with
  package-history correlation.
- **mtimes lie**: birth/ctime are kernel-set (fakeable only via clock shift — ruled out by
  journal continuity).
- **Genuine binaries look suspicious**: distros ship things like `arpd` — verify birth time
  inside a package-history window before condemning.
- **cloud-init drop-ins override sshd hardening**: `PasswordAuthentication yes` in a
  `sshd_config.d` drop-in defeats a `no` in the main config (first match wins). Audit `sshd -T`.
- **`PPID` is readonly in shells**: tests that try to set it fail silently — provide an
  overridable session-key variable in hook scripts.
- **Background mail work dies with the session**: SIGHUP teardown kills subshells — `trap '' HUP`.
- **sftp/scp pass-through**: sftp-mode scp sets `SSH_ORIGINAL_COMMAND` to the sftp-server binary
  path (with a trailing space) — normalize and exec the real binary; legacy scp protocol needs
  `eval`, not `exec "$OC"` (which treats the whole string as one program name).
- **Alias double-delivery**: a recipient on multiple aliases gets deduplicated by the platform's
  duplicate sieve — "discard action" log lines are correct behavior, not filtering.
- **Auditd limits**: shell builtins generate no events; args with spaces may render hex-encoded.
- **Unanchored globs in wrappers**: a `*sftp-server*` case matches any command *containing* the
  string — your own audit commands become the failure.

## Checklist

**Detection stack deployment**
- [ ] Open-alert hook installed (root 0700, PAM line appended, original PAM file backed up)
- [ ] Injection test passed (CRLF in source fields creates no headers)
- [ ] Real-login delivery verified to the security alias (postfix status=sent)
- [ ] Close-summary email with auditd command list verified end-to-end
- [ ] Session-transcript fallback verified (ForceCommand wrapper + pass-through tests:
      exec, sftp upload, legacy scp, tunnel behavior documented)
- [ ] Redundant second channel (Telegram/webhook/collector) considered

**Audit sweep**
- [ ] Family IoCs swept; symlink targets match package lists
- [ ] Full raw SUID inventory vs stock; capabilities; eBPF; modules; deleted-binary processes
- [ ] PAM stacks, sudoers, sshd effective config, all authorized_keys, UID-0 and shell accounts
- [ ] Persistence triggers: cron/at/systemd (services+timers+sockets+paths), udev, dbus,
      initramfs, profile.d, python `.pth`, rc.local
- [ ] Timestamp forensics: birth/ctime correlated with package history; clock-shift ruled out
- [ ] Containers: diffs vs images, in-container processes/IoCs, webshells, service DB admins
- [ ] Mail-plane: admin accounts attributed, sieve redirects, SASL/IMAP senders per source IP,
      queue composition, stuffing campaigns vs real mailboxes
- [ ] Guest-agent channel: journal read, every host-executed command mapped to date/purpose
- [ ] Every unconfirmed source IP on an operator-confirmation list
- [ ] Evidence archived (tar -p, SHA-256, transferred, checksum-verified) before deletions

**Decision**
- [ ] Verdict assigned: compromised / exposed / clean / unknown (with the right vocabulary —
      removal is not certification)
- [ ] Rebuild/rotation plan issued with pre-compromise backup restore path where applicable
- [ ] Session history written; corrections appended as dated addenda, never silently rewritten
