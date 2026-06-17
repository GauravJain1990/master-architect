# System Design Curriculum
> Master the framework first, then the building blocks, then full designs.
> Source: ByteByteGo + system-design-101 + SYSTEM_DESIGN_INTERVIEW.md

---

## The RESHADED Framework
> Use this on every system design problem. Never skip a section.

```
R — Requirements        (functional + non-functional, 5 min)
E — Estimation          (scale: QPS, storage, bandwidth, 5 min)
S — Storage Schema      (data model, DB choice, 5 min)
H — High-Level Design   (components + data flow diagram, 10 min)
A — APIs                (key endpoints + contracts, 5 min)
D — Deep Dives          (bottlenecks + solutions, 15 min)
E — Edge Cases          (failures, retries, consistency, 5 min)
D — Discussion          (tradeoffs you made + why, 5 min)
```

**Total: ~45 minutes** — practice hitting each section.

---

## Building Blocks (must know cold)

### 1. DNS → Load Balancer → Web Server → App Server → DB/Cache

```
Client → DNS → CDN (static) → LB → App Servers → [DB, Cache, Queue]
```

### 2. Database Selection Decision Tree
```
Need ACID transactions?     → PostgreSQL / MySQL
Need massive scale + KV?    → DynamoDB / Redis
Need time-series?           → InfluxDB / TimescaleDB
Need full-text search?      → Elasticsearch
Need graph?                 → Neo4j
Need analytics (OLAP)?      → Redshift / BigQuery / ClickHouse
Need blob storage?          → S3 / GCS
```

### 3. Numbers Every Engineer Must Know
```
L1 cache ref:        0.5 ns
Main memory ref:     100 ns
SSD random read:     150 µs
Network round trip:  1-10 ms (same region)
Disk seek:           10 ms
```

### 4. Back-of-Envelope Math Template
```
DAU: 100M
Requests/day: 100M × 10 = 1B
QPS: 1B / 86400 ≈ 12,000 (peak ~2x = 24K)
Storage/day: 1B × 1KB = 1TB/day
Storage/year: 365TB ≈ 400TB
Bandwidth: 12K × 1KB = 12 MB/s
```

---

## B1 — SD Framework
**Goal:** Internalize RESHADED so it flows automatically.
**Practice:** Apply to URL Shortener before moving on. Time yourself.

---

## B2 — Scalability Fundamentals
**Key Concepts:**
- Vertical vs Horizontal scaling
- Stateless services (scale-out by adding instances)
- DB replication: master-slave, multi-master
- DB partitioning: horizontal (sharding), vertical
- When to shard: >5TB or >100K QPS per DB
- Consistent hashing: minimize re-distribution when nodes change

**Tradeoffs:** Strong consistency vs eventual consistency. When each is OK.

---

## B3 — Databases & Storage
**Sharding Strategies:**
1. Range-based (hot spots risk)
2. Hash-based (even distribution)
3. Directory-based (flexible, single point of failure)
4. Geographic (user location based)

**Replication:**
- Synchronous: strong consistency, slower writes
- Asynchronous: eventual consistency, faster writes

**Key Interview Traps:**
- "Where do you store user sessions?" → Redis (not DB)
- "How do you handle large blobs?" → S3, not relational DB
- "How do you handle time-series data?" → Dedicated TSDB

---

## B4 — Caching
**Patterns:**
- **Cache-aside (lazy):** App checks cache → if miss, fetch from DB, then store
- **Write-through:** Write to cache + DB simultaneously (consistent, slower write)
- **Write-behind (write-back):** Write to cache, async write to DB (fast, risk of loss)
- **Read-through:** Cache sits in front of DB; app only talks to cache

**Eviction Policies:** LRU, LFU, FIFO, TTL-based

**Cache Pitfalls:**
- **Cache stampede (thundering herd):** Many requests miss simultaneously → use mutex/lock
- **Cache penetration:** Key doesn't exist in DB → cache null values or bloom filter
- **Cache avalanche:** Many keys expire at once → random TTL jitter

---

## B5 — Load Balancing
**Algorithms:**
1. Round Robin (default)
2. Least Connections (good for variable request time)
3. IP Hash (sticky sessions)
4. Weighted Round Robin (heterogeneous servers)
5. Random

**Layer 4 vs Layer 7:**
- L4: TCP/UDP level, faster, less flexible
- L7: HTTP level, can route by URL/headers, more expensive

**API Gateway vs Load Balancer vs Reverse Proxy:**
- Load Balancer: distributes traffic
- Reverse Proxy: hides backend, can do SSL termination
- API Gateway: authentication, rate limiting, request transformation

---

## B6 — Message Queues & Kafka
**Why Kafka is fast:**
1. Sequential disk I/O (append-only log)
2. Zero-copy (sendfile syscall)
3. Batch compression
4. Consumer groups for parallel consumption

**Key Kafka Concepts:**
- Topic → Partitions → Replicas
- Consumer Group: one message per consumer in group per partition
- Offset: consumer tracks where it is
- At-least-once vs exactly-once (idempotent producers)

**When to use:**
- Async processing, event streaming, audit logs, activity tracking

---

## B7 — CAP Theorem & Distributed Systems
**CAP:** Can only guarantee 2 of 3:
- **C**onsistency: all nodes see same data
- **A**vailability: every request gets a response
- **P**artition tolerance: system works despite network partition

In practice: Network partitions happen → choose CP or AP.
- CP examples: ZooKeeper, HBase
- AP examples: DynamoDB, Cassandra, CouchDB

**BASE** (AP systems): Basically Available, Soft state, Eventually consistent

**Consistent Hashing:**
- Virtual nodes distribute load evenly
- Adding/removing a node only affects adjacent slots
- Used in: DynamoDB, Cassandra, Chord

---

## B8 — API Design
**REST Principles:** Stateless, resource-based URLs, HTTP verbs (GET/POST/PUT/DELETE/PATCH)

**gRPC:** Binary protocol (Protobuf), HTTP/2, streaming, strongly typed
- Use when: service-to-service, performance critical, strongly typed contracts

**GraphQL:** Client specifies exact data needed, single endpoint
- Use when: flexible client needs, mobile (minimize bandwidth), multiple clients

**Pagination:** Cursor-based (stable, for real-time data) vs offset-based (simple, can skip rows)

**Rate Limiting Algorithms:**
1. Fixed window counter (simple, burst at boundary)
2. Sliding window log (accurate, memory heavy)
3. Token bucket (bursty traffic OK, most common)
4. Leaky bucket (smooth output, queue-based)

---

## B9 — Authentication & Security
**Session vs JWT:**
- Session: server stores state, easy to invalidate, not scalable across servers
- JWT: stateless, scalable, hard to invalidate before expiry

**OAuth 2.0 Flows:**
- Authorization Code: web apps (most secure)
- Client Credentials: service-to-service
- Device Code: TV/IoT
- PKCE: mobile/SPA

**SSO:** One login for multiple services. Central auth server issues tokens.

---

## B10 — CDN
**How it works:**
1. User requests cdn.example.com/image.jpg
2. DNS routes to nearest CDN edge server
3. Edge has it? Serve directly (cache hit)
4. Edge doesn't? Fetch from origin, cache, serve

**Push vs Pull CDN:**
- Push: you upload content to CDN proactively
- Pull: CDN fetches on first request, caches

**Use for:** Static assets, images, video segments, API responses (with care)

---

## B11 — Microservices
**Patterns:**
- **Saga:** Distributed transactions via choreography or orchestration
- **CQRS:** Separate read/write models
- **Event Sourcing:** Store events, not state
- **Circuit Breaker:** Stop cascading failures
- **Strangler Fig:** Gradually migrate monolith to microservices

**Service Mesh:** Sidecar proxies (Istio/Envoy) handle: service discovery, load balancing, retries, TLS, observability

---

## Classic Designs Quick Reference

| System | Key Challenges | Key Solutions |
|--------|---------------|---------------|
| URL Shortener | Hash collisions, redirect latency | Base62 + zookeeper counter, cache hot URLs |
| Rate Limiter | Distributed counting | Redis + token bucket per user |
| Twitter | Fan-out at scale | Push model for non-celebrity, pull for celebrities |
| Chat (WhatsApp) | Real-time, offline delivery | WebSocket + message queue + push notification |
| Netflix | Video delivery, CDN | Adaptive bitrate + geo-distributed CDN |
| Payment | Correctness, double-charge | Idempotency key + 2PC + reconciliation |
| Uber | Real-time location, matching | WebSocket + geo-indexing (QuadTree/H3) |
| KV Store | Consistency, partition | Consistent hashing + quorum reads/writes |
| Web Crawler | Scale, politeness | BFS queue + bloom filter + robots.txt |
| Notification | Fan-out, multi-channel | Queue per channel + push/pull hybrid |
