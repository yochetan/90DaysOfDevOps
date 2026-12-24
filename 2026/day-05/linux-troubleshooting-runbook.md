# Linux Troubleshooting Runbook

## Target service
`ssh` (sshd) on an Ubuntu 24.04 EC2 instance (AWS, ~1 GB RAM)

Note: the instance had just booted (`up 0 min`), so these numbers are a fresh-boot baseline, not a busy system.

## 0. Environment basics

### `uname -a`
```
Linux <hostname> 6.17.0-1009-aws #9~24.04.2-Ubuntu SMP Fri Mar  6 23:50:29 UTC 2026 x86_64 x86_64 x86_64 GNU/Linux
```
**Observed:** Linux kernel 6.17 (AWS build), x86_64.

### `cat /etc/os-release`
```
PRETTY_NAME="Ubuntu 24.04.3 LTS"
VERSION="24.04.3 LTS (Noble Numbat)"
ID=ubuntu
ID_LIKE=debian
```
**Observed:** Ubuntu 24.04.3 LTS, Debian family, so `apt` and `systemd` apply.

## 0.5 Filesystem sanity

### `cp /etc/hosts /tmp/runbook-demo/hosts-copy && ls -l /tmp/runbook-demo`
```
total 4
-rw-r--r-- 1 ubuntu ubuntu 221 Mar 30 19:05 hosts-copy
```
**Observed:** the copy worked (`&&` ran `ls` only after `cp` succeeded). The file is owned by `ubuntu`, 221 bytes, permissions `rw-r--r--`.

## 1. Snapshot: CPU & Memory

### `ps -o pid,pcpu,pmem,comm -p $(pgrep -o sshd)`
```
    PID %CPU %MEM COMMAND
    693  0.0  0.8 sshd
```
**Observed:** sshd (PID 693) uses 0.0% CPU and 0.8% memory. It is idle and light.

### `top -bn1 | head -12`
```
top - 10:28:12 up 0 min,  1 user,  load average: 0.39, 0.13, 0.05
Tasks: 120 total,   1 running, 119 sleeping,   0 stopped,   0 zombie
%Cpu(s):  0.0 us,  0.0 sy,  0.0 ni, 95.7 id,  4.3 wa,  0.0 hi,  0.0 si,  0.0 st
MiB Mem :    908.6 total,    380.8 free,    317.3 used,    319.8 buff/cache
MiB Swap:      0.0 total,      0.0 free,      0.0 used.    591.2 avail Mem
```
**Observed:** CPU is 95.7% idle, with 119 of 120 tasks sleeping and 0 zombies. The load average is slightly raised (0.39) and `wa` is 4.3%, both from boot activity.

### `free -h`
```
               total        used        free      shared  buff/cache   available
Mem:           911Mi       406Mi       228Mi       2.7Mi       435Mi       505Mi
Swap:             0B          0B          0B
```
**Observed:** about 900Mi RAM with 505Mi available. There is no swap, so if memory runs out there is no fallback and the OOM killer may stop processes.

## 2. Snapshot: Disk & IO

### `df -h` (trimmed to the real disks)
```
Filesystem       Size  Used Avail Use% Mounted on
/dev/root        6.7G  2.0G  4.7G  31% /
/dev/nvme0n1p13  989M   98M  824M  11% /boot
/dev/nvme0n1p15  105M  6.3M   99M   7% /boot/efi
```
**Observed:** the root disk is 31% used with 4.7G free, so there is no disk pressure.

### `sudo du -sh /var/log`
```
17M     /var/log
```
**Observed:** logs are 17M, which is small. (Without `sudo`, `du` can't read every folder and under-reports the size.)

### `vmstat 1 3`
```
procs -----------memory---------- ---swap-- -----io---- -system-- -------cpu-------
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st gu
 0  0      0 389272  15704 312888    0    0  5955  1426 1210    7 17  8 72  3  0  0
 0  0      0 389200  15704 313024    0    0     0     0   85   64  0  0 100  0  0  0
 0  0      0 389200  15704 313024    0    0     0     4   47   45  0  0 100  0  0  0
```
**Observed:** the first line is an average since boot (17% user, 3% IO wait). The next two lines show the system idle (100% id, 0 wa), and swap in/out (`si`/`so`) is 0.

## 3. Snapshot: Network

### `ss -tulpn`
```
Netid State  Recv-Q Send-Q      Local Address:Port Peer Address:Port
udp   UNCONN 0      0              127.0.0.54:53        0.0.0.0:*
udp   UNCONN 0      0           127.0.0.53%lo:53        0.0.0.0:*
udp   UNCONN 0      0       172.31.x.x%ens5:68        0.0.0.0:*
udp   UNCONN 0      0               127.0.0.1:323       0.0.0.0:*
udp   UNCONN 0      0                   [::1]:323          [::]:*
tcp   LISTEN 0      4096           127.0.0.54:53        0.0.0.0:*
tcp   LISTEN 0      4096        127.0.0.53%lo:53        0.0.0.0:*
tcp   LISTEN 0      4096              0.0.0.0:22        0.0.0.0:*
tcp   LISTEN 0      4096                 [::]:22           [::]:*
```
**Observed:** sshd listens on port 22 for both IPv4 (`0.0.0.0`) and IPv6 (`[::]`). The other ports are local only (DNS on 53, time sync on 323, DHCP on 68). The `Process` column is empty because I ran it without `sudo`.

### `curl -I https://example.com`
```
HTTP/2 200
date: Thu, 24 Dec 2026 10:28:14 GMT
content-type: text/html; charset=utf-8
server: cloudflare
```
**Observed:** `HTTP/2 200` means outbound internet and DNS both work from this instance.

### `ping -c 3 8.8.8.8`
```
3 packets transmitted, 3 received, 0% packet loss, time 2002ms
rtt min/avg/max/mdev = 6.041/6.048/6.063/0.010 ms
```
**Observed:** 0% packet loss at about 6 ms, so the network path is healthy.

## 4. Logs reviewed

### `journalctl -u ssh -n 50 --no-pager`
```
Dec 24 10:27:33 <host> systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Dec 24 10:27:33 <host> sshd[693]: Server listening on 0.0.0.0 port 22.
Dec 24 10:27:33 <host> systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
Dec 24 10:27:33 <host> sshd[693]: Server listening on :: port 22.
Dec 24 10:27:48 <host> ec2-instance-connect[1233]: Providing ssh key from EC2 Instance Connect with fingerprint: SHA256:<redacted>, request-id: <redacted>, for IAM principal: arn:aws:iam::<account-id>:root
Dec 24 10:27:49 <host> sshd-session[1091]: Accepted publickey for ubuntu from <my-ip> port 35133 ssh2: ED25519 SHA256:<redacted>
Dec 24 10:27:49 <host> sshd-session[1091]: pam_unix(sshd:session): session opened for user ubuntu(uid=1000) by ubuntu(uid=0)
```
**Observed:** no errors or warnings. The service started, began listening, and then my one login succeeded. (Some lines trimmed.)

### `sudo tail -n 50 /var/log/auth.log` (last lines)
```
... sshd-session[1091]: Accepted publickey for ubuntu from <my-ip> port 35133 ssh2: ED25519 SHA256:<redacted>
... systemd-logind[669]: New session '1' of user 'ubuntu' with class 'user' and type 'tty'.
... sudo: ubuntu : TTY=/dev/pts/0 ; PWD=/home/ubuntu ; USER=root ; COMMAND=/usr/bin/du -sh /var/log
... sudo: ubuntu : TTY=/dev/pts/0 ; PWD=/home/ubuntu ; USER=root ; COMMAND=/usr/bin/tail -n 50 /var/log/auth.log
```
**Observed:** no failed logins. Every `sudo` command I ran was logged with who ran it and what it was, so privileged actions leave an audit trail.

## 5. Quick findings
- sshd is healthy: running, listening on port 22, idle on CPU, and no errors in the logs.
- Resources are fine (31% disk used, 591Mi memory available), but with no swap and about 900Mi RAM this small instance has little headroom.
- Network is fine: outbound HTTP works and ping shows 0% loss.

## 6. If this worsens (next steps)
1. **Restart safely:** keep a second SSH session open, run `sudo systemctl restart ssh`, then check `systemctl status ssh`.
2. **Increase log verbosity:** set `LogLevel VERBOSE` in `/etc/ssh/sshd_config`, validate with `sudo sshd -t`, reload, then watch `journalctl -u ssh -f`.
3. **Collect a trace:** `sudo strace -p $(pgrep -o sshd) -f -tt -o /tmp/sshd.trace` to see what the process is doing at the system call level.
