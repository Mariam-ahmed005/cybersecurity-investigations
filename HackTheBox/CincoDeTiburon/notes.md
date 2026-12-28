# CincoDeTiburon — Investigation Notes

## 1. Initial Investigation

**Tool:** Wireshark

Opened the provided PCAPNG capture and began inspecting HTTP traffic.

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

q

## 5. Lessons Learned

- HTTP requests can reveal downloaded filenames and hostnames.
- HTTP response codes and content types provide additional evidence about file transfers.
- TCP SYN, SYN-ACK and ACK packets establish a TCP connection.
- TLS application data is encrypted and cannot normally be read directly from a packet capture.
- Network activity should be correlated with other evidence before attributing it to a specific process.

## 6. Questions to Explore

- How can endpoint telemetry identify which process initiated a network connection?
- How can TLS traffic be investigated when payloads are encrypted?
- What additional evidence would help establish whether a destination is malicious?