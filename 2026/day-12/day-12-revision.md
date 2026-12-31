# Breather & Revision (Days 01-11)

## 1. Mindset & plan check
- Plan: Linux fundamentals, then cloud, Docker, CI/CD, Terraform, Kubernetes and DevSecOps.
- Still right: yes. The first 10 days built the base I need for everything after (processes, services, logs, files, permissions, users).
- Tweaks: <!-- e.g. practice journalctl flags and chmod octal numbers more; write a short recap every week -->

## 2. Processes & services (re-run)
```
systemctl status ssh
journalctl -u ssh -n 20 --no-pager
```
```
<paste output>
```
**Observed today:** <!-- e.g. active (running), listening on port 22, no errors in the last 20 lines -->

## 3. File skills (re-run)
```
echo "revision" >> notes.txt
chmod 640 notes.txt
ls -l notes.txt
```
```
<paste ls -l output, expect -rw-r----->
```
**Observed today:** `>>` appended without overwriting, and `640` gives owner `rw-`, group `r--`, others nothing.

## 4. User/group sanity (re-run)
```
id berlin
ls -l bank-heist/
```
```
<paste output>
```
**Observed today:** <!-- groups listed by id, owner and group columns in ls -l -->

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
- <!-- pick your own, e.g. journalctl flags (-b, -p, --since), chmod octal numbers without looking, writing runbooks faster -->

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
