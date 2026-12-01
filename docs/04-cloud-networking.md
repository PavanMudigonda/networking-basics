# Cloud networking

[← Guide contents](../README.md)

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
