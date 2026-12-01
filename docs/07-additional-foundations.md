# Additional network foundations

[← Guide contents](../README.md)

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
