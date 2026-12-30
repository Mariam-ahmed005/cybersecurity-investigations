# Hack The Box Sherlock — CincoDeTiburon

## Overview

A network forensics investigation involving the analysis of a PCAPNG capture to identify a malicious executable download and investigate subsequent network communication.


## Challenge Information

- **Platform:** [Hack The Box](https://www.hackthebox.com/)
- **Challenge:** CincoDeTiburon
- **Category:** Sherlock
- **Focus:** Network Traffic Analysis and Digital Forensics
- **Tool:** Wireshark


## Investigation Objectives

- Identify the website hosting the malicious download.
- Determine the name of the downloaded executable.
- Identify the IP address the malicious file connected to.

## Findings

| Task | Finding |
|---|---|
| Download website | `www.w3ch43t3rz.com` |
| Malicious filename | `RobRunAimBot.exe` |
| Connected IP address | `10.0.0.6` |

## Evidence and Analysis

### Task 1 — Identifying the Download Website

**Finding:** `www.w3ch43t3rz.com`

HTTP traffic was inspected in Wireshark to identify requests made by the victim. The Host header revealed the website associated with the executable download.

**Evidence:**
- Protocol: HTTP
- Request method: GET
- Host: `www.w3ch43t3rz.com`
- Request URI: `/download/RobRunAimBot.exe`

![Download website evidence](screenshots/01-Website.png)

### Task 2 — Identifying the Malicious File

**Finding:** `RobRunAimBot.exe`

The HTTP request revealed the executable's filename in its request URI. The corresponding server response returned `200 OK`, with the content type `application/x-msdos-program`.

**Evidence:**
- Filename: `RobRunAimBot.exe`
- HTTP response: `200 OK`
- Content type: `application/x-msdos-program`

![Malicious file download evidence](screenshots/02-Malicious-File.png)

### Task 3 — Identifying the Network Connection

**Finding:** `10.0.0.6`

Further traffic analysis revealed an established TCP connection between the victim (`10.0.0.34`) and `10.0.0.6`.

The connection began with a TCP three-way handshake, followed by a TLS 1.2 handshake and repeated encrypted application-data exchanges.

**Connection details:**
- Victim IP: `10.0.0.34`
- Destination IP: `10.0.0.6`
- Destination port: `9876`
- Protocol: TCP / TLS 1.2
- Relevant packets: `23431–23443`

![Network connection evidence](screenshots/03-Malware-Network-Connection.png)


### Task 4 - Identifying the Process ID

**Finding:`11164`**

After updating Wireshark from version 4 to version 5, I was able to access the process ID information associated with the malicious executable.

The identified PID for RobRunAimBot.exe was 11164.

**Process details:**

Malicious file: RobRunAimBot.exe

Process ID (PID): 11164

Tool: Wireshark 5


## Skills Demonstrated

- Network traffic analysis
- HTTP request inspection
- Identifying suspicious executable downloads
- TCP connection analysis
- TLS traffic identification
- Packet-level evidence documentation

## Tools Used

- Wireshark
- PCAPNG network capture analysis

![process ID evidence](screenshots/04-processID.png)


### Task 5 — Identifying the Malicious Process Start Time

**Finding:** `2026-12-07 02:02:40 UTC`

I filtered traffic using `ip.src == 10.0.0.6` and inspected the first relevant packet to identify the process start time.

The timestamp was displayed in UTC+4 (`+0400`), so I converted it to UTC by subtracting four hours.

**Process start time:** `2026-12-07 02:02:40 UTC`

![Time Evidence](screenshots/05-time.png)



### Task 6 — Identifying the Parent Process and PPID

**Finding:** `firefox.exe:8368`

After identifying the malicious process, I inspected its parent process ID (PPID), which was `8368`.

I then used the following Wireshark display filter to locate the parent process:

`frame.process.pid == 8368`

By inspecting the matching process information, I identified the parent executable as `firefox.exe`.

**Process details:**
- Parent process: `firefox.exe`
- Parent Process ID (PPID): `8368`

![parent process Evidence](screenshots/06-parent-process.png)



### Task 7 — Identifying the Migrated Process

**Finding:** `explorer.exe:4680`

The investigation revealed a change in the process associated with the malicious network traffic. Although the traffic continued to originate from the victim (`10.0.0.34`) and communicate with the same destination (`10.0.0.6`), the associated process name and PID differed.

This indicated that the malicious activity had migrated to another process.

**Process details:**
- Original malicious process: `RobRunAimBot.exe`
- Original PID: `11164`
- Parent process: `firefox.exe`
- Parent PID: `8368`
- Migrated process: `explorer.exe`
- Migrated PID: `4680`
- Destination IP: `10.0.0.6`
- Destination port: `9876`


![migration Evidence](screenshots/07-migration.png)



### Task 8 — Identifying the Exfiltration Destination

**Finding:** `209.94.62.96:4321`

The investigation identified an external destination associated with the file exfiltration activity.

**Connection details:**
- Destination IP: `209.94.62.96`
- Destination port: `4321`
- Activity: File exfiltration
- Protocol: HTTP


![Exfiltration Evidence](screenshots/08-exfilltrated-evidence.png)

### Task 9 — Identifying the Exfiltrated File

**Finding:** `C:\Users\Blue\Desktop\SECRET.txt`

The investigation identified the full path of the file involved in the exfiltration activity by examining the HTTP POST communication and its associated TCP stream.

**File details:**
- File name: `SECRET.txt`
- Full path: `C:\Users\Blue\Desktop\SECRET.txt`
- Associated process: `powershell.exe`

![file path evidence](screenshots/09-powershell.png)

### Task 10 — Identifying the Encryption Key

**Finding:** `H3sN0tC0mingH0m3`

By inspecting the PowerShell command line associated with the exfiltration activity, I identified the key used to encrypt the file before it was uploaded.

The command revealed that the script used ASCII encoding to convert the key into bytes before applying XOR encryption.

**Encryption details:**
- Encryption method: XOR
- Key: `H3sN0tC0mingH0m3`
- Exfiltration destination: `209.94.62.96:4321`

![Encryption Key evidence](screenshots/10-encryption-key.png)


### Task 11 — Recovering the Secret from the Exfiltrated Document

**Finding:** `MomStillThinksImGood123`

The exfiltrated document was recovered in encrypted form as `CincoDeTiburon-encrypted.enc`.

Using the previously identified encryption key and the XOR encryption method revealed in the PowerShell command, I decrypted the file and inspected its contents.

**File details:**
- Encrypted file: `CincoDeTiburon-encrypted.enc`
- Encryption method: XOR
- Recovered secret: `MomStillThinksImGood123`

![secret evidence](screenshots/11-terminal.png)
