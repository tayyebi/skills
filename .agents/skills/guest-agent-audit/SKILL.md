---
name: guest-agent-audit
description: Use when auditing or locking down hypervisor guest-agent channels on Linux VMs — qemu-guest-agent (qemu-ga), VMware open-vm-tools/vmtoolsd, SPICE vdagent, and any provider-installed agent. These agents are root command channels from the hypervisor side: the host layer can and does execute arbitrary commands inside the VM (guest-exec, file reads, shadow extraction, retire/decommission flows). Covers journal forensics to reconstruct every command ever executed into the VM, fleet-wide agent-state baselining, masking/disablement trade-offs, and the operational traps (retire automation, provider sweeps, wrong-OS misfires).
---

# Guest Agent Audit — The Hypervisor's Root Channel Into Your VM

A guest agent is a **root command channel from the hypervisor into your VM**. If the host layer
(or whoever controls it) runs `guest-exec`, commands execute inside your VM as root — filesystem
sweeps, `/etc/shadow` reads, config changes, retirement flows — none of which appear in SSH
logs, auth records, or wtmp. The channel is invisible to network monitoring entirely.

**Assume every agent-capable VM grants its hypervisor operator:**
- Arbitrary command execution (`guest-exec`) as root
- File read/write inside the guest (`guest-file-*`)
- Shutdown/reboot, network config inspection, credential-file reads

This is normal provider capability — but it must be **documented, journaled, and consciously
allowed**, not silently ignored.

## When to use

- Any VM audit (same battery as host compromise triage — agents are a persistence/command layer)
- After detecting an agent unit you did not consciously install
- Fleet-wide agent-state baselining (which VMs expose the channel, which are masked)
- When investigating unexplained sessions absent from wtmp (guest-exec leaves no auth records)
- Before/after a provider announces decommission, migration, or "maintenance"
- When a provider abuse team hunts malware on customer VMs (their sweeps land in your journal)

## Core pattern

```
1. Inventory     → which agent units exist, are enabled/active/masked, and run now
2. Journal       → read the agent's journal: it logs every command the host sent (guest-exec …)
3. Analyze       → date, purpose, and blast radius of each command; correlate with events
4. Decide        → keep (provider ops needed) or mask (deny the channel)
5. Baseline      → fleet table + journals archived as evidence; monitor for new entries
```

## Implementation notes

### Inventory (every VM)

```bash
# units — note state and whether you installed them
systemctl list-unit-files | grep -iE 'qemu|vmtools|spice|guest|vz|ovirt'
systemctl is-active qemu-guest-agent qemu-ga vmtoolsd open-vm-tools spice-vdagentd 2>/dev/null
ps aux | grep -E '[q]emu-ga|[v]mtoolsd|[s]pice-vd'
ls /etc/systemd/system/ | grep -iE 'qemu|ga\.service|vmtools|spice'
ls -la /dev/virtio-ports/ 2>/dev/null          # the channel device itself (org.qemu.guest_agent.0)

# the evidence — the agent's journal records every command the host side ran
journalctl -u qemu-guest-agent -u qemu-ga --no-pager | grep 'guest-exec called'
zgrep -h 'guest-exec called' /var/log/syslog* 2>/dev/null
ls /var/tmp/qga-retire* /run/qga* 2>/dev/null   # provider lifecycle automation leftovers
```

### Reading the journal

`guest-exec called: "<command>"` lines are the complete command the hypervisor executed, as root,
with arguments. Map each to date + purpose:
- IOC sweeps grepping filesystems for malware/kit keywords (provider abuse teams; expect brand
  names of platforms the provider protects)
- Credential/config checks: `sshd -T` dumps, cloud-init user-data greps, `/etc/shadow` reads
- Inventory scripts (hostname/IP echo, base64-wrapped)
- Lifecycle: `qga-retire` / decommission / migration automation — **operational urgency**: verify
  with the provider what is being retired and when

Also audit **non-qemu agents the same way**: `vmtoolsd` (VMware — runs scripts via
`vmware-toolbox-cmd`/host guest operations), `spice-vdagent` (console channel), and any
provider-installed collector. Both may coexist on one VM (mixed virtualization signals).

### Disable / mask (deny the channel)

```bash
systemctl mask qemu-guest-agent.service qemu-ga.service 2>/dev/null
systemctl stop qemu-guest-agent 2>/dev/null; pkill -x qemu-ga 2>/dev/null   # static-unit leftovers run outside systemd
```
- Masking beats disable: static/indirect/aliased units and init.d scripts restart otherwise.
- A stopped agent can be re-started by the host side only if the unit isn't masked.
- Trade-offs to record: provider panel loses graceful shutdown and agent reporting; abuse-team
  sweeps and retire flows lose the channel; SPICE console clipboard/sharing lost.
- The virtio device (`/dev/virtio-ports/org.qemu.guest_agent.0`) remains — only masking the agent
  stops the conversation; removing the device requires the provider.

### Fleet baseline

Build the table for every VM: host → agent units → state (active/masked/inactive) → journal size
→ last guest-exec date → decision (keep/masked) → owner-confirmed-by. Re-run on a schedule;
**any new `guest-exec` line after your baseline date is an alert**, and any agent unit that
appears on a host that never had one is an incident.

## Pitfalls

- **"Normal VM agent" is not a verdict.** The journal is the audit — a qemu-ga unit dismissed as
  stock once hid a provider command channel running `/etc/shadow` extraction sweeps.
- **Metadata-vs-content confusion in docker/ tar tools**: a file changed only by chmod still shows
  as modified; verify content against the image before judging.
- **Cross-OS automation misfires happen**: Windows commands (`cmd.exe /c reg query …`) have been
  observed executed on Linux guests by provider orchestration — evidence the automation is
  fleet-wide and loosely targeted, and another reason to mask channels you don't need.
- **Provider sweeps read secrets**: sweeps grep user-data and config files for
  passwords/API keys — treat anything matching as read by the provider layer, and rotate if the
  provider boundary is not fully trusted.
- **Retire flows arrive unannounced**: decommission automation may run while the VM still holds
  live services. Keep backups off-host; verify service health after any unexplained guest-exec
  burst; contact the provider when retire units appear without a ticket.
- **Flaky VM network + long evidence transfers**: capture the small journal files individually;
  a dropped connection mid-tarball wastes the window.

## Checklist

- [ ] All agent units inventoried (qemu-ga, vmtoolsd, spice, provider collectors) with state
- [ ] Agent journals read; every `guest-exec` mapped to date + purpose
- [ ] Credential reads (`/etc/shadow`, user-data greps) identified and secrets rotated if the
      provider boundary is not fully trusted
- [ ] Retire/lifecycle automation events confirmed with the provider
- [ ] Channel decision recorded per VM: keep (provider ops required) or masked (denied)
- [ ] Fleet baseline table built; monitoring for new `guest-exec` lines after baseline date
- [ ] Evidence archived off-host with SHA-256 before any masking/removal
