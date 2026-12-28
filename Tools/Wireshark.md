# Wireshark Reference

A personal reference for analysing network traffic, investigating PCAP files, and identifying suspicious network activity.

## 1. Display Filters

| Filter | Purpose |
|---|---|
| `ip` | Show IPv4 traffic |
| `ipv6` | Show IPv6 traffic |
| `tcp` | Show TCP traffic |
| `udp` | Show UDP traffic |
| `dns` | Show DNS traffic |
| `http` | Show HTTP traffic |
| `tls` | Show TLS traffic |
| `quic` | Show QUIC traffic |

## 2. IP Address Filtering

| Filter | Purpose |
|---|---|
| `ip.addr == 10.0.0.6` | Traffic involving an IP |
| `ip.src == 10.0.0.6` | Packets originating from an IP |
| `ip.dst == 10.0.0.6` | Packets sent to an IP |

## 3. HTTP Analysis

| Filter | Purpose |
|---|---|
| `http.request` | Show HTTP requests |
| `http.response` | Show HTTP responses |
| `http.request.method == "GET"` | Show GET requests |
| `http.request.method == "POST"` | Show POST requests |
| `http.request.uri contains ".exe"` | Find requests containing `.exe` |

## 4. DNS Analysis

| Filter | Purpose |
|---|---|
| `dns` | Show DNS packets |
| `dns.flags.response == 0` | DNS queries |
| `dns.flags.response == 1` | DNS responses |

## 5. TCP Analysis

| Filter | Purpose |
|---|---|
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Initial TCP connection attempts |
| `tcp.flags.reset == 1` | TCP reset packets |
| `tcp.analysis.retransmission` | Retransmitted TCP packets |
| `tcp.stream == 0` | Show one TCP stream |

## 6. Useful Wireshark Features

- **Follow TCP Stream:** Reconstruct a TCP conversation.
- **Follow HTTP Stream:** Inspect an HTTP conversation.
- **Statistics → Conversations:** Review communication between endpoints.
- **Statistics → Endpoints:** Review network endpoints.
- **Statistics → Protocol Hierarchy:** Review protocols in the capture.
- **File → Export Objects → HTTP:** Extract transferred HTTP objects.

## 7. Investigation Notes

- Display filters only change which packets are shown; they do not modify the capture.
- A successful HTTP `200 OK` response indicates the server returned a successful response.
- A DNS query shows a domain lookup, not necessarily a successful connection.
- Encrypted TLS traffic generally does not expose application contents without decryption keys.
- A packet capture alone does not normally identify the originating process PID.