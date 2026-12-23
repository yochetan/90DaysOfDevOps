# Linux Practice: Processes and Services

Environment: Ubuntu on AWS EC2
Service inspected: `ssh`

## 1. Process checks

### `ps`
```
    PID TTY          TIME CMD
   2557 pts/0    00:00:00 bash
   2680 pts/0    00:00:00 ps
```
**What I noticed:** plain `ps` only shows processes from my current terminal (bash and ps itself). It does not show system processes.

### `ps aux | head -10`
```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  7.0  1.7  25268 16076 ?        Ss   10:50   0:02 /sbin/init
root           2  0.0  0.0      0     0 ?        S    10:50   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        S    10:50   0:00 [pool_workqueue_release]
root           4  0.0  0.0      0     0 ?        I<   10:50   0:00 [kworker/R-rcu_gp]
root           5  0.0  0.0      0     0 ?        I<   10:50   0:00 [kworker/R-sync_wq]
root           6  0.0  0.0      0     0 ?        I<   10:50   0:00 [kworker/R-kvfree_rcu_reclaim]
root           7  0.0  0.0      0     0 ?        I<   10:50   0:00 [kworker/R-slub_flushwq]
root           8  0.0  0.0      0     0 ?        I<   10:50   0:00 [kworker/R-netns]
root           9  0.0  0.0      0     0 ?        I    10:50   0:00 [kworker/0:0-events]
```
**What I noticed:**
- PID 1 is `/sbin/init`, which is systemd, and it is the first process the kernel starts.
- Names in `[brackets]` (like `kthreadd`) are kernel threads, not normal programs. `kthreadd` (PID 2) is their parent.
- `STAT` shows the state: `S` is sleeping, `I` is an idle kernel thread, and `Ss` means a sleeping session leader.

### `pgrep -a sshd`
```
712 sshd: /usr/sbin/sshd -D -o AuthorizedKeysCommand /usr/share/ec2-instance-connect/eic_run_authorized_keys %u %f -o AuthorizedKeysCommandUser ec2-instance-connect [listener] 0 of 10-100 startups
1092 sshd-session: ubuntu [priv]
1507 sshd-session: ubuntu@pts/0
```
**What I noticed:**
- PID 712 is the main `sshd` listener, and it matches `Main PID` in `systemctl status`.
- PIDs 1092 and 1507 are child processes created for my own login session.

## 2. Service checks

### `systemctl status ssh`
```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; disabled; preset: enabled)
    Drop-In: /usr/lib/systemd/system/ssh.service.d
             └─ec2-instance-connect.conf
     Active: active (running) since Wed 2026-12-23 10:50:43 UTC; 59s ago
 Invocation: 9b571ad10040463dbaaf5d860b0e1eb7
TriggeredBy: ● ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 712 (sshd)
      Tasks: 1 (limit: 627)
     Memory: 7.9M (peak: 14.8M)
        CPU: 1.124s
     CGroup: /system.slice/ssh.service
             └─712 "sshd: /usr/sbin/sshd -D -o AuthorizedKeysCommand /usr/share/ec2-instance-connect/eic_run_authorized_keys %u %f -o AuthorizedKeysCommandUser ec2-instance-connect [listener] 0 of 10-100 startu>
```
**What I noticed:**
- `Active: active (running)` means the service is healthy, and `Main PID: 712` is its process.
- It says `disabled` but is running anyway, because it is `TriggeredBy: ssh.socket`. systemd listens on port 22 and starts sshd when a connection arrives.
- The drop-in `ec2-instance-connect.conf` shows AWS customizes how sshd handles keys on this instance.

### `systemctl list-units --type=service --state=running`
```
 UNIT                                           LOAD   ACTIVE SUB     DESCRIPTION
  acpid.service                                  loaded active running ACPI event daemon
  chrony.service                                 loaded active running chrony, an NTP client/server
  cron.service                                   loaded active running Regular background program processing daemon
  dbus.service                                   loaded active running D-Bus System Message Bus
  getty@tty1.service                             loaded active running Getty on tty1
  irqbalance.service                             loaded active running irqbalance daemon
  ModemManager.service                           loaded active running Modem Manager
  multipathd.service                             loaded active running Device-Mapper Multipath Device Controller
  networkd-dispatcher.service                    loaded active running Dispatcher daemon for systemd-networkd
  polkit.service                                 loaded active running Authorization Manager
  rsyslog.service                                loaded active running System Logging Service
  serial-getty@ttyS0.service                     loaded active running Serial Getty on ttyS0
  snap.amazon-ssm-agent.amazon-ssm-agent.service loaded active running Service for snap application amazon-ssm-agent.amazon-ssm-agent
  snapd.service                                  loaded active running Snap Daemon
  ssh.service                                    loaded active running OpenBSD Secure Shell server
  systemd-journald.service                       loaded active running Journal Service
  systemd-logind.service                         loaded active running User Login Management
  systemd-networkd.service                       loaded active running Network Management
  systemd-resolved.service                       loaded active running Network Name Resolution
  systemd-udevd.service                          loaded active running Rule-based Manager for Device Events and Files
  udisks2.service                                loaded active running Disk Manager
  unattended-upgrades.service                    loaded active running Unattended Upgrades Shutdown
  user@1000.service                              loaded active running User Manager for UID 1000

23 loaded units listed.
```
**What I noticed:**
- 23 services are running on a fresh EC2 instance.
- Some are core system services (`systemd-journald`, `systemd-logind`, `cron`, `rsyslog`), and some are AWS-specific (`amazon-ssm-agent`).
- `ssh.service` is in the list, so the service I'm inspecting is part of the normal baseline.

## 3. Log checks

### `journalctl -u ssh -n 20 --no-pager`
```
Dec 23 10:50:43 ip-172-31-41-237 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Dec 23 10:50:43 ip-172-31-41-237 sshd[712]: Server listening on 0.0.0.0 port 22.
Dec 23 10:50:43 ip-172-31-41-237 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
Dec 23 10:50:43 ip-172-31-41-237 sshd[712]: Server listening on :: port 22.
Dec 23 10:50:51 ip-172-31-41-237 ec2-instance-connect[1201]: Querying EC2 Instance Connect keys for matching fingerprint: SHA256:<redacted>
Dec 23 10:50:51 ip-172-31-41-237 ec2-instance-connect[1233]: Providing ssh key from EC2 Instance Connect with fingerprint: SHA256:<redacted>, request-id: <redacted>, for IAM principal: arn:aws:iam::<account-id>:root
Dec 23 10:50:53 ip-172-31-41-237 ec2-instance-connect[1351]: Querying EC2 Instance Connect keys for matching fingerprint: SHA256:<redacted>
Dec 23 10:50:53 ip-172-31-41-237 sshd-session[1092]: Accepted publickey for ubuntu from <my-ip> port 42564 ssh2: ED25519 SHA256:<redacted>
Dec 23 10:50:53 ip-172-31-41-237 sshd-session[1092]: pam_unix(sshd:session): session opened for user ubuntu(uid=1000) by ubuntu(uid=0)
```
**What I noticed:**
- The logs show the full story: systemd starts the service, sshd listens on port 22 (IPv4 and IPv6), then my login arrives.
- `Accepted publickey for ubuntu` is my own login using EC2 Instance Connect.
- Logs for one service only are easy to read compared with the whole system log.

### `tail -n 20 /var/log/auth.log`
```
2026-12-23T10:50:44.942430+00:00 ip-172-31-41-237 useradd[610]: add 'ubuntu' to shadow group 'cdrom'
2026-12-23T10:50:44.942440+00:00 ip-172-31-41-237 useradd[610]: add 'ubuntu' to shadow group 'sudo'
2026-12-23T10:50:44.942444+00:00 ip-172-31-41-237 useradd[610]: add 'ubuntu' to shadow group 'dip'
2026-12-23T10:50:44.942448+00:00 ip-172-31-41-237 useradd[610]: add 'ubuntu' to shadow group 'lxd'
2026-12-23T10:50:44.942454+00:00 ip-172-31-41-237 passwd[616]: password for 'ubuntu' changed by 'root'
2026-12-23T10:50:44.943106+00:00 ip-172-31-41-237 sshd[712]: Server listening on 0.0.0.0 port 22.
2026-12-23T10:50:44.943115+00:00 ip-172-31-41-237 sshd[712]: Server listening on :: port 22.
2026-12-23T10:50:44.943141+00:00 ip-172-31-41-237 systemd-logind[679]: New seat seat0.
2026-12-23T10:50:44.943159+00:00 ip-172-31-41-237 systemd-logind[679]: Watching system buttons on /dev/input/event0 (Power Button)
2026-12-23T10:50:44.943168+00:00 ip-172-31-41-237 systemd-logind[679]: Watching system buttons on /dev/input/event1 (Sleep Button)
2026-12-23T10:50:44.943173+00:00 ip-172-31-41-237 systemd-logind[679]: Watching system buttons on /dev/input/event2 (AT Translated Set 2 keyboard)
2026-12-23T10:50:51.339400+00:00 ip-172-31-41-237 ec2-instance-connect[1201]: Querying EC2 Instance Connect keys for matching fingerprint: SHA256:<redacted>
2026-12-23T10:50:51.410042+00:00 ip-172-31-41-237 ec2-instance-connect[1233]: Providing ssh key from EC2 Instance Connect with fingerprint: SHA256:<redacted>, request-id: <redacted>, for IAM principal: arn:aws:iam::<account-id>:root
2026-12-23T10:50:53.448173+00:00 ip-172-31-41-237 ec2-instance-connect[1351]: Querying EC2 Instance Connect keys for matching fingerprint: SHA256:<redacted>
2026-12-23T10:50:53.516281+00:00 ip-172-31-41-237 ec2-instance-connect[1383]: Providing ssh key from EC2 Instance Connect with fingerprint: SHA256:<redacted>, request-id: <redacted>, for IAM principal: arn:aws:iam::<account-id>:root
2026-12-23T10:50:53.835608+00:00 ip-172-31-41-237 sshd-session[1092]: Accepted publickey for ubuntu from <my-ip> port 42564 ssh2: ED25519 SHA256:<redacted>
2026-12-23T10:50:53.838710+00:00 ip-172-31-41-237 sshd-session[1092]: pam_unix(sshd:session): session opened for user ubuntu(uid=1000) by ubuntu(uid=0)
2026-12-23T10:50:53.862268+00:00 ip-172-31-41-237 systemd-logind[679]: New session '1' of user 'ubuntu' with class 'user' and type 'tty'.
2026-12-23T10:50:53.893916+00:00 ip-172-31-41-237 (systemd): pam_unix(systemd-user:session): session opened for user ubuntu(uid=1000) by ubuntu(uid=0)
2026-12-23T10:50:53.895053+00:00 ip-172-31-41-237 systemd-logind[679]: New session '2' of user 'ubuntu' with class 'manager' and type 'unspecified'.
```
**What I noticed:**
- `auth.log` records authentication events: user setup at boot, sshd starting, and my login.
- The first lines show the `ubuntu` user being set up when the instance first booted.
- The same SSH login appears here and in `journalctl -u ssh`, so I can cross-check two log sources.

## 4. Mini troubleshooting flow

Scenario: the `ssh` service is not working.

1. Is it running? `systemctl status ssh`
2. Does the process exist? `pgrep -a sshd`
3. What do the logs say? `journalctl -u ssh -n 50 --no-pager`
4. Is it listening on its port? `ss -tulpn | grep 22`
5. Try restarting: `sudo systemctl restart ssh`, then check the status again

## What I learned
- Plain `ps` only shows processes from my current terminal (bash and ps itself). I need `ps aux` to see everything on the system, including systemd as PID 1.
- `systemctl status <service>` is the fastest health check. It shows whether the service is running, its Main PID, and how it is started.
- `journalctl -u <service>` shows logs for one service only, so I can start debugging there instead of searching through every log on the system.
