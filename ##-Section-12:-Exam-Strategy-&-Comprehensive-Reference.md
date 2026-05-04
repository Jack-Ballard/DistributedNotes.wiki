# Section 12: Exam Strategy & Comprehensive Reference

## 12.1 How the Exam Questions Work
The exam presents a client scenario with three distinct elements, each requiring you to design and justify a distributed system. The structure is consistent but the scenario domain changes. You advise a client. You must:
* Propose an architecture and justify it by comparing it against alternatives
* Identify specific technologies and explain how they work — not just name them
* Address security, authentication, and data privacy explicitly in every element
* Handle concurrency wherever multiple users access shared data
* Consider scalability and deployment in the context of the scenario
* Make assumptions explicit wherever the requirements leave gaps

**The exam rewards depth and justification**. The scenario domain is irrelevant — the same principles, patterns, and technologies apply regardless of whether it is healthcare, emergency services, retail, gaming, or scientific computing. Learn to map any requirement to the correct pattern.
## 12.2 Design Checklist
**For every system element you design, ask:**
1. **ARCHITECTURE**: Client-server / microservices / SOA / P2P / multi-tier? Justify and compare.
2. **TOPOLOGY**: Star / mesh / tree / ring? What redundancy, routing and failure tolerance does the scenario require?
3. **COMMUNICATION**: REST / gRPC / SignalR / SOAP / message bus / sockets? Justify the choice.
4. **REAL-TIME NEEDS**: Does data need to be pushed immediately? Persistent connection? SignalR / WebRTC?
5. **DATA STORAGE**: SQL / NoSQL / graph? One DB or distributed? Loosely coupled from the service layer?
6. **CLIENT TYPE**: Desktop / browser / mobile / embedded? Thin or thick client? Offline capability needed?
7. **AUTHENTICATION**: Username+password / OAuth2 / certificate / 2FA? How are credentials stored safely?
8. **AUTHORISATION**: RBAC / ACL / capability / policy? Who can do what, and where?
9. **DATA IN TRANSIT**: TLS/HTTPS enforced? Certificates? Key exchange method?
10. **DATA AT REST**: Encrypted? Where is the key stored (KMS / hardware store)?
11. **CONCURRENCY**: ACID transactions? Locking (pessimistic) or OCC (optimistic)? Why?
12. **ASYNC**: Where does async improve responsiveness or throughput? Identify specific call sites.
13. **SCALABILITY**: Stateless? Horizontal scaling? Microservices? Cloud tier?
14. **CACHING**: Where does caching reduce load or improve speed? What is the invalidation strategy?
15. **DEPLOYMENT**: 2/3/4-tier? PaaS / FaaS / IaaS? Containers? Cloud region / edge?
16. **FAILURE**: What fails if one component goes down? Single point of failure? How does the system recover?

## 12.3 Approaching a Scenario
**Step 1 — Identify the Data Flow**
Ask: what data is produced, where, and who needs to consume it? This determines your topology and communication pattern. For example: many distributed sensors producing data that a central server needs to aggregate — this is a star or tree topology with a message bus or REST API.

**Step 2 — Identify the Interaction Model**
* **Request/response**: client asks for data when it needs it. REST/gRPC. Use when data freshness is not critical.
* **Real-time push**: server sends data as soon as it is available. SignalR/WebSockets. Use for chat, live updates, collaborative tools.
* **Async messaging**: producer publishes to a queue; consumers pick it up when ready. Message bus / RabbitMQ. Use for decoupled, load-levelled processing.
* **P2P**: devices communicate directly without a server intermediary. WebRTC / direct sockets. Use when latency is critical and a relay server would add unacceptable overhead.

**Step 3 — Identify the Dominant Constraint**
Every scenario has one or two dominant constraints that should drive the architecture. Identify them first and let them lead your justification.

Dominant Constraint | Architecture Implications
-- | --
Latency (must respond in milliseconds) | Edge computing; P2P; in-memory state; UDP; avoid cloud round-trips
Scale (millions of concurrent users) | Stateless services; horizontal scaling; microservices; CDN; load balancing
Reliability / No single point of failure | Mesh topology; distributed DB; redundant services; failover; health checks
Privacy / Regulation (GDPR, medical, legal) | Encryption at rest and in transit; minimal data exposure; RBAC; audit logging; data residency
Loose coupling / Maintainability | SOA / microservices; message bus; contracts; façade pattern; interface abstraction
Update frequency (client must not be updated) | Thin client (browser-based or SaaS); server-side logic; versioned APIs; mobile code pattern
Cost sensitivity | FaaS (pay per use); stateless; caching; avoid always-on connections; efficient serialisation (gRPC)
Real-time coordination | Persistent connections (SignalR); synchronisation protocols; timestamps; sequence numbers

**Step 4 — Apply the Checklist**
With the architecture decided, work through section 12.2 for each element. Every answer should include at minimum: architecture choice with comparison, communication protocol with justification, security (auth + encryption), and concurrency handling.

## 12.4 Scenario-Specific Playbooks
### IoT / Sensor Networks

**Typical requirements:** many devices (sensors, actuators) collecting data; some devices are mobile or intermittently connected; data needs to be aggregated and acted upon; limited bandwidth and power on devices.
* **Topology:** mesh between nearby sensors for redundancy and local relay; tree or star from sensor clusters up to a central server. If devices move, consider ad-hoc / MANET protocols.
* **Architecture:** edge-fog-cloud hierarchy. Sensors do minimal local processing. Edge nodes (physically close: roadside, building) aggregate and filter data. Fog provides higher-power intermediate processing. 

Cloud stores historical data and runs analytics.
* **Communication:** lightweight protocols at the device level (UDP, MQTT-style). REST or gRPC from edge to fog/cloud. Message bus (e.g. RabbitMQ) between fog and cloud to decouple high-volume sensor data from downstream services.
* **Data:** time-series data — consider a NoSQL or time-series DB (e.g. InfluxDB). Filter aggressively at the edge to avoid sending unnecessary data to the cloud.
* **Concurrency:** many sensors writing simultaneously. Use OCC or a message queue (naturally serialises writes). Timestamps are critical for ordering.
* **Security:** authenticate each device (device certificate or API key). TLS for all connections to the cloud. Physical tamper detection if hardware is unattended.
* **Scalability:** add edge/fog nodes geographically. Cloud auto-scales. Key challenge: avoid all sensors sending to cloud simultaneously (use aggregation).
### High-Performance / Scientific Computing

**Typical requirements:** a computationally expensive task (e.g. simulations, big data analysis, AI training) that cannot run on a single machine in acceptable time; results must be accurate; may involve large datasets.

* **Architecture:** distributed computation across a cluster. A controller node distributes work packages to worker nodes. Results are aggregated by the controller. Alternatively, use a cloud cluster (e.g. AWS EC2 spot instances).
* **Pattern:** this is a direct application of the Command pattern — tasks are encapsulated as work units, placed on a queue, and worker nodes pick them up. This naturally handles varied worker availability.
* **Communication:** gRPC or message bus between controller and workers. Binary format (protobuf) reduces serialisation overhead for large data.
* **Concurrency:** each work unit should be independent (no shared state). If workers share state (e.g. iterative algorithms), use timestamping or versioned checkpoints to manage consistency.
* **Scalability:** add more worker nodes. FaaS in cloud scales automatically but has cold-start overhead — use PaaS or IaaS cluster for sustained heavy computation.
* **Fault tolerance:** if a worker fails mid-task, the controller detects the timeout and reassigns the work unit to another worker. Keep work units idempotent.
* **Security:** if third-party machines are used (e.g. distributed volunteer computing like SETI@Home), data integrity is critical — verify results using checksums or redundant calculation.
### Peer-to-Peer Architectures

**When P2P is appropriate:** there is no natural authority to act as a central server; all participants have equal roles; high availability and resilience are paramount; or direct low-latency communication between peers is required (e.g. file sharing, direct video calls, blockchain).
* **Topology:** partial mesh. Each peer connects to several others, not necessarily all. DHT (Distributed Hash Tables) allow structured lookup without a central directory.
* **Trade-offs vs client-server:** P2P has no single point of failure but is much harder to manage, audit, and secure. Every node must be trusted equally, which is a significant security challenge.
* **WebRTC P2P:** for direct video/audio between two users, WebRTC establishes a P2P connection using a STUN server to discover public addresses. A TURN relay is used if direct P2P fails (e.g. behind symmetric NAT). Once established, all data is direct — no server relay cost or latency.
* **Blockchain:** a distributed database where all peers hold a full copy. Consensus mechanisms (proof of work) ensure only valid transactions are added. Extremely resilient to tampering but costly to run and slow to confirm transactions.
* **Concurrency:** P2P systems typically use eventual consistency — not all nodes see the same state at the same instant, but the system converges over time. This is a major difference from centralised systems.
### Multiplayer Gaming / Collaborative Tools

**Typical requirements:** many users interacting with a shared state in real time; very low latency; state must be consistent (or at least appear consistent) to all participants; often many concurrent users with variable load.
* **Architecture:** authoritative server model — all game state is managed server-side. Clients send inputs; server validates and updates state; server broadcasts updated state to all clients. This prevents cheating.
* **Communication:** SignalR / WebSockets for browser-based. UDP (with application-level reliability) for native games where maximum speed is needed. gRPC streaming for internal service-to-service coordination.
* **State management:** server is stateful during a session. State is lost if the server goes down — use session failover or periodic checkpointing to persistent storage.
* **Concurrency:** every player action is a write operation on shared state. Pessimistic locking is typically used on the game state object to prevent lost updates (e.g. two players picking up the same item simultaneously). For collaborative document editing, OCC with conflict resolution (Operational Transformation or CRDTs) is preferred.
* **Scalability:** use separate server instances per game room/session. A matchmaking service (stateless REST API) assigns players to sessions. This isolates failure to one session.
* **Security:** validate all inputs server-side; never trust client-reported position, health, or score. Rate-limit inputs to prevent flooding. TLS for all connections.
## 12.5 Additional Technology Decision Guide
**Presentation Layer: Desktop vs Web vs Mobile**

Client Type | When to choose it | Key implications for architecture
-- | -- | --
Desktop application (installed) | Locked-down machines that cannot use a browser; requires offline capability; frequent local device interaction (printers, cameras, files) | Thick client pattern; requires update mechanism or 'mobile code' approach to avoid update cycles; harder to push changes; use XCOPY/self-contained deployment in .NET Core
Web browser (thin client) | Universal access; no install required; easy to update; cross-platform | All logic on server; thin client just renders; REST or SignalR for data; SSO and OAuth2 work naturally; stateless server preferred
Mobile app | Field workers; users on the move; offline capability needed; device sensors required (GPS, camera) | May need offline data sync; async programming essential for connectivity; consider edge processing for battery/data saving
Embedded / headless | IoT devices, sensors, industrial equipment with no screen | Minimal processing; lightweight protocols; edge compute; certificate-based auth; no human UI login flow

**The 'no update cycle' requirement**: use a thin-client approach where all business logic lives on the server and the desktop app is a lightweight shell that calls APIs. Alternatively, in .NET Core, publish a self-contained application with all dependencies bundled — the app can be updated by replacing files without reinstalling frameworks. A web-based thin client is the ideal answer for this requirement.

### Message Queuing vs Direct API Calls

  | Direct API Call (REST / gRPC) | Message Queue (RabbitMQ, Amazon SQS)
-- | -- | --
Coupling | Tight — caller must know the endpoint and it must be available | Loose — producer and consumer are decoupled; consumer can be offline
Delivery guarantee | Synchronous — you know immediately if it failed | Asynchronous — messages are persisted and retried automatically
Load levelling | None — spike in requests hits the service directly | Queue absorbs spikes; consumers process at their own rate
Latency | Low for simple calls | Higher — message sits in queue until processed
Best for | User-facing requests needing immediate responses | Background tasks, event-driven workflows, decoupled microservices, high-volume ingestion

**Use a message queue when:** the consumer can be offline; you need guaranteed delivery; processing load is spiky; you want to scale consumers independently; tasks are fire-and-forget (e.g. sending an email, processing an image, logging an event).

### When to Use a Graph Database
**Use a graph database** (e.g. Neo4j) when your data has many complex, traversable relationships — especially when you do not know all relationship types at design time, or when querying chains of relationships is a core operation.
* **Good fit:** social networks (friends of friends), recommendation engines (users who bought X also bought Y), fraud detection (networks of related accounts), access control graphs (who has access through which roles/groups)
* **Poor fit:** flat, tabular data with few relationships — SQL is simpler and performs better
* **Key advantage over SQL:** graph databases follow edges (pointers) to related nodes directly, rather than performing JOIN operations across tables. This makes multi-hop traversals orders of magnitude faster at scale.

### Legacy System Integration

**SOAP / WCF** is the correct choice when integrating with an existing enterprise system that already exposes a SOAP endpoint — you do not control the server and cannot change it. The WSDL contract allows you to auto-generate a client proxy.

**Façade pattern** is the standard approach for wrapping a legacy system: build a new service that exposes a clean modern interface (REST or gRPC) and internally calls the legacy system. Other parts of your architecture communicate with the façade, not the legacy system directly. This enables the legacy system to be replaced later without affecting other components.
* **Message transformation:** if the legacy system uses a different data format, add a transformation filter in the pipeline between your service and the legacy system
* **Broker pattern:** if multiple services need to talk to multiple legacy systems, a message bus with adapters prevents each service needing its own legacy-specific connector

### Caching
**Caching** stores the result of an expensive operation (DB query, API call, computation) so that subsequent identical requests return the cached result instantly, reducing load and improving response time.
* **Where to cache:** CDN (static assets, publicly cacheable content); in-memory cache on application server (e.g. IMemoryCache); distributed cache (e.g. Redis, shared across multiple server instances); DB query result cache
* **Cache invalidation:** the hardest problem in caching. Strategies: TTL (time-to-live — expire after X seconds), write-through (update cache when data changes), event-driven invalidation (publish an event when data changes; subscribers clear affected cache entries)
* **When NOT to cache:** frequently mutating data (bank balances, live inventory); personalised data (per-user caches at scale are wasteful); data where stale reads are dangerous

### Load Balancing and Horizontal Scaling

**Horizontal scaling** adds more server instances rather than upgrading a single server. It requires:
* **Stateless services:** any request can go to any instance; no session data is stored on the server (use distributed cache or JWT tokens instead)
* **Load balancer:** sits in front of server instances; distributes incoming requests using round-robin, least-connections, or weighted strategies. Also performs health checks and removes failed instances from the pool
* **Shared data store:** all instances read from and write to the same database (or distributed DB cluster); caching must also be shared (Redis rather than in-memory)
* **In cloud:** PaaS platforms (e.g. Azure App Service, AWS Elastic Beanstalk) handle load balancing automatically based on CPU/memory thresholds
## 12.6 Technology Decision Shortcuts

Scenario / Requirement | Recommended Approach | Key Justification
-- | -- | --
Live chat / collaborative editing | SignalR over WebSockets | Persistent bidirectional connection; server pushes without polling; supports groups
Public REST API for data access | ASP.NET Core Web API | Stateless; HTTP verbs map to CRUD; widely supported; fast; no contract setup
Internal microservice-to-microservice | gRPC + protobuf | Binary format; fast; language-independent; type-safe; streaming supported
Enterprise / legacy system integration | SOAP/WCF or Facade over REST | WSDL contract for auto-generated proxies; or wrap legacy in a facade for loose coupling
Login without managing passwords | OAuth2 (Microsoft/Google) | Delegate auth to trusted provider; reduces liability; SSO for users
Desktop app that must never need updates | Thin client or server-side logic via REST | All logic on server; client just renders; or self-contained .NET Core publish
IoT sensors aggregating data | Edge-Fog-Cloud + message bus | Local processing at edge; queue absorbs spikes; cloud for analytics
Decoupled async background processing | Message queue (RabbitMQ / SQS) | Fire-and-forget; retry on failure; scale consumers independently
Highly connected relational data | Graph database (Neo4j) | Fast multi-hop traversals; flexible schema for unknown relationship types
Real-time video/audio (two parties) | WebRTC (STUN/TURN) | P2P when possible; TURN relay fallback; lower latency than server relay
Many users streaming same content | Server push / SignalR broadcast | One-to-many; same data sent to all; efficient fan-out
Secure data in transit | TLS/HTTPS | Certificate-based auth; symmetric session key after RSA handshake
Password storage | SHA-256 + Salt + Pepper | One-way; salt prevents rainbow tables; pepper protects entire DB if stolen
High-conflict concurrent writes | Pessimistic locking (C# lock/Mutex) | Blocks other transactions; prevents any lost updates; use when conflicts likely
Low-conflict concurrent writes | OCC with EF RowVersion | No blocking; only checks at save time; retry loop on conflict
Variable / unpredictable load | PaaS or FaaS + containers | Auto-scaling; pay per use; containers ensure environment consistency
High availability / no SPOF | Mesh topology + distributed DB + microservices + load balancer | Redundancy at every layer; any node failure is absorbed
Reduce repeated expensive DB queries | Caching (Redis or in-memory) | TTL or event-driven invalidation; shared cache across scaled instances
Accelerate multi-hop relationship queries | Graph DB instead of SQL JOINs | Graph follows pointers; SQL JOIN chains are O(n) at scale
Audit trail / non-repudiation | Digital signatures + append-only logs | Signed records prove origin; immutable log prevents denial

## 12.7 Lecture Reference Index

Lecture | Topic | Key Content
-- | -- | --
1 | Module Introduction | Definition of distributed systems; concurrency; scalability; fault tolerance
2 | Distributed Systems & Applications | Intranets; IoT; performance vs scalability trade-off; security overview
3 | Topologies & Client–Server | All 7 topologies; ad-hoc/MANETs; sockets; thick vs thin clients; communication tech
4 | Message-Based Patterns | Point-to-point; broker; message bus; queuing (RabbitMQ); pipes & filters; routing
5 | Software Design Patterns | Proxy; Facade; Command; Observer; Singleton; Factory
6 | Services & SOA | Three-layer architecture; SOA; contracts; microservices; loose coupling
7 | ROA & REST | Stateful vs stateless; REST principles; ROA vs SOA; REST vs SOAP
8 | ASP.NET Core Web API | Controllers; routing; parameter binding; response types; dependency injection
9 | Databases & EF | SQL vs NoSQL vs graph; distributed DB; EF code-first; lazy/eager loading; JSON vs XML
10 | Asynchronous Operations | Async vs sync vs threaded; await; Task; WhenAll; client and server async use cases
11 | Real-Time Services | Request/response vs real-time; UDP/TCP; buffers; timestamps; synchronisation; compression
12 | RPC & gRPC | RPC concepts; marshalling; proxy stubs; gRPC; protobuf field numbers; HTTP/2
13 | Web Security | STRIDE; DREAD; attack vectors; threat trees; real-world exploits; penetration testing
14 | Auth & Authorisation | Authentication; passwords; RBAC; ACL; impersonation; certificates; zero trust
15 | Hashing & Encryption (Theory) | Hash properties; AES block cipher; RSA; certificates and PKI; TLS; salt; pepper
16 | Hashing & Encryption (.NET) | .NET crypto APIs; SHA-256; AES; RSA; TLS in ASP.NET; key storage; KMS
17 | Concurrency Principles | Processes vs threads; ACID; lost updates; dirty reads; inconsistent retrieval; serial equivalence
18 | Concurrency Solutions | Locks; Mutex; Semaphore; ReaderWriter; deadlocks; OCC; timestamping
19 | Design & Deployment | 2/3/4-tier; XaaS types; MVC/MVP/MVVM; layered vs tiered; deployment models
20 | Cloud Computing | VMs vs containers; IaaS/PaaS/FaaS examples; edge computing; fog; cloud benefits/risks; centralised vs decentralised vs distributed