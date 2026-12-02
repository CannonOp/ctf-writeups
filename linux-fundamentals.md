# Linux Fundamentals (Security-Focused Cheat Sheet)

Day 1 notes. Everything here is something you'll use in labs, CTFs, and when reading logs for the mini SIEM.

---

## 1. How Linux is organised

**Analogy:** think of the filesystem as a building. `/` is the main gate, and every room hangs off it.

| Path | What lives there | Why a security person cares |
|------|------------------|-----------------------------|
| `/` | Root of everything | Starting point |
| `/home` | User folders | Personal files, SSH keys, shell history |
| `/root` | Root user's home | High-value target |
| `/etc` | Config files | Passwords, users, services (`/etc/passwd`, `/etc/shadow`) |
| `/var/log` | Logs | **Your main source for the SIEM** |
| `/tmp` | Temporary files | Attackers drop tools here |
| `/bin`, `/usr/bin` | Programs | Binaries, SUID hunting |
| `/opt` | Optional software | Custom apps often live here |

---

## 2. Navigation

```bash
pwd                 # where am I?
ls                  # list files
ls -la              # list all (including hidden), with permissions
cd /var/log         # go to a folder
cd ..               # go up one level
cd ~                # go home
```

Hidden files start with a dot (`.bash_history`, `.ssh`). Always use `ls -la`.

---

## 3. Working with files

```bash
cat file.txt            # print whole file
head -n 10 file.txt     # first 10 lines
tail -n 10 file.txt     # last 10 lines
tail -f file.txt        # follow a file live (great for logs)
less file.txt           # scroll through a file (q to quit)
touch new.txt           # create empty file
mkdir mydir             # create folder
cp a.txt b.txt          # copy
mv a.txt /tmp/          # move or rename
rm file.txt             # delete (no recycle bin!)
rm -r mydir             # delete folder
```

---

## 4. Searching (you will use this daily)

```bash
grep "Failed password" auth.log          # find lines containing text
grep -i "error" file.txt                 # case-insensitive
grep -v "success" file.txt               # lines NOT containing text
grep -c "Failed" auth.log                # count matches
find / -name "flag.txt" 2>/dev/null      # find a file by name
find / -perm -4000 2>/dev/null           # find SUID files (privesc hunting)
```

**Pipes** chain commands: the output of one becomes the input of the next.

```bash
cat auth.log | grep "Failed" | wc -l     # how many failed logins?
```

Useful log helpers:

```bash
cut -d' ' -f1-3 auth.log                 # grab first 3 space-separated fields
sort file.txt | uniq -c | sort -rn       # count duplicates, biggest first
```

Example: top attacker IPs from a log:

```bash
grep "Failed password" auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -rn | head
```

---

## 5. Users and permissions

```bash
whoami              # current user
id                  # user ID, group IDs
who                 # who is logged in
sudo -l             # what can I run as root? (privesc favourite)
su username         # switch user
```

### Reading permissions

```
-rwxr-xr--  1 vyshnav staff  1024 Dec 1 10:00 script.sh
```

| Part | Meaning |
|------|---------|
| `-` | File type (`d` = directory) |
| `rwx` | Owner can read, write, execute |
| `r-x` | Group can read, execute |
| `r--` | Everyone else can only read |

Numeric form: `r=4, w=2, x=1`. So `755 = rwxr-xr-x`, `644 = rw-r--r--`.

```bash
chmod 755 script.sh     # change permissions
chmod +x script.sh      # make executable
chown user:group file   # change owner
```

**Why it matters:** wrong permissions (like a world-writable script run by root) are a classic privilege escalation path.

---

## 6. Processes and network

```bash
ps aux              # all running processes
top                 # live process view (q to quit)
kill 1234           # stop process with PID 1234
ss -tulnp           # open ports and listening services
ip a                # IP addresses
ping 8.8.8.8        # is the network up?
```

---

## 7. Logs: the part that feeds your mini SIEM

| Log file | What it records |
|----------|-----------------|
| `/var/log/auth.log` | Logins, sudo use, SSH (Debian/Ubuntu/Kali) |
| `/var/log/secure` | Same as above on RHEL/CentOS |
| `/var/log/syslog` | General system messages |
| `/var/log/apache2/access.log` | Web requests |
| `/var/log/apache2/error.log` | Web server errors |
| `/var/log/nginx/access.log` | Nginx web requests |
| `/var/log/wtmp` | Login history (read with `last`) |

```bash
last                                    # recent logins
grep "sshd" /var/log/auth.log | tail    # recent SSH activity
sudo grep "Failed password" /var/log/auth.log
```

### What a failed SSH login looks like

```
Dec  1 10:15:32 server sshd[1234]: Failed password for root from 192.168.1.50 port 52114 ssh2
```

Fields to extract for your parser: **timestamp, service, result, username, source IP, port**.

---

## 8. Package management and handy tools

```bash
sudo apt update             # refresh package list
sudo apt install nmap       # install a tool
man grep                    # manual for any command
grep --help                 # quick help
history                     # your previous commands
```

---

## 9. Practice tasks (do these today)

- [ ] Run `ls -la ~` and spot the hidden files
- [ ] Read the last 20 lines of `/var/log/auth.log`
- [ ] Count how many times `sudo` appears in `auth.log`
- [ ] Find all SUID files on the system
- [ ] Use a pipe chain to list the unique usernames in `auth.log`
- [ ] Make a script, make it executable, run it

---

## 10. Day 1 writeup template

```markdown
# Day 1: Linux Fundamentals

**Date:**
**Platform:** TryHackMe
**Room:** Linux Fundamentals
**Category:** Linux basics

## What I did
-

## 3 commands I learned
1.
2.
3.

## Something that confused me
-

## Link to SIEM project
Which log file would I parse, and what pattern would a rule look for?
```

---

## Key takeaways

1. Everything in Linux is a file, and permissions control who can touch it.
2. `grep`, pipes, `sort`, and `uniq` can answer most log questions.
3. `/var/log/auth.log` is where login attacks show up.
4. If you see something odd in permissions, ask "can I abuse this?"
