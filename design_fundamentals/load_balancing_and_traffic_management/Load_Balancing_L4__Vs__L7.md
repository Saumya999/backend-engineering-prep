# Load Balancing (L4 vs. L7)

A comprehensive guide tailored for **System Design Interviews**, covering architecture, packet-level mechanics, capacity planning math, resiliency patterns, and critical trade-off decisions.

---

## 1. Core Concepts & OSI Model Context

Load balancing distributes incoming network traffic across a group of backend servers (also known as a server farm or server pool) to ensure no single server bears too much demand.

```
+-------------------------------------------------------------------+
|                        OSI MODEL CONTEXT                          |
+-------------------------------------------------------------------+
| Layer 7: Application  | HTTP/HTTPS, gRPC, WebSockets, DNS         | <-- L7 LB (Smart, Content-Aware)
| Layer 6: Presentation | SSL/TLS Encryption/Decryption             |
| Layer 5: Session      | Session establishment & termination       |
+-------------------------------------------------------------------+
| Layer 4: Transport    | TCP, UDP, Ports (e.g., :80, :443)         | <-- L4 LB (Fast, Packet-Aware)
| Layer 3: Network      | IP Addresses (IPv4, IPv6), Routing        |
+-------------------------------------------------------------------+
```

### Layer 4 (Transport Layer) Load Balancing
* **Mechanism:** Operates at the TCP/UDP packet level. It makes routing decisions based purely on **Network Information**: Source IP, Source Port, Destination IP, and Destination Port.
* **Connection Handling:** Acts as a packet forwarder (via NAT, DSR - Direct Server Return, or IP Tunneling). It does **not** terminate the TCP connection (in DSR/NAT modes) or inspect the payload. A single TCP connection exists from the client to the backend server, passing *through* the L4 LB.
* **Statefulness:** Maintains a connection tracking table (`conntrack`) mapping the 5-tuple `(Protocol, Src IP, Src Port, Dst IP, Dst Port)` to a specific backend IP so all packets of a TCP stream go to the same server.

### Layer 7 (Application Layer) Load Balancing
* **Mechanism:** Operates at the application protocol level (HTTP/1.1, HTTP/2, HTTP/3, gRPC). It inspects the **Application Payload**: URL paths (`/api/v1/users`), HTTP headers (`Host`, `User-Agent`, `Authorization`), cookies, and message bodies.
* **Connection Handling:** Acts as a **Reverse Proxy**. It terminates the client's TCP/TLS connection, decrypts the payload, parses the HTTP request, makes a routing decision, and establishes a *new* (or pooled) TCP connection to the chosen backend server.
* **Statefulness:** Fully buffers and understands application sessions, allowing intelligent multiplexing (e.g., HTTP/2 on frontend, HTTP/1.1 on backend).

---

## 2. Architecture Diagrams

### A. Layer 4 Architecture (Direct Server Return - DSR Mode)
*DSR solves the asymmetric bandwidth bottleneck where response traffic (e.g., video streaming) is much larger than request traffic.*

```
                    [ Client ]
                    (IP: 1.1.1.1)
                       |      ^
      1. SYN/Request   |      | 4. Direct Response
     (Dst: VIP 10.0.0.1)      | (Src: VIP 10.0.0.1)
                       v      |
             +-------------------+
             |   L4 Load Balancer| (VIP: 10.0.0.1)
             |  (NAT / MAC Swap) |
             +-------------------+
                       |
      2. Forward Packet| (Dst MAC changed to Backend A, IP stays VIP)
                       v
             +-------------------+
             |  Backend Server A | (Has VIP 10.0.0.1 on Loopback lo0)
             +-------------------+
```
* **Flow:** Client sends request to Virtual IP (VIP). L4 LB rewrites the destination MAC address to Backend A and forwards it. Backend A processes it and replies *directly* to the Client using the VIP as the source IP, completely bypassing the L4 LB on the return path.

### B. Layer 7 Architecture (Reverse Proxy / TLS Termination)

```
                    [ Client ]
                        |
          1. TCP Handshake + TLS 1.3
             GET /payments/checkout
                        v
             +--------------------+
             |  L7 Load Balancer  | <--- Terminates TLS & Inspects HTTP Headers
             | (e.g., Envoy/NGINX)|
             +--------------------+
                /              \
  2a. Pool Conn/                \ 2b. Pool Conn
     (/users) /                  \ (/payments)
             v                    v
   +-----------------+  +------------------+
   | User Service    |  | Payment Service  |
   | (HTTP/1.1)      |  | (gRPC)           |
   +-----------------+  +------------------+
```

### C. Hybrid Tiered Architecture (Industry Standard: AWS ALB + NLB, Cloudflare, Google Maglev + Envoy)
*In massive-scale systems, you rarely choose "either/or." You combine both.*

```
   [ Internet Traffic ]
            |
            v
   +-----------------+
   |  Anycast DNS /  | (BGP Routing to closest Edge PoP)
   |   Edge Routers  |
   +-----------------+
            |
            v
   +-----------------+
   |   L4 LB Tier    | (Stateless/Maglev/NLB) -> Absorbs DDoS, millions of PPS,
   | (Packet Router) |    distributes TCP flows evenly across L7 fleet.
   +-----------------+
            |
            v
   +-----------------+
   |   L7 LB Tier    | (Envoy / HAProxy / ALB) -> TLS Termination, WAF,
   | (Reverse Proxy) |    Rate Limiting, Microservice Path Routing.
   +-----------------+
         /     \
        v       v
   [Svc A]     [Svc B]
```

---

## 3. Numerical Analysis & Capacity Planning Calculations

In an interview, backing up your choice with back-of-the-envelope math distinguishes a Senior/Staff engineer.

### Scenario: Designing a High-Throughput API Gateway
* **Assumptions:**
    * Peak Traffic: $100,000\text{ Requests Per Second (RPS)}$.
    * Average Request Payload: $2\text{ KB}$.
    * Average Response Payload: $10\text{ KB}$.
    * Average TLS Handshake CPU cost: $\approx 1\text{ ms}$ of CPU time (RSA-2048/ECDSA) per new connection.
    * Average L4 Packet Forwarding CPU cost: $\approx 0.005\text{ ms}$ ($5\ \mu\text{s}$).

#### 1. Bandwidth Calculation
$$\text{Ingress Bandwidth} = 100,000\text{ RPS} \times 2\text{ KB} = 200,000\text{ KB/s} \approx 200\text{ MB/s} = 1.6\text{ Gbps}$$
$$\text{Egress Bandwidth} = 100,000\text{ RPS} \times 10\text{ KB} = 1,000,000\text{ KB/s} \approx 1\text{ GB/s} = 8.0\text{ Gbps}$$
* **Design Takeaway:** Total throughput is $9.6\text{ Gbps}$. A standard $10\text{ Gbps}$ NIC on a single L7 LB is saturated at $\approx 96\%$ capacity!
    * **If using L7:** You need at least **2 to 3 L7 nodes** just to handle the network NIC bandwidth (accounting for $50\%$ headroom for failover).
    * **If using L4 with DSR:** The L4 LB only handles Ingress ($1.6\text{ Gbps}$). Egress ($8.0\text{ Gbps}$) bypasses the LB entirely, easily fitting on a single $10\text{ Gbps}$ L4 node.

#### 2. Compute (CPU) & Connection Math (L4 vs. L7)
Suppose $20\%$ of requests establish a *new* TLS connection ($20,000\text{ new connections/sec}$):
* **L7 CPU Requirement for TLS Termination:**
  $$\text{CPU Time/sec} = 20,000\text{ handshakes} \times 1\text{ ms} = 20,000\text{ ms} = 20\text{ CPU-seconds/sec}$$
  You need **20 dedicated CPU cores** just for TLS handshakes! Adding HTTP parsing, header routing, and logging ($\approx 0.2\text{ ms/req}$):
  $$100,000\text{ RPS} \times 0.2\text{ ms} = 20\text{ CPU-seconds/sec}$$
  **Total L7 Fleet:** Minimum $40\text{ vCPUs}$ (e.g., $6 \times 8\text{-vCPU}$ instances at $80\%$ utilization).
* **L4 CPU Requirement (Packet Forwarding):**
  Assume $1\text{ request} = 3\text{ packets}$ (SYN, Data, ACK) and $1\text{ response} = 8\text{ packets}$ ($10\text{ KB} / 1.46\text{ KB MSS}$).
  $$\text{Total Packets Per Second (PPS)} = 100,000 \times (3 + 8) = 1.1\text{ Million PPS}$$
  $$\text{CPU Time/sec} = 1,100,000\text{ packets} \times 0.005\text{ ms} = 5.5\text{ CPU-seconds/sec}$$
  **Total L4 Fleet:** Minimum $6\text{ vCPUs}$ (using kernel-bypass like DPDK/XDP, a single 8-core machine can handle $10\text{M+ PPS}$).

#### 3. Latency Impact Calculation
* **L4 Latency Overhead:** Packet header rewrite takes **$\approx 10 - 50\ \mu\text{s}$ ($0.01 - 0.05\text{ ms}$)**. Negligible.
* **L7 Latency Overhead:**
    1. TCP 3-way handshake ($1\text{ RTT}$) + TLS 1.3 handshake ($1\text{ RTT}$) = $2\text{ RTT}$ saved if terminated close to the user (Edge).
    2. Internal processing (buffering, regex path matching, connection pool checkout) = **$\approx 1 - 5\text{ ms}$**.
    * *Crucial Insight:* Even though L7 adds $1-5\text{ ms}$ of compute latency, terminating TLS at an edge L7 LB **reduces overall user latency** when clients are geographically far from backend servers. Why? Because a $100\text{ ms}$ RTT from New York to Frankfurt means a TCP+TLS handshake takes $200\text{ ms}$. Terminating TLS at a New York Edge L7 LB ($10\text{ ms}$ RTT) and using warm, persistent connections over a private backbone to Frankfurt saves $\approx 180\text{ ms}$!

#### 4. Memory Calculation for Connection Tracking (`conntrack`)
* Each TCP connection state entry in an L4 LB takes $\approx 300\text{ bytes}$.
* For $10,000,000$ ($10\text{M}$) concurrent persistent connections (e.g., WhatsApp/IoT):
  $$\text{Memory} = 10^7 \times 300\text{ bytes} = 3\text{ GB RAM}$$
* In an L7 LB, two TCP sockets are held open per client (client-facing + backend-facing) plus read/write buffers (default $\approx 16\text{ KB}$ per socket):
  $$\text{Memory} = 10^7 \times (16\text{ KB} + 16\text{ KB}) \approx 320\text{ GB RAM}$$
  *(This mathematically proves why L7 LBs struggle with millions of idle/long-lived connections compared to L4).*

---

## 4. Critical Design Choices & Interview Q&A

### Choice 1: Which Load Balancing Algorithm to use?
* **Answer:** Use **Power of Two Choices (P2C) with Least Connections** for L7, and **Consistent Hashing (Maglev)** for L4.
* **Why:**
    * *Round Robin* fails when request costs vary wildly (e.g., `/login` takes $5\text{ ms}$, `/generate-report` takes $5\text{ seconds}$). One server gets stuck with heavy requests.
    * *Pure Least Connections* causes a "thundering herd" problem when a new, empty server boots up—all LBs simultaneously flood it with traffic until it crashes.
    * *P2C (Power of Two Choices)* picks two random backends and routes to the one with fewer active connections. It achieves near-optimal load distribution with $O(1)$ complexity and avoids thundering herds.

### Choice 2: Where should TLS Termination happen?
* **Answer:** Terminate TLS at the **L7 Load Balancer**, and use **mTLS (Mutual TLS)** between the L7 LB and backend services if inside a zero-trust VPC.
* **Why:** Offloads heavy asymmetric cryptography from application servers, enables L7 HTTP header inspection/WAF, and allows centralized SSL certificate management.

### Choice 3: How to handle Long-Lived Connections (WebSockets / gRPC streams)?
* **Answer:** Use **L4 Load Balancing** (or L7 with explicit connection draining/ping-pong heartbeats), and **do not** rely on DNS-based load balancing for scaling.
* **Why:** Because WebSockets are persistent, adding new backend servers won't shift existing load. You must either use an L4 LB with Least Connections for *new* connections, or actively force clients to reconnect with exponential jitter when rebalancing.

### Choice 4: How to ensure High Availability of the Load Balancer itself?
* **Answer:** Never deploy a single LB. Use **Active-Active clusters** fronted by **Anycast BGP** (at the edge) or **ECMP (Equal-Cost Multi-Path)** routing (inside the data center), paired with **Consistent Hashing** so if an L4 node dies, surviving L4 nodes still route existing TCP flows to the exact same backend server without breaking TCP connections!

---

## 5. Pros & Cons Comparison Matrix

| Dimension | Layer 4 (Transport) Load Balancer | Layer 7 (Application) Load Balancer |
| :--- | :--- | :--- |
| **Throughput & PPS** | **Pro:** Ultra-high (Millions of PPS); operates at kernel/NIC speed. | **Con:** Lower throughput; bottlenecked by CPU (TLS/HTTP parsing) and RAM. |
| **Latency** | **Pro:** Sub-millisecond ($< 0.1\text{ ms}$) packet forwarding overhead. | **Con:** Higher compute overhead ($1 - 5\text{ ms}$) due to buffering & inspection. |
| **Routing Intelligence** | **Con:** Blind to content. Can only route by IP/Port. | **Pro:** Smart routing by URL path, headers, cookies, JWT claims, gRPC methods. |
| **Security & WAF** | **Con:** Only basic SYN-flood / IP blocklist protection. | **Pro:** Full Web Application Firewall (WAF), SQLi/XSS inspection, TLS termination. |
| **Caching & Compression** | **Con:** Impossible (cannot read payload). | **Pro:** Can cache static assets, compress responses (Gzip/Brotli), and deduplicate. |
| **Connection Efficiency** | **Con:** 1:1 mapping of client TCP connections to backend TCP connections. | **Pro:** Connection multiplexing (terminates $100\text{k}$ client conns, pools into $1\text{k}$ backend conns). |
| **Protocol Support** | **Pro:** Protocol-agnostic (works for MySQL, Redis, Kafka, Custom TCP/UDP). | **Con:** Restricted to supported app protocols (HTTP/1.1, HTTP/2, gRPC, WebSockets). |

---

## 6. Throttling, Robustness, & Resiliency Patterns

In system design interviews, you must explain how your LB protects the system when things go wrong.

### 1. Throttling & Rate Limiting (L7 Specialty)
* **Local vs. Distributed Rate Limiting:**
    * *Local (In-Memory on LB):* Zero network latency, uses Token Bucket algorithm. Good for protecting against sudden single-node spikes, but inaccurate across a fleet of $50$ LBs.
    * *Distributed (LB + Redis):* Accurate global limits (e.g., $100\text{ req/min}$ per API key), adds $\approx 1-2\text{ ms}$ Redis RTT. *Optimization:* LBs fetch quotas in batches (e.g., grab $10$ tokens at a time from Redis) to reduce Redis load by $90\%$.
* **Load Shedding (Prioritization):** When backend CPU hits $90\%$, the L7 LB inspects custom headers (e.g., `X-Priority: critical` for `/checkout` vs. `X-Priority: low` for `/recommendations`) and immediately drops low-priority traffic with `HTTP 503 Service Unavailable`.

### 2. Robustness & Health Checks
* **Passive Health Checks (Outlier Detection):** Instead of waiting $10\text{ seconds}$ for a synthetic `/health` ping to fail, the L7 LB monitors live traffic. If a backend returns three `5xx` errors or TCP timeouts within $5\text{ seconds}$, the LB immediately ejects it from the pool for $30\text{ seconds}$.
* **Active Health Checks:** Deep health checks (`/healthz`) verify downstream dependencies (DB/Cache connectivity), whereas shallow checks (`/ping`) only verify the web server process is alive. *Rule of thumb:* Use shallow checks for LB routing to avoid cascading failures if a shared DB blips; use deep checks for alerting.

### 3. Resiliency Patterns
* **Retries with Exponential Backoff & Jitter:** L7 LBs can transparently retry idempotent requests (`GET`, `PUT`) on a different backend if the first fails. **Mandatory rule:** Configure a *Retry Budget* (e.g., max $10\%$ of total traffic can be retries) to prevent a retry storm from DDoS-ing a recovering service.
* **Connection Draining (Graceful Shutdown):** During deployments, the LB stops sending *new* requests to a terminating backend, waits up to `drain_timeout` (e.g., $30\text{s}$) for in-flight requests to finish, and then closes the connection.
* **Slowloris Protection:** L7 LBs buffer the entire HTTP request headers/body before forwarding to the backend. This prevents malicious slow clients from tying up expensive application worker threads.

---

## 7. Real-World Industry Examples

1. **Google (Maglev + GFE):**
    * **Maglev (L4):** Software-based distributed L4 load balancer using ECMP and Consistent Hashing. Handles millions of packets per second and ensures TCP connection affinity even when Maglev nodes fail or scale.
    * **Google Front End - GFE (L7):** Sits behind Maglev, terminates TLS/QUIC (HTTP/3), applies DDoS/WAF policies, and routes traffic globally over Google's private fiber network.
2. **AWS (NLB vs. ALB):**
    * **Network Load Balancer (NLB - L4):** Built on AWS Hyperplane; handles millions of RPS with ultra-low latency ($\approx 100\ \mu\text{s}$), preserves client source IP natively, and supports static/Elastic IPs. Used for gaming, IoT, and fronting L7 proxies.
    * **Application Load Balancer (ALB - L7):** Deeply integrated with AWS WAF, Cognito authentication, path/host-based routing, and AWS Lambda targets.
3. **Netflix (Zuul / Envoy):**
    * Uses AWS NLB (L4) at the ingress to distribute raw TCP streams to an auto-scaling fleet of **Zuul / Envoy (L7)** proxies. Zuul handles adaptive concurrency limits, dynamic routing for A/B testing, and chaos engineering fault injection.
4. **Cloudflare (Unimog + Pingora):**
    * **Unimog (L4):** Built on Linux XDP/eBPF, routes packets across servers within an edge data center to balance CPU and network load dynamically.
    * **Pingora (L7):** Rust-based reverse proxy handling over $40\text{ million}$ requests per second, chosen over NGINX to eliminate memory safety issues and reduce CPU/memory overhead via multi-threaded connection pooling.

---

## 8. Interview Cheat Sheet: Quick Decision Framework

When the interviewer asks *"Which load balancer would you put here?"*, follow this checklist:

1. **At the absolute front door of a global, high-scale system?**
   $\rightarrow$ **Both (Tiered):** L4 (Maglev/NLB) for DDoS absorption & packet distribution $\rightarrow$ L7 (Envoy/ALB) for TLS & API routing.
2. **In front of Stateful/Non-HTTP infrastructure (Databases, Kafka, Redis, Gaming UDP)?**
   $\rightarrow$ **L4 Load Balancer** (L7 doesn't speak custom binary protocols efficiently).
3. **Between internal Microservices (Service-to-Service / Service Mesh)?**
   $\rightarrow$ **L7 Load Balancer** (Client-side via Envoy sidecar or gRPC look-aside LB) for retries, circuit breaking, mTLS, and canary deployments.
4. **Video Streaming / Large File Downloads?**
   $\rightarrow$ **L4 Load Balancer with Direct Server Return (DSR)** so massive egress bandwidth bypasses the LB completely.