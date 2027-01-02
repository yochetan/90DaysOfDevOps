# Networking Fundamentals & Hands-on Checks

Environment: Ubuntu 24.04 on AWS EC2
Target host for checks: `google.com` (plus the local Nginx on this server)

## Quick Concepts

**OSI vs TCP/IP**
- OSI is a 7-layer theoretical model used to explain networking. TCP/IP is the 4-layer practical model the internet actually runs on.

| OSI layer | TCP/IP layer |
|-----------|--------------|
| L7 Application | Application |
| L6 Presentation | Application |
| L5 Session | Application |
| L4 Transport | Transport |
| L3 Network | Internet |
| L2 Data Link | Link |
| L1 Physical | Link |

**Where things sit**
- **IP:** Network layer (OSI L3) / Internet layer (TCP/IP).
- **TCP / UDP:** Transport layer.
- **HTTP / HTTPS:** Application layer.
- **DNS:** Application layer (it usually runs over UDP port 53).

**Real example:** `curl https://in.pinterest.com/` is an HTTPS request (application) carried over a TCP connection to port 443 (transport), which travels in IP packets (internet).

## Hands-on Checklist

### Identity: `hostname -I` and `ip addr show`
```
$ hostname -I
172.31.29.59

$ ip addr show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 ...
    inet 127.0.0.1/8 scope host lo
2: ens5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc mq state UP ...
    link/ether <mac-address> brd ff:ff:ff:ff:ff:ff
    inet 172.31.29.59/20 metric 100 brd 172.31.31.255 scope global dynamic ens5
       valid_lft 3138sec preferred_lft 3138sec
```
**Observed:** my private IP is `172.31.29.59` on interface `ens5`, in a `/20` subnet. The address is `dynamic` (a DHCP lease, about 52 minutes left), and the MTU is 9001 (AWS uses jumbo frames). `lo` is the loopback interface.

### Reachability: `ping`
```
$ ping -c 4 google.com
<paste output>
```
**Observed:** <!-- latency in ms and packet loss % -->

### Path: `traceroute google.com`
```
traceroute to google.com (142.251.46.78), 30 hops max, 60 byte packets
 1  242.16.82.107 (242.16.82.107)  5.809 ms 242.16.83.107 (242.16.83.107)  5.787 ms 242.16.82.109 (242.16.82.109)  5.942 ms
 2  * * *
 3  99.83.117.221 (99.83.117.221)  5.471 ms *  5.372 ms
 4  * * *
 5  216.239.56.222 (216.239.56.222)  6.555 ms 142.251.229.76 (142.251.229.76)  5.419 ms 142.251.55.202 (142.251.55.202)  5.465 ms
 6  142.251.55.197 (142.251.55.197)  5.587 ms 192.178.240.174 (192.178.240.174)  7.934 ms  7.904 ms
 7  pnseab-ad-in-f14.1e100.net (142.251.46.78)  5.574 ms  5.345 ms 108.170.255.135 (108.170.255.135)  6.534 ms
```
**Observed:** 7 hops and every reply took about 5-8 ms, so the path is short and fast. Hops 2 and 4 show `* * *`. Those routers simply don't answer the probes, and it isn't a problem, because the later hops replied and the destination was reached.

### Ports: `ss -tulpn` and `sudo netstat -tulpn`
```
$ ss -tulpn
Netid State  Recv-Q Send-Q  Local Address:Port
udp   UNCONN 0      0          127.0.0.54:53
udp   UNCONN 0      0       127.0.0.53%lo:53
udp   UNCONN 0      0   172.31.29.59%ens5:68
udp   UNCONN 0      0           127.0.0.1:323
tcp   LISTEN 0      4096       127.0.0.54:53
tcp   LISTEN 0      511           0.0.0.0:80
tcp   LISTEN 0      4096          0.0.0.0:22
tcp   LISTEN 0      4096    127.0.0.53%lo:53
tcp   LISTEN 0      511              [::]:80
tcp   LISTEN 0      4096             [::]:22

$ sudo netstat -tulpn
tcp   0.0.0.0:80      LISTEN   606/nginx: master p
tcp   0.0.0.0:22      LISTEN   1/init
tcp   127.0.0.53:53   LISTEN   328/systemd-resolve
udp   172.31.29.59:68          489/systemd-network
udp   127.0.0.1:323            587/chronyd
```
**Observed:**
- Nginx listens on port 80 (PID 606) and SSH on port 22, both on IPv4 (`0.0.0.0`) and IPv6 (`[::]`).
- `ss` without `sudo` leaves the Process column empty, and `sudo netstat` shows the owner.
- Port 22 belongs to PID 1 (`init`, which is systemd), not to sshd. That is socket activation again (`ssh.socket` from Day 3): systemd holds the port and starts sshd on demand.
- The other ports are local services: DNS resolver (53), DHCP client (68) and time sync (`chronyd`, 323).

### Name resolution: `dig` and `nslookup`
```
$ dig google.com
;; ANSWER SECTION:
google.com.             56      IN      A       142.251.46.78
;; Query time: 0 msec
;; SERVER: 127.0.0.53#53(127.0.0.53) (UDP)

$ nslookup google.com
Server:         127.0.0.53
Non-authoritative answer:
Name:   google.com
Address: 142.251.46.78
Name:   google.com
Address: 2607:f8b0:400a:809::200e
```
**Observed:** `google.com` resolves to `142.251.46.78` (IPv4). `nslookup` also shows an IPv6 address. The query went to `127.0.0.53`, the local resolver that `netstat` showed on port 53 (`systemd-resolve`). It answered in 0 ms from cache, and the TTL (56 s) is how long the answer may be cached.

### HTTP check: `curl -I https://in.pinterest.com/`
```
HTTP/2 200
```
**Observed:** status `200` means the request succeeded end to end: DNS, TCP, TLS and HTTP all worked.

### Connections snapshot: `netstat -an | head`
```
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 127.0.0.54:53           0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:22              0.0.0.0:*               LISTEN
tcp        0      0 127.0.0.53:53           0.0.0.0:*               LISTEN
tcp        0      0 172.31.29.59:22         <remote-ip>:37633       ESTABLISHED
tcp6       0      0 :::80                   :::*                    LISTEN
tcp6       0      0 :::22                   :::*                    LISTEN
```
**Observed:** about 6 `LISTEN` and 1 `ESTABLISHED`. The established connection is my own SSH session into port 22.

## Mini Task: Port Probe & Interpret

Chosen port: **80 (Nginx)**, from `ss -tulpn`.
```
nc -zv localhost 80
curl -I http://localhost
```
```
<paste output>
```
**Result:** <!-- e.g. "Reachable: connection succeeded and Nginx answered HTTP 200." If not reachable: check systemctl status nginx, then the firewall / security group. -->

## Reflection

**Which command gives the fastest signal when something is broken?**
`curl -I <url>`. One command tests DNS, TCP, TLS and HTTP, and the error or status code shows where it failed: "could not resolve host" means DNS, "connection refused" or a timeout means network or port, and a 5xx means the application.

**Which layer next if DNS fails? If HTTP 500 shows up?**
- DNS fails: DNS is an application-layer service, but I'd also check whether the resolver is reachable (network and transport). Run `dig google.com` against the default resolver and then `dig @8.8.8.8 google.com` to compare.
- HTTP 500: the request reached the server and the app answered, so the network is fine. I'd go to the application layer: service status and logs.

**Two follow-up checks in a real incident:**
- `journalctl -u <service> -n 50` (or `/var/log/nginx/error.log`) for what the app says.
- `ss -tulpn | grep <port>` to confirm the service is actually listening.

## What I Learned
- The TCP/IP model groups OSI layers 5-7 into Application and layers 1-2 into Link.
- HTTP and DNS are application-layer protocols, TCP and UDP are transport, and IP is the internet layer.
- `* * *` in traceroute doesn't always mean a failure. What matters is whether later hops and the destination answer.
- Port 22 can be owned by systemd (PID 1) because of socket activation.
- `curl -I` is the fastest end-to-end check.

## Why This Matters for DevOps
- Most incidents come down to "is it the network, DNS, the port or the app?", and these commands separate those layers quickly.
