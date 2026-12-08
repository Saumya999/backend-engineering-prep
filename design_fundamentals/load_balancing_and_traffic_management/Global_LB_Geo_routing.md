# Global Load Balancing (GSLB) & Geo-Routing

---

## 1. Executive Summary & Core Concepts

In distributed systems, a single data center (DC) or availability zone (AZ) cannot serve a global user base efficiently due to the **speed of light** and **single points of failure (SPOF)**. **Global Server Load Balancing (GSLB)** and **Geo-Routing** solve this by distributing traffic across multiple geographically dispersed Points of Presence (PoPs) and Regions.

### Core Goals:
1. **Minimize Latency:** Route users to the closest or fastest edge/origin server.
2. **Maximize Availability & Resiliency:** Automatically reroute traffic if an entire AWS/GCP region or undersea fiber cable goes down.
3. **Regulatory Compliance (Data Sovereignty):** Enforce rules like GDPR (EU user data stays in Frankfurt) or CCPA.
4. **Load Shedding & Throttling:** Absorb DDoS attacks at the edge and prevent cascading failures across regions.

---

## 2. End-to-End Global Traffic Architecture

Below is the standard multi-tier global routing architecture combining **BGP Anycast** at the network edge, **GeoDNS** for dynamic traffic steering, and **Regional L7 Load Balancers** for application routing.

```
                         [ Global Users ]
                        /       |        \
             (US-West) /     (EU-Central) \ (AP-South)
                      v         v          v
        +--------------------------------------------------+
        |         TIER 1: DNS & BGP Anycast Edge           |
        |  (Cloudflare / AWS Route53 / Akamai / Fastly)    |
        |  - Same Anycast IP: 192.0.2.1 advertised globally|
        |  - TLS Termination (0-RTT / TLS 1.3)             |
        |  - L3/L4 DDoS Mitigation & Edge Rate Limiting    |
        +--------------------------------------------------+
               /                |                 \
     (Private Backbone) (Private Backbone) (Private Backbone)
             /                  |                   \
            v                   v                    v
+-------------------+ +-------------------+ +-------------------+
|  REGION: US-WEST  | | REGION: EU-CENT   | | REGION: AP-SOUTH  |
| +---------------+ | | +---------------+ | | +---------------+ |
| | Regional L7 LB| | | | Regional L7 LB| | | | Regional L7 LB| |
| | (Envoy / ALB) | | | | (Envoy / ALB) | | | | (Envoy / ALB) | |
| +---------------+ | | +---------------+ | | +---------------+ |
|    /         \    | |    /         \    | |    /         \    |
| [App 1]   [App 2] | | [App 1]   [App 2] | | [App 1]   [App 2] |
|    \         /    | |    \         /    | |    \         /    |
|  [Regional DB/Cache]| | [Regional DB/Cache]| | [Regional DB/Cache]|
+-------------------+ +-------------------+ +-------------------+
            \                   |                   /
             +------> [ Cross-Region Sync ] <------+
                     (Spanner / CockroachDB / Kafka)
```

---

## 3. Deep Dive: Routing Mechanisms & Critical Design Choices

In a system design interview, you must choose *how* a user resolves and connects to your infrastructure. Here are the critical architectural decisions:

### Choice 1: GeoDNS vs. BGP Anycast

| Dimension | GeoDNS (Unicast) | BGP Anycast |
| :--- | :--- | :--- |
| **Mechanism** | Authoritative DNS inspects client IP (via EDNS0) and returns a region-specific IP. | Multiple global PoPs advertise the *exact same IP prefix* via Border Gateway Protocol (BGP). |
| **Routing Metric** | Geographic proximity, latency tables, or weighted capacity. | BGP AS-Path length (network hops), not necessarily physical distance or server load. |
| **Failover Speed** | Slow ($30\text{s}$ to $5\text{ mins}$) due to DNS TTL caching by ISPs. | Near-instant ($1\text{s}$ to $10\text{s}$) via BGP route withdrawal. |
| **Statefulness** | High; deterministic IP per region. Great for long-lived TCP/WebSockets. | Low; route flaps mid-connection can reset TCP streams (mitigated by ECMP/Consistent Hashing). |
| **DDoS Resilience** | Vulnerable; attacks target a single regional IP. | Extremely high; attack traffic is naturally absorbed by the nearest PoPs. |

* **Interview Answer / Verdict:** Use a **Hybrid Approach**. Terminate TCP/TLS at the Edge using **BGP Anycast** (e.g., Cloudflare/CloudFront) for instant failover, DDoS absorption, and fast TLS handshakes. From the Edge PoP, route over a private backbone to your Regional Origin using **Latency-based DNS / Service Discovery**.

---

### Choice 2: Routing Policy (Geolocation vs. Geoproximity vs. Latency-Based)

1. **Geolocation Routing:** Maps IP blocks to political boundaries (Country/State).
    * *Use Case:* GDPR compliance (EU IPs *must* hit `eu-central-1`), licensing restrictions (Netflix regional catalogs).
2. **Latency-Based Routing (LBR):** Routes based on active RTT (Round-Trip Time) measurements between ISP resolvers and cloud regions.
    * *Use Case:* Gaming, real-time bidding, API gateways where political borders don't matter.
3. **Geoproximity Routing (with Bias):** Routes based on physical coordinates + an artificial weight ($\text{Bias}$).
    * *Formula:* $\text{Effective Distance} = \text{Actual Distance} \times (1 - \frac{\text{Bias}}{100})$
    * *Use Case:* Shifting traffic away from an overloaded region (e.g., setting $\text{Bias} = -50$ shrinks a region's geographic footprint without taking it offline).

---

### Choice 3: Client-Side vs. Server-Side Global Load Balancing

* **Server-Side (DNS + Edge Proxy):** Standard for web/mobile apps. Clients are dumb; infrastructure handles routing.
* **Client-Side (gRPC / Envoy xDS):** Fat clients receive a dynamic list of regional endpoints and weights from a global Control Plane.
    * *Pros:* Zero extra network hop; client knows exact client-to-server latency; client-side circuit breaking.
    * *Cons:* Complex SDK maintenance; security risk exposing internal topology; slow rollout of routing logic changes.
    * *Verdict:* Use **Server-Side** for public external traffic; use **Client-Side (xDS)** for internal microservice-to-microservice cross-region calls.

---

### Choice 4: State & Session Stickiness Across Regions

* **Stateless (JWT / Token-based):** Any region can authenticate and process requests.
    * *Pros:* Trivial cross-region failover.
    * *Cons:* Token revocation requires a globally replicated cache (e.g., Redis Enterprise).
* **Stateful / Geo-Pinned (e.g., Chat, Multiplayer Gaming, Shopping Cart):** User is pinned to a "Home Region" via a Geo-Router lookup table.
    * *Verdict:* Store a lightweight **Global Routing Directory** (e.g., `UserID -> HomeRegion`) replicated globally via DynamoDB Global Tables or Google Spanner. Edge PoPs inspect the JWT/Cookie and proxy the request over the private backbone to the Home Region.

---

## 4. Numerical Analysis & Back-of-the-Envelope Calculations

Interviewers love concrete math to justify architectural choices.

### A. Speed of Light & Latency Physics
Light travels in vacuum at $c \approx 300,000\text{ km/s}$. In fiber optic glass (refractive index $n \approx 1.5$), speed drops to:
$$v_{\text{fiber}} = \frac{c}{1.5} \approx 200,000\text{ km/s} = 200\text{ km/ms}$$

* **Scenario:** User in **Mumbai, India** connecting to **US-East (Virginia, USA)**.
    * Great-circle distance $\approx 13,000\text{ km}$.
    * Fiber routing overhead (non-straight undersea cables, router hops) $\approx 1.4\times \implies 18,200\text{ km}$.
    * One-way propagation delay: $\frac{18,200\text{ km}}{200\text{ km/ms}} = 91\text{ ms}$.
    * **Minimum Physical RTT:** $91\text{ ms} \times 2 = \mathbf{182\text{ ms}}$.
* **Handshake Impact:**
    * TCP 3-way handshake ($1\text{ RTT}$) + TLS 1.3 handshake ($1\text{ RTT}$) + HTTP Request ($1\text{ RTT}$) = $3\text{ RTTs}$.
    * **Without Edge Termination:** $3 \times 182\text{ ms} = \mathbf{546\text{ ms}}$ just to get the first byte!
    * **With Local Edge PoP in Mumbai ($RTT_{\text{edge}} = 10\text{ ms}$) + Persistent Connection Pool to US-East:**
        * TCP + TLS happens locally: $2 \times 10\text{ ms} = 20\text{ ms}$.
        * HTTP request travels over pre-warmed connection to US-East: $182\text{ ms}$.
        * **Total Latency:** $20\text{ ms} + 182\text{ ms} = \mathbf{202\text{ ms}}$ (**$63\%$ latency reduction**).

### B. DNS TTL vs. Failover Impact Calculation
Suppose your system handles **$100,000\text{ RPS}$** globally, evenly split across 4 regions ($25,000\text{ RPS}$ per region).
* **Scenario:** `us-east-1` suffers a total outage.
* **With $\text{TTL} = 300\text{s}$ (5 minutes):**
    * Assuming uniform cache expiration, traffic drains linearly over $300\text{s}$.
    * Average failed RPS during window = $\frac{25,000}{2} = 12,500\text{ RPS}$.
    * **Total Dropped Requests:** $12,500\text{ RPS} \times 300\text{s} = \mathbf{3,750,000\text{ failed requests}}$.
* **With $\text{TTL} = 30\text{s}$:**
    * **Total Dropped Requests:** $12,500\text{ RPS} \times 30\text{s} = \mathbf{375,000\text{ failed requests}}$ ($10\times$ improvement).
* **Trade-off Calculation (DNS Cost & Query Load):**
    * At $\text{TTL} = 300\text{s}$, assuming $10\text{M}$ active ISP resolvers/clients, DNS QPS $\approx \frac{10\text{M}}{300} \approx 33,333\text{ QPS}$.
    * At $\text{TTL} = 30\text{s}$, DNS QPS jumps $10\times$ to $\mathbf{333,333\text{ QPS}}$. At AWS Route53 pricing ($\approx \$0.40$ per million queries), monthly cost rises from $\$345\text{/mo}$ to $\$3,450\text{/mo}$—a negligible price for saving $3.37\text{M}$ requests per outage.

### C. Regional Capacity Planning (N+1 / N+2 Redundancy)
If you have $N$ regions handling peak load $L$:
* **Formula for Regional Target Utilization ($U_{\text{target}}$) to survive $k$ region failures:**
  $$U_{\text{target}} = \frac{N - k}{N}$$
* **Example:** $N = 3$ regions (US, EU, APAC). Total global peak = $300,000\text{ RPS}$ ($100k$ per region).
    * To survive $k = 1$ regional blackout without auto-scaling lag:
    * $U_{\text{target}} = \frac{3 - 1}{3} = \mathbf{66.7\%}$.
    * Each region must be provisioned for $\frac{100,000}{0.667} = \mathbf{150,000\text{ RPS}}$ capacity (i.e., $50\%$ headroom).

---

## 5. Robustness, Resiliency & Throttling Strategies

When one region dies, its traffic floods surviving regions. Without safeguards, this causes a **Cascading Regional Meltdown**.

### 1. Adaptive Load Shedding & Throttling
* **Edge Token Bucket (Distributed Rate Limiting):**
    * Enforce coarse rate limits at Edge PoPs (e.g., $100\text{ req/min}$ per IP) using local memory + asynchronous gossip/Redis sync.
* **Priority-Based Load Shedding:**
    * Tag every request at the Edge with a criticality header: `X-Priority: CRITICAL | HIGH | BEST_EFFORT`.
    * *Example (E-commerce):* `POST /checkout` = `CRITICAL`; `GET /product` = `HIGH`; `GET /recommendations` = `BEST_EFFORT`.
    * If a surviving region's CPU $> 80\%$ or p99 latency $> 500\text{ms}$, Regional L7 LBs immediately drop `BEST_EFFORT` requests with `HTTP 503` + `Retry-After` header.

### 2. Circuit Breaking & Outlier Detection
* **Active Health Checks (Control Plane):** GSLB probes `/healthz` from multiple global vantage points every $5\text{s}$. Must require $M\text{-of-}N$ failures (e.g., 3 out of 5 probes fail) before marking a region unhealthy to avoid **Split-Brain / False Positives** caused by a localized network blip.
* **Passive Health Checks (Data Plane):** Edge Envoy proxies monitor real user traffic. If $5xx$ error rate to `eu-west-1` exceeds $5\%$ over a $10\text{s}$ rolling window, the Edge trips a **Circuit Breaker** and immediately diverts $50\%$ of traffic to `eu-central-1` without waiting for DNS TTLs.

### 3. Avoiding "Thundering Herd" on Recovery
When a dead region comes back online, its caches (Redis/Memcached) are **cold**.
* **Slow Start (Warm-up Mode):** Regional L7 LBs and GSLB ramp traffic linearly from $0\%$ to $100\%$ over $5\text{–}10\text{ minutes}$ using weighted routing:
  $$W(t) = W_{\max} \times \min\left(1, \frac{t}{T_{\text{warmup}}}\right)$$

---

## 6. Pros & Cons Matrix of Architectural Choices

| Architectural Choice | Pros | Cons |
| :--- | :--- | :--- |
| **Low DNS TTL ($10\text{s} - 30\text{s}$)** | Fast failover; granular traffic shifting. | Higher DNS query costs; increased latency due to frequent cache misses; rogue ISPs ignore TTLs $< 30\text{s}$. |
| **BGP Anycast at Edge** | Sub-second failover; massive DDoS absorption; single global IP simplifies config. | Vulnerable to BGP route flaps resetting long-lived TCP/gRPC connections; ISP peering quirks can route users sub-optimally. |
| **Active-Active Multi-Region** | Zero RTO (Recovery Time Objective); highest resource utilization; lowest latency globally. | Complex distributed data consistency (CAP theorem); conflict resolution (CRDTs / Last-Write-Wins); high cross-region egress costs. |
| **Active-Passive (DR)** | Simple data consistency (single primary DB); zero write conflicts. | High RTO ($5\text{–}30\text{ mins}$); idle standby hardware wastes money; standby DB often fails during untested failover. |
| **Private Cloud Backbone** (e.g., AWS Global Accelerator, Google Premium Tier) | Predictable low latency; avoids congested public internet hops; faster TCP window scaling. | Significantly higher bandwidth cost per GB compared to public internet transit. |

---

## 7. Real-World Case Studies

### 1. Netflix (Zuul + AWS Route53 + Eureka)
* **Architecture:** Netflix runs Active-Active across 3 AWS regions (`us-east-1`, `us-west-2`, `eu-west-1`).
* **How they route:**
    1. **GeoDNS (Route53)** routes users to the nearest region.
    2. **Smart Routing at Edge (Zuul):** If a user in Europe hits `us-east-1` due to a stale ISP DNS cache, Netflix's edge proxy inspects the user's account metadata and seamlessly proxies the control-plane traffic to `eu-west-1`.
    3. **Chaos Kong:** Netflix regularly simulates an entire AWS region failure in production, evacuating millions of users within ~6 minutes by updating Route53 weights and draining regional connections.

### 2. Cloudflare (100% BGP Anycast + Unimog)
* **Architecture:** Operates in $300+$ cities globally. Every data center advertises the exact same Anycast IP ranges.
* **How they solve Anycast TCP Resets & Overload:**
    * BGP doesn't know if a PoP's CPUs are at $100\%$. Cloudflare built **Unimog** (an L4 load balancer running on every edge server).
    * If a PoP in Frankfurt becomes overloaded, Unimog encapsulates incoming packets (using IPIP/GRE) and forwards them over Cloudflare's private backbone to an underutilized PoP in Amsterdam, maintaining TCP connection state seamlessly.

### 3. Uber (Multi-Region Active-Active Dispatch)
* **Problem:** Real-time driver/rider matching requires low latency and strict regional state consistency (two drivers cannot claim the same ride).
* **Solution:** Geo-sharded architecture using **Google S2 Geometry** (dividing the globe into hexagonal/quadtree cells). Cities are mapped to specific home regions. Global L7 edge proxies route all requests for a given city's S2 cells to its designated active region, failing over to a backup region via dynamic control-plane config if health checks fail.

---

## 8. System Design Interview Checklist (Cheat Sheet)

When asked to design a global system in an interview, mention these 5 points proactively:
1. **Terminate TLS at the Edge** via BGP Anycast to save $2\text{ RTTs}$ of handshake latency.
2. **Use EDNS0 Client Subnet (ECS)** in GeoDNS so public DNS resolvers (like `8.8.8.8`) pass the user's actual `/24` subnet instead of the resolver's IP.
3. **Separate Control Plane from Data Plane:** Never rely solely on DNS for failover; use Edge L7 health checks and circuit breakers for sub-second rerouting.
4. **Provision $N+1$ Headroom:** Explicitly calculate regional spare capacity ($\frac{N-1}{N}$) so surviving regions don't collapse during a failover event.
5. **Address Data Sovereignty & CAP Theorem:** Clarify whether user data is geo-pinned (GDPR) or globally replicated, and how write conflicts are resolved.