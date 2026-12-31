# Breather & Revision (Days 01-11)

## 1. Mindset & plan check
- Plan: Linux fundamentals, then cloud, Docker, CI/CD, Terraform, Kubernetes and DevSecOps.
- Still right: yes. The first 10 days built the base I need for everything after (processes, services, logs, files, permissions, users).
- Tweaks:
  - Practice journalctl flags more (-b, -p, --since). Commenters showed me that -b limits logs to the current boot.
  - Add systemctl cat and sudo -l -U to my troubleshooting notes. Both came from comments on my posts.
  - Get chmod octal numbers (755, 644, 640, 600, 400) to the point where I don't need to look them up.
  - Write a short recap every week, like today's.
  - Test permissions as the real user (sudo -u), not as root.

## 2. Processes & services (re-run)
```
systemctl status ssh
journalctl -u ssh -n 20 --no-pager
```
```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; disabled; preset: enabled)
    Drop-In: /usr/lib/systemd/system/ssh.service.d
             └─ec2-instance-connect.conf
     Active: active (running) since Thu 2026-12-31 06:59:26 UTC; 2min 23s ago
 Invocation: fe75ffffe2214563a0a553de3135e750
TriggeredBy: ● ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 611 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 658 (sshd)
      Tasks: 1 (limit: 627)
     Memory: 9.1M (peak: 10.2M)
        CPU: 105ms
     CGroup: /system.slice/ssh.service
             └─658 "sshd: /usr/sbin/sshd -D -o AuthorizedKeysCommand /usr/share/ec2-instance-connect/eic_run_authorized_keys %u %f -o AuthorizedKeys>


Dec 29 09:44:42 ip-172-31-46-18 sshd-session[2442]: Connection closed by authenticating user root 195.178.110.228 port 36676 [preauth]
Dec 29 09:46:00 ip-172-31-46-18 sshd-session[2444]: Connection closed by authenticating user root 195.178.110.228 port 39986 [preauth]
Dec 29 09:47:23 ip-172-31-46-18 sshd-session[2446]: Connection closed by authenticating user root 195.178.110.228 port 43298 [preauth]
Dec 29 09:48:46 ip-172-31-46-18 sshd-session[2449]: Connection closed by authenticating user root 195.178.110.228 port 46552 [preauth]
Dec 29 09:50:12 ip-172-31-46-18 sshd-session[2454]: Connection closed by authenticating user root 195.178.110.228 port 49794 [preauth]
Dec 29 09:51:37 ip-172-31-46-18 sshd-session[2462]: Connection closed by authenticating user root 195.178.110.228 port 53052 [preauth]
Dec 29 09:53:08 ip-172-31-46-18 sshd-session[2464]: Connection closed by 195.178.110.228 port 57534
Dec 29 09:53:08 ip-172-31-46-18 sshd-session[2465]: Connection closed by authenticating user root 195.178.110.228 port 57544 [preauth]
Dec 29 10:07:54 ip-172-31-46-18 sshd[659]: Received signal 15; terminating.
Dec 29 10:07:54 ip-172-31-46-18 systemd[1]: Stopping ssh.service - OpenBSD Secure Shell server...
Dec 29 10:07:54 ip-172-31-46-18 systemd[1]: ssh.service: Deactivated successfully.
Dec 29 10:07:54 ip-172-31-46-18 systemd[1]: Stopped ssh.service - OpenBSD Secure Shell server.
-- Boot 1d4ca789840d436885206be574a1426e --
Dec 31 06:59:26 ip-172-31-46-18 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Dec 31 06:59:26 ip-172-31-46-18 sshd[658]: Server listening on 0.0.0.0 port 22.
Dec 31 06:59:26 ip-172-31-46-18 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
Dec 31 06:59:26 ip-172-31-46-18 sshd[658]: Server listening on :: port 22.
Dec 31 07:00:40 ip-172-31-46-18 sshd-session[984]: Accepted publickey for ubuntu from 49.43.26.173 port 55110 ssh2: RSA SHA256:Zmb/X4ivAGKmS0hlRP0jY3ZSXTAWJz7mR+v2cdAol/Q
Dec 31 07:00:40 ip-172-31-46-18 sshd-session[984]: pam_unix(sshd:session): session opened for user ubuntu(uid=1000) by ubuntu(uid=0)
Dec 31 07:00:42 ip-172-31-46-18 sshd-session[1026]: Accepted publickey for ubuntu from 49.43.26.173 port 18748 ssh2: RSA SHA256:Zmb/X4ivAGKmS0hlRP0jY3ZSXTAWJz7mR+v2cdAol/Q
Dec 31 07:00:42 ip-172-31-46-18 sshd-session[1026]: pam_unix(sshd:session): session opened for user ubuntu(uid=1000) by ubuntu(uid=0)

```
**Observed today:** <!-- e.g. active (running), listening on port 22, no errors in the last 20 lines -->

## 3. File skills (re-run)
```
echo "revision" >> notes.txt
chmod 640 notes.txt
ls -l notes.txt
```
```
-rw-r----- 1 ubuntu ubuntu 9 Dec 31 07:03 notes.txt
```
**Observed today:** `>>` appended without overwriting, and `640` gives owner `rw-`, group `r--`, others nothing.

## 4. User/group sanity (re-run)
```
id berlin
```

```
uid=1002(berlin) gid=1002(berlin) groups=1002(berlin),1004(developers),1005(admins)
```
**Observed today:** berlin has its own primary group (gid=1002) plus developers and admins, exactly as I set it up on Day 8

Small ownership re-run:
```
mkdir -p ~/revision-demo && touch ~/revision-demo/test.txt
sudo chown tokyo:vault-team ~/revision-demo/test.txt
ls -l ~/revision-demo/
```
```
-rw-rw-r-- 1 tokyo vault-team 0 Dec 31 07:09 test.txt
```

## 5. Five commands I'd reach for first in an incident
| Command | Why |
|---------|-----|
| `systemctl status <service>` | state, main PID and the latest log lines in one view |
| `journalctl -u <service> -n 50` | the reason it failed |
| `ss -tulpn` | is it actually listening on the port? |
| `df -h` and `free -h` | is the disk or memory the problem? |
| `ls -l <path>` | owner and permissions behind most "Permission denied" errors |

## Mini self-check

**1. Which 3 commands save me the most time right now, and why?**
- `systemctl status <service>`: one command shows whether it's running and why it isn't.
- `journalctl -u <service> -n 50`: goes straight to that service's logs.
- `ls -l`: shows owner, group and permissions, which explains most access errors.

**2. How do I check if a service is healthy?**
```
systemctl status <service>
journalctl -u <service> -n 50 --no-pager
ss -tulpn | grep <port>
```
Running, no errors in the logs, and listening on its port.

**3. How do I safely change ownership and permissions without breaking access?**
Check first, change a specific path, then verify:
```
ls -ld /opt/dev-project
sudo chgrp developers /opt/dev-project
sudo chmod 775 /opt/dev-project
ls -ld /opt/dev-project
sudo -u tokyo touch /opt/dev-project/test.txt
```
- Avoid `-R` on a broad path, keep a second SSH session open, and test as the real user with `sudo -u`.

**4. What will I focus on in the next 3 days?**
- Journalctl flags: practice -b (this boot), -p err (errors only) and
  --since, so I can narrow logs fast instead of scrolling.
- Chmod octal numbers (755, 644, 640, 600, 400): get to the point
  where I don't need to look them up, and re-check with ls -l after
  every change.
- Checking before I change things: confirm that a user or group exists
  (id, getent group) before chown, because I hit "invalid group" when
  a group I expected wasn't on the server.

## Things I picked up from comments
- `sudo -l -U <user>` shows what a user can actually do with sudo. On Ubuntu, a group named `admin` or `sudo` can mean root access.
- `systemctl cat <service>` shows the unit file plus any override in effect.
- `journalctl -b -u <service>` limits logs to this boot, and `systemctl show <service> -p Result -p ExecMainStatus` shows how it exited.

## Mistakes I caught this week
- `du -sh /var/log` without `sudo` said 152K. With `sudo` it was 17M, because `du` skips folders it can't read.
- `sudo touch` doesn't test permissions, because root ignores them. `sudo -u <user>` does.
- `chown <user> file` changes only the owner, and the group stays the same.

## Key takeaways
- Troubleshooting order: status, logs, enabled, then act.
- Everything in Linux is a file with an owner, a group and permission bits.
- Security groups, sudo and file permissions are all about least privilege.
