# Subnetting and protocols

[← Guide contents](../README.md)

## 4. Subnetting step by step

**CIDR notation** combines an address and prefix length: `10.20.30.0/24`. IPv4 has 32 bits. `/24` means the first 24 bits describe the network; the remaining 8 bits identify addresses within it.

**Total addresses = 2^(32 − prefix length).** For a conventional IPv4 LAN, subtract two for network and broadcast addresses. Cloud reservations differ, and `/31` point-to-point links and `/32` host routes are special cases: do not blindly subtract two for those.

| Prefix | IPv4 mask | Total | Conventional LAN host addresses |
|---|---|---:|---:|
| `/16` | `255.255.0.0` | 65,536 | 65,534 |
| `/24` | `255.255.255.0` | 256 | 254 |
| `/25` | `255.255.255.128` | 128 | 126 |
| `/26` | `255.255.255.192` | 64 | 62 |
| `/27` | `255.255.255.224` | 32 | 30 |
| `/28` | `255.255.255.240` | 16 | 14 |

### Worked example A: identify a subnet

Given `192.168.10.70/26`:

1. `/26` leaves 6 host bits: `2^6 = 64` addresses.
2. A `/26` advances in blocks of 64 in the final octet: `0`, `64`, `128`, `192`.
3. `70` falls in the block beginning at `64`.
4. Network: `192.168.10.64/26`; last address: `192.168.10.127`.
5. For a conventional LAN, usable host range: `192.168.10.65`–`192.168.10.126` (62 addresses).

**Optional check:** If Python 3 is installed, run the following in a terminal to verify the network, last address, and total addresses. On Windows, replace `python3` with `py -3` if needed.

```sh
python3 -c "import ipaddress; n = ipaddress.ip_network('192.168.10.70/26', strict=False); print('Network:', n, 'Last:', n.broadcast_address, 'Total:', n.num_addresses)"
```

`strict=False` finds the containing network even when the input is a host address. This gives the total address count, not the number available to cloud workloads; account for the provider's reservations separately.

### Worked example B: divide one network

Split `10.20.30.0/24` into four equally sized subnets:

1. Four = `2^2`, so borrow two host bits: `/24` becomes `/26`.
2. Each subnet contains 64 addresses.
3. The four non-overlapping ranges are:

| Subnet | Complete range | Conventional host range |
|---|---|---|
| `10.20.30.0/26` | `.0`–`.63` | `.1`–`.62` |
| `10.20.30.64/26` | `.64`–`.127` | `.65`–`.126` |
| `10.20.30.128/26` | `.128`–`.191` | `.129`–`.190` |
| `10.20.30.192/26` | `.192`–`.255` | `.193`–`.254` |

```mermaid
flowchart TD
    Parent["10.20.30.0/24<br/>256 total addresses"]
    Parent --> A["10.20.30.0/26<br/>.0 to .63"]
    Parent --> B["10.20.30.64/26<br/>.64 to .127"]
    Parent --> C["10.20.30.128/26<br/>.128 to .191"]
    Parent --> D["10.20.30.192/26<br/>.192 to .255"]
```

Each child contains 64 addresses; usable counts depend on the environment.

### Worked example C: choose a size

A conventional LAN needs 50 host addresses. `/27` has only 30 usable addresses, so choose at least `/26` (62). In production, also plan for growth, provider reservations, load balancers, cluster nodes and pods, and service-specific requirements.

### Binary, masks, and boundaries beyond `/24`

Each IPv4 octet is eight bits. For example, decimal `192` is `11000000`; the bit positions have values `128, 64, 32, 16, 8, 4, 2, 1`. A modern CIDR subnet mask has contiguous leading network bits set to 1 followed by host bits set to 0. A mask such as `255.255.255.241` is not a valid CIDR subnet mask, even if a theoretical exercise discusses non-contiguous bits. The bitwise AND of the address and mask gives the network address.

**Worked binary AND:** For `192.168.10.70/27`, the mask is `255.255.255.224`. The first three octets remain unchanged. In the final octet, AND gives 1 only when both bits are 1:

```text
IP address       70 = 01000110
Subnet mask     224 = 11100000
AND result       64 = 01000000
```

The network address is therefore `192.168.10.64/27`. The same operation applies across all four octets, including when a prefix boundary is not in the last octet.

The block-size shortcut also works in an octet other than the last. For `10.42.31.5/20`:

1. `/20` has mask `255.255.240.0`. The changing, or **interesting**, octet is the third.
2. `256 - 240 = 16`, so third-octet blocks start at 0, 16, 32, and so on.
3. `31` is in the 16–31 block: the network is `10.42.16.0/20`, and its last address is `10.42.31.255`.
4. It has `2^12 = 4,096` total addresses. Conventional LAN hosts are `10.42.16.1`–`10.42.31.254`; cloud reservations vary.

A **wildcard mask**, used in some router ACLs, commonly reverses a subnet mask: `255.255.255.192` becomes `0.0.0.63`. For the common Cisco-style interpretation, 0 bits must match and 1 bits are ignored. Do not confuse a wildcard mask with a subnet mask; syntax varies by product.

### VLSM and route aggregation

**Variable-length subnet masking (VLSM)** allocates different-sized subnets based on need. Given `10.70.0.0/24` and conventional LAN requirements of 50, 25, and 10 hosts:

| Requirement | Chosen subnet | Address range | Conventional usable hosts |
|---|---|---|---:|
| 50 | `10.70.0.0/26` | `10.70.0.0`–`10.70.0.63` | 62 |
| 25 | `10.70.0.64/27` | `10.70.0.64`–`10.70.0.95` | 30 |
| 10 | `10.70.0.96/28` | `10.70.0.96`–`10.70.0.111` | 14 |

Allocate larger blocks first, align each block to its prefix boundary, and leave room for growth. These blocks do not overlap; check cloud-specific reservations and product minimum sizes before deploying.

**Route aggregation**, or supernetting, combines suitably aligned contiguous prefixes. For example, `10.20.4.0/24` and `10.20.5.0/24` together cover exactly `10.20.4.0/23`. Advertising a summary is safe only when the routing design can handle all addresses it covers; otherwise traffic may be misrouted or dropped.

Historical class A/B/C labels appear in older references, but modern routing uses CIDR prefixes, not classful default masks. Multicast and reserved ranges have separate purposes; a class label does not determine a modern subnet boundary.

### Cloud reservation example: a normal IPv4 `/24`

| Environment | Reserved by platform | Addresses remaining in this simple example |
|---|---:|---:|
| Conventional IPv4 LAN | 2 | 254 |
| AWS ordinary subnet | First 4 and last 1 | 251 |
| Azure subnet | First 4 and last 1 | 251 |
| Google Cloud subnet **primary** range | First 2 and last 2 | 252 |

These are not guarantees of available workload capacity: other resources may consume addresses. AWS documents special BYOIP behavior; Google Cloud secondary IPv4 ranges have different rules. Verify each product's limits before sizing.

### Overlap: an architect's frequent mistake

If your office and cloud both use `10.0.0.0/16`, routing between them becomes difficult or ambiguous. Plan non-overlapping ranges before connecting sites, clouds, containers, and Kubernetes. Include future acquisitions and other teams' networks in IP address management (**IPAM**).

Subnets organize addresses and routing, but subnet separation alone is not a complete security boundary. Enforce the desired isolation with applicable routes, firewalls, and access controls.

**Your existing subnetting PDFs:** Use the PDFs in this folder as supplementary exercises after mastering the examples above. The rules here explain why conventional LAN and cloud usable counts can differ.

---

## 5. DNS and DHCP

### DNS: names to records

When an application requests `api.example.com`, it usually asks a configured **recursive resolver**, which may answer from cache or query authoritative DNS servers. The application receives records and connects to an address.

| Record | Purpose |
|---|---|
| `A` | Name to IPv4 address. |
| `AAAA` | Name to IPv6 address. |
| `CNAME` | Alias to another name. |
| `MX` | Mail exchange for a domain. |
| `TXT` | Text data, often used for verification and email policies. |
| `PTR` | Reverse lookup from address to name. |

**TTL** influences caching. **Split-horizon DNS** can return different records inside and outside an organization. Private cloud endpoints often depend on private DNS: a route can be correct while the name still resolves to a public address.

**DNS failure checklist:** What exact name is queried? Which resolver? Is it public or private DNS? Is the answer IPv4, IPv6, or both? Is there a stale cache, forwarding issue, or missing private zone association?

### DHCP: automatic configuration

DHCP commonly supplies an IPv4 address, subnet mask, default gateway, DNS servers, and a lease time. A useful shorthand is **DORA**: Discover, Offer, Request, Acknowledge. Static addressing can be appropriate for some infrastructure, but avoid manually choosing addresses that conflict with an existing pool.

```mermaid
sequenceDiagram
    participant Client as Client
    participant Server as DHCP server
    Client->>Server: Discover
    Server-->>Client: Offer
    Client->>Server: Request
    Server-->>Client: Acknowledge
```

This simplified exchange shows the usual IPv4 DHCP sequence; relays can forward messages between networks.

---

## 6. TCP, UDP, ports, TLS, and HTTP

### TCP versus UDP

- **TCP** is connection-oriented and provides ordered, reliable byte delivery. Its common handshake is SYN → SYN-ACK → ACK. Lost packets are retransmitted, but an established TCP connection does not guarantee an application is healthy.
- **UDP** sends datagrams without TCP's connection and delivery guarantees. Applications can implement their own reliability. DNS commonly uses UDP and also uses TCP; QUIC/HTTP/3 runs over UDP.
- **ICMP** carries network-control messages such as those used by ping. ICMP may be blocked even when a service works.

```mermaid
sequenceDiagram
    participant Client as Client
    participant Server as Server
    Client->>Server: SYN
    Server-->>Client: SYN-ACK
    Client->>Server: ACK
    Note over Client,Server: TCP connection established
    Client->>Server: Begin TLS handshake
    Server-->>Client: TLS handshake responses
    Client->>Server: HTTP request after TLS completes
```

The three arrows before the note are the TCP handshake. TLS and HTTP happen afterward for a typical HTTPS-over-TCP connection.

### Reliability, flow control, and congestion

- **Sequence numbers and acknowledgments** let TCP track delivered bytes; retransmission helps recover loss. Applications still need timeouts and error handling.
- **Flow control** prevents a fast sender from overwhelming the receiver, using the receiver's advertised window.
- **Congestion control** adjusts sending to network conditions, using a congestion window. A simplified slow-start explanation is that the sender increases its window rapidly while acknowledgments arrive; loss or other congestion signals can cause it to reduce its sending rate. Specific algorithms differ.
- TCP can suffer **head-of-line blocking** when missing bytes delay delivery of later bytes to an application. UDP itself does not provide retransmission or ordering; protocols such as QUIC implement their own mechanisms on top.

**AIMD**, or additive increase and multiplicative decrease, is a simplified model used by some congestion-control algorithms: increase the sending window gradually when conditions permit, and reduce it proportionally when congestion is detected. For example, a VM transferring data over a congested path can reduce its sending rate after a congestion signal. Algorithms and responses vary.

A **token bucket** is a separate rate-limiting model, not TCP congestion control. Tokens accumulate at a configured rate up to a capacity; a request consumes a token. If a bucket holds at most 10 tokens and refills at 2 tokens per second, it permits a burst of 10 requests when full; after consuming all 10, 6 tokens accumulate over the next 3 seconds. A cloud API might use such a limiter, but its actual limits, burst behavior, and response depend on the service.

These teaching examples illustrate acknowledgment and retransmission strategies; they are not interchangeable descriptions of modern TCP:

- **Stop-and-wait:** send one frame and wait for its acknowledgment before sending the next.
- **Go-Back-N:** allow multiple outstanding frames; after a timeout, retransmit the missing frame and subsequent outstanding frames.
- **Selective repeat:** allow multiple outstanding frames and retransmit only missing or damaged frames, while the receiver can buffer later frames.

### Detecting errors versus securing data

- Parity, checksums, and cyclic redundancy checks (**CRC**) can detect certain accidental bit errors; they have different strengths and do not detect every possible corruption.
- Error-correcting codes, including Hamming-code variants, can correct certain errors under their design assumptions. Detection, correction, and retransmission are different techniques.
- A checksum or CRC does **not** authenticate a sender or prevent deliberate tampering. TLS uses cryptographic mechanisms to protect data in transit; verify certificates and hostnames.

The **well-known (system) port range** is `0–1023`; registered ports are `1024–49151`, and dynamic/private ports are `49152–65535`. TCP and UDP have separate port spaces, and a service can use a non-default port.

Common ports (defaults, not universal rules):

| Service | Protocol / port | Notes |
|---|---|---|
| DNS | UDP and TCP 53 | TCP is also used for some larger answers and zone transfers. |
| HTTP / HTTPS | TCP 80 / 443 | HTTPS may also use HTTP/3 over UDP 443. |
| SMTP | TCP 25 | Commonly used for mail server-to-server transfer. |
| FTP | TCP 20 / 21 | Classic FTP uses port 21 for control; port 20 is used for data in active mode. |
| POP3 | TCP 110 | Mail retrieval; secure variants commonly use different ports. |
| IMAP | TCP 143 | Mail access and synchronization; secure variants commonly use different ports. |
| SSH | TCP 22 | Remote administration; restrict access. |
| RDP | TCP 3389 | Remote Windows desktop; don't expose directly to the internet. |
| PostgreSQL / MySQL | TCP 5432 / 3306 | Database listeners should usually be private and tightly restricted. |

### Trace a connection

Example: client `10.1.1.10:51000` → web server `10.2.1.20:443`.

- `51000` is a client **ephemeral source port**. `443` is the server destination port.
- A **stateful** firewall can associate reply packets with the allowed connection. A **stateless** filter needs rules to permit relevant traffic in both directions, including return traffic.
- TLS normally authenticates the server using its certificate and encrypts application data in transit. A TCP connection can succeed while TLS fails because of an untrusted, expired, or hostname-mismatched certificate.
- HTTP errors such as `403` or `500` mean an HTTP-speaking component responded; they do not prove the intended backend is healthy.

---
