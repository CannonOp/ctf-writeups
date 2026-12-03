# Day 2: Nmap Basics

**Date:** 2026-12-03
**Platform:** TryHackMe
**Room:** Nmap
**Category:** Networking / Enumeration
**Difficulty:** Easy

---

## Goal

Understand how Nmap finds open ports and services, how the different scan types work under the hood, and how to use NSE scripts.

**Analogy:** scanning is like checking every door of a building. Ports are the doors, services are what's behind them, and each scan type is a different way of knocking.

---

## Ports in one minute

- Ports direct traffic to the right application on a server.
- There are 65,535 per machine, and the first 1,024 are the "well-known" ones (80 for HTTP, 22 for SSH, 21 for FTP).
- By default Nmap scans only the top 1,000 ports, so unusual services can be missed. `-p-` scans all of them.

---

## Switches I practised

| Switch | What it does |
|--------|--------------|
| `-sS` | SYN scan (default when run as root) |
| `-sT` | TCP connect scan |
| `-sU` | UDP scan |
| `-sV` | Detect service versions |
| `-O` | Detect the operating system |
| `-A` | Aggressive: versions, OS, scripts, traceroute |
| `-sC` / `--script` | Run default scripts / a chosen script |
| `-p 80`, `-p 1000-1500`, `-p-` | One port, a range, all ports |
| `-Pn` | Skip host discovery (treat host as up) |
| `-T0` to `-T5` | Timing: slow and quiet to fast and loud |
| `-v`, `-vv` | More verbose output |
| `-oN`, `-oG`, `-oA` | Save as normal, grepable, or all formats |

---

## How the scan types work

**TCP connect (`-sT`):** completes the full three-way handshake. It's reliable but noisy and easy to log. A closed port answers with RST.

**SYN scan (`-sS`):** sends SYN, and if the port is open the target replies SYN/ACK. Nmap then drops the connection without finishing the handshake, which is why it's called half-open or stealth. It needs root because it crafts raw packets.

**UDP scan (`-sU`):** UDP has no handshake, so silence is ambiguous. No reply gets marked `open|filtered`. A closed port should send back an ICMP "port unreachable". UDP scans are slow.

**NULL, FIN and Xmas scans:** these send unusual flag combinations (Xmas sets FIN, PSH and URG) to try to slip past basic firewalls. Per RFC 793, a closed port should reply RST and an open one stays silent. Windows doesn't follow this, so results there aren't reliable.

**Ping sweep:** `nmap -sn 172.16.0.0/16` checks which hosts are alive without scanning ports. The `/16` is CIDR notation for a 255.255.0.0 netmask.

**Firewall note:** many firewalls block ICMP, so Nmap may think a live host is down. `-Pn` fixes that. `--data-length` appends random data to packets to change their size.

---

## NSE scripts

- Written in Lua, stored in `/usr/share/nmap/scripts/`.
- Grouped into categories like `safe`, `default`, `vuln` and `intrusive`. Intrusive scripts can affect the target, so they don't belong on production systems.
- Find scripts with `ls /usr/share/nmap/scripts | grep smb`.

### Reading `smb-os-discovery.nse`

I opened the script source to see what it relies on:
- It starts an SMB session on port 445 or 139 and the server replies with OS, computer name, domain and system time.
- It's listed as `dependencies = {"smb-brute"}`, which only sets run order if both scripts are selected. It's not a hard requirement.
- Libraries: `smb` does the real work, plus `stdnse`, `nmap` and `datetime`.
- It's in `default`, `discovery` and `safe`, so `-sC` runs it automatically.

---

## Practical (my results)

Target: `10.48.149.137` (TryHackMe machine). Scanned from my Kali on 2026-12-03.

### 1. Does the target respond to ping?

```
(cannon㉿kali)-[~/Desktop/tryhackme]
└─$ sudo nmap -PE 10.48.149.137
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-03 18:39 +0530
Stats: 0:00:02 elapsed; 0 hosts completed (0 up), 1 undergoing Ping Scan
Ping Scan Timing: About 66.67% done; ETC: 18:39 (0:00:01 remaining)
Note: Host seems down. If it is really up, but blocking our ping probes, try -Pn
Nmap done: 1 IP address (0 hosts up) scanned in 2.08 seconds
```

**Answer: No.** The ICMP echo request got no reply, so Nmap reported the host as down even though it was running. ICMP is blocked, so I need `-Pn` to scan it.

### 2. Xmas scan on ports 1-999

```
sudo nmap -sX -p 1-999 10.48.149.137 -Pn -vv
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-03 18:39 +0530
Initiating Parallel DNS resolution of 1 host. at 18:39
Completed Parallel DNS resolution of 1 host. at 18:39, 0.50s elapsed
Initiating XMAS Scan at 18:39
Scanning 10.48.149.137 [999 ports]
Stats: 0:00:02 elapsed; 0 hosts completed (1 up), 1 undergoing XMAS Scan
XMAS Scan Timing: About 0.99% done
Stats: 0:00:25 elapsed; 0 hosts completed (1 up), 1 undergoing XMAS Scan
XMAS Scan Timing: About 19.37% done; ETC: 18:42 (0:01:44 remaining)
XMAS Scan Timing: About 56.55% done; ETC: 18:43 (0:01:36 remaining)
Completed XMAS Scan at 18:43, 201.26s elapsed (999 total ports)
Nmap scan report for 10.48.149.137
Host is up, received user-set.
Scanned at 2026-12-03 18:39:54 IST for 201s
All 999 scanned ports on 10.48.149.137 are in ignored states.
Not shown: 999 open|filtered tcp ports (no-response)

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 201.81 seconds
           Raw packets sent: 1998 (79.920KB) | Rcvd: 0 (0B)
```

**Result:** all 999 ports came back `open|filtered` with the reason **no-response**, and I received 0 packets.

**What it means:** a closed port should answer an Xmas packet with RST, and an open one stays silent. Because nothing replied at all, open ports and firewalled ports looked identical, so the scan told me nothing useful. Xmas scans are unreliable against hardened or Windows hosts.

### 3. SYN scan on ports 1-5000

```
(cannon㉿kali)-[~/Desktop/tryhackme]
└─$ sudo nmap -sS -p 1-5000 10.48.149.137 -Pn -vv
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-03 18:44 +0530
Initiating Parallel DNS resolution of 1 host. at 18:44
Completed Parallel DNS resolution of 1 host. at 18:44, 0.50s elapsed
Initiating SYN Stealth Scan at 18:44
Scanning 10.48.149.137 [5000 ports]
Discovered open port 3389/tcp on 10.48.149.137
Discovered open port 80/tcp on 10.48.149.137
Discovered open port 21/tcp on 10.48.149.137
Discovered open port 135/tcp on 10.48.149.137
Discovered open port 53/tcp on 10.48.149.137
Completed SYN Stealth Scan at 18:44, 14.32s elapsed (5000 total ports)
Nmap scan report for 10.48.149.137
Host is up, received user-set (0.021s latency).
Scanned at 2026-12-03 18:44:40 IST for 15s
Not shown: 4995 filtered tcp ports (no-response)
PORT     STATE SERVICE       REASON
21/tcp   open  ftp           syn-ack ttl 126
53/tcp   open  domain        syn-ack ttl 126
80/tcp   open  http          syn-ack ttl 126
135/tcp  open  msrpc         syn-ack ttl 126
3389/tcp open  ms-wbt-server syn-ack ttl 126

Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 14.89 seconds
           Raw packets sent: 10005 (440.220KB) | Rcvd: 15 (660B)
```

**Open ports: 5**

| Port | Service | Notes |
|------|---------|-------|
| 21 | ftp | File transfer, check for anonymous login |
| 53 | domain | DNS |
| 80 | http | Web server |
| 135 | msrpc | Windows RPC |
| 3389 | ms-wbt-server | Remote Desktop (RDP) |

**What it means:** MSRPC and RDP point to a Windows host, and the TTL of 126 fits (Windows defaults to 128, minus a couple of hops). That's a hint, not proof, so I'd confirm it with `-O` or `-sV`. Unlike the Xmas scan, the SYN scan got 15 replies, because SYN is ordinary traffic that open services answer.

### 4. FTP anonymous login (`ftp-anon`)

**First attempt: without `-Pn` (failed)**

```
nmap --script=ftp-anon -p 21 10.48.149.137 -vv
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-03 18:45 +0530
NSE: Loaded 1 scripts for scanning.
NSE: Script Pre-scanning.
NSE: Starting runlevel 1 (of 1) scan.
Initiating NSE at 18:45
Completed NSE at 18:45, 0.00s elapsed
Initiating Ping Scan at 18:45
Scanning 10.48.149.137 [4 ports]
Completed Ping Scan at 18:45, 3.03s elapsed (1 total hosts)
Initiating Parallel DNS resolution of 0 hosts. at 18:45
Completed Parallel DNS resolution of 0 hosts. at 18:45, 0.00s elapsed
Nmap scan report for 10.48.149.137 [host down, received no-response]
NSE: Script Post-scanning.
NSE: Starting runlevel 1 (of 1) scan.
Initiating NSE at 18:45
Completed NSE at 18:45, 0.00s elapsed
Read data files from: /usr/share/nmap
Note: Host seems down. If it is really up, but blocking our ping probes, try -Pn
Nmap done: 1 IP address (0 hosts up) scanned in 3.11 seconds
           Raw packets sent: 8 (304B) | Rcvd: 0 (0B)
```

Nmap pinged the host first, got no reply, and gave up before the script ran. Same lesson as scan 1: the host was up, ICMP was blocked.

**Second attempt: with `-Pn`**

```
(cannon㉿kali)-[~/Desktop/tryhackme]
└─$ nmap --script=ftp-anon -p 21 10.48.149.137 -Pn -vv
Starting Nmap 7.991 ( https://nmap.org ) at 2026-12-03 18:48 +0530
NSE: Loaded 1 scripts for scanning.
NSE: Script Pre-scanning.
NSE: Starting runlevel 1 (of 1) scan.
Initiating NSE at 18:48
Completed NSE at 18:48, 0.00s elapsed
Initiating Parallel DNS resolution of 1 host. at 18:48
Completed Parallel DNS resolution of 1 host. at 18:48, 0.50s elapsed
Initiating SYN Stealth Scan at 18:48
Scanning 10.48.149.137 [1 port]
Discovered open port 21/tcp on 10.48.149.137
Completed SYN Stealth Scan at 18:48, 0.04s elapsed (1 total ports)
NSE: Script scanning 10.48.149.137.
NSE: Starting runlevel 1 (of 1) scan.
Initiating NSE at 18:48
Completed NSE at 18:48, 30.10s elapsed
Nmap scan report for 10.48.149.137
Host is up, received user-set (0.019s latency).
Scanned at 2026-12-03 18:48:01 IST for 30s

PORT   STATE SERVICE REASON
21/tcp open  ftp     syn-ack ttl 126
| ftp-anon: Anonymous FTP login allowed (FTP code 230)
|_Can't get directory listing: TIMEOUT

NSE: Script Post-scanning.
NSE: Starting runlevel 1 (of 1) scan.
Initiating NSE at 18:48
Completed NSE at 18:48, 0.00s elapsed
Read data files from: /usr/share/nmap
Nmap done: 1 IP address (1 host up) scanned in 30.74 seconds
           Raw packets sent: 1 (44B) | Rcvd: 1 (44B)
```

**Result: Yes.** Nmap logged in to the FTP server on port 21 with the anonymous account (FTP code 230).

**What it means:** anonymous login means anyone can connect to the FTP server without a password. The directory listing timed out, so I couldn't see the files through Nmap, but I could connect manually with an FTP client (`ftp 10.48.149.137`, username `anonymous`) to look around. In a real engagement, open anonymous FTP is a finding: it can leak files, and if it's writable it can be abused to upload things.

---

## What I learned

1. The default top-1000 scan can miss services, so a full `-p-` scan is worth the time.
2. Scan type changes how noisy you are, and how much a firewall or log will notice.
3. NSE scripts are readable Lua files, so I can open one and see exactly what it does.
4. Always save output with `-oN` or `-oA` so I can come back to it.

## Something that confused me

- I ran the `ftp-anon` script without `-Pn` and Nmap said the host was down without running the script, because ICMP is blocked on this target. Adding `-Pn` fixes it. Now I add it whenever a host I know is up shows as down.

---

## Detection angle (for my mini-siem)

A port scan in logs looks like:
- One source IP touching many different ports in a short time
- Many connection attempts ending in resets or no response
- SMB probes on ports 139 or 445 from an unexpected host

**Rule idea:** alert when one IP hits more than N distinct ports within M seconds.
**MITRE ATT&CK:** T1046, Network Service Discovery

---

## References

- Nmap book: https://nmap.org/book/
- NSE script docs: https://nmap.org/nsedoc/
