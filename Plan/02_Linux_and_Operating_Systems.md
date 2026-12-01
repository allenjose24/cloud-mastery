# 02 — LINUX & OPERATING SYSTEMS (THE TROUBLESHOOTING FOUNDATION)

> **Teaching contract (for ANY Claude session given this file):**
> This file lists WHAT to learn, not the explanations. Teach one leaf at a time, in file order, Basic → Intermediate → Advanced.
> For each leaf: plain-English concept + why it exists + analogy → exact verified command/config → line-by-line / flag-by-flag breakdown → tie-back → key takeaway → ⚠ NOTE → comparison tables.
> Comma-separated items on one line are separate leaf topics. Verify version-sensitive facts; never invent flags. Gap-check and add missing topics. Summary table + confirmation after each section.
> Levels: (B) (I) (A). Core tags: [OS] [CN] [DBMS] [DS/ALGO] [SE] [DM] [SEC] [PERF].
> Environment: Ubuntu LTS on WSL2 (with systemd) plus a real cloud VM later; Windows Server basics for Azure.

---

## 1. MINDMAP

```
LINUX & OPERATING SYSTEMS
│
├── 1. OS FUNDAMENTALS (B)
│   ├── Kernel vs user space, system calls, interrupts, privilege rings [OS]
│   ├── Monolithic vs micro kernels, loadable modules, distributions (Ubuntu, Debian, RHEL/Rocky/Alma, Amazon Linux, Azure Linux)
│   ├── Boot sequence: firmware (BIOS/UEFI) → bootloader (GRUB) → kernel → initramfs → systemd → targets [OS]
│   ├── Cloud boot: cloud-init, user-data / custom-data, instance metadata, first-boot scripts
│   └── Filesystem Hierarchy Standard: /, /etc, /var, /usr, /home, /opt, /tmp, /proc, /sys, /dev, /run
│
├── 2. SHELL & COMMAND-LINE FLUENCY (B → I)
│   ├── Navigation & files: ls, cd, pwd, cp, mv, rm, mkdir, find, locate, tree, stat, file, ln (hard/soft), touch
│   ├── Viewing: cat, less, head, tail -f, tac, wc, nl, column
│   ├── Text processing: grep (-rnEiv), sed, awk, cut, sort, uniq, tr, tee, xargs, diff, comm, paste, join
│   ├── Pipes, redirection (>, >>, 2>&1, &>), here-docs, process substitution, exit codes ($?), command substitution
│   ├── Variables & environment: export, env, PATH, ~/.bashrc vs ~/.profile, aliases, history, ulimit
│   ├── Job control: &, jobs, fg, bg, nohup, disown, screen/tmux
│   ├── Editors: vim essentials, nano
│   └── Regular expressions (BRE/ERE/PCRE) [DM]
│
├── 3. USERS, GROUPS, PERMISSIONS (B → I)
│   ├── /etc/passwd, /etc/shadow, /etc/group, UID/GID, system vs normal users
│   ├── Permissions rwx, chmod (symbolic/octal), chown, chgrp, umask
│   ├── Special bits: setuid, setgid, sticky; ACLs (getfacl/setfacl); capabilities [SEC]
│   ├── sudo, sudoers/visudo, su, least privilege
│   ├── PAM overview (A), SELinux/AppArmor overview [SEC]
│   └── Common failures: Permission denied causes (mode, owner, ACL, SELinux, noexec mount, parent dir x bit)
│
├── 4. PROCESSES & THREADS (B → A)
│   ├── Process lifecycle: fork/exec/wait, states (R, S, D, Z, T), PID/PPID, PID 1 [OS]
│   ├── Tools: ps (aux, -ef, -eLf), top, htop, pstree, pgrep, pkill, kill, lsof, pidstat
│   ├── Signals: SIGTERM, SIGKILL, SIGHUP, SIGINT, SIGSTOP/CONT, SIGCHLD; graceful shutdown; trap
│   ├── Zombies & orphans, defunct processes, uninterruptible sleep (D state)
│   ├── Priority: nice, renice, ionice, scheduler classes, CFS/EEVDF overview [OS]
│   ├── Threads vs processes, context switches, load average meaning vs CPU utilization [PERF]
│   ├── cgroups v1/v2 (CPU, memory, io, pids), systemd slices, resource limits [OS]
│   ├── Namespaces: pid, net, mnt, uts, ipc, user, cgroup, time (foundation of containers) [OS] [SEC]
│   └── /proc per-process files: status, maps, fd, limits, environ, cmdline, stack
│
├── 5. MEMORY MANAGEMENT (I → A)
│   ├── Virtual memory, paging, page tables, TLB, page faults (minor/major) [OS]
│   ├── Page cache, buffers, free vs available memory, swap, swappiness
│   ├── Tools: free -h, vmstat, /proc/meminfo, smem, slabtop, pmap
│   ├── OOM killer: oom_score, oom_score_adj, dmesg evidence, cgroup memory limit OOM [OS]
│   ├── Memory leaks vs cache growth; RSS vs VSZ vs PSS; hugepages; NUMA (A)
│   └── Troubleshooting: "free memory is low but fine" misunderstandings; swap thrash
│
├── 6. CPU & PERFORMANCE (I → A) [PERF]
│   ├── CPU states: user, system, iowait, steal, irq/softirq, idle; mpstat, sar, top
│   ├── Run queue, load average, saturation; CPU throttling (cgroup quota); burstable credit exhaustion
│   ├── USE method (Utilization, Saturation, Errors) and the "60-second Linux performance analysis" checklist
│   ├── Profiling: perf, flame graphs (A), strace, ltrace, ptrace limits, bpftrace/eBPF (A)
│   └── Benchmarking: stress-ng, sysbench, fio, iperf3
│
├── 7. STORAGE & FILESYSTEMS (B → A)
│   ├── Block devices: lsblk, blkid, fdisk/parted, partition tables (MBR/GPT), udev
│   ├── Filesystems: ext4, xfs, btrfs overview, tmpfs, overlayfs; mkfs, mount/umount, /etc/fstab, UUIDs
│   ├── Inodes, hard vs symbolic links, journaling, fsck/xfs_repair
│   ├── LVM (PV/VG/LV), growing volumes & filesystems online (growpart, resize2fs, xfs_growfs) — cloud volume resize workflow
│   ├── RAID levels (concepts), device-mapper, encryption (LUKS) overview [SEC]
│   ├── Usage tools: df -h, df -i, du -sh, ncdu, lsof +L1 (deleted-but-open files), iostat, iotop
│   ├── Failure modes: disk full, inode exhaustion, read-only remount, mount failures at boot, deleted file still held by process
│   └── Network filesystems: NFS, SMB/CIFS (maps to EFS/Azure Files)
│
├── 8. PACKAGES, SERVICES, SCHEDULING (B → I)
│   ├── Package managers: apt/dpkg, dnf/yum/rpm, snap; repos, GPG keys, pinning, unattended upgrades
│   ├── systemd: units (service, timer, socket, target, mount), systemctl (status, start, enable, mask, daemon-reload), unit file anatomy, dependencies, restart policies, resource controls
│   ├── Logs: journalctl (-u, -f, -b, -p, --since), rsyslog, /var/log/{syslog,messages,auth.log,secure,kern.log,dmesg}, logrotate
│   ├── Scheduling: cron (crontab syntax, env gotchas), systemd timers, at
│   ├── Time: chrony/NTP, timedatectl, timezones, clock skew effects on TLS/auth/logging [CN] [SEC]
│   └── Troubleshooting a failing service: status → journal → config test → ports → permissions → dependencies
│
├── 9. LINUX NETWORKING (I → A) [CN]
│   ├── iproute2: ip addr/link/route/neigh/rule, ss -tulpn, legacy ifconfig/netstat mapping
│   ├── Name resolution: /etc/hosts, /etc/resolv.conf, nsswitch.conf, systemd-resolved, resolvectl
│   ├── Firewalls: iptables/nftables basics, ufw, firewalld, conntrack table
│   ├── Tools: ping, traceroute, mtr, dig, curl, wget, nc, nmap, tcpdump, ethtool
│   ├── Kernel tuning: sysctl (net.core.somaxconn, ip_local_port_range, tcp_tw_reuse, tcp_keepalive), file descriptor limits, conntrack limits
│   ├── Network namespaces & veth (container networking primitives)
│   └── Troubleshooting: port listening vs reachable, bind address 127.0.0.1 vs 0.0.0.0, ephemeral port exhaustion, TIME_WAIT buildup
│
├── 10. SSH & REMOTE ACCESS (B → I) [SEC]
│   ├── Key pairs, authorized_keys, ssh-agent, ssh -i/-J/-L/-R/-D, ~/.ssh/config, known_hosts
│   ├── sshd_config hardening: PasswordAuthentication, PermitRootLogin, AllowUsers, ports, MFA options
│   ├── Bastion/jump hosts, ProxyJump, port forwarding, SOCKS, scp/sftp/rsync
│   ├── Cloud alternatives: AWS SSM Session Manager / EC2 Instance Connect, Azure Bastion / serial console / Run Command
│   └── Failures: permissions on key (0600), wrong user per distro, host key changed, timeout vs refused vs denied
│
├── 11. SECURITY HARDENING BASICS (I) [SEC]
│   ├── Patching, minimal packages, services audit, CIS benchmark overview, fail2ban, auditd, file integrity
│   └── Secrets on disk, env vars, process listings, shell history leakage
│
├── 12. SCRIPTING FOR OPS (B → I) → continues in module 04
│   └── Bash robustness basics: set -euo pipefail, quoting, shellcheck
│
├── 13. WINDOWS SERVER ESSENTIALS (for Azure) (B → I)
│   ├── PowerShell basics, Get-Process/Service/EventLog, Event Viewer, Task Manager, Resource Monitor, perfmon
│   ├── RDP, WinRM, Windows Firewall, services, scheduled tasks, registry basics, IIS basics, disk management
│   └── Troubleshooting: boot diagnostics, RDP failures (NSG, NLA, firewall), high CPU, disk space
│
└── 14. LINUX DEBUGGING METHOD (I → A)
    ├── Hypothesis-driven loop: observe → hypothesize → test → change one thing → verify → document
    ├── What changed? (packages, configs, deploys, certs, time, disk, memory)
    ├── Tools by symptom: slow, hung, crashed, can't connect, can't write, can't start, high load
    └── Evidence capture: logs, core dumps, strace output, tcpdump pcap, sar history
```

## 2. LEVELED TABLE

| Level | Topics |
|---|---|
| (B) | FHS, shell basics, permissions, processes, ps/top, disks (df/du), systemd basics, journalctl, SSH basics |
| (I) | Signals, cgroups/namespaces, memory model, OOM, LVM, fstab, iostat/vmstat/sar, iproute2/ss, sysctl, hardening, Windows essentials |
| (A) | strace/perf/eBPF, NUMA, kernel tuning, deleted-open-files, advanced PAM/SELinux, flame graphs |

## 3. LABS (FREE, LOCAL)

- [ ] L2.1 Build a "cheat-sheet" of 60 commands in your repo, each with an example output
- [ ] L2.2 Write a systemd unit for a small Python/Node app; enable, break, fix; add restart policy
- [ ] L2.3 Create a loopback disk image, partition, format, mount, add to fstab, grow it
- [ ] L2.4 Use `stress-ng` to produce CPU, memory, and I/O pressure; read the symptoms in top/vmstat/iostat
- [ ] L2.5 Set a cgroup memory limit and watch the OOM kill in dmesg/journal
- [ ] L2.6 Create network namespaces + veth pair; ping across; add NAT
- [ ] L2.7 Harden SSH on a lab VM; log in through a bastion with ProxyJump
- [ ] L2.8 Complete 10+ scenarios on a hands-on troubleshooting site (SadServers-style) [verify availability]

## 4. TROUBLESHOOTING DRILLS

- [ ] Disk full (data) vs disk full (inodes) vs deleted-but-held files
- [ ] OOM kill of the wrong process; tune oom_score_adj
- [ ] Zombie processes piling up; fix parent
- [ ] High load with low CPU (iowait / D state)
- [ ] Service fails only after reboot (enable, ordering, mount timing)
- [ ] "Permission denied" on every layer (mode, owner, ACL, SELinux, noexec)
- [ ] SSH works by IP not by name (DNS); SSH hangs (MTU / reverse DNS / firewall)
- [ ] Clock drift breaking TLS/JWT
- [ ] cron job works manually but not in cron (PATH/env)
- [ ] Port in use / service bound to localhost only

## 5. CAPSTONE / DONE WHEN

- [ ] Given a sick VM, produce a root-cause analysis in under 20 minutes using only CLI tools
- [ ] Explain load average, steal, iowait, page cache, and OOM to a beginner
- [ ] Rebuild a server from scratch with cloud-init and document every step

## 6. OFFICIAL / FREE SOURCES

man pages & `tldr` · Linux kernel docs · systemd docs · Brendan Gregg's performance pages · Ubuntu Server docs · Red Hat learning docs · Linux Foundation intro courses (free) · Microsoft Learn: Windows Server, WSL · The Linux Command Line (free book) · OverTheWire Bandit (free practice)
