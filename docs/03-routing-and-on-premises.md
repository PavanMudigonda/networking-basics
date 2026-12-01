# Routing and on-premises

[← Guide contents](../README.md)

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
