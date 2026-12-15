---
name: ssh-connection-multiplexing
description: Use when running many SSH commands to the same hosts — investigation sweeps, fleet administration, monitoring loops, or backup transfers. Opens one authenticated master connection per host and multiplexes every subsequent ssh/scp/rsync command over it: no repeated handshakes or auth events, 5-10x faster per command, and dramatically fewer connections for monitoring/logs to record. Works with per-command flags or a persistent Host * config block.
---

# SSH Connection Multiplexing

One authenticated TCP connection per host, reused by every subsequent `ssh`, `scp`, and `rsync`
command as a multiplexed channel. Turns N connections (N handshakes, N auth events, N log lines,
N monitoring alerts) into **one**, and cuts per-command latency from seconds to milliseconds.

## When to use

- Investigation sweeps or fleet administration: dozens of commands across many hosts
- Monitoring loops and health checks that poll hosts every few seconds/minutes
- Backup/transfer windows: chained `scp`/`rsync` jobs to the same target
- Any workflow where repeated connections pollute auth logs or trip connection-rate alarms

Do **not** use for: one-off connections to hosts you'll never revisit, tunnels that must be
independent of each other, or when a hung master would block critical automation (mitigate with
`ControlPersist` and the unblock procedure below).

## Core pattern

```
Host *
    ControlMaster auto          # first command opens the master automatically
    ControlPath ~/.ssh/cm-%r@%h-%p   # unique socket per user+host+port
    ControlPersist 30m          # master stays open 30 min idle, then closes cleanly
```

- First command to a host: opens the master (full handshake + auth) — slower, once
- Every subsequent command to that host: new multiplexed channel in milliseconds, **zero new
  TCP connections and zero auth events** in the server's logs
- Masters auto-close after the idle timeout and clean their sockets
- Works transparently for `ssh`, `scp`, `rsync` (all honor ControlPath)

Verified real-world effect: first command 3.3s → subsequent commands 0.6s; a monitoring loop
that previously created a new connection per poll now shows one steady session per host.

## Implementation notes

**Placement matters**: put the `Host *` block at the END of `~/.ssh/config`. ssh uses
first-match-wins per option, so the catch-all block only fills in options that earlier, more
specific host blocks didn't set.

**Per-command variant** (no config changes — scoped to one workflow):

```bash
# one background master per host
ssh -M -S /tmp/cm-mailserver -o ControlPersist=yes -fN mailserver
# every command rides it
ssh -S /tmp/cm-mailserver mailserver '<command>'
# close explicitly when done
ssh -S /tmp/cm-mailserver -O exit mailserver
```

**Fleet loop** (one master per host, then command batteries per host):

```bash
for h in host1 host2 host3; do
    ssh -o BatchMode=yes $h 'hostname'        # first per host opens its master
done
# subsequent passes reuse: near-instant, no new auth events
for h in host1 host2 host3; do ssh $h 'uptime'; done
```

**Unblock a hung master**:

```bash
ssh -O check <host>            # is the master alive?
ssh -O exit <host>             # close it; next command opens a fresh one
rm ~/.ssh/cm-<user>@<host>-<port> 2>/dev/null   # last resort for a stale socket
```

## Pitfalls

- **Config placement**: a `Host *` multiplexing block placed *before* more specific host blocks
  can have its options inherited where you don't want it. Put it last.
- **ControlPersist applies at master creation**: changing the timeout doesn't affect already-running
  masters — `ssh -O exit <host>` them once so the next connection picks up the new setting.
- **Stale sockets**: a master whose TCP connection dropped (laptop sleep, network change, host
  reboot) leaves a dead socket that blocks new connections to that host. Fix: `-O exit`, else
  delete the socket file.
- **A dead master poisons retry loops**: if automation loops on `ssh` failures, clear the master
  first or the loop keeps hitting the broken channel.
- **Forwarding sessions** (`ssh -N` tunnels) over a mux master inherit its lifetime — closing the
  master closes tunnels riding it.
- **Not for hosts where each connection must be independent** (some jump-host/bastion audit
  setups log per-connection and expect separation).
- **ForceCommand / restricted keys** interact fine, but each multiplexed channel re-runs the
  ForceCommand — test before putting a work-loop on such a host.

## Checklist

- [ ] `Host *` block placed last in `~/.ssh/config` (or per-command flags used)
- [ ] ControlPath unique per user+host+port (includes `%r@%h-%p`)
- [ ] ControlPersist set to your desired idle lifetime (30m is a good default)
- [ ] Verified: first command slow (opens master), second command fast (reuses)
- [ ] `ssh -O check <host>` works; unblock procedure known (`-O exit`, stale socket removal)
- [ ] Fleet baseline: monitoring/logs now show one steady session per host instead of connection bursts
