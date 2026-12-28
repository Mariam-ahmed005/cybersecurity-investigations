# Linux Commands Cheat Sheet

A collection of useful Linux commands encountered during cybersecurity labs and investigations.

## 1. Navigation

| Command | Purpose |
|---|---|
| `pwd` | Display current directory |
| `ls` | List files and directories |
| `ls -la` | Show all files, including hidden files |
| `cd folder` | Enter a directory |
| `cd ..` | Move one directory up |
| `cd ~` | Go to home directory |

## 2. File Operations

| Command | Purpose |
|---|---|
| `touch file.txt` | Create an empty file |
| `mkdir folder` | Create a directory |
| `mkdir -p a/b` | Create nested directories |
| `cp file destination` | Copy a file |
| `mv file destination` | Move or rename a file |
| `rm file` | Delete a file |
| `cat file.txt` | Display file contents |
| `less file.txt` | Read a file page by page |

## 3. Searching and Filtering

| Command | Purpose |
|---|---|
| `grep "text" file` | Search for text |
| `grep -i "text" file` | Case-insensitive search |
| `grep -n "text" file` | Show matching line numbers |
| `grep -A 5 "text" file` | Show 5 lines after a match |
| `grep -B 5 "text" file` | Show 5 lines before a match |
| `grep -C 5 "text" file` | Show 5 lines around a match |
| `find . -name "file.txt"` | Find a file by name |

## 4. File Inspection

| Command | Purpose |
|---|---|
| `head file.txt` | Display first 10 lines |
| `tail file.txt` | Display last 10 lines |
| `tail -f file.txt` | Follow a file as it changes |
| `wc -l file.txt` | Count lines |
| `file filename` | Identify file type |
| `strings filename` | Extract readable strings |

## 5. Networking

| Command | Purpose |
|---|---|
| `ip addr` | Display network interfaces (Linux) |
| `ip route` | Display routing table |
| `ping IP` | Test connectivity |
| `curl URL` | Make an HTTP request |
| `nslookup domain` | Query DNS |
| `dig domain` | Perform DNS lookup |
| `ss -tuln` | Display listening network ports |
| `traceroute IP` | Trace network route |

## 6. Permissions

| Command | Purpose |
|---|---|
| `whoami` | Display current username |
| `id` | Display user and group IDs |
| `sudo command` | Run a command with elevated privileges |
| `chmod 755 file` | Change file permissions |
| `chown user file` | Change file owner |

## 7. Useful Cybersecurity Commands

| Command | Purpose |
|---|---|
| `nmap -sV IP` | Identify services and versions |
| `nmap -sC IP` | Run default scripts |
| `ssh user@IP` | Connect to a remote machine |
| `tcpdump -i any` | Capture network traffic |
| `sha256sum file` | Calculate SHA-256 hash |

## Notes

- Commands may behave differently between Linux and macOS.
- Some commands require installation or elevated privileges.
- Only run security scans against systems you are authorised to test.