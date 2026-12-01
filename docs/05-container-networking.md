# Container networking

[← Guide contents](../README.md)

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
