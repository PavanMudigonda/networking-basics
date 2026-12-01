# Practice and learning

[← Guide contents](../README.md)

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
