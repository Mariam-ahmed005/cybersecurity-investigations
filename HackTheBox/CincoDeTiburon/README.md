# Hack The Box Sherlock — CincoDeTiburon

## Overview

A network forensics investigation involving the analysis of a PCAPNG capture to identify a malicious executable download and investigate subsequent network communication.

**Platform:** Hack The Box  
**Category:** Network Forensics  
**Tool:** Wireshark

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

![Malicious file download evidence](screenshots/02-malicious-file.png)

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

![Network connection evidence](screenshots/03-malware-network-connection.png)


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