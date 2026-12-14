---
name: network-triggered-backdoor-detection
description: Use when hunting for a dormant, network-triggered backdoor on a Linux host — mechanisms with no listening port that activate on a packet signal (port-knocking, single-packet authorization, raw/packet-socket sniffers, traffic-inspecting daemons, XDP/TC/eBPF hooks, or malware waiting on a network event). Read-only inspection with distribution-native tools; covers socket-to-process attribution, capability review, kernel hooks, firewall triggers, persistence paths, and evidence-safe escalation. A clean result is never proof of integrity.
---

# Detecting Dormant Network-Triggered Backdoors on Linux

A system can have **no unexpected TCP or UDP listening port and still contain a
packet-triggered mechanism** — a dormant implant that watches traffic below the socket layer
and activates only after receiving a secret signal. Checking listening ports alone is not
sufficient. This skill hunts that class of mechanism using distribution-native, read-only tools.

## When to use

- Port-knocking or single-packet-authorization mechanisms that open a service after a packet sequence
- Programs that inspect ICMP/TCP/UDP packet contents for a secret trigger
- Packet-capture listeners that activate a command channel or modify firewall rules
- Kernel-level network hooks: XDP, traffic-control (TC), eBPF
- Malware that waits for a network event before spawning a process or dialing out

**Audience:** admins/incident responders on Debian, Ubuntu, AlmaLinux, and similar distros.
**Do** run from a privileged account (out-of-band console preferred). **Do not initially:** reboot,
kill processes, flush firewall rules, delete files, unload modules, send guessed trigger
sequences, or install tools on a possibly-compromised host before preserving evidence.
**Native-tool availability varies** — never install missing tools on the investigated host just
to complete the checklist.

## Core pattern

Nine phases; every phase is read-only. Treat each observation as a *lead* — the backdoor shows
itself when independent findings support one explanation.

```
1. Capture state        → sockets, processes, routes, packet/raw socket tables
2. Attribute            → correlate socket inodes to owning processes (owner or orphan?)
3. Privileges           → who may create raw/packet sockets (capabilities)
4. Kernel hooks         → XDP / TC filters / eBPF / modules (below-socket inspection)
5. Firewall triggers    → nftables/iptables port-knock & conditional-grant mechanisms
6. Persistence          → systemd units/timers, cron, startup scripts, deleted-executables-running
7. Outbound evidence    → triggered backdoors dial OUT rather than listen
8. Correlate            → independent findings that agree beat any single lead
9. Escalate or close    → per the escalation criteria; preserve evidence first
```

## Implementation notes

### Phase 1 — capture state

```bash
umask 077; mkdir -p "$HOME/network-backdoor-investigation"; cd "$HOME/network-backdoor-investigation"
date -u; hostnamectl; uname -a; cat /etc/os-release; uptime
ip -br addr; ip route; ip rule
ps auxfww > processes.txt; ss -aepn > sockets-all.txt; ss -tulpen > sockets-listening.txt
ip -details link show > network-links.txt; ip route show table all > routes.txt
```

Protect collected output: process arguments, connection details, and logs may contain secrets.

### Phase 2 — sockets and listeners

```bash
ss -tulpen; ss -ap
cat /proc/net/packet      # non-empty (beyond header) = packet sockets exist → attribute in phase 3
cat /proc/net/raw /proc/net/raw6
cat /proc/net/tcp /proc/net/tcp6 /proc/net/udp /proc/net/udp6   # supplement to ss, not a substitute
```

Investigate: unexpected listeners; all-interface binds that should be local-only; unfamiliar
owners; recurring connections. Do not treat an unfamiliar port as malicious — identify the owning
process and whether it belongs to an approved package.

### Phase 3 — attribute socket inodes to processes

```bash
INODE=123456   # from the /proc/net/* entry
for fd in /proc/[0-9]*/fd/*; do
  target=$(readlink "$fd" 2>/dev/null) || continue
  [ "$target" = "socket:[$INODE]" ] || continue
  pid=${fd#/proc/}; pid=${pid%%/*}
  ps -fp "$pid"; readlink "/proc/$pid/exe"; tr '\0' ' ' < "/proc/$pid/cmdline"; echo
done
# per-process context
PID=1234; ps -fp "$PID"; readlink "/proc/$PID/exe"; readlink "/proc/$PID/cwd"
tr '\0' ' ' < "/proc/$PID/cmdline"; cat "/proc/$PID/status" "/proc/$PID/cgroup"
```

No owning process ≠ ownerless malware: the process may have exited, inspection may be
permission-blocked, or the socket lives in another execution context (container, namespace).
Determine: expected executable path? known package? expected parent? appropriate account?
justified capabilities/namespaces?

### Phase 4 — capabilities

```bash
for p in /proc/[0-9]*; do
  grep -Eq '^Cap(Eff|Prm|Amb):[[:space:]]*[0-9a-fA-F]*[1-9a-fA-F]' "$p/status" 2>/dev/null || continue
  echo "=== PID ${p##*/} ==="; grep -E '^(Name|Uid|CapEff|CapPrm):' "$p/status"
  readlink "$p/exe" 2>/dev/null; tr '\0' ' ' < "$p/cmdline" 2>/dev/null; echo
done
getcap -r / 2>/dev/null        # if already installed
```

Key capabilities for network-triggered mechanisms: `CAP_NET_RAW` (raw/packet sockets),
`CAP_NET_ADMIN` (network administration), `CAP_SYS_ADMIN` (broad). Non-zero masks are leads, not
verdicts — interpret the masks, and expect legitimate services (monitoring, container networking)
to hold these.

### Phase 5 — kernel-level network hooks

```bash
ip -details link show                          # XDP attachments per interface
tc qdisc show; tc filter show dev "$IFACE" ingress; tc filter show dev "$IFACE" egress
ls -la /sys/fs/bpf /sys/kernel/tracing /sys/kernel/debug/tracing 2>/dev/null
cat /proc/modules; lsmod
```

Unexpected TC filters/XDP programs need investigation but may be legitimate shaping, container
networking, or security controls. The BPF filesystem and tracing mounts are **not** a complete
eBPF inventory — without dedicated tooling you cannot comprehensively enumerate programs and
links; document that limitation. Module presence alone proves nothing — verify origin against a
package/kernel baseline.

### Phase 6 — firewall and packet-trigger mechanisms

```bash
nft list ruleset                                # dynamic sets+timeouts, packet marks, redirects/DNAT,
iptables-save; ip6tables-save                   # unusual ICMP handling, pattern-based grants
systemctl list-units --all --no-pager | grep -Ei 'firewall|iptables|nft|knock|port'
grep -RniE 'knock|fwknop|iptables|nft|icmp|raw|packet' \
    /etc/systemd /etc/cron.d /etc/cron.daily /usr/local/bin /usr/local/sbin 2>/dev/null
```

Port-knocking/SPA often manifest as *conditional firewall grants*. Lead-generation only: the
grep misses renamed, encoded, dynamically generated implementations and can return harmless hits.

### Phase 7 — persistence and activation paths

```bash
systemctl list-units --type=service --all --no-pager; systemctl list-unit-files --all --no-pager
systemctl list-timers --all --no-pager
find /etc/systemd /usr/lib/systemd /lib/systemd -type f -ls 2>/dev/null   # unfamiliar unit? systemctl cat UNIT
cat /etc/crontab; ls -la /etc/cron.d /etc/cron.hourly /etc/cron.daily /etc/cron.weekly /etc/cron.monthly
ls -la /var/spool/cron /var/spool/cron/crontabs 2>/dev/null
find /etc/init.d /etc/profile.d -type f -ls 2>/dev/null; [ -f /etc/rc.local ] && cat /etc/rc.local
for p in /proc/[0-9]*; do exe=$(readlink "$p/exe" 2>/dev/null); case "$exe" in *' (deleted)') echo "Review ${p##*/}: $exe";; esac; done
```

### Phase 8 — outbound activity

```bash
ss -tpn; ss -upn               # unexpected destinations/processes/timing — correlate to owning process
ip -s -s link; cat /proc/net/dev      # aggregate counters only
cat /proc/net/snmp /proc/net/netstat # protocol-stat trends, no trigger visibility
```

Triggered backdoors dial **out** instead of listening. `/proc/net/*` files expose kernel state
and counters — **never** claim they provide packet-level visibility. If packet evidence is
required and no approved capture tool exists, capture at a tap/switch mirror/hypervisor/upstream
monitor instead. Never send guessed trigger sequences at a production host.

### Correlation table — leads that combine into a verdict

| Observation | Interpretation | Action |
|---|---|---|
| Unexpected packet socket | process receives link-layer traffic | identify inode owner + executable |
| Unexpected raw socket | process uses raw protocols | owner, purpose, provenance |
| Unknown process with `CAP_NET_RAW` | raw/packet operations possible | verify binary, service, business purpose |
| Unknown XDP/TC attachment | traffic processed at interface/kernel level | compare with approved network config |
| Unrecognized BPF program/link | kernel-level processing | complete inventory via trusted tooling |
| Dynamic firewall rules | conditional access grants | trace rule ownership/change history |
| Unknown service or timer | persistence / delayed activation | inspect unit definition + executable |
| Unexpected outbound connection | C2 or other triggered activity | attribute process, correlate logs |
| Deleted executable still running | code gone from disk, alive in memory | preserve evidence, investigate provenance |

Do **not** label a server compromised merely because it has a raw socket, a network capability,
an eBPF program, or an unfamiliar port — validate against host role and known-good baseline.

### Escalation criteria

Escalate when found: unexplained packet/raw socket owned by an untrusted executable; unauthorized
XDP/TC/eBPF attachment; unexplained conditional firewall grant; unknown privileged process with
network-monitoring capability; suspicious executable with persistence + unexplained outbound
activity; evidence the running kernel or inspection tools were modified.

Preserve: UTC timestamps + host identity; process listings/metadata; socket tables and
socket→process mappings; firewall/routing config; unit/timer/scheduled-task definitions; relevant
logs; package and executable metadata; approved network captures; hashes of everything collected.
Do not modify or delete artifacts before evidence collection unless containment is urgent. For
suspected **kernel** compromise, do not rely on commands executed inside the suspect OS — use a
trusted rescue environment or external forensic process.

## Pitfalls

- **Listening-port-only checks** miss the entire dormant class — a packet-triggered implant has
  nothing to see in `ss`.
- **Raw/packet sockets are normal** for monitoring, virtualization, and container networking —
  attribute before judging.
- **Installed package files replaced without SUID changes** bypass SUID sweeps — verify binaries
  against package databases.
- **`/proc/net/*` is not a packet capture** — claiming payload visibility from it is wrong.
- **Rootkit concealment**: a kernel implant can hide processes, sockets, modules, and even the
  answers of inspection tools; repeat critical checks from a trusted rescue environment and verify
  the boot chain.
- **Installing tools on the suspect host** taints evidence and may trip attacker monitoring.
- **Guessed triggers against production** can activate what you are hunting.

## Checklist

Record each item as **Pass**, **Finding**, **Not Applicable**, or **Unable to Verify**.

### Network visibility
- [ ] TCP/UDP listeners identified and attributed
- [ ] Packet sockets identified and attributed
- [ ] Raw IPv4/IPv6 sockets identified and attributed
- [ ] Unexpected socket owners investigated

### Privileges and processes
- [ ] Processes with network capabilities reviewed
- [ ] File capabilities reviewed (where `getcap` available)
- [ ] Executable paths, command lines, parent processes reviewed
- [ ] Deleted-executables-still-running investigated

### Kernel and network hooks
- [ ] Interfaces and XDP attachments reviewed
- [ ] TC qdiscs/filters reviewed (where `tc` available)
- [ ] BPF interfaces inspected; inventory limitations documented
- [ ] Kernel modules reviewed

### Activation and persistence
- [ ] nftables/iptables reviewed; firewall-related services reviewed
- [ ] systemd services and timers reviewed
- [ ] Cron and startup scripts reviewed
- [ ] Packet-trigger / port-knocking configuration investigated

### Behavior and integrity
- [ ] Current outbound connections reviewed; traffic evidence considered
- [ ] Compared against a trusted baseline (per server role — a monitoring host, hypervisor,
      router, database, and web server legitimately differ)
- [ ] Kernel-level concealment considered; verify-from-rescue-environment noted where applicable
- [ ] Every "Unable to Verify" recorded

### Outcome (choose one)
- **No suspicious findings identified** — checks found no indicators; **not** proof the host is clean
- **Suspicious findings require investigation** — one or more observations unexplained
- **Likely compromise** — multiple findings support network-triggered functionality
- **Unable to determine** — visibility/permissions/integrity limits prevent assessment
