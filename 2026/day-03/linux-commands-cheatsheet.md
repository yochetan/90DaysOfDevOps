# Linux Commands Cheat Sheet

Quick reference for real troubleshooting. Grouped by what I'm trying to find out.

## 1. Process management
| Command | What it does |
|---------|--------------|
| `ps aux` | List all running processes with their state (STAT) |
| `top` | Live view of CPU and memory usage per process |
| `pgrep nginx` | Find the PID of a process by name |
| `kill <PID>` | Ask a process to stop gracefully (SIGTERM) |
| `kill -9 <PID>` | Force kill a process that won't stop (SIGKILL) |
| `systemctl status <service>` | Check if a service is running and why it failed |
| `systemctl restart <service>` | Restart a service |
| `journalctl -u <service>` | Read the logs of one service |

## 2. File system
| Command | What it does |
|---------|--------------|
| `ls -lah` | List files with permissions, sizes and hidden files |
| `df -h` | Show free and used disk space per mount |
| `du -sh *` | Show the size of each item in the current folder |
| `find / -name "app.log"` | Locate a file by name |
| `tail -f /var/log/syslog` | Follow a log file live as it grows |
| `grep -r "error" /var/log` | Search for text inside files |
| `cat file` / `less file` | Read a file / scroll through a long file |
| `chmod 644 file` | Change file permissions |
| `chown user:group file` | Change file owner and group |

## 3. Networking troubleshooting
| Command | What it does |
|---------|--------------|
| `ping <host>` | Check if a host is reachable |
| `ip addr` | Show this machine's IP addresses and interfaces |
| `ss -tulpn` | List open ports and which process owns them |
| `dig <domain>` | Look up DNS records for a domain |
| `curl -I <url>` | Fetch only HTTP headers (status code, server) |
| `traceroute <host>` | Show the network path to a host |

## 4. System info
| Command | What it does |
|---------|--------------|
| `free -h` | Show memory usage |
| `uptime` | Show how long the system is up and the load average |
| `uname -a` | Show kernel version and system details |

## My troubleshooting flow
1. Is the service up? `systemctl status`
2. What do the logs say? `journalctl -u`
3. Is it using too much CPU/memory/disk? `top`, `free -h`, `df -h`
4. Is the port open and reachable? `ss -tulpn`, `curl -I`, `ping`
5. Is DNS the problem? `dig`
