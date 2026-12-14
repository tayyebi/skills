---
name: security-incident-investigation
description: Use when a server, container, or workstation may be compromised — hunting backdoors across every persistence layer (accounts, authorized_keys, PAM hooks, cron/systemd/timers/sockets, udev, SUID/setgid/capabilities, shared-library hijacks, package-manager tampering, python startup hooks, kernel modules, eBPF, containers, git hooks), plus timestamp forensics, login attribution, evidence preservation, and the removal-vs-rebuild decision. Read-only until approved; assumes the intruder may have held root for months.
---

# Security Incident Investigation

A layered backdoor hunt for Linux hosts and containers: walk every layer where an *unauthorized
access path + persistence + trigger* can exist, diff reality against a known-good baseline, and
let evidence decide between "genuine package" and "planted artifact". Ends with a verdict
(compromised / exposed / clean / unknown) and an ordered remediation plan.

## When to use

- A sibling host was compromised and you must check the rest of the fleet for the same IoCs.
- A user reports suspicious activity, or an audit must certify a host.
- Before decommissioning a compromised server: archive, audit, then wipe.
- After removing a known implant: verify removal, then hunt for *additional* persistence.

Do **not** use for: continuous monitoring design, defensive hardening from scratch, or CTF-style
exploitation. This is response work on systems you administer.

## Core pattern

A backdoor = an **unauthorized access path** + **persistence** + a **trigger**. Hunt every layer
where those can exist, always diffing against a baseline:

| Layer | What can hide there |
|---|---|
| Network surface | unexpected listeners, NAT/redirect firewall rules |
| Accounts & auth | UID-0 duplicates, rogue `authorized_keys`, sshd drop-in overrides, `AuthorizedKeysCommand`, NOPASSWD sudoers, **PAM `pam_exec` hooks** |
| Execution triggers | cron (all users + system dirs), systemd services/timers/sockets/paths/automounts, sysv rc, udev `RUN+=`, dbus services, initramfs hooks, `if-up.d`, profile.d, python `.pth`, git hooks (`core.hookspath` targets!) |
| Loaded/trusted code | SUID/setgid/capabilities files, `ld.so.preload`, shared-library symlink hijacks, package-manager metadata poisoning, container filesystems vs images |
| Memory & kernel | processes from deleted binaries, eBPF programs, kernel modules |
| Data layer (service-specific) | mail sieve redirects, rogue admin accounts, webshells, git hooks & config injections |

Workflow: **triage battery** (fast sweep) → **login attribution** → **deep dives per layer** →
**timestamp forensics** → **verdict** → **remediation**. Document each phase.

## Implementation notes

### Golden rules

1. **Read-only until approved.** Investigation never modifies the host.
2. **Evidence first**: tar + SHA-256 + download + verify checksum — *then* delete.
3. **Diff FULL raw output against a baseline.** Never clear a host from a filtered/allowlisted
   summary — the one unowned file always falls into the "expected" bucket.
4. **`dpkg -V` / `rpm -V` alone is not proof.** A root attacker can poison package metadata
   (`.md5sums`, `.list`). Correlate file birth times with the package manager's history log.
5. **mtimes lie; inode birth/ctime usually don't** — unless the clock was shifted. Rule that out
   via journal continuity before trusting timestamps.
6. **Shell/cloud TCP probes lie** (proxies complete handshakes). Probe ports from a trusted
   vantage point or via `ssh` itself.
7. **Trust nothing by default.** A plausible name is not verification: a unit called
   `security-log-collector`, a 0700 root script, a "provider VM agent", or a hook that runs
   `lint-staged` must still be read, hashed, journal-checked, and behavior-captured. Narratives
   ("it's our EDR", "that's the backup", "the provider runs that") are claims, not evidence —
   verify what the thing actually executes and does, then record who confirmed it and when.
8. **Rebuild is the only certification.** Root access for months = assume tainted.

### Triage battery (fast sweep)

```bash
# distro quirks first: Debian 12/13 have no rsyslog (auth only in journald) and no wtmp entries;
# Debian ships arpd + libkeyutils.so.1.10 as GENUINE files — baseline the same distro before calling IoCs.
id; hostname; head -2 /etc/os-release; uptime

# family IoCs (start here if a sibling host is compromised)
ls -la /usr/lib/x86_64-linux-gnu/libkeyutils.so.1* /lib/x86_64-linux-gnu/libkeyutils.so.1*
readlink -f /usr/lib/x86_64-linux-gnu/libkeyutils.so.1     # must match dpkg -L libkeyutils1
dpkg -V libkeyutils1

# full raw SUID inventory (never allowlist-filtered)
find / -xdev -perm -4000 -type f 2>/dev/null | sort

# auth paths — EFFECTIVE sshd config (drop-ins override the main file; first match wins)
sshd -T | grep -iE '^(port|permitrootlogin|passwordauthentication)'
grep -riE '^\s*(PermitRootLogin|PasswordAuthentication)' /etc/ssh/sshd_config /etc/ssh/sshd_config.d/ | grep -v '#'
passwd -S root                                             # P = password set/unlocked
awk -F: '$3==0 {print $1}' /etc/passwd                     # UID 0
find / -name "authorized_keys*" -not -path "/proc/*" -not -path "/var/lib/docker/*" 2>/dev/null
grep -rn "pam_exec\|pam_python\|pam_sql" /etc/pam.d/       # PAM hooks (stock Ubuntu stacks end in pam_permit — normal)

# persistence triggers
for u in $(cut -f1 -d: /etc/passwd); do c=$(crontab -l -u "$u" 2>/dev/null | grep -v '^#'); [ -n "$c" ] && echo "$u: $c"; done
ls /etc/cron.d/ /etc/cron.daily/ /etc/cron.hourly/; ls /var/spool/cron/atjobs/ 2>/dev/null
ls /etc/systemd/system/*.service /etc/systemd/system/*.timer /etc/systemd/system/*.socket 2>/dev/null
ls /etc/udev/rules.d/; ls /etc/initramfs-tools/hooks/ 2>/dev/null
cat /etc/ld.so.preload 2>&1                                # absent = good
find /usr/lib/python3* -name "*.pth" -path "*site-packages*" 2>/dev/null

# guest-agent command journals — providers/hosts execute commands INTO VMs via qemu-ga;
# the journal records every one (IoC hunts, /etc/shadow reads, retire flows)
ls /etc/systemd/system/ | grep -iE 'qemu|ga\.service|vmtools|spice'
systemctl is-active qemu-guest-agent qemu-ga 2>/dev/null
journalctl -u qemu-guest-agent -u qemu-ga --no-pager 2>/dev/null | grep -E 'guest-exec called'
ls /var/tmp/qga-retire* /run/qga* 2>/dev/null             # provider lifecycle automation leftovers

# package integrity
dpkg -V openssh-server sudo systemd bash coreutils util-linux login 2>&1 | grep -v "Permission denied"
```

### Login attribution

Attribute EVERY accepted login to a human or documented automation:

```bash
zgrep -h "Accepted" /var/log/auth.log* 2>/dev/null | sed -E "s/.*Accepted ([a-z]+) for ([^ ]+) from ([0-9.]+) .*/\1 \2 \3/" | sort | uniq -c | sort -rn
zgrep -h "Accepted publickey" /var/log/auth.log* 2>/dev/null | grep -oE "SHA256:[A-Za-z0-9+/=]+" | sort | uniq -c | sort -rn
journalctl -u ssh --no-pager | grep -c "Accepted password"  # separate password successes from key logins
```

- Fingerprint all authorized_keys entries with `ssh-keygen -lf <file>` (it handles option-prefixed
  lines like `from=` and `restrict,command=`; manual field parsing doesn't).
- Build the table: fingerprint → key name → source IPs → first/last seen → verdict.
- A fingerprint that authenticates but isn't in the current file = rotated-out key (confirm dates
  vs file mtime) **or** an anomaly — check for `AuthorizedKeysCommand` before assuming.
- Every unconfirmed source IP goes on an operator-confirmation list; never self-resolve.
- Separate failures from successes when counting (a username line appears in both).

### Deep dives

| Layer | Checks |
|---|---|
| PAM | every `/etc/pam.d/*` for `pam_exec/pam_python/pam_sql`; stock Ubuntu stacks end in `pam_permit` (normal) |
| sudoers | full file + sudoers.d; NOPASSWD users must exist |
| systemd | services AND timers/sockets/paths/automounts/mounts; user units; generators. For EVERY custom unit: `systemctl cat UNIT` (read ExecStart, env, User), hash the referenced binaries/scripts, then read the unit's own journal — it is a behavioral record of what actually ran |
| udev | `/etc/udev/rules.d/` for `RUN+=` |
| dbus | `/etc/dbus-1/system.d/`, `/usr/share/dbus-1/system-services/` |
| sysv | `/etc/rc*.d/S*` vs stock |
| capabilities | `getcap -r / 2>/dev/null | grep -v docker` |
| kernel | `lsmod` names vs stock; `bpftool prog list` (systemd tracing/cgroup-device programs are normal) |
| processes | `ls -la /proc/[0-9]*/exe | grep deleted` — stock daemons pending post-upgrade restart are benign |
| python | `.pth` files in site-packages |
| shell | `/etc/profile.d/`, `/etc/bash.bashrc`, `~/.ssh/rc`, `~/.config/systemd` |
| git | hooks (any non-`.sample` AND every `core.hookspath` target — read full contents; a 57-byte hook can source another file), config keys: `packObjectsHook`, `hooksPath`, `sshCommand`, `fsmonitor`, `pager`, `alias`, `filter.*`, `.gitattributes` smudge, `.gitmodules`, remote hosts. Follow the execution chain: a hook calling `npx lint-staged` pulls a package-defined script — audit package.json scripts too |

### Execution-behavior verification — trust nothing, dig in

Listing a suspicious-named unit is not enough, and a *legitimate-sounding* unit is not safe.
For every custom unit, hook, agent, or operator tool (EDR, monitoring, backup, collector,
provider agent), run the five-step verification and record the result:

1. **Read**: full unit file (`systemctl cat`), every ExecStart line, every script it calls
   (follow the chain — a 57-byte hook sourcing `_/husky.sh` leads to package scripts).
2. **Hash + attribute**: `md5sum`/`sha256sum` each executable/script; attribute to a package
   (`dpkg -S` / `rpm -qf`) or to a named owner — unowned = suspect.
3. **Read its journal**: `journalctl -u UNIT` is a behavioral record of what the thing actually
   executed and contacted. A qemu-ga journal exposed a provider command channel; a milter,
   collector, or "cleaning agent" journal will expose theirs.
4. **Capture runtime side effects**: transient files in /run//var/tmp, outbound connections,
   spawned children (race-read transient files the way login-staging hooks were exposed).
5. **Operator confirmation, dated**: "that's ours" is recorded as *who confirmed, when* —
   and re-verified after every update of that software.

Concretely on a mail/panel host, this means even the operator's own tooling gets audited:
the EDR agent, the log collector, the backup cron and its script, the firewall updater, the
retire/lifecycle automation. Any of them is a persistence path if their owner was breached.

### Container-level sweep

```bash
for c in $(docker ps --format '{{.Names}}'); do
  docker diff $c | grep -E '^C /(bin|sbin|etc|usr|lib|opt)/' | grep -vE '/(log|spool|tmp|run|cache)/'
  docker top $c | awk 'NR>1 {print $11, $12}' | grep -iE 'xmrig|minerd|/tmp|/dev/shm|bash -i'
done
# definitive content check for a flagged file (image sha from docker inspect .Image):
docker create --name verify <IMAGE_SHA> && docker cp verify:<path> /tmp/img_copy && md5sum /tmp/img_copy
# webshells + data-layer
find /var/lib/docker/volumes -name "*.php" -mtime -90 2>/dev/null
```

### Service-specific (mail / git / panel examples)

- Mail platform: query the admin/user tables (rogue admins, newest accounts), scan mail volumes
  for `*.sieve` redirects (persistence = a filter that forwards mail out), aggregate SASL/IMAP
  login sources per account, and separate authentication *failures* from *successes* before
  counting. Know the at-rest encryption story: per-box crypto keys stored on the same host do not
  protect mail from host-root attackers.
- Panel/CI: if deploy automation authenticates with a *password* stored in CI secrets, treat any
  workflow/repo compromise as instant root — the supply chain is part of the blast radius.

### Verdict vocabulary & false-alarm patterns

| Pattern | Meaning | Lesson |
|---|---|---|
| Genuine package binary flagged (e.g., `arpd`) | distro does ship it; birth time sits inside an apt/dpkg-history window | correlate every suspect file with package-manager history |
| SUID file present but prior audit said "clean" | prior audit used an allowlist-filtered summary | never trust filtered summaries |
| Config "modified" per package verification | operator tooling (PAM hooks, hardening) | read the file before judging |
| Host key changed on SSH | reinstall/reprovision vs MITM | compare old/new fingerprints; ask the operator; verify in provider console |
| `PasswordAuthentication yes` despite config `no` | drop-in override (first match wins) | audit effective config, not the main file |
| Process from deleted binary | stock daemon pending post-upgrade restart | benign if the name is stock |
| Repeated auth failures against one username | targeted credential stuffing | verify the account doesn't exist; count failures separately from successes |
| Clock-shift suspicion | journal continuity test | dense continuous entries + no clock-change messages + continuous boot list = genuine timestamps |

### Timestamp forensics

```bash
stat -c "mtime=%y ctime=%z birth=%w %n" <file>
find / -xdev -newerct "YYYY-MM-DD HH:MM" ! -newerct "YYYY-MM-DD HH:MM" 2>/dev/null   # ctime window sweep
journalctl --list-boots --no-pager                                                    # continuity/gaps
journalctl --since "..." --until "..." --no-pager | grep -iE "clock|time change|synchronized"
```

- mtime is trivially forged; birth/ctime are set by the kernel — **unless the clock was rolled
  back**, which journal continuity (dense entries, continuous boot list, no clock-change events)
  rules out.
- Correlate every suspect file's birth time with the package-manager history log: a birth inside
  an upgrade window = package artifact; zero package activity at that timestamp = intrusion artifact.
- A later clean forensic capture that predates the suspect file's birth upgrades suspicion to
  certainty (implant existed at audit date ⇒ timestamps are genuine).

## Pitfalls

- **Allowlist-filtered sweeps**: the one unowned file always falls into the "expected" bucket.
  Diff full raw output.
- **Poisoned package metadata**: `dpkg -V` clean ≠ clean when the attacker edited
  `/var/lib/dpkg/info/*.md5sums`. Cross-check with package-history correlation.
- **Host-root access defeats at-rest encryption**: per-box crypto keys stored on the same
  compromised host protect nothing from the attacker who has that host.
- **CI-held passwords**: deploy automation that authenticates as root with a password stored in
  CI secrets makes every workflow/repo compromise instant root (supply chain = blast radius).
  Provision a deploy key and disable password auth.
- **Attribution requires history**: shell history absence means the operator can't attribute an
  artifact either — flag it, don't assume.
- **Unreadable root-owned 0700 scripts** referenced from PAM/CI need `sudo` review. If sudo
  content review isn't possible, capture the *runtime behavior* (race-read the transient files it
  writes) and verify it against the documented data model.
- **Trusting a changed host key blindly** on a host that wasn't rebuilt: pin the new fingerprint
  only after operator/provider confirmation.
- **Wrong host, wrong audit**: when auditing a fleet, confirm which server you're on before
  recording findings; one host's artifacts are not another's.
- **Plausible narrative is not verification**: "that's the security collector", "the provider
  runs that agent", "it's just lint-staged" — every one of these claims must be verified by
  reading the executable and its journal. Names are chosen precisely because they sound benign.
- **Operator tooling is a persistence path**: EDR agents, backup scripts, monitoring relays,
  provider lifecycle automation run as root with scheduled or event triggers. Audit them with
  the same rigor as unknown binaries — their owner can be breached too.
- **Guest agents are a command channel from the hypervisor**: qemu-ga journals record every
  `guest-exec` the host side ran into the VM (IoC hunts, `/etc/shadow` reads, retire flows).
  Dismissing agent units as "normal VM agents" without reading their journal is the same
  rationalization error as allowlist-filtered SUID sweeps. Check the journal on every VM.

## Checklist

- [ ] Identity, distro, uptime, evidence-source coverage recorded
- [ ] Family IoCs swept (compromised-sibling artifacts) + symlink targets match package lists
- [ ] Full raw SUID inventory vs stock; capabilities; eBPF; modules vs stock; deleted-binary processes
- [ ] PAM stacks, sudoers, sshd effective config, all authorized_keys, UID-0 and shell accounts
- [ ] cron/at/systemd services+timers+sockets+paths, udev, dbus, initramfs hooks, profile.d, python `.pth`
- [ ] Guest-agent journals (qemu-ga `guest-exec` history) reviewed
- [ ] Every custom unit: ExecStart read, referenced executables hashed, unit journal reviewed
- [ ] Every non-sample git hook and hooksPath target read in full (execution chain followed)
- [ ] Operator tooling (EDR, backup, monitoring, provider agents) audited with the five-step verification
- [ ] Every accepted login attributed (user, IP, key fingerprint); failures counted separately
- [ ] Containers: diffs vs images, in-container processes/IoCs, webshells, service DB admins + data-layer rules
- [ ] Timestamp forensics: birth/ctime correlated with package history; clock-shift ruled out
- [ ] Evidence archived (tar -p, SHA-256, transferred, checksum-verified) before any deletion
- [ ] Verdict assigned with the right vocabulary; open items and required rotations listed
- [ ] Session history written (commands, findings, limitations — corrections appended, not erased)
