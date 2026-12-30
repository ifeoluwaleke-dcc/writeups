---
kind: Incident
verdict: True positive
learned: When a server can lie to you, read /proc instead of trusting ps.
tags: Wazuh, Linux, MITRE T1496, IR
---

# Cryptominer and botnet on a production server

A routine Wazuh review turned up a known botnet file on a client's production Linux server. It led to two cryptominers, a DDoS bot and a hidden backdoor that had been running for months. We cut their traffic, saved the evidence and rebuilt the server clean.

**Type:** Incident  
**Verdict:** True positive  
**Tools:** Wazuh (file integrity monitoring), Linux command line, rpm, firewalld  
**MITRE ATT&CK:** T1496 Resource Hijacking, T1053.003 Cron, T1543.002 Systemd Service, T1036.005 Masquerading, T1014 Rootkit (user mode), T1071.004 DNS  
**Author:** Ifeoluwaleke Alabi (@zekkenjun)  
**Date:** 2026

## Context
The server ran a client's web application on Linux: nginx, Docker containers and a PostgreSQL database. Users had been complaining that the app was slow and throwing errors. CPU had sat near 95% for months, but nothing alerted on it.

What tipped me off was a file-integrity alert in Wazuh for `/usr/bin/bsd-port/conf.n`. That path is a known indicator of the BillGates Linux botnet.

## What I found
Going back through Wazuh history showed hundreds of alerts on the same botnet files over several months. They had all fired at a low level with no MITRE tag, so none of them ranked high enough to be looked at.

The server was also hiding what was on it:

- `ps`, `netstat`, `ss` and `lsof` had been swapped for trojan copies. `rpm -V` showed size, checksum and timestamp mismatches.
- A script in `/etc/profile.d/` defined shell functions that deleted any output line naming the attacker's files.
- `ps` showed 3 bot processes. Reading `/proc` directly showed dozens of fake `systemd` processes, two miners and several disguised implants.

```bash
rpm -V procps-ng net-tools iproute lsof     # the tools themselves had changed
ls -l /proc/*/exe 2>/dev/null | grep -v -e /usr/lib -e /usr/sbin   # what is really running
```

Three malware families were running:

1. **A BillGates DDoS bot**, with copies posing as `systemd` and `sshd`.
2. **Two cryptominers**, using about 15 of the server's 16 CPU cores between them.
3. **A Go implant**, sitting under fake library and config names, that reached its operator over DNS.

## What I did
1. Read processes and connections straight from `/proc`, then reinstalled `procps-ng`, `net-tools`, `iproute` and `lsof` from packages and checked them with `rpm -V`.
2. Blocked outbound traffic to the mining pools and the likely bot controller with firewalld rules. Their connections then sat stuck in `SYN-SENT`.
3. Saved the binaries, scripts and hashes before touching anything.
4. Removed the cron lines, boot scripts, systemd units and implant copies, clearing the immutable flag (`chattr -i`) first so deletions would actually work.
5. Watched the miner come back twice anyway. That's when I mapped the full persistence chain:
   - a cron job every minute that restored the payloads
   - an `@reboot` root crontab
   - a systemd timer and service
   - SysV init scripts and `rc.local`
   - login hooks in `/etc/profile.d/`
   - long-lived survivor processes that relaunched the miner
6. Since any one piece could rebuild the others, cleaning in place was not going to hold. We took a data-only backup, reinstalled the OS and restored the application onto the fresh install.

## Result
On the rebuilt server the process list held no indicator processes and CPU load was back to normal. The app served users without the slowdowns, and a new Wazuh agent was reporting. The incident has since been closed.

Logs from the start of the compromise had not been kept, so the entry point is not proven. The strongest lead is password SSH login to root from the internet, which was taking thousands of brute-force attempts a day.

## What I learned
When a server can lie to you, read /proc instead of trusting ps. The trojan tools and output filters made each cleaning pass look more complete than it was.

Persistence was built in layers, so deleting one piece only bought a minute. Mapping the whole chain first, or rebuilding, beats whack-a-mole.

The alerts were there for months, but at a severity nobody reviewed. Good detection is as much about ranking as about collecting.

## Detection or prevention
- Raise the Wazuh level and add MITRE tags for file changes on known botnet paths, so they rank as attacks.
- Turn on real-time file integrity monitoring for `/etc/profile.d`, `/etc/cron*`, `/etc/rc.d`, `/usr/bin`, `/usr/sbin`, `/tmp` and `/dev/shm`.
- Alert on sustained high CPU from processes running out of `/tmp`, `/dev/shm` or hidden directories.
- Use key-only SSH with no root password login, and keep databases off the internet.
- Apply an outbound allow-list on servers, so a miner can't reach its pool.
- Make a quick check for trojaned tools part of triage: `rpm -Va | grep '^..5'`.

## References
- MITRE ATT&CK T1496 Resource Hijacking: https://attack.mitre.org/techniques/T1496/
- MITRE ATT&CK T1014 Rootkit: https://attack.mitre.org/techniques/T1014/
- Wazuh file integrity monitoring: https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/index.html
