# CincoDeTiburon — Investigation Notes

## 1. Initial Investigation

**Tool:** Wireshark

Opened the provided PCAPNG capture and began inspecting traffic.

### Filter Used

```text
http
```

The HTTP traffic was inspected to identify suspicious requests and downloadable files.

## 2. Task 1 — Download Website

**Filter:**

```text
http
```

**Finding:** `www.w3ch43t3rz.com`

Identified the website through the HTTP request's Host header.

## 3. Task 2 — Malicious Filename

While inspecting HTTP traffic, identified the following request:

```http
GET /download/RobRunAimBot.exe HTTP/1.1
```

**Finding:** `RobRunAimBot.exe`

The corresponding response showed:

```http
HTTP/1.1 200 OK
Content-Type: application/x-msdos-program
```

This indicated that the server successfully returned an executable file.

## 4. Task 3 — Network Connection

**Finding:** `10.0.0.6`

Investigated TCP traffic involving the victim and the identified destination.

### Filter Used

```text
ip.src == 10.0.0.34 && tcp.flags.syn == 1 && tcp.flags.ack == 0
tcp.stream eq 38
```

The packet list revealed repeated communication between:

- Victim: `10.0.0.34`
- Destination: `10.0.0.6`

### Initial TCP Connection

Inspected packets 23431–23434.

| Packet | Description |
|---|---|
| 23431 | SYN |
| 23433 | SYN-ACK |
| 23434 | ACK |

This confirmed that the TCP three-way handshake completed successfully.

### TLS Communication

Further inspection revealed:

| Packet | Description |
|---|---|
| 23435 | TLS Client Hello |
| 23437 | TLS Server Hello and Certificate |
| 23440 | Client Key Exchange |
| 23441 | New Session Ticket |
| 23443 | Encrypted Application Data |

The communication continued through repeated TLS application-data exchanges.

**Connection details:**
- Destination port: `9876`
- Protocol: TCP
- Encryption: TLS 1.2

### Investigation Note

The traffic confirms an established encrypted connection between the victim and `10.0.0.6`. The capture alone does not establish process-level attribution.

## 5. Task 4 – Process ID
**Finding:** `11164`


### Filter Used
```text
ip.src == 10.0.0.6
```

### Investigation

Initially, I couldn't identify the PID using Wireshark 4. After researching the issue, I found that Wireshark 5 introduced the process ID display feature needed for this investigation. I updated Wireshark to version 5 and used the available process information to identify the PID associated with RobRunAimBot.exe

## 6. Task 5 — Malicious Process Start Time

**Answer:** `2026-12-07 02:02:40 UTC`

**Investigation steps:**
1. Applied the display filter:
   `ip.src == 10.0.0.6`
2. Selected the first relevant packet.
3. Inspected its timestamp.
4. The timestamp was displayed in UTC+4:
   `2026-12-07T06:02:40.739164500+0400`
5. Converted the timestamp to UTC by subtracting four hours.

**Result:** `2026-12-07 02:02:40 UTC`

## 7. Task 6 — Parent Process and PPID

**Answer:** `firefox.exe:8368`

**Investigation steps:**
1. Located the previously identified malicious process.
2. Inspected its parent process ID (PPID).
3. Identified the PPID as `8368`.
4. Applied the filter:
   `frame.process.pid == 8368`
5. Selected the matching result and inspected the process executable name.

**Result:**
- Parent executable: `firefox.exe`
- PPID: `8368`


## 8. Task 7 — Identifying the Migrated Process

**Investigation approach:**

1. Continued investigating traffic associated with the malicious destination IP `10.0.0.6`.
2. Compared the process information associated with the traffic.
3. Excluded previously identified process IDs using the following display filters:

   `frame.process.pid != 8368`

   `frame.process.pid != 8976`

4. Inspected the remaining process activity.
5. Identified a different process name and PID associated with the same malicious network communication.

**Key observation:**

The destination IP remained `10.0.0.6`, but the process name and PID changed, indicating process migration.

**Result:** `explorer.exe:4680`




## 9. Task 8 — Identifying the Exfiltration Destination

**Answer:** `209.94.62.96:4321`

**Investigation steps:**
1. Applied the Wireshark display filter:

   `http.request.method == "POST"`

2. Reviewed the matching HTTP POST requests.
3. Investigated the surrounding packets to understand the associated communication.
4. Identified the destination IP address and port.

**Result:**
- Destination IP: `209.94.62.96`
- Destination port: `4321`
- Protocol: HTTP
- Activity: File exfiltration





## 10. Task 9 — Identifying the Exfiltrated File

**Answer:** `C:\Users\Blue\Desktop\SECRET.txt`

**Investigation steps:**
1. Applied the Wireshark display filter:

   `http.request.method == "POST"`

2. Investigated the surrounding packets associated with the HTTP POST requests.
3. Located a packet associated with `powershell.exe`.
4. Right-clicked the packet and selected **Follow → TCP Stream**.
5. Selected the first stream and inspected its contents.
6. Located the `[Command line […]:` field, which revealed the full path of the exfiltrated file.

**Result:** `C:\Users\Blue\Desktop\SECRET.txt`

## 11. Task 10 — Identifying the Encryption Key

**Investigation steps:**
1. Reused the HTTP POST investigation from the previous tasks.
2. Followed the relevant TCP stream.
3. Inspected the PowerShell command line.
4. Located the text encoding operation:

   `[Text.Encoding]::ASCII.GetBytes('H3sN0tC0mingH0m3')`

5. Identified the string inside the ASCII encoding operation as the encryption key.

**Result:** `H3sN0tC0mingH0m3`

## 12. Task 11 — Recovering the Secret from the Exfiltrated Document

**Investigation steps:**
1. Obtained the encrypted file `CincoDeTiburon-encrypted.enc`.
2. Reused the encryption key identified in Task 10.
3. Used a Python XOR decryption command to reverse the encryption.
4. Read the decrypted file contents.

**Result:** `MomStillThinksImGood123`



## Lessons Learned

- HTTP requests can reveal downloaded filenames, hostnames, and file transfer activity.
- HTTP POST requests can help identify potential data exfiltration.
- TCP three-way handshakes help establish how network connections are initiated.
- TLS application data is encrypted and cannot normally be read directly from a packet capture.
- Process IDs and process information can help correlate network activity with running processes.
- Process migration can be investigated by identifying changes in the process associated with suspicious network activity.
- PowerShell command-line arguments can reveal file paths, encryption methods, and other details of malicious activity.
- XOR encryption can be reversed when the encryption key and method are known.
- Timestamp time zones must be considered when converting process start times to UTC.
- Multiple sources of evidence should be correlated before drawing conclusions about malicious activity.

## Questions to Explore

- How can endpoint telemetry provide more reliable process-to-network connection attribution?
- How can encrypted network traffic be investigated when decryption keys are unavailable?
- What other techniques can attackers use to hide data exfiltration?
- How can process injection and process migration be detected through endpoint monitoring?
- What are the limitations of relying solely on packet captures during malware investigations?