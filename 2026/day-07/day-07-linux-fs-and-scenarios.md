# Linux File System Hierarchy & Scenario Practice

## Part 1: File System Hierarchy

### Core directories

**`/` (root)**: the top of the whole directory tree. Everything on the system lives under it.
```
$ ls -l /
lrwxrwxrwx   1 root root     7 Apr 22  2024 bin -> usr/bin
drwxr-xr-x   5 root root  4096 Mar 13 22:12 boot
drwxr-xr-x  16 root root  3300 Mar 31 18:58 dev
drwxr-xr-x 108 root root  4096 Mar 31 18:58 etc
drwxr-xr-x   3 root root  4096 Mar 31 18:58 home
lrwxrwxrwx   1 root root     7 Apr 22  2024 lib -> usr/lib
drwxr-xr-x   2 root root  4096 Mar 13 22:05 opt
dr-xr-xr-x 172 root root     0 Mar 31 18:58 proc
drwx------   4 root root  4096 Mar 31 18:58 root
drwxrwxrwt  13 root root  4096 Mar 31 19:20 tmp
drwxr-xr-x  12 root root  4096 Mar 13 22:05 usr
drwxr-xr-x  13 root root  4096 Mar 31 18:58 var
(trimmed)
```
- `bin`, `lib` and `sbin` are symlinks (`->`) into `/usr`, so they are shortcuts, not real folders.
- `proc` and `sys` show size 0 because they are virtual and exist only in memory.
- **I would use this when** I need to see the overall layout or work out where to look next.

**`/home`**: personal folders for normal users.
```
$ ls -l /home
drwxr-x--- 4 ubuntu ubuntu 4096 Mar 31 19:17 ubuntu
```
- Only one user, `ubuntu`. The `drwxr-x---` means other users cannot enter it.
- **I would use this when** I look for a user's files, scripts or SSH keys.

**`/root`**: the home directory of the root (admin) user.
```
$ sudo ls -l /root
drwx------ 3 root root 4096 Mar 31 18:58 snap
```
- It needs `sudo` because `drwx------` allows only root.
- **I would use this when** I am doing admin work as root. It is rarely needed.

**`/etc`**: system-wide configuration files, mostly plain text.
```
$ cat /etc/hostname
<hostname>
```
- `ls -l /etc` shows 108 entries, such as `ssh/`, `hosts` and `hostname`.
- **I would use this when** I need to change or check how a service is configured (for example `/etc/ssh/sshd_config`).

**`/var/log`**: log files that grow over time.
```
$ du -sh /var/log/* 2>/dev/null | sort -h | tail -5
48K     /var/log/dmesg
60K     /var/log/kern.log
132K    /var/log/cloud-init.log
140K    /var/log/syslog
17M     /var/log/journal
```
- The biggest item is `journal` (17M), the systemd journal that `journalctl` reads. `syslog` and `kern.log` are plain text.
- **I would use this when** something breaks and I need to find out why. It is my first stop in an incident.

**`/tmp`**: temporary files that any user can write, usually cleared on reboot.
- In `ls -l /` it shows `drwxrwxrwt`. The final `t` (sticky bit) means users can only delete their own files there.
- **I would use this when** I need a scratch place for a throwaway file, like `/tmp/runbook-demo`.

### Additional directories

**`/bin`**: essential command binaries.
```
$ ls -l /bin
lrwxrwxrwx 1 root root 7 Apr 22  2024 /bin -> usr/bin
```
- On modern Ubuntu, `/bin` is only a symlink to `/usr/bin`.
- **I would use this when** I need to know where a basic command like `ls` or `cat` lives.

**`/usr/bin`**: the actual location of most user commands.
- **I would use this when** I want to check that a command exists, with `which <command>`.

**`/opt`**: optional or third-party software that does not come from the package manager.
- Empty on my system for now.
- **I would use this when** I install a vendor tool that ships as its own folder.

### Hands-on: home directory
```
$ ls -la ~
drwxr-x--- 4 ubuntu ubuntu 4096 Mar 31 19:35 .
-rw-r--r-- 1 ubuntu ubuntu  220 Mar 31  2024 .bash_logout
-rw-r--r-- 1 ubuntu ubuntu 3771 Mar 31  2024 .bashrc
drwx------ 2 ubuntu ubuntu 4096 Mar 31 18:58 .cache
drwx------ 2 ubuntu ubuntu 4096 Mar 31 18:58 .ssh
-rw-rw-r-- 1 ubuntu ubuntu   21 Mar 31 19:15 notes.txt
(trimmed)
```
- Names starting with `.` are hidden, and they hold settings (`.bashrc`) and keys (`.ssh`).
- `.ssh` is `drwx------`, so only I can read my SSH keys.
- `notes.txt` is the file I created in the file I/O practice.

## Part 2: Scenario Practice

### Solved example: is nginx running?
Install: `sudo apt update` refreshes the package list, then `sudo apt install nginx` installs it.

**Step 1:** `systemctl status nginx`
Why: shows whether the service is active, failed or stopped.
```
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-03-31 20:05:10 UTC; 2min 17s ago
   Main PID: 2405 (nginx)
      Tasks: 3 (limit: 1004)
     Memory: 2.4M (peak: 5.3M)
     CGroup: /system.slice/nginx.service
             ├─2405 "nginx: master process ..."
             ├─2407 "nginx: worker process"
             └─2408 "nginx: worker process"
```
`active (running)` means healthy. `enabled` means it starts at boot. One master process runs two workers.

**Step 2:** `systemctl list-units --type=service`
Why: if the service isn't found, list what exists.

**Step 3:** `systemctl is-enabled nginx`
Why: tells me whether it will start after a reboot.

### Scenario 1: Service not starting after reboot (`myapp`)
1. `systemctl status myapp`: is it running, failed or not found?
2. `journalctl -u myapp -n 50 --no-pager`: why did it fail? Read the last error lines.
3. `systemctl is-enabled myapp`: if it says `disabled`, it did not start at boot.
4. `sudo systemctl enable --now myapp`: enable it for boot and start it now, then re-check with step 1.

Practiced the same flow on nginx. The journal showed the stop and start events:
```
Mar 31 20:15:45 <host> systemd[1]: Stopping nginx.service - A high performance web server and a reverse proxy server...
Mar 31 20:15:45 <host> systemd[1]: nginx.service: Deactivated successfully.
Mar 31 20:15:45 <host> systemd[1]: Stopped nginx.service - A high performance web server and a reverse proxy server.
```

### Scenario 2: High CPU usage
1. `top`: live view, sorted by CPU by default (press `q` to quit).
2. `ps aux --sort=-%cpu | head -10`: a snapshot of the top 10 CPU users.
3. Note the PID of the top process, then `ps -o pid,pcpu,pmem,comm -p <PID>` to check that one process.
4. Decide next: check its logs (`journalctl -u <service>`) before killing anything.

### Scenario 3: Where are the docker logs?
Systemd services log to the journal.
1. `systemctl status docker`: confirm the service state first.
2. `journalctl -u docker -n 50`: the last 50 lines.
3. `journalctl -u docker -f`: follow live, like `tail -f`.

### Scenario 4: "Permission denied" on `backup.sh`
1. `ls -l /home/user/backup.sh`: no `x` in `-rw-r--r--` means it is not executable.
2. `chmod +x /home/user/backup.sh`: add execute permission.
3. `ls -l /home/user/backup.sh`: should now show `-rwxr-xr-x`.
4. `./backup.sh`: run it again.

## What I learned
- `/etc` is where I configure things, `/var/log` is where I investigate, and `/tmp` is where I experiment.
- `/bin` is a symlink to `/usr/bin` on modern Ubuntu, so one command can live under two paths.
- The troubleshooting order stays the same: status, logs, enabled, then act.
