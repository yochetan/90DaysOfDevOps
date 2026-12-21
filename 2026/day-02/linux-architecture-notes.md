# Linux Architecture, Processes and systemd

## 1. Core components of Linux
- **Kernel:** the core of the OS. Manages CPU, memory, devices and processes, and talks to the hardware.
- **User space:** everything outside the kernel: shell, commands, services and apps. It asks the kernel for resources through system calls.
- **Init system (systemd):** the first process started by the kernel (PID 1). It starts and manages all other services.

## 2. Boot flow (what happens when the PC starts)
1. **BIOS/UEFI:** powers on and checks the hardware
2. **GRUB:** the bootloader, which loads the kernel
3. **Kernel:** loads and sets up CPU, memory and devices
4. **systemd (PID 1):** starts the services (ssh, network, etc.) and brings up the login screen

## 3. How processes are created and managed
- A process is a running program, and each one has a PID.
- A parent process calls `fork()` to make a copy of itself. The child then often calls `exec()` to run a new program.
- Every process traces back to PID 1 (systemd).
- Manage processes with `ps`, `top` and `kill`.

## 4. Process states
| State | Name | Meaning |
|-------|------|---------|
| R | Running | Using the CPU, or ready and waiting for its turn |
| S | Sleeping | Waiting for an event (input, network). Most processes are here |
| D | Uninterruptible sleep | Waiting on disk/network I/O. Cannot be killed until it finishes |
| T | Stopped | Paused (for example Ctrl+Z or SIGSTOP) |
| Z | Zombie | Finished, but the parent has not collected its exit status. Uses no CPU or memory |

- Check the state in the `STAT` column of `ps aux`, or in `top`.
- To clear a zombie, fix or restart its parent process.

## 5. What systemd does and why it matters
- Starts services at boot and in the right order
- Restarts services that crash
- Handles logs (journald) and service dependencies
- Without understanding it, you can't debug "why didn't my service start or restart?"

## 6. Five commands I'd use daily
- `man <command>`: read the manual for any command
- `ps aux`: list running processes and their states
- `top`: live view of CPU and memory usage
- `systemctl status <service>`: check if a service is running and why it failed
- `journalctl -u <service>`: read the logs of a service

## 7. Useful systemd commands
- `systemctl start|stop|restart <service>`
- `systemctl enable <service>`: start at boot
- `systemctl status <service>`

## 8. Command output

<!-- Replace these blocks with the real output from your machine -->

### `ps aux | head -5`
```
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  1.6  25036 15656 ?        Ss   07:34   0:01 /sbin/init
root           2  0.0  0.0      0     0 ?        S    07:34   0:00 [kthreadd]
root           3  0.0  0.0      0     0 ?        S    07:34   0:00 [pool_workqueue_release]
root           4  0.0  0.0      0     0 ?        I<   07:34   0:00 [kworker/R-rcu_gp]
```
- PID 1 is systemd, the parent of all other processes.
- `STAT` shows the state: `S` = sleeping, `s` = session leader.

### `systemctl status ssh`
```
● ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/usr/lib/systemd/system/ssh.service; disabled; preset: enabled)
    Drop-In: /usr/lib/systemd/system/ssh.service.d
             └─ec2-instance-connect.conf
     Active: active (running) since Mon 2026-12-21 07:35:04 UTC; 2h 32min ago
 Invocation: 3836d1dbd9bd4b2ebef2dd9e079936f4
TriggeredBy: ● ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
    Process: 624 ExecStartPre=/usr/sbin/sshd -t (code=exited, status=0/SUCCESS)
   Main PID: 662 (sshd)
      Tasks: 1 (limit: 627)
     Memory: 8.7M (peak: 12.4M)
        CPU: 278ms
     CGroup: /system.slice/ssh.service
             └─662 "sshd: /usr/sbin/sshd -D -o AuthorizedKeysCommand /usr/share/ec2-instance-connect/eic_run_authorized_keys %u %f -o >
```
- `active (running)` means the service is healthy.
- `enabled` means it starts at boot.

### `journalctl -u ssh -n 5`
```
Dec 21 08:45:36 ip-172-31-43-106 sshd-session[2352]: Connection closed by 178.126.26.0 port 60062
Dec 21 08:46:41 ip-172-31-43-106 sshd-session[2369]: Connection closed by 178.126.26.0 port 58056
Dec 21 09:24:13 ip-172-31-43-106 sshd-session[2819]: Connection closed by 160.155.154.43 port 46862
Dec 21 09:24:16 ip-172-31-43-106 sshd-session[2820]: Connection closed by 160.155.154.43 port 52324
Dec 21 10:06:58 ip-172-31-43-106 sshd-session[3535]: Unable to negotiate with 216.25.90.0 port 58442: no matching key exchange method >
lines 1-5/5 (END)
```
- Logs for one service only. This is the first place to look when it fails.
