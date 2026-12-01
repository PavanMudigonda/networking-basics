# Network fundamentals

[← Guide contents](../README.md)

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
