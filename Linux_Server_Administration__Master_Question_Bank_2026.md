# US Linux & Server Administration Interview Master Question Bank (2026)
## 200 practical questions and answers for candidates with 3–5 years of experience

**Target roles:** Linux Administrator, Linux Server Administrator, System Administrator, Infrastructure Administrator, Server Operations Engineer.
**Audience:** Candidates preparing for enterprise interviews, including US-based roles.
**Focus:** Clear explanations, real command examples, troubleshooting, production safety, and operational judgement.

> This is a practical preparation resource, not a verified ranking of questions asked by every employer. Commands, service names, paths, and package managers vary by distribution and version. Practise in disposable lab systems; never experiment with destructive commands on production servers.

## How to answer in an interview

1. Explain the concept in plain language.
2. Show the command and explain what it verifies.
3. Interpret the likely output.
4. Give a realistic server example.
5. Explain risk, validation, and rollback before changing production.
6. Communicate impact and document the result.

## Question bank

## Linux fundamentals and architecture

### Q1. What is Linux, and what is the role of the kernel?

**Difficulty:** Easy

Linux distributions combine the Linux kernel with user-space tools, libraries, package management, and applications. The kernel manages CPU scheduling, memory, devices, processes, and system calls. Example: when `nginx` reads a file, it requests filesystem access through kernel interfaces. Check the running kernel with `uname -r` and the distribution with `cat /etc/os-release`.

### Q2. How is a Linux distribution different from the kernel?

**Difficulty:** Easy

The kernel is the core operating-system component; a distribution packages it with utilities, installers, repositories, and support. Ubuntu/Debian commonly use APT and DEB packages; RHEL/Rocky/Alma commonly use DNF and RPM. Example: installing Nginx uses `apt install nginx` on Ubuntu or `dnf install nginx` on RHEL-family systems.

### Q3. Explain the Linux boot process.

**Difficulty:** Medium

Firmware (BIOS/UEFI) initializes hardware, a bootloader loads the kernel and initramfs, the kernel initializes devices and mounts the real root filesystem, and systemd starts units and reaches the default target. Investigate with `journalctl -b`, `systemd-analyze time`, and `systemctl get-default`. Example: emergency mode after a reboot may be caused by an invalid `/etc/fstab` entry.

### Q4. What is initramfs?

**Difficulty:** Easy

Initramfs is a temporary early-boot root filesystem containing drivers and tools needed to locate and mount the real root filesystem. If a required storage driver or root-volume configuration is missing, the machine may fail before mounting `/`. Review boot logs and distribution-specific initramfs configuration.

### Q5. What is systemd and what are targets?

**Difficulty:** Easy

Systemd is a service manager and init system. Targets group units into operating states. `multi-user.target` is a common non-graphical server state; `graphical.target` includes a graphical login stack. Use `systemctl get-default` and `systemctl list-units --type=target`.

### Q6. Explain BIOS versus UEFI.

**Difficulty:** Medium

BIOS is the older firmware interface; UEFI is newer and supports features such as GPT booting and Secure Boot. A UEFI machine does not necessarily have Secure Boot enabled. Check boot mode with `[ -d /sys/firmware/efi ] && echo UEFI || echo BIOS`.

### Q7. What are the main Linux directories?

**Difficulty:** Easy

`/etc` stores configuration, `/var` variable data and logs, `/home` user homes, `/root` the root home, `/tmp` temporary data, `/usr` user-space programs, `/opt` optional software, `/boot` boot files, `/dev` device nodes, and `/proc` and `/sys` virtual kernel interfaces. Example: when `/var` fills, inspect logs, caches, queues, and application data before deleting anything.

### Q8. What is the difference between a process and a thread?

**Difficulty:** Medium

A process has its own virtual address space and resources. Threads in one process share much of that address space but have separate execution state and stacks. Inspect threads with `ps -eLf` or `top -H -p PID`. Example: a web server may create worker threads to handle concurrent requests.

### Q9. What is an inode?

**Difficulty:** Easy

An inode stores filesystem metadata and references to file data blocks; a directory entry maps a filename to an inode. Check with `ls -i file` and `stat file`. If `df -h` shows free space but file creation fails, check inode availability using `df -i`.

### Q10. What is the difference between a hard link and a symbolic link?

**Difficulty:** Medium

A hard link is another directory entry for the same inode; a symlink stores a path to another object. Hard links generally cannot cross filesystems. Symlinks can cross filesystems but can become dangling. Try `ln source hard` and `ln -s /opt/app/releases/v2 current`.

### Q11. What are environment variables?

**Difficulty:** Easy

Environment variables are named values inherited by child processes. `PATH` controls executable lookup; `HOME` identifies a user's home. Use `printenv`, `echo "$PATH"`, and `export APP_ENV=staging`. Do not store long-lived secrets in plain environment variables when a secrets manager is available.

### Q12. What is the difference between a shell, terminal, and console?

**Difficulty:** Medium

A terminal provides text input/output, a shell interprets commands, and a console is a system-level access interface that can be physical or virtual. Bash is a user-space shell, not part of the kernel. Check the current shell with `echo "$SHELL"`.

### Q13. What are runlevels and systemd targets?

**Difficulty:** Easy

Traditional SysV init used runlevels; systemd uses targets to group units. `systemctl set-default multi-user.target` changes the default boot target. Treat this as a configuration change and verify console access before modifying remote servers.

### Q14. How do you identify system architecture and CPU details?

**Difficulty:** Medium

`uname -m` reports architecture, `lscpu` reports CPU topology, and `getconf LONG_BIT` reports the userspace word size. Example: use `lscpu` to confirm CPU count before interpreting load average or planning capacity.

## Files, permissions and ACLs

### Q15. Explain Linux file permissions.

**Difficulty:** Medium

Permissions are read, write, and execute for owner, group, and others. For directories, execute means traversal/search. `chmod 750 deploy.sh` gives owner full access, group read/execute, and no access to others. Avoid broad `777` permissions.

### Q16. How do numeric permissions work?

**Difficulty:** Easy

Read=4, write=2, execute=1. Thus 644 means owner read/write and everyone else read; 600 means owner-only read/write; 755 means owner full and others read/execute. Confirm with `stat -c '%a %n' file`.

### Q17. Differentiate chmod, chown, and chgrp.

**Difficulty:** Easy

`chmod` changes mode bits, `chown` changes owner (and optionally group), and `chgrp` changes group. Example: `chown app:app /opt/app/config.yml` and `chmod 640 /opt/app/config.yml` allow the service owner and group to access configuration without making it world-readable.

### Q18. What is umask?

**Difficulty:** Easy

Umask removes permissions from the default creation mode. A umask of 027 commonly creates files as 640 and directories as 750. Test with `umask 027; touch testfile; mkdir testdir; stat -c '%a %n' testfile testdir`. It does not change existing files.

### Q19. Explain SUID, SGID, and sticky bit.

**Difficulty:** Medium

SUID on an executable may run it with the file owner's effective UID; SGID can apply the file group's effective GID, and on directories causes group inheritance; sticky bit on shared writable directories restricts deletion/rename. Audit SUID files with `find / -xdev -type f -perm -4000 -ls 2>/dev/null`.

### Q20. What are POSIX ACLs?

**Difficulty:** Easy

ACLs grant access to named users or groups beyond owner/group/other. Use `getfacl report.csv` and `setfacl -m u:auditor:r-- report.csv`. Example: grant an auditor read access without changing the file's owning group.

### Q21. How do you troubleshoot Permission denied?

**Difficulty:** Hard

Check user identity, supplementary groups, each directory in the path, mode bits, ACLs, mount options, SELinux/AppArmor, and service identity. Commands: `id user`, `namei -l /srv/app/file`, `getfacl file`, `ls -Z file`, `findmnt -T file`. Never solve it by blindly using chmod 777.

### Q22. How do you find large or old files?

**Difficulty:** Medium

`find /var -type f -size +500M` finds large files; `find /tmp -type f -mtime +7` finds files modified more than seven days ago. Preview results before deletion and ensure files are not active application data.

### Q23. How do you search logs for an error?

**Difficulty:** Medium

`grep -n 'ERROR' app.log` searches a pattern; `grep -Rni 'listen' /etc/nginx` searches recursively; `grep -F 'request_id=abc' app.log` searches a literal string. Include timestamps and request IDs when correlating incidents.

### Q24. Explain tar and compression.

**Difficulty:** Medium

`tar` packages files; gzip/xz/bzip2 compress data. Example: `tar -czf logs.tar.gz /var/log/myapp`, list with `tar -tzf`, extract with `tar -xzf archive.tar.gz -C /tmp/restore`. Validate archive and free space before extraction.

### Q25. What is the difference between df and du?

**Difficulty:** Medium

`df -hT` reports filesystem usage; `du -sh /var/log` estimates directory usage. If df is much higher than du, check deleted-but-open files with `lsof +L1`, reserved blocks, and whether the scan covered the same mounted filesystem.

### Q26. What is a deleted-but-open file?

**Difficulty:** Easy

Unlinking removes a directory entry, but blocks remain allocated while a process holds the file open. `lsof +L1` identifies such files. Example: an application continues writing to a deleted log; use its documented log-reopen or restart procedure rather than killing it without impact review.

### Q27. What are Linux file capabilities?

**Difficulty:** Easy

Capabilities split root privileges into smaller units. `getcap -r /usr/bin` audits capabilities; `setcap cap_net_bind_service=+ep /opt/app/server` can permit binding to a privileged port without full root. Apply only after security review.

### Q28. How do you preserve permissions and ACLs during a copy?

**Difficulty:** Medium

Use tools and options that preserve required metadata. For example `rsync -aHAX source/ destination/` preserves common metadata, hard links, ACLs, and extended attributes when supported. Validate ownership, SELinux contexts, and destination filesystem support.

## Users, groups, authentication and SSH

### Q29. How do you create and manage users?

**Difficulty:** Medium

Use `useradd -m -s /bin/bash user`, `passwd user`, `usermod -aG group user`, and `passwd -l user`. `userdel -r` also removes the home directory, so verify retention and ownership requirements first.

### Q30. Explain /etc/passwd, /etc/shadow and /etc/group.

**Difficulty:** Medium

`/etc/passwd` contains account identity fields; `/etc/shadow` contains protected password hashes and aging data; `/etc/group` contains group definitions. Use `getent passwd user` because enterprise identities may come from LDAP/AD rather than local files.

### Q31. What are UID and GID?

**Difficulty:** Easy

UID identifies a user and GID identifies a group. The kernel uses process credentials for access checks. `id username` displays UID, primary group, and supplementary groups.

### Q32. What is sudo and how is it different from root login?

**Difficulty:** Easy

Sudo authorizes selected commands as another user and can log activity; a root shell grants broad privileges. Use `sudo -l` to inspect permissions and `visudo` to edit policy safely. Grant only required commands.

### Q33. How do you configure SSH key authentication?

**Difficulty:** Medium

Generate a key pair with `ssh-keygen -t ed25519`, install the public key using `ssh-copy-id user@host`, and connect with `ssh user@host`. Keep the private key on the client, protect it with a passphrase, and verify server-side ownership and permissions.

### Q34. How do you harden SSH?

**Difficulty:** Medium

Use supported modern algorithms, key-based authentication, restrict users/groups, disable direct root login where feasible, patch OpenSSH, monitor authentication, and restrict network exposure. Validate configuration with `sshd -t`; reload the correct unit (`sshd` or `ssh`) while keeping an existing session open.

### Q35. How do you troubleshoot SSH failures?

**Difficulty:** Hard

Separate DNS, route, TCP port, daemon, authentication, and account-policy problems. Client: `ssh -vvv user@host`, `nc -vz host 22`. Server: `systemctl status sshd`, `journalctl -u sshd`, `ss -lntp`. TCP reachability does not prove authentication works.

### Q36. What is PAM?

**Difficulty:** Easy

Pluggable Authentication Modules provide configurable authentication, account, password, and session controls. Review `/etc/pam.d` and authentication logs. Incorrect PAM changes can lock out administrators; maintain console access and test changes.

### Q37. How do you manage password aging?

**Difficulty:** Medium

`chage -l user` displays policy; `chage -M 90 -W 14 user` sets maximum age and warning period. Follow organization and identity-provider policy; service accounts and SSO environments need special handling.

### Q38. How do you find interactive local accounts?

**Difficulty:** Medium

Inspect shells with `getent passwd` and filter out `nologin`/`false` shells. This is only a local/NSS view and should be compared with central identity records and approved access lists.

### Q39. What is SSSD?

**Difficulty:** Easy

SSSD integrates Linux with identity sources such as Active Directory and LDAP, providing identity lookup, authentication integration, and caching. Check `systemctl status sssd`, `sssctl domain-list`, and `getent passwd user` when domain login fails.

### Q40. Why is time synchronization important for Kerberos?

**Difficulty:** Easy

Kerberos tickets are time-sensitive. Significant clock skew can cause authentication failures. Check `timedatectl`, `chronyc tracking`, DNS, and domain connectivity.

### Q41. How do you audit recent logins?

**Difficulty:** Medium

Use `last -a`, `lastlog`, `who`, `w`, and SSH journal records. Centralize and retain logs because local records may be rotated or altered. Correlate source IP, identity provider, and SIEM data.

### Q42. A former employee must lose access immediately. What do you do?

**Difficulty:** Easy

Disable central identity access, revoke keys/tokens, lock local accounts, review sudo/groups and active sessions, preserve audit evidence, and inspect service credentials and scheduled jobs. Do not delete home data until retention and ownership are resolved.

## Processes, services and systemd

### Q43. How do you list running processes?

**Difficulty:** Medium

`ps aux`, `ps -ef`, `top`, `pgrep -a nginx`, and `pstree -ap` show processes in different ways. Use process ID, owner, elapsed time, CPU, memory, and parent process to understand the workload.

### Q44. Explain PID, PPID and process states.

**Difficulty:** Medium

PID is process ID; PPID is parent PID. Common states include R (runnable), S (interruptible sleep), D (uninterruptible sleep), T (stopped), and Z (zombie). Inspect with `ps -eo pid,ppid,stat,etime,cmd`.

### Q45. Differentiate kill, pkill and killall.

**Difficulty:** Easy

`kill` targets a PID; `pkill` selects by pattern/attributes; `killall` selects by process name on common Linux systems. Prefer graceful `SIGTERM`; use `SIGKILL` only when necessary and after impact review.

### Q46. SIGTERM versus SIGKILL?

**Difficulty:** Easy

SIGTERM requests graceful shutdown and can be handled by the application. SIGKILL cannot be caught and forces termination. For a database or application, forced termination may interrupt cleanup or recovery.

### Q47. How do you manage services with systemctl?

**Difficulty:** Medium

Use `systemctl start|stop|restart|reload|status service`. Start/stop affect current state; enable/disable affect boot behavior. `reload` is only supported if the service implements it.

### Q48. What is the difference between enable and start?

**Difficulty:** Medium

`enable` configures a unit to start at boot; `start` starts it now; `enable --now` does both. Example: `systemctl enable --now chronyd`.

### Q49. How do you troubleshoot a service that will not start?

**Difficulty:** Hard

Check `systemctl status`, `journalctl -u`, config syntax, permissions, dependencies, port conflicts, disk space, and security denials. Example: `nginx -t` may reveal a bad directive before service restart.

### Q50. What is a systemd unit file?

**Difficulty:** Easy

A unit file defines a service or other managed resource. It can specify dependencies, user, command, restart policy, and security settings. After editing, run `systemctl daemon-reload` and test the service.

### Q51. Explain After, Requires and Wants.

**Difficulty:** Medium

`After=` defines ordering but does not itself start the other unit. `Requires=` creates a stronger dependency; `Wants=` expresses a weaker dependency. Use `network-online.target` only when actual network readiness is required.

### Q52. How do you inspect current and previous boot logs?

**Difficulty:** Medium

`journalctl -b` shows current boot; `journalctl -b -1` shows previous boot if persistent journal data exists. Filter by unit, priority, or time to narrow the investigation.

### Q53. Reload versus restart?

**Difficulty:** Easy

Reload asks the running process to reread configuration, often without dropping connections. Restart stops and starts the process and may interrupt service. Validate config first, for example `nginx -t` then reload.

### Q54. How do you configure restart-on-failure?

**Difficulty:** Medium

A systemd service can use `Restart=on-failure` and `RestartSec=5s`. Add rate limits and monitor repeated failures; automatic restarts do not fix the underlying fault.

### Q55. What is a zombie process and can you kill it?

**Difficulty:** Easy

A zombie has exited but its parent has not collected its exit status. It is already terminated, so killing it does not work. Identify PPID and investigate or repair the parent process.

### Q56. Service is active but users cannot connect. What do you check?

**Difficulty:** Easy

Check listening address/port, host firewall, routing, DNS, TLS, reverse proxy, dependencies, and application health. `ss -lntp`, `curl -vk`, and `journalctl -u service` help distinguish process state from end-to-end availability.

## Packages, repositories and patching

### Q57. What is package management?

**Difficulty:** Easy

Package managers install, update, remove, and verify software and dependencies. Debian/Ubuntu commonly use APT/DEB; RHEL-family uses DNF/RPM; SUSE uses Zypper/RPM.

### Q58. apt update versus apt upgrade?

**Difficulty:** Easy

`apt update` refreshes repository metadata; `apt upgrade` installs available updates. Review package changes, maintenance window, reboot needs, and application compatibility before production patching.

### Q59. How do you manage packages on RHEL?

**Difficulty:** Medium

Use `dnf repolist`, `dnf info package`, `dnf install package`, and `dnf updateinfo list security`. Confirm subscription/repository access and approved sources.

### Q60. How do you find which package owns a file?

**Difficulty:** Medium

Use `rpm -qf /path/file` on RPM systems or `dpkg -S /path/file` on Debian systems. This helps identify the owning package before changes.

### Q61. How do you verify package files?

**Difficulty:** Medium

`rpm -V package` or `dpkg -V package` compares installed files with package metadata. Configuration files may legitimately differ; interpret verification output rather than treating every change as compromise.

### Q62. What is a package repository?

**Difficulty:** Easy

A repository provides package metadata and package files. Use trusted, authenticated, maintained sources. Unapproved third-party repositories can introduce supply-chain risks and dependency conflicts.

### Q63. Describe a safe patch process.

**Difficulty:** Easy

Inventory assets, assess advisories, test representative systems, back up/snapshot as appropriate, obtain change approval, patch in waves, reboot if required, validate services and monitoring, and document exceptions.

### Q64. How do you check installed and running kernel versions?

**Difficulty:** Medium

`uname -r` shows the running kernel. `rpm -q kernel` or `dpkg -l 'linux-image*'` shows installed packages. A new kernel package is not active until booted.

### Q65. When is a reboot required after patching?

**Difficulty:** Easy

A kernel update usually requires reboot to run the new kernel; some user-space updates require service restarts. Live patching covers only supported fixes. Validate with distribution tooling and policy.

### Q66. How do you roll back a bad package update?

**Difficulty:** Medium

Use a tested downgrade, known-good image/snapshot, configuration management, or restore process. Check dependency and data/schema compatibility; not every package change is safely reversible.

### Q67. What are unattended security updates?

**Difficulty:** Easy

They automatically apply selected security fixes. They reduce exposure but require policy, testing, monitoring, reboot handling, and rollback planning. Ubuntu commonly offers unattended-upgrades.

### Q68. A vulnerability scan still flags a patched host. What do you check?

**Difficulty:** Easy

Validate the finding, package version and vendor backport, reboot status, package exclusions/pinning, failed transaction, scanner credentials, and asset identity. Document compensating controls and approved risk exceptions.

## Networking, DNS and firewalls

### Q69. Explain the TCP/IP model.

**Difficulty:** Medium

The link layer handles local network delivery, internet layer handles IP routing, transport handles TCP/UDP, and application layer includes protocols such as DNS, HTTP, and SSH. Use the layers to isolate faults.

### Q70. TCP versus UDP?

**Difficulty:** Easy

TCP is connection-oriented with sequencing and retransmission; UDP is datagram-based without TCP delivery guarantees. SSH/HTTPS normally use TCP; DNS often uses UDP but may use TCP.

### Q71. How do you inspect interfaces and IP addresses?

**Difficulty:** Medium

`ip -br addr`, `ip link`, `ip route`, and `nmcli device status` show interface state and configuration. `ifconfig` is legacy on many systems.

### Q72. How do you inspect routing?

**Difficulty:** Medium

`ip route` shows routes; `ip route get 10.20.30.40` shows the selected route for a destination. Check default gateway, route specificity, and policy routing.

### Q73. How do you troubleshoot DNS?

**Difficulty:** Hard

Use `getent hosts name`, `dig name`, `resolvectl status`, and inspect resolver configuration. Check DNS reachability, search domains, split DNS, caching, and authoritative records.

### Q74. Explain A, AAAA, CNAME, MX and PTR records.

**Difficulty:** Medium

A maps a name to IPv4; AAAA to IPv6; CNAME aliases a name; MX identifies mail exchangers; PTR supports reverse lookup. Query with `dig A name`, `dig MX domain`, and `dig -x IP`.

### Q75. How do you check listening ports?

**Difficulty:** Medium

`ss -lntup` lists listening sockets; `lsof -iTCP:443 -sTCP:LISTEN` shows owning processes. A listening socket alone does not prove remote connectivity.

### Q76. How do you test a remote port?

**Difficulty:** Medium

`nc -vz host 443` tests TCP reachability; `curl -v https://host` tests more of the HTTP/TLS path. A successful TCP handshake does not prove authentication or application correctness.

### Q77. ping versus traceroute versus mtr?

**Difficulty:** Easy

`ping` tests ICMP reachability/latency; traceroute estimates path hops; mtr combines repeated path probing. Firewalls may block or rate-limit probes.

### Q78. How do you inspect firewalld?

**Difficulty:** Medium

Use `firewall-cmd --get-active-zones` and `--list-all`. Add an approved rule with `--add-service=https --permanent`, then reload. Confirm the correct zone/interface first.

### Q79. How do you inspect UFW?

**Difficulty:** Medium

`ufw status verbose` shows policy. Before enabling or changing a remote firewall, allow the management path and maintain console access.

### Q80. What is NAT?

**Difficulty:** Easy

NAT translates IP addresses and sometimes ports. SNAT is commonly used for outbound translation; DNAT redirects inbound destinations. Troubleshoot both host routes and upstream NAT/firewall policy.

### Q81. What is MTU and how does it fail?

**Difficulty:** Easy

MTU is the maximum packet size a link carries without fragmentation at that layer. Incorrect MTU/path-MTU discovery can cause large transfers or TLS to stall while small pings work. Test carefully with `tracepath` and do not change production MTU blindly.

### Q82. How do you troubleshoot no internet access?

**Difficulty:** Hard

Check interface, IP, default route, DNS, host firewall, proxy, gateway, NAT, cloud security controls, and provider network. Compare reachability to a known IP and a hostname to isolate DNS.

### Q83. How do you inspect a TLS certificate?

**Difficulty:** Medium

`openssl s_client -connect host:443 -servername host` shows the presented chain; `openssl x509 -in cert.pem -noout -subject -issuer -dates` shows certificate details. Validate SAN, expiry, trust chain, and system time.

### Q84. Local application works but remote clients cannot connect. Why?

**Difficulty:** Easy

It may bind only to loopback, be blocked by host/cloud firewall, have incorrect routes, or fail at a proxy/load balancer. Compare `curl 127.0.0.1`, `curl server-ip`, `ss -lntp`, and authorized packet captures.

## Storage, filesystems, LVM and RAID

### Q85. What is a filesystem?

**Difficulty:** Easy

A filesystem organizes files, directories, metadata, and free space on storage. Common Linux filesystems include ext4, XFS, and Btrfs. Inspect with `lsblk -f`, `findmnt`, and `df -hT`.

### Q86. ext4 versus XFS?

**Difficulty:** Easy

Both are mature journaling filesystems. ext4 is widely used; XFS is common in enterprise Linux and supports online growth, but standard XFS tools do not support shrinking in place. Choose based on workload and platform policy.

### Q87. How do you inspect disks and partitions?

**Difficulty:** Medium

`lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINTS`, `fdisk -l`, and `blkid` show device layout. Verify serial/WWN and data ownership before partitioning; device names can change.

### Q88. How do you mount a filesystem temporarily?

**Difficulty:** Medium

Create a mount point, run `mount /dev/device /mnt/data`, verify with `findmnt`, and unmount with `umount`. Confirm the target directory is not already in use.

### Q89. How do you configure persistent mounts?

**Difficulty:** Medium

Use UUIDs from `blkid` in `/etc/fstab`, then validate with `mount -a` and `findmnt --verify`. Example: `UUID=... /data xfs defaults 0 0`. Avoid rebooting before validation.

### Q90. What is LVM?

**Difficulty:** Easy

Logical Volume Manager groups physical volumes into volume groups and allocates logical volumes. It provides flexible allocation and resizing. Inspect with `pvs`, `vgs`, and `lvs`.

### Q91. Explain PV, VG and LV.

**Difficulty:** Medium

PV is a disk/partition initialized for LVM; VG pools PV capacity; LV is a virtual block device allocated from the pool. A filesystem can be created on an LV.

### Q92. How do you extend an LVM filesystem?

**Difficulty:** Medium

Check VG free space, backup, mount and filesystem type; extend the LV; then grow the filesystem. Example: `lvextend -L +10G /dev/vg/lv`, `resize2fs` for ext4, or `xfs_growfs /mountpoint` for mounted XFS.

### Q93. How do you add a disk to an LVM volume group?

**Difficulty:** Medium

Verify the device identity and that it contains no required data; initialize with `pvcreate`, then `vgextend vgname device`. Prefer stable `/dev/disk/by-id` identifiers and verify with `pvs`/`vgs`.

### Q94. Explain RAID 0, 1, 5, 6 and 10.

**Difficulty:** Medium

RAID 0 stripes without redundancy; RAID 1 mirrors; RAID 5 tolerates one disk failure; RAID 6 tolerates two; RAID 10 mirrors stripes. RAID is not a backup and rebuilds carry risk.

### Q95. How do you inspect software RAID?

**Difficulty:** Medium

For mdadm arrays, check `/proc/mdstat` and `mdadm --detail /dev/md0`. Hardware RAID may require vendor controller tools. Monitor degraded arrays and rebuild progress.

### Q96. What is swap?

**Difficulty:** Easy

Swap backs memory pages on storage and can absorb some memory pressure, but is much slower than RAM. Check `free -h`, `swapon --show`, and `/proc/swaps`. Heavy swapping can degrade service.

### Q97. Filesystem is full. What do you do?

**Difficulty:** Hard

Confirm mount and impact, inspect directory growth, inodes, deleted-open files, logs, caches, and application queues. Use `df -hT`, `df -i`, `du -xhd1`, and `lsof +L1`. Do not delete unknown active data.

### Q98. What is inode exhaustion?

**Difficulty:** Easy

A filesystem can run out of inodes even when data blocks remain, often due to millions of small files. Use `df -i`, identify the directory/source, and apply application-aware cleanup or redesign.

### Q99. A disk reports I/O errors. How do you investigate?

**Difficulty:** Medium

Review kernel logs, SMART/device health, storage paths, controller alerts, and multipath. Use `journalctl -k`, `dmesg -T`, `lsblk`, and authorized `smartctl`. Protect data before running repairs or stress tests.

## Performance and capacity troubleshooting

### Q100. How do you check CPU utilization?

**Difficulty:** Medium

Use `top`, `mpstat -P ALL 1`, `sar -u`, and `uptime`. Distinguish user, system, idle, I/O wait, and steal time. High CPU alone does not identify root cause.

### Q101. What is load average?

**Difficulty:** Easy

Load average is the average number of runnable or uninterruptible tasks over 1, 5, and 15 minutes; it is not CPU percent. Interpret against CPU count using `uptime` and `nproc`.

### Q102. What is I/O wait?

**Difficulty:** Easy

I/O wait is CPU time reported as idle while tasks await I/O completion. Correlate with storage latency and process I/O using `iostat -xz 1`, `vmstat 1`, and `pidstat -d 1`.

### Q103. How do you identify memory-heavy processes?

**Difficulty:** Medium

Use `free -h`, `ps aux --sort=-%mem`, `top`, or `smem`. Interpret RSS and shared pages carefully; RSS may double-count shared memory.

### Q104. Explain Linux cache and buffers.

**Difficulty:** Medium

Linux uses otherwise idle RAM for filesystem cache and buffers. Much of it can be reclaimed when applications need memory. `available` in `free -h` is usually more useful than treating all used RAM as unavailable.

### Q105. What is the OOM killer?

**Difficulty:** Easy

The kernel may terminate processes when memory cannot be allocated. Check `journalctl -k` for OOM messages and inspect cgroup/container limits, application heap, and workload trends.

### Q106. What is vmstat used for?

**Difficulty:** Easy

`vmstat 1 5` reports processes, memory, swap, I/O, system, and CPU metrics. Look for blocked tasks, swap activity, and CPU saturation.

### Q107. How do you identify disk bottlenecks?

**Difficulty:** Medium

Use `iostat -xz 1`, `iotop -o`, and `pidstat -d 1`. Interpret latency, throughput, queue depth, and workload context; utilization alone does not prove a fault.

### Q108. What is sar?

**Difficulty:** Easy

System Activity Reporter collects historical metrics when configured. Use `sar -u`, `sar -r`, and `sar -n DEV` to compare CPU, memory, and network behavior over time.

### Q109. High load but low CPU: what might be wrong?

**Difficulty:** Easy

Tasks may be blocked in uninterruptible sleep, often due to storage or network filesystem I/O. Inspect `D` state tasks, kernel wait channels, `iostat`, NFS, and storage path health.

### Q110. RSS versus VSZ?

**Difficulty:** Easy

VSZ is virtual address space mapped/reserved; RSS is resident physical memory mapped into a process. Neither alone equals unique physical memory consumption when pages are shared.

### Q111. What is NUMA?

**Difficulty:** Easy

NUMA systems have memory local to CPU nodes with different access costs. For high-performance workloads, placement and locality matter. Inspect with `numactl --hardware` and `numastat`.

### Q112. Server slows at the same time every day. How do you investigate?

**Difficulty:** Medium

Correlate with cron jobs, systemd timers, backups, scans, batch jobs, traffic, and metrics. Check `systemctl list-timers --all`, crontabs, and historical sar data.

### Q113. How do you build a capacity baseline?

**Difficulty:** Medium

Track CPU, memory, disk capacity/latency, network, process counts, application latency/errors, and growth trends. Define workload-specific normal ranges, headroom, and actionable alerts.

## Logs, monitoring and time synchronization

### Q114. Where are Linux logs stored?

**Difficulty:** Easy

Many logs are under `/var/log`; systemd systems may also store structured journal records. Use `journalctl -b` and inspect service-specific logging configuration.

### Q115. How do you monitor logs live?

**Difficulty:** Medium

Use `tail -F /var/log/app.log`, `journalctl -f`, or `journalctl -u service -f`. `tail -F` handles common log rotation scenarios better than following only an open file descriptor.

### Q116. What is logrotate?

**Difficulty:** Easy

Logrotate rotates, compresses, retains, and removes logs according to policy. Inspect with `logrotate -d /etc/logrotate.conf`; forced rotation should only be used when post-rotate actions are understood.

### Q117. How do you troubleshoot missing logs?

**Difficulty:** Hard

Check whether the service emits logs, destination, journald/rsyslog status, permissions, disk space, rotation, filters, and forwarding. A running service does not guarantee logs are being delivered.

### Q118. What should be monitored on a production Linux host?

**Difficulty:** Hard

Availability, CPU, memory, swap, filesystem/inodes, disk latency, network errors, service health, restarts, certificate expiry, backup status, security events, and application latency/error rate.

### Q119. Monitoring versus observability?

**Difficulty:** Easy

Monitoring tracks known conditions with metrics/logs/alerts. Observability uses metrics, logs, and traces to infer internal state and investigate unknown failure modes.

### Q120. How do you investigate repeated service restarts?

**Difficulty:** Medium

Check systemd restart count, service journal, application logs, OOM events, health checks, dependencies, and recent changes. Determine whether the process exits, is killed, or an external supervisor restarts it.

### Q121. What is SNMP used for?

**Difficulty:** Easy

SNMP exposes device/server management metrics to monitoring systems. Prefer secure versions and restrict management access; avoid broadly exposing legacy community strings.

### Q122. How do you avoid alert fatigue?

**Difficulty:** Medium

Use duration windows, severity, deduplication, dependency awareness, clear ownership, and actionable runbooks. Alert on user impact and trends rather than every harmless spike.

### Q123. How do you forward logs to a SIEM?

**Difficulty:** Medium

Configure an approved agent/syslog forwarder, encrypted transport, source identity, parsing, time synchronization, and queue monitoring. Verify receipt at the SIEM; local log creation alone does not prove forwarding.

### Q124. Why is time synchronization important?

**Difficulty:** Easy

Accurate time supports log correlation, Kerberos, TLS, and distributed systems. Check `timedatectl`, `chronyc tracking`, and `chronyc sources -v`.

### Q125. NTP versus chrony?

**Difficulty:** Easy

NTP is the synchronization protocol; Chrony is an implementation that synchronizes clocks and handles changing network conditions. Other NTP implementations also exist.

### Q126. Monitoring says host down but SSH works. What do you check?

**Difficulty:** Easy

Identify the check type: ICMP, agent heartbeat, service probe, or API. Check agent state, path, credentials, proxy, DNS, clock, firewall, and monitoring platform health.

### Q127. What belongs in an incident timeline?

**Difficulty:** Easy

Record timestamps with timezone, symptoms, affected systems, alerts, evidence, commands, changes, decisions, communications, mitigation, and recovery validation. Separate facts from hypotheses.

## Bash scripting and automation

### Q128. What is a shell script?

**Difficulty:** Easy

A shell script is a text file interpreted by a shell to automate tasks. Example: `#!/usr/bin/env bash; set -euo pipefail; date -Is; df -h /`. Use it for repeatable health checks and controlled operations.

### Q129. What does a shebang do?

**Difficulty:** Easy

The shebang selects the interpreter, such as `#!/bin/bash` or `#!/usr/bin/env bash`. The latter searches PATH for Bash; an absolute path can be more predictable in controlled environments.

### Q130. Explain $?, $0, $1 and $#.

**Difficulty:** Medium

`$?` is the previous exit status; `$0` is script name; `$1` first argument; `$#` argument count. Use `${1:-default}` to handle an optional argument safely.

### Q131. What are exit codes?

**Difficulty:** Easy

Zero normally means success; non-zero means failure or another condition. Check return codes rather than assuming commands worked. Use `if command; then ... else ... fi`.

### Q132. Explain set -euo pipefail.

**Difficulty:** Medium

`-e` exits on many unhandled failures, `-u` errors on unset variables, and `pipefail` propagates failures within pipelines. `-e` has exceptions, so critical scripts still need explicit error handling.

### Q133. Show a safe loop over hosts.

**Difficulty:** Easy

Example: `for host in app01 app02; do if ping -c1 -W1 "$host" >/dev/null; then echo "$host up"; else echo "$host down"; fi; done`. Quote variables to prevent word splitting and glob expansion.

### Q134. How do you schedule jobs with cron?

**Difficulty:** Medium

Use `crontab -e`; inspect with `crontab -l`. Example `0 2 * * * /usr/local/sbin/backup.sh`. Use absolute paths, logging, locks, and explicit environment settings.

### Q135. Cron versus systemd timers?

**Difficulty:** Easy

Cron is a traditional scheduler. Systemd timers integrate with service units, journald, dependencies, and calendar/monotonic scheduling. Choose according to platform standards.

### Q136. Write a disk threshold check.

**Difficulty:** Easy

Example: `df -P -x tmpfs -x devtmpfs | awk 'NR>1 {gsub(/%/,"",$5); if ($5 >= 80) print "WARNING",$6,$5"%"}'`. Production scripts should handle escaped mount names, exclusions, and notification failures.

### Q137. How do you handle filenames with spaces?

**Difficulty:** Medium

Use null delimiters: `find /data -type f -print0 | while IFS= read -r -d '' f; do printf '%s\n' "$f"; done`. Avoid parsing `ls` output.

### Q138. What is awk used for?

**Difficulty:** Easy

Awk processes records and fields. Example: `df -P | awk 'NR==1 || $5+0 > 80'` prints the header and filesystems above 80%.

### Q139. What is sed used for?

**Difficulty:** Easy

Sed edits text streams. Example `sed -n '1,20p' file` prints the first 20 lines; `sed 's/old/new/g' file` substitutes text. Preview before in-place production edits.

### Q140. How do you prevent overlapping script runs?

**Difficulty:** Medium

Use `flock` on a lock file: `exec 9>/run/lock/job.lock; flock -n 9 || exit 1`. Ensure the lock directory exists and the script handles errors and timeouts.

### Q141. What makes automation production-ready?

**Difficulty:** Hard

Validate inputs, use least privilege, quote variables, use absolute paths, log actions, return meaningful exit codes, be idempotent, lock concurrent runs, protect secrets, provide dry-run for destructive tasks, test, monitor, and document.

## Security hardening, SELinux and auditing

### Q142. Explain least privilege.

**Difficulty:** Medium

Users, services, and automation should receive only the permissions required for their work and duration. Run daemons under dedicated service accounts instead of root where possible.

### Q143. What is SELinux?

**Difficulty:** Easy

SELinux is a mandatory access control framework using labels and policy to restrict processes and resources beyond traditional Unix permissions. Inspect with `getenforce`, `sestatus`, and `ls -Z`.

### Q144. Enforcing versus permissive versus disabled?

**Difficulty:** Easy

Enforcing blocks denied actions and logs; permissive logs without enforcing; disabled turns SELinux off. Do not disable it as a first troubleshooting step.

### Q145. How do you investigate SELinux denials?

**Difficulty:** Medium

Use `ausearch -m AVC -ts recent`, journal logs, `ls -Z`, and `sealert` if installed. Confirm whether access is expected, then correct labels or policy; do not blindly apply generated allow rules.

### Q146. What is AppArmor?

**Difficulty:** Easy

AppArmor confines programs using path-based profiles. It is common on Ubuntu. Check `aa-status` and relevant journal messages when a process is unexpectedly denied.

### Q147. How do you find unexpected listening services?

**Difficulty:** Medium

Run `ss -lntup` and compare ports/bind addresses with the approved server role. Check whether listeners are exposed on all interfaces or only loopback.

### Q148. Describe a secure Linux baseline.

**Difficulty:** Easy

Use supported images, patching, minimal packages/services, strong identity controls, SSH hardening, host firewall, SELinux/AppArmor, centralized logs, audit, encryption, backup protection, and configuration-drift monitoring.

### Q149. What is auditd?

**Difficulty:** Easy

The Linux audit subsystem records security-relevant events according to rules. Check `systemctl status auditd`, `ausearch`, and `aureport`. Rules should be managed and tested to avoid excessive event volume.

### Q150. How do you investigate suspicious sudo use?

**Difficulty:** Medium

Correlate sudo logs, authentication records, audit events, SSH source, central identity, and process telemetry. Shell history alone is not reliable audit evidence.

### Q151. What is file integrity monitoring?

**Difficulty:** Easy

It detects unexpected changes to important files using hashes or metadata. AIDE is one example. Protect baselines and update them only through controlled changes.

### Q152. How do you identify vulnerable packages?

**Difficulty:** Medium

Use vendor advisories, package manager security metadata, vulnerability scanners, and lifecycle records. Account for vendor backported fixes; version strings alone can mislead.

### Q153. What is LUKS?

**Difficulty:** Easy

LUKS is a common Linux disk-encryption format built on dm-crypt. Key management, recovery, boot availability, and secure backup of recovery material are essential.

### Q154. How should applications store secrets?

**Difficulty:** Easy

Use an approved secrets manager or protected secret store, restrict access, rotate credentials, audit retrieval, and avoid hardcoding secrets in repositories, scripts, or world-readable files.

### Q155. A server may be compromised. What are your first steps?

**Difficulty:** Hard

Follow incident response: assess impact, notify security, preserve evidence, contain through approved controls, protect credentials and adjacent systems, document actions, and rebuild from trusted sources after investigation. Do not wipe logs or run ad hoc cleanup.

## Backup, restore, DR and high availability

### Q156. Backup versus replication?

**Difficulty:** Easy

Backup creates recoverable points in time; replication copies changes and may copy deletion or corruption. Replication improves availability but is not a substitute for independent backups.

### Q157. Full versus incremental versus differential backup?

**Difficulty:** Hard

Full copies selected data; incremental captures changes since the previous backup; differential captures changes since the last full. Storage and restore complexity differ.

### Q158. Explain RPO and RTO.

**Difficulty:** Medium

RPO is the maximum acceptable data loss measured in time; RTO is the target time to restore service. Example: RPO 15 minutes and RTO 2 hours define data-loss and recovery-time goals.

### Q159. How do you verify a backup?

**Difficulty:** Medium

Check job status, integrity, encryption, retention, offsite/immutable copies, access controls, and restore tests. A successful job does not prove recoverability.

### Q160. Explain the 3-2-1 backup rule.

**Difficulty:** Medium

Keep at least three copies, on two types of storage, with one offsite. Ransomware resilience often adds offline or immutable copies and tested recovery.

### Q161. How do you archive a directory with metadata?

**Difficulty:** Medium

Example: `tar --xattrs --acls -czpf /backup/etc.tar.gz /etc`. Validate destination and restore process. Live databases need database-aware backups.

### Q162. How do you use rsync safely?

**Difficulty:** Medium

`rsync -aHAX --numeric-ids --dry-run /srv/data/ backup:/backups/host/` previews synchronization. `--delete` is destructive at destination; verify direction and test first. A mirror is not necessarily a versioned backup.

### Q163. How do you restore a file?

**Difficulty:** Medium

Confirm restore point, destination, ownership, ACLs, extended attributes, SELinux context, and approval. Restore to a temporary path first when feasible, compare, then replace safely.

### Q164. What is disaster recovery?

**Difficulty:** Easy

DR restores services after major disruption. It includes people, facilities, identity, network, compute, storage, dependencies, runbooks, communication, and data—not only server backups.

### Q165. What is high availability?

**Difficulty:** Easy

HA uses redundancy and failover to reduce interruption. It may include clustering, load balancing, replicated storage, health checks, and application resilience.

### Q166. Active-active versus active-passive?

**Difficulty:** Easy

Active-active nodes serve traffic concurrently; active-passive keeps a standby ready to take over. Data consistency, health checks, quorum, and failover testing are critical.

### Q167. What is split brain?

**Difficulty:** Easy

Cluster nodes independently believe they are active, risking conflicting writes. Quorum and fencing help prevent simultaneous ownership.

### Q168. Why is a snapshot not a backup?

**Difficulty:** Easy

Snapshots may depend on the same storage system and can grow or be lost with it. They are useful for short-term rollback but not independent disaster recovery.

### Q169. A backup succeeds but restore fails. What do you do?

**Difficulty:** Easy

Treat the backup as unrecoverable until proven otherwise. Identify missing data, corruption, keys, application consistency, permissions, dependencies, and runbook gaps; escalate risk and repeat a full restore test.

## Web, application and database server administration

### Q170. What does a web server do?

**Difficulty:** Easy

It accepts HTTP/HTTPS requests and serves content or proxies to application services. Nginx and Apache are common Linux web servers.

### Q171. How do you validate Nginx configuration?

**Difficulty:** Medium

Run `nginx -t` before reload, inspect `systemctl status nginx`, and test the route with curl after the change. Keep a rollback plan.

### Q172. What is a reverse proxy?

**Difficulty:** Easy

A reverse proxy accepts client requests and forwards them to backend services. It can handle TLS termination, routing, load balancing, and access controls. Example: Nginx on 443 proxies `/api` to an app on 8080.

### Q173. Explain HTTP 502, 503 and 504.

**Difficulty:** Medium

502 means invalid upstream response; 503 means service unavailable; 504 means upstream timeout. Check backend health, connection errors, DNS, timeouts, resource pressure, and proxy logs.

### Q174. How do you troubleshoot Apache?

**Difficulty:** Hard

Use `apachectl configtest`, inspect service (`httpd` on many RHEL systems, `apache2` on Debian/Ubuntu), and review journal/error logs. Paths and unit names vary by distribution.

### Q175. What is TLS termination?

**Difficulty:** Easy

A load balancer or reverse proxy decrypts client TLS and forwards traffic to backend services, optionally over TLS again. Validate backend trust, network isolation, and end-to-end encryption requirements.

### Q176. How do you check a database service?

**Difficulty:** Medium

Check `systemctl status postgresql`, `ss -lntp`, and service logs. A running service/listener does not prove an authenticated query works; use an approved health check.

### Q177. What should a Linux admin know about database backups?

**Difficulty:** Easy

Know native backup tools, consistency, WAL/transaction logs, point-in-time recovery, retention, encryption, restore order, and application validation. Copying live database files with generic cp/tar may be inconsistent.

### Q178. Database connection refused: what do you check?

**Difficulty:** Easy

Check DNS, route, port, listener, bind address, firewall/security group, service status, and connection limits. Then check credentials if TCP succeeds. Use `getent hosts`, `nc -vz host 5432`, and `ss -lntp`.

### Q179. What is a connection pool?

**Difficulty:** Easy

A pool reuses a bounded set of database connections, reducing setup overhead. Misconfiguration can exhaust DB connections or cause application queues to grow.

### Q180. How do you deploy an application safely?

**Difficulty:** Medium

Use versioned artifacts, approved configuration, dedicated service identity, secrets management, health checks, controlled rollout, rollback, logs/metrics, and post-deployment validation.

### Q181. HTTP 500 after deployment: how do you investigate?

**Difficulty:** Medium

Confirm scope, compare release versions, inspect app/proxy logs, config/secrets, dependencies, permissions, migrations, and resource health. Roll back if the release is causal and rollback is safe; validate recovery.

## Virtualization, cloud and configuration management

### Q182. What is virtualization?

**Difficulty:** Easy

Virtualization abstracts physical resources to run isolated VMs. A hypervisor allocates CPU, memory, storage, and network resources.

### Q183. Type 1 versus Type 2 hypervisor?

**Difficulty:** Easy

Type 1 runs directly on hardware; Type 2 runs on a host OS. Enterprise server virtualization commonly uses Type 1 platforms.

### Q184. Is a VM snapshot a backup?

**Difficulty:** Easy

No. It may depend on the same storage and is generally a short-term rollback mechanism. Maintain independent, tested backups.

### Q185. What is cloud-init?

**Difficulty:** Easy

Cloud-init initializes cloud instances using metadata/user data, often configuring users, SSH keys, packages, and startup tasks. Avoid embedding long-lived secrets in user data.

### Q186. Cloud security group versus host firewall?

**Difficulty:** Easy

A cloud security group filters traffic at the provider/network layer; a host firewall enforces policy inside the OS. Both may be required and should be reviewed together.

### Q187. What is Ansible?

**Difficulty:** Easy

Ansible automates configuration, commonly over SSH. Playbooks describe desired state; modules perform tasks. Example: use `ansible.builtin.package` to ensure Nginx is present and `ansible.builtin.service` to keep it running.

### Q188. What is idempotency?

**Difficulty:** Easy

Repeating an idempotent task leaves the system in the same desired state. Ensuring a package is present is safer than running an unconditional installer each time.

### Q189. What is Terraform?

**Difficulty:** Easy

Terraform provisions infrastructure through declarative configuration and provider APIs, such as cloud networks, VMs, and storage. It complements rather than replaces OS configuration management.

### Q190. A cloud VM is unreachable. What do you check?

**Difficulty:** Easy

Check instance/provider state, IP, routes, security groups, network ACLs, host firewall, boot logs, SSH daemon, user/key, and resource exhaustion. Use serial console or provider recovery tools if needed.

### Q191. What is configuration drift?

**Difficulty:** Easy

Drift is deviation from approved desired configuration due to manual edits, deployments, or incomplete automation. Detect it with configuration management, compliance scans, and baselines.

## Real-world troubleshooting and behavioral scenarios

### Q192. A production Linux server is unresponsive. What do you do first?

**Difficulty:** Hard

Confirm impact using multiple signals; identify role/owner; check provider and out-of-band console; test network/SSH/application; review recent changes and monitoring; inspect CPU/memory/disk/logs if accessible; engage incident teams; apply safe mitigation; validate recovery and document. Avoid rebooting before understanding impact unless the runbook requires it.

### Q193. Server responds by IP but not hostname. What do you check?

**Difficulty:** Easy

Check DNS records, resolver, search domain, NSS order, and reachability. Use `getent hosts`, `dig`, `resolvectl status`, and `/etc/nsswitch.conf`. `dig` may work while NSS lookup fails.

### Q194. SSH stopped after a security change. How do you recover?

**Difficulty:** Medium

Use console/out-of-band access, inspect firewall and SSH config, validate with `sshd -t`, review auth logs, and restore the management path through emergency change control. Keep an existing session open during future changes.

### Q195. High CPU and slow application: how do you find root cause?

**Difficulty:** Hard

Establish timing and scope; identify hot processes/threads; compare user/system/steal; inspect app logs and recent deployment; correlate traffic/downstream latency; profile only with approved overhead. Use `top`, `ps`, `pidstat`, and service logs.

### Q196. A server rebooted unexpectedly. How do you investigate?

**Difficulty:** Medium

Correlate `last -x`, `journalctl --list-boots`, previous boot logs, kernel events, hypervisor/provider events, hardware alerts, monitoring, and change records. Possible causes include patching, panic, watchdog, power, provider maintenance, or manual action.

### Q197. Tell me about a production incident you resolved.

**Difficulty:** Hard

Use STAR: Situation and business impact; Task and ownership; Action with evidence, commands, risk controls, and communication; Result with measurable outcome; Learning and prevention. Replace sample stories with truthful personal experience.

### Q198. How do you handle a risky production change?

**Difficulty:** Hard

Define scope and impact, identify dependencies, test, obtain approval, schedule, prepare backup/rollback, validate, communicate, execute with peer review, monitor, and document. Stop rollout and invoke rollback if validation fails.

### Q199. Why should we hire you as a Linux/System Administrator?

**Difficulty:** Easy

Connect real experience to the employer's distributions, server scale, automation, cloud/virtualization, monitoring, patching, security, and incident work. Give one concrete troubleshooting example and one reliability or automation improvement. Be honest about lab versus production experience.

### Q200. How do you communicate during a major outage?

**Difficulty:** Medium

State the confirmed impact, affected services, current mitigation, owner, next update time, and known risks. Separate confirmed facts from hypotheses, avoid speculative ETAs, and keep a timestamped incident record. After recovery, communicate validation results and follow-up actions.

## Practical command-line revision sheet

| Task | Commands |
|---|---|
| OS and kernel | `cat /etc/os-release`, `uname -r`, `hostnamectl` |
| CPU and memory | `lscpu`, `free -h`, `top`, `vmstat 1` |
| Disks and filesystems | `lsblk -f`, `df -hT`, `df -i`, `findmnt` |
| Large directories | `du -xhd1 /var 2>/dev/null | sort -h` |
| Processes | `ps aux`, `pgrep -a name`, `pstree -ap` |
| Services and logs | `systemctl status service`, `journalctl -u service` |
| Network | `ip -br addr`, `ip route`, `ss -lntup` |
| DNS and connectivity | `getent hosts name`, `dig name`, `nc -vz host port`, `curl -v URL` |
| Users and permissions | `id user`, `getent passwd user`, `namei -l path`, `getfacl file` |
| Packages | `apt list --upgradable`, `dnf updateinfo list security`, `rpm -qa`, `dpkg -l` |
| LVM | `pvs`, `vgs`, `lvs` |
| Time | `timedatectl`, `chronyc tracking` |
| Deleted-open files | `sudo lsof +L1` |
| Kernel errors | `journalctl -k`, `dmesg -T` |

## Practical lab plan

| Lab | Task | Evidence to capture |
|---|---|---|
| 1 | Identify OS, kernel, CPU, RAM, disks | `os-release`, `uname`, `lscpu`, `lsblk` |
| 2 | Create users/groups; configure permissions and ACLs | `id`, `stat`, `getfacl` |
| 3 | Configure SSH key login and hardening | Successful second SSH session; `sshd -t` |
| 4 | Install and manage Nginx | `systemctl`, `journalctl`, `curl` |
| 5 | Diagnose DNS, routes, and port access | `ip route`, `dig`, `ss`, `nc` |
| 6 | Create and persist a test filesystem mount | `lsblk`, `blkid`, `findmnt` |
| 7 | Create and extend a test LVM volume | `pvs`, `vgs`, `lvs`, `df` |
| 8 | Investigate controlled CPU, memory, and I/O load | `top`, `vmstat`, `iostat`, `sar` |
| 9 | Configure log rotation and verify forwarding | Rotation output and receiver-side event |
| 10 | Build disk and service health scripts | Script, exit codes, test output |
| 11 | Inspect SELinux/AppArmor and audit events | Policy status and relevant logs |
| 12 | Back up and restore test data with metadata | Restore validation and checksum |
| 13 | Deploy a reverse proxy and diagnose 502/504 | Config test, logs, curl results |
| 14 | Run an Ansible package/service playbook twice | Playbook output and idempotent second run |
| 15 | Simulate a full disk or failed service incident | Timeline, evidence, remediation, validation |

## 30-day preparation plan

| Days | Focus | Outcome |
|---|---|---|
| 1–3 | Linux architecture, boot, filesystem layout | Explain boot and core OS concepts |
| 4–6 | Permissions, users, groups, SSH | Complete access-control labs |
| 7–9 | Processes, systemd, packages | Troubleshoot failed services and patch safely |
| 10–12 | Networking, DNS, firewall, TLS | Diagnose layered connectivity failures |
| 13–15 | Storage, LVM, RAID, backup | Complete storage expansion and restore labs |
| 16–18 | CPU, memory, I/O, monitoring | Explain performance evidence |
| 19–21 | Bash, cron, Ansible | Build and test safe automation |
| 22–24 | Security, SELinux/AppArmor, audit | Explain a secure server baseline |
| 25–27 | Cloud, virtualization, web/database | Troubleshoot an enterprise-style stack |
| 28–30 | Mock interviews and incident scenarios | Give concise, evidence-based answers |

## Role-specific priorities

| Role | Prioritize |
|---|---|
| Linux System Administrator | Fundamentals, users, services, networking, storage, security, troubleshooting |
| Linux Server Administrator | Services, patching, networking, storage, monitoring, backup, web/app support |
| Infrastructure Administrator | Automation, virtualization/cloud, monitoring, patching, storage, DR |
| Production Support / Operations | Incident response, logs, performance, networking, service health, communication |
| Cloud Linux Administrator | SSH/identity, cloud networking, automation, monitoring, security, storage |
| Senior Linux Administrator | Troubleshooting depth, architecture, security, automation, incident ownership, DR |

## Interview guidance

- Do not memorize commands without understanding the output.
- Explain what you would check before changing a production server.
- Be precise about Ubuntu/Debian versus RHEL-family differences.
- Distinguish a successful command from a validated service outcome.
- Use truthful examples from your own work; do not claim production experience with tools used only in a lab.
- Practise explaining one incident in two minutes, then handle detailed follow-ups.
- Communicate impact, ownership, collaboration, risk, documentation, and measurable outcomes—not only command syntax.

**End of question bank — 200 questions across 15 modules.**