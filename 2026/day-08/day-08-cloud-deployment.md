# Cloud Server Setup: Docker, Nginx & Web Deployment

Environment: AWS EC2 (us-west-2), Ubuntu 24.04.4 LTS, kernel 6.17.0-1007-aws
Goal: launch a server, connect over SSH, install Nginx, open port 80, verify the page from the internet, and save the logs.

## Commands Used

### 1. Launch the instance and connect via SSH
EC2 settings: Ubuntu 24.04, Free Tier instance, key pair `practiceserver.pem`, security group with SSH (22) and HTTP (80).

```
chmod 400 practiceserver.pem
ssh -i "practiceserver.pem" ubuntu@<public-dns>
```
- `chmod 400` is required, because SSH refuses a key file that other users can read.
- On the first connection SSH warned that it "permanently added" the host to `known_hosts`. This is normal and happens once per server.

**What the login banner showed:** system load 0.0, disk 33.8% of 6.71GB used, memory 28%, swap 0%, 117 processes. It also reported `*** System restart required ***` and `1 update can be applied immediately`.

📸 `<img width="1286" height="518" alt="SSH connection to your server" src="https://github.com/user-attachments/assets/95888681-f219-45f5-aca6-0e7bc0828497" />
`

### 2. Update the system and install Nginx
```
sudo apt update
sudo apt install -y nginx
systemctl status nginx
```
```
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: enabled)
     Active: active (running) since Tue 2026-03-31 20:05:10 UTC; 2min 17s ago
       Docs: man:nginx(8)
   Main PID: 2405 (nginx)
      Tasks: 3 (limit: 1004)
     Memory: 2.4M (peak: 5.3M)
        CPU: 25ms
     CGroup: /system.slice/nginx.service
             ├─2405 "nginx: master process /usr/sbin/nginx -g daemon on; master_process on;"
             ├─2407 "nginx: worker process"
             └─2408 "nginx: worker process"

Mar 31 20:05:10 <host> systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server...
Mar 31 20:05:10 <host> systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
```
- `apt update` refreshes the package list, and `apt install` installs Nginx.
- `active (running)` means Nginx started successfully.

Local check from inside the server:
```
curl -I http://localhost
```
```
HTTP/1.1 200 
```

### 2b. Docker (the task title includes it)
```
sudo apt install -y docker.io
sudo systemctl enable --now docker
docker --version
```
```
<paste docker --version output>
```

### 3. Security group (firewall)
Inbound rules:

| Type | Port | Source | Why |
|------|------|--------|-----|
| SSH | 22 | My IP only | only I can log in |
| HTTP | 80 | 0.0.0.0/0 | anyone can load the website |

Tested in the browser at `http://<instance-ip>`. The "Welcome to nginx!" page loaded.

📸 `<img width="973" height="467" alt="Nginx welcome page accessible from browser" src="https://github.com/user-attachments/assets/30957a4d-ca5d-4e22-a25f-ebd7237abacd" />
`

### 4. Extract and save the logs
```
sudo tail -n 50 /var/log/nginx/access.log
sudo tail -n 50 /var/log/nginx/error.log
journalctl -u nginx -n 50 --no-pager
```
```
$ journalctl -u nginx -n 50 --no-pager
Mar 31 20:05:10 <host> systemd[1]: Starting nginx.service - A high performance web server and a reverse proxy server...
Mar 31 20:05:10 <host> systemd[1]: Started nginx.service - A high performance web server and a reverse proxy server.
Mar 31 20:15:45 <host> systemd[1]: Stopping nginx.service - A high performance web server and a reverse proxy server...
Mar 31 20:15:45 <host> systemd[1]: nginx.service: Deactivated successfully.
Mar 31 20:15:45 <host> systemd[1]: Stopped nginx.service - A high performance web server and a reverse proxy server.

$ sudo tail -n 20 /var/log/nginx/access.log
<paste access.log lines, with visitor IPs redacted>

$ sudo tail -n 20 /var/log/nginx/error.log
<paste error.log lines, or write "empty" if there are none>
```
Save everything into one file:
```
{
echo "=== access.log"; sudo tail -n 100 /var/log/nginx/access.log
echo "=== error.log";  sudo tail -n 50  /var/log/nginx/error.log
echo "=== journalctl";  journalctl -u nginx -n 50 --no-pager
} > ~/nginx-logs.txt
```
Download it to my local machine (run on my laptop):
```
scp -i practiceserver.pem ubuntu@<instance-ip>:~/nginx-logs.txt .
```
The transfer finished at 100% (1490 bytes), so `nginx-logs.txt` is 1.5 KB.

📸 `screenshots/03-scp-download-logs.png`
📸 `screenshots/04-log-file-contents.png` <!-- run `cat nginx-logs.txt` on your laptop and screenshot it -->

Log file: `nginx-logs.txt`

## Challenges Faced
<!-- Write what actually happened, in your own words. Ideas from your screenshots: the public IP in the scp command differs from the DNS name in the SSH login. If you stopped and started the instance, its public IP changed. -->
- 

## What I Learned
- A security group is the cloud firewall: Nginx can be running perfectly and still be unreachable until port 80 is allowed.
- SSH should be limited to my own IP, while HTTP is open to everyone. Different ports need different access rules.
- `access.log` shows who requested what and the status code, and `error.log` shows what went wrong on the server side.
- `systemctl status nginx` and `curl -I localhost` check the server from the inside, and the browser checks it from the outside.
- <!-- add one learning in your own words -->

## Why This Matters for DevOps
- **Cloud provisioning:** launching and configuring a server.
- **Remote management:** SSH, key permissions and access control.
- **Service deployment:** installing and running an application.
- **Log management:** finding and saving logs for analysis.
- **Security:** firewalls and security groups.
