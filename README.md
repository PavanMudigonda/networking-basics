# Networking from zero to cloud architect

A practical, beginner-friendly guide for Windows, macOS, Linux, on-premises networks, AWS, Azure, Google Cloud, Docker, and Kubernetes.

## Table of contents

- [1. Start with the big picture](#1-start-with-the-big-picture)
- [2. Layers: where does a problem belong?](#2-layers-where-does-a-problem-belong)
- [3. IP addresses, local networks, and gateways](#3-ip-addresses-local-networks-and-gateways)
- [4. Subnetting step by step](#4-subnetting-step-by-step)
- [5. DNS and DHCP](#5-dns-and-dhcp)
- [6. TCP, UDP, ports, TLS, and HTTP](#6-tcp-udp-ports-tls-and-http)
- [7. Routing, NAT, firewalls, and load balancers](#7-routing-nat-firewalls-and-load-balancers)
- [8. On-premises networking](#8-on-premises-networking)
- [9. Inspect networking on your own computer](#9-inspect-networking-on-your-own-computer)
- [10. A common cloud vocabulary](#10-a-common-cloud-vocabulary)
- [11. AWS VPC networking](#11-aws-vpc-networking)
- [12. Azure virtual networking](#12-azure-virtual-networking)
- [13. Google Cloud VPC and subnet networking](#13-google-cloud-vpc-and-subnet-networking)
- [14. Docker networking](#14-docker-networking)
- [15. Kubernetes networking](#15-kubernetes-networking)
- [16. A repeatable troubleshooting method](#16-a-repeatable-troubleshooting-method)
- [17. Architect's design checklist](#17-architects-design-checklist)
- [18. Practice questions](#18-practice-questions)
- [19. Twelve-week learning plan](#19-twelve-week-learning-plan)
- [Supplement: additional network foundations](#supplement-additional-network-foundations)
- [20. Official references and further study](#20-official-references-and-further-study)

---

## 1. Start with the big picture

A **network** lets computers exchange information. When you open a website, several things cooperate:

1. Your computer learns its IP address and a DNS server, usually via DHCP.
2. DNS translates a name such as `example.com` into one or more IP addresses.
3. Your computer chooses a route to the destination.
4. On a typical home or office network, traffic for an outside network goes to the **default gateway**, usually a router.
5. Firewalls and routers along the path inspect and forward packets.
6. Your browser establishes a connection to the server, usually TCP port 443, and negotiates TLS encryption.
7. HTTP requests and responses flow over the connection.

```mermaid
flowchart LR
    Browser["Browser on your computer"] -. "1. Look up the name" .-> DNS["DNS resolver"]
    DNS -. "2. Return an IP address" .-> Browser
    Browser <-->|"HTTPS"| LAN["Wi-Fi or switch"]
    LAN <--> Gateway["Gateway / router"]
    Gateway <--> Internet["Other networks"]
    Internet <--> Server["Web server"]
```

The HTTPS request and response travel through the network path; DNS is a separate lookup.

In modern browsers HTTP/3 may use QUIC over UDP instead of TCP. The example above is a useful starting model, not the only possible path.

### The essential vocabulary

| Term | Plain-language meaning |
|---|---|
| **IP address** | An address used to identify a network interface or endpoint for IP communication. |
| **Subnet** | A range of IP addresses described by a network prefix, used as an address and routing boundary. |
| **Port** | A number identifying an application endpoint on a host, such as TCP 443. TCP and UDP have separate port spaces. |
| **Packet** | A unit of data sent across a network; a large message is broken into smaller units. |
| **Router** | A device or service that forwards traffic between IP networks. |
| **Switch** | Connects devices within a local network, forwarding Ethernet frames using MAC addresses. |
| **Gateway** | A next hop used to reach another network; often the local router. |
| **DNS** | The naming system that maps names to records, including IP addresses. |
| **Firewall** | Rules or a device that permits or denies traffic based on properties such as source, destination, protocol, and port. |
| **Latency** | Time taken for data to travel, often measured as round-trip time. |
| **Bandwidth / throughput** | Capacity of a link / the actual data rate achieved. |

**Mental model:** An IP address is like a building address, a port is like a department inside that building, DNS is like a directory, and a route is a set of directions. These are analogies, not exact equivalents.

---

## 2. Layers: where does a problem belong?

The OSI model has seven layers. For day-to-day troubleshooting, use this simpler model:

| Layer | Examples | Question |
|---|---|---|
| Application | HTTP, DNS, SSH | Is the name, request, authentication, and application response correct? |
| Transport | TCP, UDP, ports | Can the client reach the correct port and establish the needed connection? |
| Internet / network | IPv4, IPv6, routing, ICMP | Is there a route to the destination and a return path? |
| Link / physical | Ethernet, Wi-Fi, MAC, VLAN | Is the interface connected to the expected local network? |

**OSI mapping:** This simplified application layer roughly combines OSI layers 7 (application), 6 (presentation), and 5 (session). Transport corresponds to layer 4, network to layer 3, and link/physical to layers 2 (data link) and 1 (physical). The models do not map perfectly in every protocol.

**Encapsulation:** An application message is carried inside transport data, then an IP packet, then a link-layer frame. Each layer has its own addressing and purpose.

For an ordinary TCP request, think `HTTP message → TCP segment → IP packet → Ethernet frame`. A router forwards the IP packet toward its destination and sends it in a new link-layer frame appropriate to the next link. The application message and transport connection are end-to-end concepts, although proxies, NAT, and other middleboxes can modify or terminate traffic.

```mermaid
flowchart TD
    App["Application: HTTP message"] --> Transport["Transport: TCP segment"]
    Transport --> Network["Network: IP packet"]
    Network --> Link["Link: Ethernet frame"]
    Link --> Wire["Physical: bits on a link"]
```

Read downward as data is prepared for transmission. At the receiving end, the layers process it in the opposite direction.

### Link-layer error control and shared media

The link layer sends an IP packet inside a **frame** over one local link. A frame check sequence (often based on a CRC) can detect many transmission errors, but it does not repair the frame, encrypt it, or authenticate its sender. Depending on the link protocol, a damaged frame may be discarded or retransmitted. Forward error correction, such as a Hamming code, adds enough redundancy to correct some errors at the receiver.

Reliable links may use acknowledgements and retransmissions:

- **Stop-and-wait** sends one frame and waits for its acknowledgement before sending the next. It is simple, but can leave a high-latency link underused.
- A **sliding window** allows several frames to be in flight before acknowledgements arrive. Sequence numbers, acknowledgements, and timeouts help the sender recover from loss.

These are link-level mechanisms; TCP provides its own end-to-end reliability. Receiver **flow control** protects a receiver that cannot keep up, while **congestion control** responds to limits in the network path; see Section 6 for TCP.

On a shared medium, devices also need a way to take turns. ALOHA is a simple historical example; CSMA listens before sending. CSMA/CD is associated with older shared, half-duplex Ethernet. Modern switched full-duplex Ethernet avoids those shared-medium collisions; Wi-Fi still coordinates access to a shared radio channel and uses CSMA/CA.

### Why networks feel slow

Total delay can include **processing** time at devices, **queuing** while packets wait, **transmission** time to put bits on a link, and **propagation** time for the signal to travel. These are different from link bandwidth.

Example: sending 1,500 bytes on a 100 megabit/s link takes `1,500 × 8 / 100,000,000 = 0.00012 seconds`, or **0.12 ms**, of transmission time. If a signal travels 200 km at an assumed 200,000 km/s, propagation takes **1 ms one way**. This simplified example excludes other overhead and queues; actual RTT includes both directions and processing.

High bandwidth does not remove long-distance latency. With long RTTs, the amount of data that can be in flight matters: the **bandwidth-delay product** is link rate × RTT. At 100 megabits/s and 100 ms RTT, it is about 10 megabits, or 1.25 MB. This is a useful diagnostic estimate, not a guarantee of application throughput.

**Example:** If DNS works but TCP 443 times out, the name-to-address step succeeded; investigate the route, firewall, listener, load balancer, or return path. DNS success does not prove the application is reachable.

---

## 3. IP addresses, local networks, and gateways

### IPv4

An IPv4 address has four numbers from 0 to 255, for example `192.168.10.25`. An address alone does not tell you the whole network boundary: you also need a subnet mask or prefix, such as `192.168.10.25/24`.

Private IPv4 ranges commonly used inside organizations:

- `10.0.0.0/8`
- `172.16.0.0/12` — from `172.16.0.0` to `172.31.255.255`.
- `192.168.0.0/16`

Private addresses are not globally routed on the public internet. A host with a private IPv4 address normally needs a translation or proxy mechanism to access public IPv4 services. This general idea is different from the Azure **Private Endpoint** service discussed later. A **public IP** is globally routable in principle, but that does not mean a host is reachable: routes, firewalls, and an application listener also matter.

Special addresses worth recognizing:

- `127.0.0.1`: IPv4 loopback, meaning this same machine or network namespace.
- `169.254.0.0/16`: IPv4 link-local; an address here can indicate a DHCP problem, although link-local has legitimate uses.
- `100.64.0.0/10`: shared address space commonly used for carrier-grade NAT. It is not an RFC 1918 private range; include it in overlap checks when an ISP or another network uses it.
- `224.0.0.0/4`: IPv4 multicast; not ordinary unicast host addressing.
- `240.0.0.0/4`: reserved IPv4 space; do not assume it is generally usable for hosts.
- `255.255.255.255`: IPv4 limited broadcast on the local network.
- `0.0.0.0/0`: the IPv4 default route, matching all IPv4 destinations not matched by a more specific route.
- `0.0.0.0`: can mean an unspecified address or a server listening on all IPv4 interfaces, depending on context; it is not a normal remote destination.

### Same subnet versus another subnet

Suppose your laptop is `192.168.10.25/24` and the gateway is `192.168.10.1`.

- To reach `192.168.10.50`, the laptop normally sends directly on the local link after resolving its link-layer address with ARP.
- To reach `192.168.20.50` or an internet IP, it normally sends to the gateway. The destination IP remains the remote IP; the next-hop link-layer address is the gateway's.

The actual decision comes from the route table, including any more-specific routes; this example assumes ordinary local and default routes.

**ARP** maps a local IPv4 next hop to a MAC address. A **MAC address** is a link-layer address, not an internet-wide identity. A switch learns MAC addresses to forward frames within a local Ethernet network.

### IPv6 in plain language

IPv6 uses 128-bit addresses, for example `2001:db8:1234::10`; `::` compresses consecutive zero groups. `2001:db8::/32` is reserved for documentation examples. A common subnet prefix is `/64`, although provider and use-case rules vary.

- `::1` is loopback; `::/0` is the IPv6 default route.
- `fe80::/10` is link-local; `fc00::/7` is unique local address space.
- IPv6 uses Neighbor Discovery instead of IPv4 ARP and does not use IPv4-style broadcast.
- Dual-stack means IPv4 and IPv6 coexist. Test and secure **both** paths; IPv4 firewall rules and NAT do not automatically protect IPv6.
- IPv6 can use DHCPv6 and/or router advertisements/SLAAC depending on the network.

**Subdivision example:** A `/56` has eight fewer prefix bits than a `/64`, so it contains `2^8 = 256` distinct `/64` subnets. For `2001:db8:1234:1200::/56`, the first is `2001:db8:1234:1200::/64` and the last is `2001:db8:1234:12ff::/64`. This is a mathematical example, not a promise that a cloud provider allocates these sizes.

---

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

## 7. Routing, NAT, firewalls, and load balancers

### Routing

A route table says where to send packets for destination prefixes. The **longest matching prefix** wins among applicable routes; cloud providers also have their own route selection and precedence rules.

| Destination | Next hop | Example |
|---|---|---|
| `10.20.0.0/16` | Local network | A nearby workload. |
| `10.30.0.0/16` | VPN | A remote office or cloud network. |
| `0.0.0.0/0` | Internet gateway or other next hop | Anything without a more specific IPv4 route. |

A successful connection needs a forward **and** return path, plus permission at each relevant control point. Asymmetric routing can be problematic for stateful middleboxes.

### How routers learn paths

- **Static routes** are configured explicitly and are useful for simple, predictable paths, but changes require management.
- **Distance-vector** protocols exchange reachability information with neighbors; RIP is a classic example.
- **Link-state** protocols such as OSPF distribute topology information within a routing domain and calculate paths using a shortest-path algorithm.
- **BGP** exchanges reachability information between autonomous systems and is driven by routing policy as well as path attributes. It is common in internet and hybrid-cloud connectivity.

These are different ways to learn or select routes; forwarding still requires an appropriate route, next hop, return path, and permitted traffic. Protocol convergence and failure behavior depend on design and implementation.

### NAT

**Network address translation** changes addresses and sometimes ports. Source NAT often lets private IPv4 clients initiate outbound connections through a shared public address. Destination NAT or port forwarding maps an incoming address/port to a backend. NAT is not encryption and should not be treated as a complete firewall.

### Firewalls and security

Start with least privilege: permit only required sources, destinations, protocols, and ports. Know whether a rule affects inbound or outbound traffic, where it is applied, and whether it is stateful. Cloud firewalls and operating-system firewalls can both apply.

### Load balancers

A load balancer presents an entry point and forwards or proxies traffic to healthy backends. Layer 4 load balancing uses transport information; Layer 7 understands application protocols such as HTTP and can route by hostname or path. Details vary by product.

**Health checks** independently test backends; a backend can be running but considered unhealthy because of the wrong port, path, firewall, or response.

---

## 8. On-premises networking

An on-premises data center or office usually has physical switches, routers, firewalls, wireless access points, and servers. Virtual machines and virtual switches add software layers.

```mermaid
flowchart LR
    Laptop["Laptop"] --> AP["Wi-Fi access point"]
    AP --> Users["Access switch<br/>VLAN 10"]
    Server["Server"] --> Servers["Access switch<br/>VLAN 20"]
    Users --> Router["Router / firewall"]
    Servers --> Router
    Router --> Internet["Internet"]
    Router --> Hybrid["VPN or private circuit"]
    Hybrid --> Cloud["Cloud network"]
```

The router can connect the VLANs when routing and security rules permit.

- A **VLAN** logically separates Layer 2 networks on shared physical switching infrastructure. An access port typically carries one VLAN; a trunk can carry multiple tagged VLANs. Inter-VLAN traffic requires routing and is subject to firewall rules.
- **Site-to-site VPN** usually encrypts traffic over an existing IP network using IPsec. **Remote-access VPN** connects an individual user's device. Verify routes, encryption settings, DNS, and firewall rules.
- **Private connectivity** such as AWS Direct Connect, Azure ExpressRoute, or Google Cloud Interconnect provides dedicated or partner connectivity options. It is not automatically encrypted end-to-end; assess encryption separately.
- **BGP** exchanges routes between networks using autonomous systems. In hybrid networking it can advertise prefixes dynamically; confirm what is advertised and accepted.
- **MTU** is the maximum packet size for a link; tunnels add overhead. If small requests work but large transfers stall, investigate path MTU and blocked ICMP, not just bandwidth.
- **Redundancy** provides independent backup components or paths so a single failure need not cause an outage. A pair can be redundant, but check for shared dependencies in power, circuits, zones, routing, failover, and DNS.

**Switching and shared media:** Packet switching divides data into packets that share network capacity; circuit switching reserves a path or capacity for a session. Ethernet switches forward frames by MAC address, whereas routers forward IP packets between networks. Legacy shared Ethernet used collision detection (CSMA/CD); modern full-duplex switched Ethernet does not use it for normal operation. Wi-Fi uses collision-avoidance mechanisms instead. Detailed ALOHA and coding calculations are useful for academic exams but are a lower priority for everyday cloud design.

**Example hybrid flow:** An office client resolves `app.internal.example.com` to a cloud private IP → office route sends the cloud prefix over VPN → cloud route returns the office prefix over the tunnel → firewalls allow the application port → TLS and application authentication succeed.

---

## 9. Inspect networking on your own computer

Commands below are primarily read-only. Availability and output vary with OS version, permissions, VPN, and installed tools. Do not change firewall, routing, or DNS configuration on a managed device. Some requests can be logged by your employer or DNS provider.

### Windows: PowerShell

```powershell
ipconfig /all
Get-NetIPConfiguration
Get-NetRoute -AddressFamily IPv4
Get-DnsClientServerAddress
Resolve-DnsName example.com
Test-NetConnection example.com -Port 443
Get-NetTCPConnection -State Listen
tracert example.com
```

`Test-NetConnection` tests a TCP port, not HTTP or TLS correctness. `tracert` can show timeouts because intermediate routers may ignore probes.

### macOS: Terminal

```sh
ifconfig
route -n get default
netstat -rn
scutil --dns
nslookup example.com
curl -I --connect-timeout 5 https://example.com
lsof -nP -iTCP -sTCP:LISTEN
traceroute example.com
```

On macOS, `scutil --dns` is useful for VPN and per-domain DNS configurations; DNS tools may not always reproduce every application resolver behavior. Some `lsof` results may require elevated privileges.

### Linux: Terminal

```sh
ip address
ip route
ip -6 route
cat /etc/resolv.conf
resolvectl status
getent hosts example.com
curl -I --connect-timeout 5 https://example.com
ss -lnt
traceroute example.com
```

`resolvectl` requires a system using systemd-resolved; `traceroute` or `curl` may not be installed. Resolver configuration varies. `getent` follows the system's name-service configuration, which can include `/etc/hosts`.

### Mini-lab: explain your path

1. Find your active IPv4 address and prefix. Do not post the actual result publicly.
2. Find your default gateway and DNS servers.
3. Resolve `example.com`. Note whether there are A and/or AAAA answers.
4. Test HTTPS. A response header shows an HTTP server or intermediary responded; it does not identify every hop.
5. Write one sentence each: what DNS did, what the route did, and what TCP/TLS/HTTP did.

**Important:** Do not assume a failed `ping` means the service is down. Check the actual protocol and port. DNS records and HTTP response codes may change over time.

---

## 10. A common cloud vocabulary

The names differ, but the questions are similar:

| Concept | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual network | VPC | Virtual Network (VNet) | VPC network |
| Regional / zonal scope | VPC regional; subnet in one Availability Zone | VNet regional; subnet in that VNet, not tied to one zone | VPC global; subnet regional, can serve zones in its region |
| Instance-level / workload traffic controls | Security groups | Network security groups (subnet and/or NIC) | VPC firewall rules / firewall policies targeting workloads |
| Subnet-level stateless filter | Network ACL | No direct stateless equivalent; NSGs can protect subnets but are stateful | No direct one-to-one equivalent; VPC firewall is stateful |
| Private internet egress | NAT Gateway, among other options | NAT Gateway, among other options | Cloud NAT, among other options |
| Private service access | VPC endpoints / PrivateLink | Private Endpoint / Private Link | Private Service Connect and other private access options |
| Hybrid private connectivity | Direct Connect | ExpressRoute | Cloud Interconnect |
| Hybrid encrypted tunnel | Site-to-Site VPN | VPN Gateway | Cloud VPN |

These are conceptual comparisons, **not interchangeable feature sets**. Details, topology, billing, and service support differ.

In all clouds, separate four questions:

1. **Address:** Does the source and destination have an appropriate address?
2. **Route:** Is there a forward and return path?
3. **Policy:** Do cloud and host firewalls allow the flow?
4. **Application:** Is the service listening, healthy, and authenticated?

---

## 11. AWS VPC networking

### Build the mental model

An AWS VPC is regional and contains subnets, each in a single Availability Zone (AZ). Route tables control subnet forwarding. A subnet is commonly called **public** if its route table has a direct route to an Internet Gateway (IGW); internet communication for an instance additionally needs appropriate addressing and permissions. A private subnet has no direct route to an IGW.

```mermaid
flowchart LR
    subgraph VPC["AWS regional VPC: 10.40.0.0/16"]
        subgraph AZA["Availability Zone A"]
            AppA["Private app subnet<br/>10.40.11.0/24"]
            subgraph PublicA["Public subnet: 10.40.1.0/24"]
                NatA["NAT gateway A"]
            end
        end
        subgraph AZB["Availability Zone B"]
            AppB["Private app subnet<br/>10.40.12.0/24"]
            subgraph PublicB["Public subnet: 10.40.2.0/24"]
                NatB["NAT gateway B"]
            end
        end
    end
    AppA -->|"IPv4 default route"| NatA
    AppB -->|"IPv4 default route"| NatB
    NatA --> IGW["Internet Gateway"]
    NatB --> IGW
    IGW --> Internet["Internet"]
```

Arrows show the intended outbound IPv4 path; the Internet Gateway is attached to the VPC. Route tables and firewall permissions still need to be configured.

This is a conceptual multi-AZ design, not a deployment recipe. Add application and database subnets, routing, permissions, and resilience according to requirements. A NAT gateway provides outbound IPv4 translation for private workloads; it does not itself accept arbitrary unsolicited inbound connections to them. Multi-AZ egress design should avoid a single AZ dependency where availability requires it.

### Controls

- **Security groups** are stateful and apply to supported network interfaces/resources; return traffic for an allowed connection is tracked.
- **Network ACLs** apply at subnet boundaries and are stateless; permit required return traffic explicitly. Rule ordering matters.
- VPC peering requires appropriate routes and policies and is **not transitive**. Transit Gateway is a different hub option.
- **VPC endpoints** provide private connectivity to supported services; endpoint types and DNS behavior differ.
- IPv6 has its own routing and security requirements; IPv4 NAT does not govern IPv6 egress.

### AWS troubleshooting walkthrough

An EC2 instance in a private subnet cannot reach an approved public HTTPS endpoint:

1. Confirm DNS resolves the intended name and whether the client chooses IPv4 or IPv6.
2. For IPv4, inspect the subnet route table for a default route to the intended NAT gateway; verify the gateway's subnet route to the IGW and its configuration.
3. Inspect security-group egress, subnet network ACLs in both directions, and host firewall.
4. Test DNS, then TCP 443, then TLS/HTTP from the instance using approved tools.
5. Review relevant flow logs and NAT metrics. A log acceptance is not proof of application success.

---

## 12. Azure virtual networking

An Azure **VNet** is regional; its subnets belong to that VNet and are not restricted to a single availability zone. A VM's network interface gets an address from a subnet. Azure provides system routes; user-defined routes can direct selected traffic to a firewall or virtual appliance.

- **Network security groups (NSGs)** are stateful and can be associated with subnets and/or network interfaces. Evaluate effective rules and traffic direction; if controls exist at both levels, both must permit the flow.
- **Azure Firewall** and network virtual appliances can provide centralized inspection. Routing traffic through them requires appropriate routes and a viable return path.
- **VNet peering** connects VNets, but do not assume arbitrary transitive forwarding through a peered VNet. Check gateway transit and appliance routing requirements.
- **Private Endpoint** places a private IP in a VNet for access to a supported service. Private DNS is often essential; access policies and public endpoint settings remain separate considerations.
- Explicit outbound connectivity can use NAT Gateway or another supported method. For new VNets using API versions released after March 31, 2026, subnets default to private (`defaultOutboundAccess=false`); earlier API versions and existing networks can behave differently. Do not rely on implicit outbound access.

```mermaid
flowchart LR
    subgraph VNet["Azure regional VNet"]
        VM["Application VM"]
        Endpoint["Private Endpoint<br/>private IP"]
    end
    DNS["Private DNS"]
    Service["Supported Azure service"]
    VM -. "1. Resolve service name" .-> DNS
    DNS -. "2. Return private endpoint IP" .-> VM
    VM -->|"3. Connect to private IP"| Endpoint
    Endpoint -->|"Private Link"| Service
```

This is a simplified private-service path. DNS integration, endpoint approval, routes, NSGs, and service access settings must all be checked.

### Azure troubleshooting walkthrough

A VM cannot connect to a private database:

1. Resolve the database name from the VM; confirm it returns the intended private IP.
2. Inspect the VM's effective routes to that IP and the return path.
3. Inspect effective NSG rules at subnet and NIC, then host firewall and database access rules.
4. If an Azure Private Endpoint is involved, verify the endpoint connection state, subnet, DNS zone linkage, and DNS forwarding.
5. Use Azure Network Watcher tools and relevant logs where enabled. Finally verify database listener, TLS, and credentials.

---

## 13. Google Cloud VPC and subnet networking

Google Cloud is especially important to learn carefully because its scope differs from AWS:

- A **VPC network is global**; subnetworks are **regional**. VMs in different zones of the same region can use the same regional subnet.
- In **custom mode**, you choose the regions and CIDR ranges. **Auto mode** creates predefined regional subnets and automatically adds more as regions appear; evaluate overlaps before using it. Existing default networks may contain preconfigured firewall rules.
- Each IPv4 subnet has a **primary range**. Optional **secondary ranges** can serve uses such as GKE Pod and Service address allocation, depending on cluster configuration. All relevant ranges must be planned to avoid conflicts.
- VPC firewall rules and firewall policies control ingress and egress for applicable targets; priorities and policy evaluation order matter. Google Cloud has implied rules, but actual allowed traffic depends on all applicable rules, including preconfigured default-network rules and higher-level policies.
- **Cloud NAT** enables supported resources without external IPv4 addresses to initiate outbound access using translated addresses. It is not a general-purpose inbound proxy.
- **Private Google Access** and **Private Service Connect** address different private access needs; they are not synonyms for general internet NAT.
- **Shared VPC** lets a host project provide networking to authorized service projects; IAM, project boundaries, and ownership responsibilities matter.
- **Cloud Router** can exchange routes dynamically using BGP with supported hybrid connections. Google Cloud VPC peering is not a general transitive routing hub.

### Concrete GCP design example

```mermaid
flowchart TD
    subgraph VPC["Global custom-mode VPC: corp-learning"]
        subgraph Region1["Region: us-central1"]
            subgraph Subnet1["Regional subnet: 10.50.0.0/20"]
                VMA["VM A<br/>zone us-central1-a"]
                VMB["VM B<br/>zone us-central1-b"]
                Pods["Planned GKE Pod range<br/>10.60.0.0/16"]
                Services["Planned GKE Service range<br/>10.61.0.0/20"]
            end
        end
        subgraph Region2["Region: europe-west1"]
            Subnet2["Regional subnet<br/>10.50.16.0/20"]
        end
    end
```

The VPC itself does not need an AWS-style parent CIDR; these are example, non-overlapping subnet and planned GKE ranges. The diagram assumes GKE ranges associated with the first subnet; actual Service allocation depends on cluster configuration. The ranges must also not overlap connected on-premises or other cloud networks. Routes and firewall permissions still determine connectivity; range selection alone does not grant access. Check GKE's actual IP allocation mode and sizing requirements before deployment.

### GCP troubleshooting walkthrough

VM A cannot reach VM B on TCP 443:

1. Check both IP addresses, VPC/subnet membership, and whether the destination application listens on the expected interface and port.
2. Inspect applicable routes and firewall policies/rules for source egress and destination ingress. Check targets, priorities, and protocol/port.
3. Check OS firewalls on both VMs and the return path.
4. If using a name, compare DNS results to the intended private IP.
5. Use Connectivity Tests and VPC Flow Logs where enabled, then test the real application. Logs and simulations are evidence, not substitutes for checking application health.

---

## 14. Docker networking

A container has its own network namespace in common bridge configurations. Inside a container, `localhost` normally refers to that container, **not** your laptop or another container. Containers attached to the same user-defined bridge can resolve each other by container name.

```mermaid
flowchart LR
    Host["Laptop<br/>127.0.0.1:8080"] -->|"Published port: 8080 to 80"| Web["Web container<br/>port 80"]
    Web <--> Bridge["User-defined bridge network"]
    Bridge <--> Peer["Another container<br/>on the same network"]
```

The diagram illustrates a user-defined bridge; the lab below uses Docker's default bridge unless another network is specified. Port publishing is different from exposing a port in documentation. Binding to `127.0.0.1` limits the host-side IPv4 listener to localhost; omitting the host address can expose it on other host interfaces. Docker Desktop uses a VM/backend on macOS and Windows, so do not assume the container's internal IP is directly reachable from the host.

### Optional lab: local-only web container

Prerequisites: Docker installed and running, permission to pull the official `nginx` image, and no existing container named `network-guide-web`. Pulling an image requires network access and may be restricted by your organization.

```sh
docker run -d --name network-guide-web -p 127.0.0.1:8080:80 nginx
curl -I http://127.0.0.1:8080
docker port network-guide-web
docker logs network-guide-web
```

The HTTP response may vary by image version. Port 8080 on the host maps to port 80 in the container. Stop and remove **only this lab container** when finished:

```sh
docker stop network-guide-web
docker rm network-guide-web
```

If port 8080 is already occupied, use a different approved host port and update the curl URL. If image pull fails due to organizational policy, skip the lab; do not bypass restrictions.

---

## 15. Kubernetes networking

Kubernetes is an orchestration system. A **Pod** groups one or more containers that share a network namespace and IP. A **node** hosts Pods. The cluster network is typically implemented by a **CNI** plugin.

The Kubernetes networking model expects Pods to be able to communicate across nodes without NAT, subject to network policies and implementation. A Pod's IP can change when it is replaced, so clients normally use a **Service**, not a hard-coded Pod IP.

| Component | Purpose |
|---|---|
| Pod IP | Address of a particular Pod; usually ephemeral. |
| Service / ClusterIP | Stable virtual address and DNS name for selected backend Pods inside the cluster. |
| NodePort | Makes a Service available on a port on cluster nodes; reachability still depends on configuration and firewalls. |
| LoadBalancer Service | Requests an external load balancer when supported by the environment. |
| Ingress / Gateway API | HTTP-aware or more advanced entry routing, implemented by a compatible controller. |
| EndpointSlice | Lists Service backend endpoints and readiness information. |
| NetworkPolicy | Defines allowed Pod traffic; requires a network plugin that enforces it. |
| Cluster DNS | Resolves Service names such as `web.default.svc.cluster.local`. |

```mermaid
flowchart LR
    Client["External client"] --> Entry["Load balancer or gateway"]
    Entry --> Service["Kubernetes Service"]
    Service --> PodA["Ready Pod A"]
    Service --> PodB["Ready Pod B"]
    Endpoints["EndpointSlices<br/>backend information"] -. "inform routing" .-> Service
```

EndpointSlices describe the backend endpoints; they are not an extra hop that application packets pass through.

An Ingress resource alone does nothing without a suitable controller. A NetworkPolicy object alone does not enforce isolation if the network implementation does not support it. Default-deny policies must account for DNS and any other necessary egress.

### Read-only cluster inspection, only in an authorized cluster

```sh
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get services -A
kubectl get endpointslices -A
kubectl get networkpolicies -A
```

Access may be denied by RBAC; do not change contexts or policies without authorization. `kubectl` commands can reveal sensitive names and addresses.

### Kubernetes troubleshooting flow

1. Is the client using the correct Service name and namespace? Does DNS resolve it?
2. Does the Service selector match ready Pods? Inspect EndpointSlices, not just the Service object.
3. Do `port` and `targetPort` match the application listener? Is the app listening on an address reachable from the Pod network?
4. Do applicable NetworkPolicies, node/cloud firewalls, and routes permit the flow?
5. For external traffic, check the controller or load balancer, backend health, TLS, and cloud firewall.
6. In managed Kubernetes, verify Pod and Service IP allocation and exhaustion for the chosen networking mode.

---

## 16. A repeatable troubleshooting method

Use this sequence rather than changing random settings:

1. **Define the failure:** source, destination name/IP, protocol, port, time, expected result, and exact error. Is it all users or one location?
2. **Compare a working path:** same source or same destination, with minimal differences.
3. **Resolve the name:** which address and resolver? Is private DNS expected?
4. **Check addressing and routes:** source subnet, destination range, forward and return paths, next hops, VPN/peering, overlap.
5. **Check policy:** cloud rules, host firewalls, security appliances, Kubernetes policies, and direction. Identify where each rule applies.
6. **Test transport:** use the real destination and port. Timeout can indicate dropped traffic; connection refused often means an active rejection or no listener; neither is conclusive on its own.
7. **Check TLS and application:** certificate name/trust, load balancer health, HTTP status, credentials, application logs.
8. **Collect evidence:** timestamps and correlation IDs, approved flow logs, route/effective-rule tools, metrics, and relevant app logs. Avoid exposing sensitive data.
9. **Change one thing at a time:** follow change management, record the result, and roll back if needed.

### Common symptoms

| Symptom | First hypotheses, not a definitive diagnosis |
|---|---|
| Name fails but a known IP works | Resolver, record, private DNS zone, forwarding, or cache. |
| Name resolves but connection times out | Route, firewall drop, listener, load balancer health, or return path. |
| Connection refused | Listener absent or active rejection; inspect the endpoint. |
| TLS certificate error | Wrong hostname, trust chain, expiry, interception, or wrong backend. |
| Works locally but not remotely | Listener bound to loopback, routing, firewall, DNS, or NAT. |
| Small transfers work but large ones stall | MTU/path MTU issue among other possibilities. |
| Intermittent failure | Multiple DNS answers/backends, unhealthy AZ, timeouts, resource exhaustion, packet loss. |

---

## 17. Architect's design checklist

For each application, write down:

1. **Requirements:** users, locations, protocols, throughput, latency, availability, data sensitivity, and compliance.
2. **Inventory/IPAM:** existing office, data center, cloud, VPN, container, Pod, and Service ranges; growth and overlap.
3. **Topology:** regions, zones, VPC/VNet and subnet scope, ingress/egress, load balancers, DNS, hybrid links.
4. **Traffic matrix:** source → destination → protocol/port → business reason → owner. Include DNS, monitoring, updates, health checks, and return traffic.
5. **Security:** least privilege, segmentation, private endpoints, identity and authentication, encryption in transit, IPv4 and IPv6, administrative access.
6. **Resilience:** failure domains, multiple AZs, redundant VPN/circuits, failover and DNS, tested recovery objectives.
7. **Operations:** route/firewall ownership, flow logs, metrics, alerts, IP exhaustion, change process and troubleshooting runbook.
8. **Cost:** gateways, load balancers, public IPs, logs, cross-zone/region egress, private circuits, and idle resources. Check current prices.
9. **Validation:** test allowed and denied flows, DNS, failover, performance, and rollback in an approved environment.

**Example traffic matrix:**

| Source | Destination | Protocol / port | Reason |
|---|---|---|---|
| Users | Public application load balancer | TCP 443 | Access application |
| Load balancer | Application backends | TCP 8080 | Forward application requests and health checks |
| Application | Private database | TCP 5432 | Database queries |
| Application | Approved DNS resolver | UDP/TCP 53 | Name resolution |

The table expresses intent; actual source identities, return traffic, health-check sources, DNS architecture, and rules depend on the platform.

---

## 18. Practice questions

Try these before looking at the answers.

1. A laptop is `192.168.1.20/24`. Is `192.168.1.200` in the same subnet? Is `192.168.2.10`?
2. How many total addresses are in a `/26`? How many conventional IPv4 LAN host addresses?
3. What is the subnet and conventional usable host range for `10.10.10.130/26`?
4. Split `10.0.0.0/24` into two equal CIDR blocks.
5. A typical AWS or Azure `/24` reserves five IPv4 addresses. How many remain before other allocations?
6. What is the difference between a route and a firewall rule?
7. Why can a ping fail while HTTPS works?
8. What additional checks matter when an Azure Private Endpoint's name resolves to a public IP?
9. Does a Google Cloud VPC belong to one region? What about its subnets?
10. Is an AWS subnet shared across availability zones?
11. Does a Docker container's `localhost` normally refer to the host machine?
12. A Kubernetes Service exists, but it has no endpoints. What should you inspect?
13. If VPC A peers with B and B peers with C, can you assume A can reach C through B?
14. What are two reasons TCP 443 could work while HTTPS still fails?
15. What is the network and last address of `10.42.31.5/20`?
16. What are the conventional usable host counts for `/26`, `/27`, and `/28`?
17. Can `10.20.4.0/24` and `10.20.5.0/24` be summarized exactly as one prefix? Which one?
18. What is the wildcard mask corresponding to `255.255.255.192`?
19. How do TCP flow control and congestion control differ?
20. Does a CRC provide encryption or prove the sender's identity?
21. What is the transmission time for a 1,500-byte packet at 100 megabits/s, ignoring overhead?
22. Which is a link-state routing protocol: OSPF or RIP?
23. What is the network address of `192.168.10.70/27`?
24. How many `/64` subnets fit in an IPv6 `/56`?
25. Is `100.64.0.0/10` an RFC 1918 private range?
26. A token bucket refills at 2 tokens per second. How many tokens accumulate in 3 seconds if it starts empty and has room for them?

### Answers

1. `.200` is in the same `/24`; `192.168.2.10` is not.
2. 64 total; 62 conventional host addresses.
3. `10.10.10.128/26`; conventional hosts `10.10.10.129`–`10.10.10.190`; last address `.191`.
4. `10.0.0.0/25` and `10.0.0.128/25`.
5. 251.
6. A route selects a next hop for a destination; a firewall controls whether traffic is permitted.
7. ICMP may be blocked even though TCP 443 is permitted and the application works.
8. Check private DNS records and zone associations/forwarders, endpoint connection state, routes, and access policies.
9. The VPC is global; subnets are regional.
10. No. Each AWS subnet resides in one Availability Zone.
11. No; it normally refers to that container's network namespace.
12. Service selectors, Pod labels and readiness, EndpointSlices, and target ports.
13. No. Standard VPC peering is not generally transitive; use a supported transit architecture.
14. Certificate trust or hostname mismatch; TLS protocol/configuration failure. An HTTP/application failure can also occur after TLS succeeds.
15. Network `10.42.16.0/20`; last address `10.42.31.255`.
16. 62, 30, and 14 respectively; platform reservations can reduce these counts.
17. Yes: `10.20.4.0/23` covers exactly those two `/24` ranges.
18. `0.0.0.63`.
19. Flow control protects the receiver from a sender that is too fast; congestion control adjusts sending to network conditions.
20. No. A CRC detects some accidental errors, but does not encrypt data or authenticate the sender.
21. 0.12 ms: `1,500 × 8 / 100,000,000` seconds.
22. OSPF; RIP is a distance-vector protocol.
23. `192.168.10.64/27`; `70 AND 224 = 64` in the last octet.
24. 256: `2^(64 - 56)`.
25. No. It is shared address space commonly used for carrier-grade NAT.
26. 6 tokens, assuming no tokens are consumed and the bucket capacity is at least 6.

---

## 19. Twelve-week learning plan

Each week: read, draw, practice, explain the topic aloud, and record questions in your own notes. Repeat a week if needed.

| Week | Focus | Practice / deliverable |
|---|---|---|
| 1 | Sections 1–3: vocabulary, layers, IPv4, IPv6 | Draw your laptop-to-website path; explain IP, port, gateway, and DNS. |
| 2 | Section 4: CIDR, subnetting, and VLSM | Solve five `/24`–`/28` problems and the `/20` example by hand; check with an approved calculator and your PDFs. |
| 3 | Sections 5–6: DNS, DHCP, TCP/UDP, TLS | Resolve a name; explain the TCP handshake, flow versus congestion control, and what a certificate verifies. |
| 4 | Sections 7–8: routing, NAT, firewalls, on-premises | Draw two VLANs, a router, a firewall, and VPN; compare OSPF and BGP and write a four-row traffic matrix. |
| 5 | Section 9: OS tooling | Run the read-only lab on your available OS; learn equivalent commands on the others. |
| 6 | Sections 10–11: AWS | Diagram a two-AZ VPC and explain public vs private subnet and outbound NAT. |
| 7 | Section 12: Azure | Diagram VNet, subnets, NSGs, private endpoint, and DNS; trace a database connection. |
| 8 | Section 13: Google Cloud | Diagram global VPC and two regional subnets; distinguish primary and secondary ranges. |
| 9 | Section 14: Docker | Run the optional local lab if permitted; explain container localhost and port publishing. |
| 10 | Section 15: Kubernetes | Draw client → Service → EndpointSlice → Pod; explain NetworkPolicy enforcement. |
| 11 | Sections 16–17: troubleshooting and architecture | Work through DNS failure, route failure, firewall failure, and TLS failure as separate cases. |
| 12 | Capstone below | Present your diagram, IP plan, traffic matrix, security controls, failure modes, and cost assumptions. |

#### 1. Foundations: weeks 1–4

1. [TCP three-way handshake](https://www.packetswitch.co.uk/tcp-3way-handshake/) — after Section 6, explain SYN, SYN-ACK, and ACK. The article's everyday analogy is illustrative; the actual TCP handshake has three messages.
2. [What is a VLAN?](https://www.packetswitch.co.uk/what-is-a-vlan-and-how-does-it-work/) — after Section 8, draw two VLANs connected through a router or Layer 3 switch.
3. [What is a native VLAN?](https://www.packetswitch.co.uk/what-is-a-native-vlan-and-how-does-it-work/) — optional follow-up: distinguish tagged trunk traffic from untagged traffic.

**Checkpoint:** Explain why hosts on different subnets need routing and why a TCP connection needs an allowed return path.

#### 2. AWS networking: week 6

Follow the author's numbered series in order. The first three are the highest priority; the others add hybrid and multi-network architecture.

4. [AWS Networking Fundamentals (I)](https://www.packetswitch.co.uk/aws-networking-fundamentals-for-beginners/) — VPCs, subnets, and the basic architecture. **Membership.**
5. [NAT Gateway and private/public subnets (II)](https://www.packetswitch.co.uk/aws-nat-gateway-and-private-public-subnets/) — trace private IPv4 outbound traffic.
6. [Security groups, network ACLs, and network interfaces (III)](https://www.packetswitch.co.uk/aws-security-groups-nacl-and-eni/) — compare stateful and stateless controls.
7. [Site-to-Site VPN (IV)](https://www.packetswitch.co.uk/aws-site-to-site-vpn/) — trace the office-to-cloud path and its return route.
8. [VPC peering (V)](https://www.packetswitch.co.uk/aws-vpc-peering/) — learn routes and the non-transitive peering limitation.
9. [Transit Gateway introduction (VI)](https://www.packetswitch.co.uk/aws-transit-gateway-introduction/) — learn why a transit hub differs from simple peering. **Membership.**
10. [Transit Gateway VPN attachment (VII)](https://www.packetswitch.co.uk/aws-transit-gateway-vpn-attachment-and-resource-access-manager/) — optional hybrid-network follow-up.
11. [Transit Gateway peering attachments (VIII)](https://www.packetswitch.co.uk/aws-transit-gateway-peering-attachments-viii/) — optional multi-region follow-up.
12. [Direct Connect deep dive (IX)](https://www.packetswitch.co.uk/aws-direct-connect-technical-deep-dive/) — optional private-circuit follow-up; consider encryption separately.

**Checkpoint:** Draw two AWS availability zones, identify which subnets are public or private, and explain the route, firewall, and return path for one connection. If membership blocks the first article, start with [AWS networking essentials](https://aws.amazon.com/getting-started/aws-networking-essentials/) and this guide's Section 11.

#### 3. Docker: week 9

13. [Hello Docker](https://www.packetswitch.co.uk/docker-series/) — understand images, containers, and the Docker host.
14. [Running Docker on macOS](https://www.packetswitch.co.uk/docker-series-3-running-docker-on-macos/) — understand the Docker Desktop environment on your Mac.
15. [Docker networking: bridge, host, and none](https://www.packetswitch.co.uk/docker-series-networking-and-ip-addresses/) — compare the modes and trace host-to-container port publishing.
16. [Docker Compose](https://www.packetswitch.co.uk/docker-series-docker-compose/) — optional after the basics: understand how multiple services are described together.

**Checkpoint:** Explain why a container's `localhost` normally refers to itself and what `127.0.0.1:8080:80` means in the guide's lab. The article's `docker0` examples use a Linux host; do not assume the same interfaces are visible on macOS. Avoid its bulk container-removal command.

#### 4. Troubleshooting: week 11

17. [AWS VPC Flow Logs](https://www.packetswitch.co.uk/aws-vpc-flow-logs/) — understand what network logs can help investigate; consult current AWS documentation for current features and limits.
18. [tcpdump for network troubleshooting](https://www.packetswitch.co.uk/6-tcpdump-commands-for-network-troubleshooting/) — optional deeper practice. Capture only traffic you are authorized to inspect; packet captures can contain sensitive data.
19. [Palo Alto Firewall for absolute beginners](https://www.packetswitch.co.uk/palo-alto-firewall-for-absoulte-beginners/) — optional vendor-specific introduction after understanding general firewall concepts.

**Checkpoint:** Given a timeout, describe how DNS results, routes, firewall rules, flow logs, and application logs narrow down the cause.

#### 5. BGP and hybrid networking: after the core plan

20. [BGP introduction (I)](https://www.packetswitch.co.uk/bgp-introduction/) — prefixes, autonomous systems, and route exchange. **Membership.**
21. [BGP configuration example (II)](https://www.packetswitch.co.uk/bgp-configuration-example-ii/) — see a concrete configuration. **Membership.**
22. [BGP prefix advertisement (III)](https://www.packetswitch.co.uk/bgp-prefix-advertisement-iii/) — understand how a network announces destinations. **Membership.**
23. [BGP route withdrawal and updates (IV)](https://www.packetswitch.co.uk/bgp-route-withdrawal-updates/) — consider what happens when reachability changes.
24. [BGP path attributes (IX)](https://www.packetswitch.co.uk/bgp-path-attributes/) — optional advanced follow-up after the introductory posts. **Membership.**

### Other public and open learning resources


| Study stage | Resource | How to use it |
|---|---|---|
| Weeks 1–3 | [Microsoft Learn: Fundamentals of computer networking](https://learn.microsoft.com/en-us/training/modules/network-fundamentals/) | Start here for network devices, IP addresses, protocols, DNS, and ports. |
| Weeks 1–4 | [Cisco Networking Academy: Networking Basics](https://www.netacad.com/courses/networking-basics/1000?courseLang=en-US) | Follow the introductory course for structured practice; check registration requirements. |
| Weeks 1–4 and beyond | [An Introduction to Computer Networks](https://open.umn.edu/opentextbooks/formats/2154) | A free, open textbook with diagrams and exercises. Read introductory chapters first; later chapters are more advanced. |
| Week 6 | [AWS Networking Essentials](https://aws.amazon.com/getting-started/aws-networking-essentials/) | Review VPCs, subnetting, routing, and connectivity after the fundamentals. |
| Week 7 | [Microsoft Learn: Azure network foundation services](https://learn.microsoft.com/en-us/training/paths/intro-to-azure-network-foundation-services/) | Follow the modules on VNets, routing, connectivity, and monitoring. |
| Week 8 | [Google Cloud VPC overview](https://cloud.google.com/vpc/docs/vpc) and [subnets](https://cloud.google.com/vpc/docs/subnets) | Compare a global VPC and regional subnets to AWS and Azure. |
| Week 8, optional | [Google Skills: Networking in Google Cloud](https://www.skills.google/paths/31/course_templates/35) | A structured course with labs; verify account, subscription, and lab costs before starting. |
| Week 9 | [Docker bridge networking](https://docs.docker.com/engine/network/drivers/bridge/) | Reinforce bridge networks, container DNS, and published ports. |
| Week 10 | [Kubernetes tutorials](https://kubernetes.io/docs/tutorials/) and [Kubernetes networking](https://kubernetes.io/docs/concepts/services-networking/) | Start with Kubernetes Basics, then learn Pods, Services, and traffic paths. |
| Week 10, optional | [Kubernetes training](https://kubernetes.io/training/) | Find the free introductory course; certificates or other offerings may cost extra. |


---

## Supplement: additional network foundations

The [Computer Networks left-hand navigation](https://www.geeksforgeeks.org/computer-networks/basics-computer-networking/) includes topic articles, notes, interview material, and course pages. This guide compares their accessible topics with its existing coverage of subnetting, routing, ARP, TCP/UDP, ports, DNS/DHCP, firewalls, VLANs, cloud networking, and containers. The map below distinguishes existing coverage from concepts expanded here. Explanations and diagrams are original summaries; question banks and course promotions are not duplicated.

| Navigation area | Existing guide coverage | Expanded here |
|---|---|---|
| Network basics, types, devices, and topology | Sections 1 and 8 | Network scope, architectures, topologies, device roles, and the Internet path. |
| OSI/TCP-IP, physical, and data link | Section 2; link behavior in Sections 6 and 8 | Layer mapping, media, multiplexing, switching, and frame concepts. |
| Addressing and network layer | Sections 3, 4, and 7 | Address delivery types, legacy classes, IP control protocols, and packet fields. |
| Transport and application services | Sections 5 and 6 | SCTP, TCP teardown, service roles, email/MIME, and CDN flow. |
| Security, QoS, wireless, and cloud | Sections 7–15 | Defense-in-depth, encryption/authentication, QoS models, wireless families, and cloud patterns. |
| Notes, quizzes, interview questions, and courses | Sections 18–20 | Existing practice/resources remain the study aids; repeated question lists and course marketing are not copied as new theory. |

### Layer models and the Internet path

The OSI model is a teaching and troubleshooting framework. TCP/IP is the protocol suite used in real networks; its layers do not map perfectly onto OSI.

| OSI layer | Main idea | Common TCP/IP grouping |
|---|---|---|
| 7 Application | Network services used by applications | Application |
| 6 Presentation | Data representation, encoding, and transformations | Application or application libraries |
| 5 Session | Starting, coordinating, and ending conversations | Application or application libraries |
| 4 Transport | Process-to-process delivery, ports, reliability options | Transport |
| 3 Network | Logical addressing and routing between networks | Internet |
| 2 Data link | Frames and delivery on one link | Link / network access |
| 1 Physical | Signals, media, connectors, and bit transmission | Link / network access |

Some TCP/IP diagrams combine the bottom two layers into **Link**; five-layer teaching models separate Physical and Link. Treat this as a useful correspondence, not a strict one-to-one implementation rule.

```mermaid
flowchart TD
  A["OSI 7–5<br/>Application, presentation, session"] --> T["OSI 4<br/>Transport"]
  T --> N["OSI 3<br/>Network / Internet"]
  N --> L["OSI 2–1<br/>Data link and physical"]
  L --> M["TCP/IP link / network access"]
```

The Internet is a **network of networks**, not one centrally managed network. A home or campus LAN reaches an access ISP; ISPs exchange traffic directly at Internet exchange points (IXPs) or through transit/backbone providers; service networks, CDNs, and data centers connect at different points. Actual paths depend on routing policy and peering.

```mermaid
flowchart LR
  H["Home or campus host"] --> A["Access network / ISP"]
  A --> T["Transit or backbone"]
  A --> X["Internet exchange point"]
  T --> S["Service network"]
  X --> S
  S --> E["CDN edge or origin"]
```

### Network scope, architecture, and topology

**PAN, LAN, CAN, MAN, and WAN** roughly describe geographic scope; the boundaries are practical conventions, not strict size or speed limits. **Client-server** describes a service relationship in which a client requests work from a server. **Peer-to-peer (P2P)** allows endpoints to provide resources directly to one another; a system can combine both patterns.

In a two-tier client-server design, the client talks to a service directly; a three-tier design commonly puts an application/API tier between the client and data store. These are deployment patterns, not network protocols.

```mermaid
flowchart LR
  subgraph CS["Three-tier client-server"]
    C["Client"] --> A["Application or API"]
    A --> D["Data store"]
  end
  subgraph P2P["Peer-to-peer"]
    P1["Peer A"] <--> P2["Peer B"]
  end
```

| Scope | Typical reach | Example |
|---|---|---|
| PAN | Around one person | Phone and nearby headset. |
| LAN | A home, office, or building | Ethernet and Wi-Fi networks. |
| CAN | A campus or group of nearby buildings | University or enterprise campus. |
| MAN | A metropolitan area | A city-wide provider network. |
| WAN | Long distances across regions or countries | An enterprise WAN or the Internet. |

Networks can also be classified by delivery pattern: a **broadcast** link can deliver a transmission to all attached nodes, while **point-to-point** links connect pairs of nodes and may require forwarding across several hops. This classification is separate from geographic scope and topology.

**Topology** describes physical connections or logical data paths. A star is common in switched Ethernet, while mesh links can provide alternate paths. Bus and ring designs are useful to recognize conceptually; real deployments may combine patterns.

| Topology | Shape | Trade-off |
|---|---|---|
| Star | Endpoints connect to a central switch or access point. | Easy to extend and troubleshoot; the central device is important. |
| Mesh | Nodes have multiple interconnections. | Alternate paths improve resilience, at the cost of more links and complexity. |
| Bus / ring | Nodes share a backbone / form a loop. | Simple models for shared or cyclic paths; fault behavior depends on the technology. |
| Tree / hybrid | Multiple stars or other patterns are joined hierarchically. | Scales by levels, but depends on correct design and redundant uplinks. |

```mermaid
flowchart LR
  subgraph Star["Star topology"]
    SW["Switch"] --- A["Host A"]
    SW --- B["Host B"]
    SW --- C["Host C"]
  end
  subgraph Mesh["Partial mesh"]
    R1["Router 1"] --- R2["Router 2"]
    R2 --- R3["Router 3"]
    R1 --- R3
  end
```

Public/private access and intranet/extranet describe ownership or who is allowed to use a network, not its geographic size. An intranet serves an organization's internal users; an extranet grants selected external partners controlled access.

### Transmission media and direction

**Guided media** carry signals along a physical path; **unguided media** transmit through space. Choice depends on distance, capacity, interference, installation, mobility, and cost.

| Medium | Typical use or consideration |
|---|---|
| Twisted-pair copper | Common Ethernet cabling; practical distances and performance depend on cable category and installation. |
| Coaxial cable | Shielded copper used by some broadband and video access systems. |
| Optical fiber | Carries light; useful for high capacity and longer links, with transceivers and handling appropriate to the fiber type. |
| Radio, microwave, and infrared | Wireless links such as Wi-Fi, cellular, point-to-point radio, satellite, and short-range line-of-sight systems. |

The physical layer turns bits into electrical, optical, or radio signals and defines timing and interface characteristics. Ethernet is standardized in the IEEE 802.3 family; Wi-Fi uses IEEE 802.11. The physical details vary by amendment and deployment. **Multiplexing** lets multiple signals share a medium: FDM separates frequency bands, TDM assigns time slots, WDM uses light wavelengths in fiber, and code-division systems distinguish signals by codes. Multiplexing shares a link; switching forwards traffic toward destinations.

```mermaid
flowchart TD
  M["Transmission media"] --> G["Guided: follows a physical path"]
  M --> U["Unguided: travels through space"]
  G --> Cu["Copper: twisted pair or coax"]
  G --> F["Optical fiber"]
  U --> R["Radio: Wi-Fi or cellular"]
  U --> MW["Microwave: fixed or satellite links"]
  U --> IR["Infrared: short-range, often line of sight"]
```

Transmission **direction** is separate from the medium:

| Mode | Direction | Example |
|---|---|---|
| Simplex | One way only | A one-way sensor broadcast. |
| Half-duplex | Both ways, but not at the same time | A shared radio channel or walkie-talkie. |
| Full-duplex | Both ways at the same time | A switched Ethernet link. |

Attenuation weakens a signal; noise and interference can obscure it. Repeating or amplifying a signal does not recover information already lost, so link quality and error handling still matter.

### Device roles and the path through a network

| Device | Main job |
|---|---|
| Repeater / hub | Regenerates or repeats signals at the physical level; a hub sends received bits out to its other ports. Hubs are largely historical. |
| Bridge / switch | Forwards link-layer frames using MAC addresses. A switch is a multiport bridge; VLANs define separate Layer 2 broadcast domains. |
| Wireless access point | Connects Wi-Fi clients to a wired LAN, commonly by bridging at Layer 2. A home Wi-Fi router often combines an AP, switch, router, and firewall. |
| Router | Forwards IP packets between networks using a routing table and a next hop. |
| Brouter | A legacy term for a device combining bridge and router behavior; modern switches and routers usually provide these functions separately. |
| Modem | Adapts signaling to an access technology; the exact function depends on the medium and provider. |
| Firewall | Applies traffic policy. It can be a software feature or appliance and may inspect different protocol layers. |

A **gateway** can mean the next hop a host uses to leave its subnet (often a router), or a system that connects unlike protocols. Check the context rather than assuming it names one specific device.

At each routed hop, the IP packet is placed into a link-layer frame for that hop. The frame's MAC addresses normally change at the router; the packet's IP source and destination normally remain the same unless a function such as NAT changes them.

```mermaid
flowchart LR
  A["Host A"] -->|"Frame to gateway MAC<br/>IP packet: A to B"| R["Router"]
  R -->|"New frame for next link<br/>same IP packet"| N["Next-hop network"]
  N --> B["Host B"]
```

### Link protocols and switching

The data-link layer provides **node-to-node** delivery on one link. Its **MAC** functions govern link addressing and access to a shared medium; **LLC** is a useful model for services offered upward, though real standards organize these functions differently. Framing, error detection, and link-level flow control are link-protocol responsibilities.

**How a switch learns:** A switch records a frame's source MAC address and incoming port in a table for that VLAN. If the destination is known, it forwards the frame to the matching port; if it is an unknown unicast, it floods the frame to other eligible ports in the same VLAN. A reply lets the switch learn the other host's location. Entries age out, and broadcasts are also flooded within the VLAN.

```mermaid
flowchart LR
  A["Host A"] -->|"Frame: A to B"| S["Switch: learn A on port 1"]
  S -->|"B unknown: flood in VLAN"| B["Host B"]
  S -->|"Flood to other eligible port"| C["Host C"]
  B -->|"Reply: learn B on port 2"| S
  S -->|"Later A-to-B frames: port 2"| B
```

Redundant switch links can form **Layer 2 loops**, causing repeated broadcasts and unstable MAC-table entries. Spanning Tree Protocol (STP) prevents loops by placing selected redundant ports in a non-forwarding state; a topology change can activate an alternate path. VLANs and STP must be configured consistently across switches.

| Switching approach | How it works | Trade-off |
|---|---|---|
| Circuit | Reserves a path or capacity for a session. | Predictable resources, but reserved capacity may sit idle. |
| Message | Stores and forwards a whole message at each intermediate node. | No dedicated circuit, but large messages need storage and can add delay. |
| Packet | Splits data into packets that share links with other traffic. | Efficient sharing and flexible routing; delay and loss can vary with congestion. |

IP networks primarily use packet switching. **Packet switching is not the same as Ethernet switching:** Ethernet switches forward frames within a LAN; routers forward IP packets between networks. FDM/TDM/WDM are multiplexing methods, while packet switching shares capacity dynamically.

**Flooding** forwards copies of a packet over multiple eligible links; it can help with discovery but may create duplicates and excess traffic. Ordinary routing instead selects a next hop from a route table. Circuit, message, and packet switching describe different forwarding/resource models; none is a synonym for routing.

```mermaid
flowchart LR
  A["Data stream A"] --> M["Multiplexer"]
  B["Data stream B"] --> M
  M --> L["Shared physical link"]
  L --> D["Demultiplexer"]
  D --> A2["Receiver A"]
  D --> B2["Receiver B"]
```

### Frames, IP packets, and network-layer control

| Unit | Addressing / purpose |
|---|---|
| Ethernet frame | Uses source and destination MAC addresses for delivery on one local link; an optional VLAN tag identifies a VLAN, and an FCS detects many frame errors. |
| IP packet | Uses source and destination IP addresses for delivery across networks. Routers make forwarding decisions from the destination prefix. |
| TCP segment / UDP datagram | Uses port numbers to identify transport endpoints on a host. |

**Framing** marks where a link-layer frame begins and ends; protocols use techniques such as length fields or delimiters. Some delimiter-based protocols use **byte stuffing** or **bit stuffing** so data cannot be mistaken for a frame boundary; the receiver removes the inserted escape bytes or bits. Error detection can identify corruption, while retransmission and link-level flow control are protocol-dependent. Some full-duplex protocols **piggyback** an acknowledgment onto a data frame traveling in the reverse direction, avoiding a separate acknowledgment frame when practical.

An IPv4 header carries control information as well as addresses. Important fields to recognize include:

- **Source and destination:** the IP endpoints for the packet.
- **Version and header length:** identify the IP version and IPv4 header size.
- **TTL:** reduced by each router; when it reaches zero the packet is discarded, helping prevent endless loops.
- **Protocol:** identifies the next payload, such as TCP, UDP, or ICMP.
- **Total length and fragmentation fields:** describe the packet size and, when needed, its fragments.
- **Header checksum:** detects errors in the IPv4 header, not the whole payload.
- **DSCP/ECN:** can mark traffic class and congestion information; markings only help when the network honors them.

IPv6 has a different, simplified base header and uses a hop limit instead of TTL. IPv6 routers do not fragment packets in transit.

**Path MTU discovery** helps a sender find a packet size that can travel across the entire route. In IPv4, a router that cannot forward a packet with the "don't fragment" bit set can return an ICMP fragmentation-needed message; in IPv6, a router can return an ICMPv6 packet-too-big message. The sender can then reduce packet size. Filtering these messages can produce a path-MTU black hole, where small packets work but larger transfers stall. Packetization-layer discovery is another approach when supported.

Address delivery types are also useful to distinguish:

| Type | Meaning |
|---|---|
| Unicast | One sender to one destination. |
| Broadcast | One sender to all nodes on an IPv4 broadcast domain; IPv6 does not use broadcast. |
| Multicast | One sender to members of a group; IPv4 uses `224.0.0.0/4`, and IPv6 uses `ff00::/8`. |
| Anycast | The same address is assigned at multiple locations; routing delivers traffic to one selected instance, often a nearby one. |

Keep related control functions distinct: **ARP** resolves a local IPv4 next hop to a link-layer address; **ICMP** carries network diagnostics and error messages; **IGMP** manages IPv4 multicast group membership; and routing protocols such as **RIP, OSPF, and BGP** exchange reachability information used to build routes. **RARP** is a historical way to discover an IPv4 address from a link-layer address and has largely been superseded by BOOTP/DHCP. A router then forwards packets using its installed routes.

The IPv4 multicast range lets senders address groups rather than every host. Receivers join or leave groups; IGMP helps IPv4 routers track membership on a local network. IPv6 uses multicast and Neighbor Discovery instead of broadcast and ARP; Multicast Listener Discovery (MLD) handles IPv6 multicast membership.

Classful addressing is historical, not a current subnetting method:

| Class | Historical first-octet range | Default prefix | Note |
|---|---:|---:|---|
| A | 1–126 | `/8` | `0/8` and `127/8` have special purposes. |
| B | 128–191 | `/16` | Fixed class boundary. |
| C | 192–223 | `/24` | Fixed class boundary. |
| D | 224–239 | None | Multicast. |
| E | 240–255 | None | Reserved/experimental; not ordinary host allocation. |

Modern networks use **CIDR**, where the prefix length—not an address class—defines the network boundary. Route lookup normally chooses the most-specific matching prefix; forwarding and routing protocols are related but distinct jobs.

### Upper-layer concepts and network services

The OSI **session** and **presentation** layers are useful ways to discuss conversations, data representation, compression, and cryptographic protection. They are not usually separate boxes in a modern TCP/IP implementation; applications and libraries provide these functions. SSL is obsolete; use current TLS implementations instead. PPTP is also obsolete and should not be chosen for new secure VPNs.

The **Internet** is the interconnected network infrastructure; the **World Wide Web (WWW)** is one service that uses it, commonly through HTTP(S). Email is another service. MIME labels the type and encoding of content in a message; it is not itself a mail-delivery transport protocol.

Transport protocols provide different trade-offs:

| Protocol | Service model | Good first mental model |
|---|---|---|
| TCP | Connection-oriented, ordered byte stream with retransmission, flow control, and congestion control. | Reliable stream; application messages need their own framing. |
| UDP | Connectionless datagrams with ports and a checksum, but no built-in ordering or retransmission. | Small, low-overhead messages; the application handles any needed reliability. |
| SCTP | Message-oriented transport with features such as multistreaming and multihoming. | A specialized alternative, not a drop-in replacement for TCP or UDP. |

UDP's header is eight bytes: source port, destination port, length, and checksum. TCP closes each direction independently; a simplified graceful close uses FIN/ACK exchanges, while RST resets a connection. `TIME_WAIT` lets the active closer handle delayed segments and retransmission of the final acknowledgment.

Common TCP flags worth recognizing are **SYN** (start/synchronize), **ACK** (acknowledge), **FIN** (orderly close of one direction), and **RST** (reset). These flags are part of TCP behavior; they do not mean the same thing as application-level success or failure.

```mermaid
sequenceDiagram
  participant A as Host A
  participant B as Host B
  A->>B: FIN
  B-->>A: ACK
  B->>A: FIN
  A-->>B: ACK
  Note over A,B: Each direction closes independently
```

Application protocols define the messages and services applications use:

| Protocol | Typical role |
|---|---|
| DNS / DHCP | Resolve names / provide network configuration. |
| HTTP(S) | Exchange web requests and responses. |
| SMTP / IMAP / POP3 | Send mail / access or retrieve mail. |
| SSH | Secure remote shell and related administration. |
| NTP / SNMP | Synchronize clocks / monitor and manage network devices. |
| LDAP / MQTT / SIP | Query directory services / exchange lightweight publish-subscribe messages / signal real-time sessions. |
| NFS / TFTP | Share files on managed networks / provide simple file transfer in constrained environments. |

Telnet and traditional FTP can expose credentials or content without additional protection; do not treat them as secure by default. TFTP has few built-in protections and belongs only in controlled designs. SFTP is a different file-transfer protocol that runs over SSH. MIME describes message content and multipart boundaries, while SMTP, IMAP, and POP3 perform mail transport or access functions. Legacy services such as IRC, NNTP, LPD, and X display are useful to recognize when encountered, but are not core protocols for a new beginner network.

**Example email journey:** A mail client submits a message to its outgoing mail service, commonly using authenticated SMTP submission on TCP 587. The sending server looks up the recipient domain's DNS **MX records** to find mail exchangers, then typically transfers the message to a recipient server using SMTP on TCP 25. The recipient reads it through IMAP, POP3, or webmail. TLS use and enforcement depend on the servers and their configuration; SMTP alone does not guarantee end-to-end encryption.

```mermaid
sequenceDiagram
  participant Sender as Sender's mail client
  participant Out as Sending mail server
  participant DNS as DNS
  participant In as Recipient mail server
  participant Reader as Recipient's mail client
  Sender->>Out: Submit message using SMTP
  Out->>DNS: Look up recipient domain MX records
  DNS-->>Out: Mail exchanger names
  Out->>In: Transfer message using SMTP
  Reader->>In: Access mail using IMAP or POP3
  In-->>Reader: Message
```

**HTTP versions:** HTTP/1.1 and HTTP/2 commonly use TCP; HTTP/2 can multiplex multiple requests over one connection, although loss in TCP can delay delivery across its streams. HTTP/3 uses QUIC over UDP, with independent stream delivery and integrated TLS 1.3. All three use HTTP request and response semantics; actual protocol selection depends on client, server, and network support.

A **content delivery network (CDN)** caches eligible content at distributed edge locations. DNS or anycast may direct a client toward an edge; a cache hit is served there, while a miss may be fetched from the origin. Exact selection and cache behavior depend on the CDN and configuration.

```mermaid
flowchart LR
  U["User's browser"] --> D["DNS / edge selection"]
  D --> E["Nearby CDN edge"]
  U -->|"Content request"| E
  E -->|"Cache hit"| U
  E -->|"Cache miss"| O["Origin server"]
  O --> E
```

### Quality of service, security, and wireless

**Quality of service (QoS)** manages traffic when network resources are constrained. Useful measures include throughput, latency, jitter (variation in delay), and packet loss. Classification, queues, scheduling, and shaping can prioritize traffic, but QoS cannot create capacity or replace application-level resilience.

Two common QoS approaches are **Integrated Services (IntServ)**, which can reserve resources per flow and therefore requires flow state, and **Differentiated Services (DiffServ)**, which marks traffic into classes for aggregate treatment. A marking is only a request: every relevant device must be configured to honor it.

Audio/video calls are sensitive to latency, jitter, and loss; bulk file transfer is usually more tolerant of delay. QoS can classify and queue these flows differently, but congestion control, sufficient capacity, and application adaptation still matter.

Authentication verifies an identity; authorization decides what that identity may do; encryption protects data confidentiality. Multi-factor authentication combines different evidence types, such as something known, possessed, or inherent; two passwords alone are not two different factors. **MAC filtering** can help organize a small allow-list, but MAC addresses can be observed or spoofed, so it is not a substitute for strong Wi-Fi authentication and encryption.

Encryption commonly uses **symmetric keys** for efficient bulk protection and **public-key cryptography** for functions such as authentication and establishing shared keys. TLS combines cryptographic mechanisms; certificates and correct hostname validation matter. Network security is defense in depth: physical safeguards, identity and access policy, segmentation, firewalls, endpoint protection, monitoring, and tested response all have different roles.

| Firewall style | Basic idea |
|---|---|
| Stateless packet filter | Evaluates each packet against rules without tracking a connection. |
| Stateful firewall | Tracks connection state to make return-traffic decisions. |
| Application proxy / gateway | Terminates or intermediates application traffic and can apply application-aware policy. |
| Host firewall | Applies policy on an individual endpoint; complements network controls. |

These are broad patterns; products can combine them. A firewall is one control, not a substitute for identity security, patching, segmentation, backups, and monitoring.

```mermaid
flowchart LR
  U["User or device"] --> I["Identity and authentication"]
  I --> N["Network access and segmentation"]
  N --> F["Firewall and service policy"]
  F --> W["Workload"]
  W -. "Logs and alerts" .-> O["Operations and monitoring"]
```

Wi-Fi (IEEE 802.11) provides local wireless networking, Bluetooth commonly connects nearby personal devices, and cellular systems provide wide-area mobile access. All share finite radio spectrum and can be affected by distance, obstacles, interference, and congestion.

Common Wi-Fi generation labels map to IEEE amendments: Wi-Fi 4 is 802.11n, Wi-Fi 5 is 802.11ac, Wi-Fi 6/6E is 802.11ax, and Wi-Fi 7 is 802.11be. 6E extends Wi-Fi 6 operation into 6 GHz where permitted. Actual bands, channel widths, and features require compatible devices and vary by region; advertised maximum speeds are not a promise of user throughput.

| Wireless family | Typical role |
|---|---|
| Wi-Fi | Local-area access; 2.4, 5, and 6 GHz availability and behavior depend on device, region, and standard generation. |
| Bluetooth Classic | Short-range links, including many audio connections; devices can form small piconets. |
| Bluetooth Low Energy (BLE) | Short-range, lower-duty-cycle links for peripherals and sensors; deployments can use star or mesh patterns. |
| Cellular generations | 0G is an informal label for pre-cellular mobile radio; 1G introduced analog cellular voice; 2G digitized voice and messaging; 3G expanded mobile data; 4G brought broad IP-based mobile broadband; 5G adds newer radio and service capabilities. Actual performance depends on spectrum, coverage, device, and deployment. |

In classic Bluetooth, a **piconet** is a small group organized around a coordinating device; interconnected piconets are sometimes called a **scatternet**.

Single-cloud, multicloud, and hybrid-cloud describe deployment scope: one cloud provider, multiple providers, or a mix of cloud and on-premises environments. They are architecture choices, not guarantees of resilience; identity, routing, DNS, security, and operational ownership still need to work across boundaries.

#### Quick self-check

1. What changes when a router forwards a packet to the next link: the IP packet, the link-layer frame, or both?
2. Which address delivery type targets a group, and which targets one selected instance among several?
3. How do TCP, UDP, and SCTP differ at a high level?
4. What do jitter and packet loss tell you that bandwidth alone does not?
5. Why is a MAC allow-list not strong authentication?

**Answers:** 1. Normally the frame changes while the IP packet is forwarded unchanged, except when NAT or another middlebox modifies it. 2. Multicast targets a group; anycast routes to one selected instance. 3. TCP is an ordered reliable byte stream, UDP provides datagrams without built-in reliability, and SCTP is a message-oriented transport with multistreaming/multihoming features. 4. They describe delay variation and missing packets, which matter for real-time quality. 5. A MAC address can be observed and spoofed.

---

## 20. Official references and further study

Read the relevant page after each section; start with the overview, not every linked page.

- [AWS networking essentials](https://aws.amazon.com/getting-started/aws-networking-essentials/)
- [AWS VPC subnet sizing and reservations](https://docs.aws.amazon.com/vpc/latest/userguide/subnet-sizing.html)
- [AWS VPC peering](https://docs.aws.amazon.com/vpc/latest/peering/vpc-peering-basics.html)
- [Azure virtual networks](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
- [Azure subnet IP reservations](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/private-ip-addresses)
- [Azure default outbound access](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/default-outbound-access)
- [Google Cloud VPC networks](https://cloud.google.com/vpc/docs/vpc)
- [Google Cloud subnets and IP ranges](https://cloud.google.com/vpc/docs/subnets)
- [Google Cloud firewall policies and rules](https://cloud.google.com/firewall/docs/firewall-policies-overview)
- [GKE networking fundamentals](https://cloud.google.com/kubernetes-engine/docs/learn/learn-gke-net-fundamentals)
- [Docker bridge networking](https://docs.docker.com/engine/network/drivers/bridge/)
- [Kubernetes services and networking](https://kubernetes.io/docs/concepts/services-networking/)
- [Kubernetes NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
