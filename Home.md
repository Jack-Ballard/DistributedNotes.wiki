Welcome to the DistributedNotes wiki!

# Section 1: Architecture & Network Topologies
## 1.1 What is a Distributed System?
**Definition**
A system in which components located at networked computers communicate and coordinate solely by passing messages. Key characteristics: resource sharing, transparency (appears as a whole), concurrency is the norm, fault tolerance is critical, and scalability is essential.
**Why distribute? **
Efficiency (resource sharing), reliability (fault tolerance), geographical constraints, integration with legacy systems, and the ability to use specialist hardware for specific tasks.

_Lectures 1–2_

## 1.2 Network Topologies
The physical layout of connections between devices determines redundancy, routing options, and failure resilience. Know these for exam questions that ask you to justify topology choice.

Topology | Description | Strengths | Weaknesses | Best For
-|-|-|-|-
Point-to-Point | Direct single link between two nodes | Simple, fast, low latency | No redundancy; breaks if link fails | Sensor-to-sensor, direct device links
Daisy Chain / Linear | Devices linked in a series; data passes through each | Simple to set up | Single link failure severs chain | Small sequential sensor chains
Ring | Circular chain; data routes both ways | One link failure OK (other route used) | Two link failures isolate nodes | High reliability linear networks
Bus | Common shared medium; all devices receive data | Easy to add devices | Collisions; one failure affects all | Legacy LANs; broadcast networks
Star | Central hub connects all endpoints | Isolates failures; easy to manage | Hub is single point of failure | Most modern LANs; router-based nets
Tree / Hierarchical Star | Root hub with child hubs, each like a star | Scales well; logical hierarchy | Root failure disables tree | Enterprise LANs; cloud data centres
Mesh | Many-to-many; each node has multiple links | Very high redundancy | Expensive; complex routing | Critical infrastructure; IoT sensor nets

**Ad-hoc and MANET**
When topology is unknown at design time (e.g. sensor networks, self-driving cars), protocols must handle dynamic routing. Mobile Ad-hoc Networks (MANETs) add the complication of devices moving and changing their connections.

**Exam tip**
topology selection: Mesh is often the answer for high-reliability requirements (emergency services, IoT sensors). Star is the answer when central coordination is needed. A tree suits hierarchical organisations. Always justify in terms of the scenario constraints (redundancy, cost, number of nodes, mobility).
_Lecture 3_

## 1.3 Architectural Models
The high-level architectural model describes the relationship between components, not the physical wiring.

**Client–Server**
The most common model. **Servers **provide services; **clients **consume them. From the client’s perspective it is a 1-1 connection; from the server’s perspective it is a star. The server must be multi-threaded to handle concurrent clients.
* Thick client: application logic on client, server provides data
* Thin client: client is UI only, server does processing (SaaS-style)

**Peer-to-Peer**
No fixed client/server distinction. Peers take on temporary roles. Provides natural redundancy. Hard to manage and audit. Good for: BitTorrent-style data distribution, direct video calls (WebRTC P2P).

**Multi-tier / Microservices**
A combination of client–server and P2P. A gateway (controller) distributes work to multiple independent services. Each service can fail or scale independently.
**Centralised vs Decentralised vs Distributed**
* Centralised: single hub, all connections go through it. Simple, easy to manage, single point of failure. Example: web server and its clients.
* Decentralised: central hub with secondary sub-hubs that have their own connections. Shared responsibility, more resilient. Example: intranet with routers.
* Distributed (fully): no central point; all nodes route. Most resilient, hardest to manage. Example: cryptocurrency blockchain.

_Lectures 2–3, 20_

# Section 2: Design Patterns & Service-Oriented Architecture
## 2.1 Why Patterns?
Patterns encapsulate best-practice solutions to recurring problems. Choosing the right pattern affects **performance, scalability, maintainability, and security**. Frameworks also use patterns, so understanding them helps you pick the right framework.

_Lectures 4–5_

## 2.2 Why Patterns?
**Point-to-Point**
One sender, one receiver. The client must know the server’s location. Simple but tightly coupled. Problems: both must be online simultaneously; hard to send to many receivers; hardcoded locations.

**Broker Pattern**
**Purpose:** hides the location and implementation of services from both client and server.
* **Direct broker:** finds the target, then establishes a point-to-point connection. Efficient but connections managed centrally. Example: DNS, Active Directory.
* **Indirect broker:** all communication via the broker; it forwards messages. Adds a firewall-like protection layer. Less efficient; single bandwidth bottleneck.
**Benefits:** client doesn’t need to know server location; developer doesn’t hard-code addresses; supports loose coupling.

**Message Bus**
A universal connector. Applications publish/subscribe to channels on the bus. Each application needs only one adapter for the bus rather than adapters for every other application. Supports: routing, queueing (RabbitMQ, Amazon SQS), transformation, filtering.

**Message structure:** Header (destination, source, type, sequence number) + Body (payload).

**Pipes and Filters**
Data passes through a sequence of filters, each performing a specific transformation. Filters are independent and replaceable. Good for pipelines (data processing, middleware). Drawback: sequential only, filters cannot skip each other, and data can grow as each filter adds metadata.

_Lectures 4–5; Lab: Pipes & Filters_

## 2.3 Software Design Patterns

Pattern | What it does | Distributed use
-- | -- | --
Proxy | Surrogate for another object; intercepts calls | Remote proxy: client calls proxy as if calling local method; proxy handles network
Façade | Single entry point for complex subsystem | Aggregate multiple service calls into one endpoint; move business logic off client
Observer (Pub/Sub) | Notifies dependents when subject changes | Real-time feeds, event-driven systems, SignalR broadcasts
Command | Encapsulates action as an object | Queue commands, send over network, decouple invoker from receiver (message queuing)
Singleton | Only one instance at runtime | Database context, gateway managing connections to legacy systems
Factory | Creates objects without specifying exact class | RPC: client uses factory to create proxy or local object depending on config

_Lectures 4–5_

## 2.4 Service Oriented Architecture (SOA)
**Definition:** “A loosely-coupled architecture designed to meet the business needs of the organisation.” Components communicate via a common service bus. Each component only needs to speak one language (the bus translates).

**SOA Contracts:** Service contracts (available behaviours), data contracts (data types), and message contracts (message structure) define clear public interfaces.
* Services are independently deployable
* Changes to one service don’t break others (if the contract is preserved)
* Services can be reused by multiple consumers
* Backwards compatibility is enforced by the contract

**Microservice benefits:** each service can scale independently; failure isolation; services can be built by separate teams; easy to add new services without touching existing ones.

**Microservice drawbacks:** complex to trace message flows across services; fault hiding (one service looks fine while another silently fails); performance cost of inter-service messaging; cold start delays if spinning up on demand.

**SOA vs Microservices**

  | SOA | Microservices
-- | -- | --
Service size | Large, complex multi-function services | Small, single-function services
Integration | Enterprise-wide service bus | Independent, often coordinated by an API gateway
Data store | Services may share databases | Each microservice owns its own data store
Scalability | Scales entire services | Scales individual micro-functions independently
Failure isolation | One service failure can impact bus | Only that function is affected
Best for | Enterprise systems integrating legacy apps | Cloud-native, highly scalable products

_Lecture 6_

## 2.5 Layered Architectures
Layers separate logical concerns. Tiers are physical deployments of those layers. More layers = better separation of concerns, easier to swap components, but higher boundary cost.
* **Presentation Layer:** UI components
* **Business Logic Layer:** rules, validation, orchestration
* **Data Access Layer:** database queries, ORM (e.g. Entity Framework)
* **Data Tier:** physical database server(s)

**MVC vs MVP vs MVVM**
* **MVC (Model-View-Controller):** Controller handles input, updates Model, View updates from Model. Standard ASP.NET pattern.
* **MVP (Model-View-Presenter):** Presenter mediates between View and Model. Views are more passive.
* **MVVM (Model-View-ViewModel):** ViewModel exposes data bindings; View binds directly to ViewModel properties. Common in WPF/XAML apps.

_Lecture 19_

# Section 3: REST, Web API & Resource-Oriented Architectures

## 3.1 Stateless vs Stateful Servers

  | Stateless | Stateful
-- | -- | --
What it does | Forgets client between requests; client sends all needed info each time | Keeps client session in memory between requests
Scalability | High — no session state to synchronise across servers | Low — must stick to same server or share state
Memory use | Low — no per-client memory on server | High — many concurrent sessions use RAM
Speed | Slower per-request (may need DB lookup) | Faster per-request (session in memory)
Best for | Public web services with many unknown users | Gaming, small known-user systems, real-time

**The in-between:** Some servers cache state for a short period using session cookies or tokens. The client sends the token on each request so the server can re-hydrate state. The server sets a timeout and discards state when expired. This is the most common approach in modern web applications (e.g. JWT tokens).

_Lecture 7_

## 3.2 Resource-Oriented Architecture (ROA) & REST

**REST** (Representational State Transfer) is an architectural style, not a protocol. It is built on standard HTTP principles:
* **Uniform interface:** resources identified by URIs; manipulated via standard HTTP verbs
* **Stateless:** every request contains all information needed
* **Client–server separation:** UI concerns separated from data storage concerns
* **Cacheable:** responses can be cached to improve performance

**Data Transfer Options**
* [FromQuery]: parameter in URI query string, e.g. ?id=123. Use for simple filtering/lookups.
* [FromBody]: data in HTTP message body, typically JSON. Use for POST/PUT with complex objects.
* [FromRoute]: parameter embedded in URI path, e.g. /orders/{id}. Most RESTful approach.
* [FromHeader]: from HTTP headers. Unusual for business data; used for things like auth tokens.

**HTTP verbs and CRUD mapping:**

HTTP Verb | CRUD Operation | Example URI | Effect
-- | -- | -- | --
GET | Read | GET /orders/25 | Return order 25
POST | Create | POST /orders | Create a new order (body contains data)
PUT | Update (replace) | PUT /orders/25 | Replace order 25 completely
PATCH | Update (partial) | PATCH /orders/25 | Partially update order 25
DELETE | Delete | DELETE /orders/25 | Delete order 25

_Lectures 7–8_

## 3.3 .NET Core Web API
ASP.NET Core Web API provides a pre-built RESTful framework. Controllers inherit from ControllerBase and contain action methods decorated with HTTP verb attributes.

  | REST | RPC (e.g. gRPC)
-- | -- | --
Focus | Resources and data | Actions and procedures
URI style | /users/123/posts (resource path) | /getposts (action name)
HTTP verbs | All verbs (GET, POST, PUT, DELETE, etc.) | Primarily GET and POST
Contract | No formal contract (self-documented) | Formal contract (protobuf / WSDL)
Readability | Human-readable URIs | Binary (protobuf) — not human-readable
Best for | Data access, CRUD operations | Remote computations, tightly-coupled services

_Lectures 7–8; Lab: ASP.NET WebAPI_

  | SOAP | REST
-- | -- | --
Protocol | Any (HTTP, SMTP, etc.) | HTTP/HTTPS only
Message format | XML (verbose) | JSON, XML, plaintext (flexible)
Contract | WSDL (formal, auto-generated proxies) | None required (manual or OpenAPI)
Performance | Slow due to XML overhead | Fast and lightweight
Best for | Enterprise/legacy systems; strict contracts needed | Web APIs, mobile apps, public APIs

**SOAP still matters** for enterprise systems and when you need strict, auditable contracts. WSDL allows automatic generation of client stubs.

# Section 4: Remote Procedure Calling & gRCP

## 4.1 Remote Procedure Calling (RPC)

**Definition:** invoking a function that executes in a different process, usually on another machine. The goal is to make the remote call look and feel like a local method call.

**Why RPC?**
* Offload computation from low-power clients to powerful servers
* Avoid sending all data to the client (run function where the data lives)
* Server caches results — same call with same parameters only executes once
* Prevent code reverse-engineering (critical functions stay server-side)
* Ensure correct resources and hardware are available for the computation

**How RPC Works**
1. Contract: both sides agree on function signatures, parameter types, and return types
2. Proxy/Stub: auto-generated client-side code that looks like a local method but packages and sends the call
3. Marshalling: converting local objects into a byte stream for transmission, and back again at the other end
4. Transport: sending the marshalled bytes via a protocol (usually HTTP/2 for gRPC)
5. Unmarshalling: server decodes incoming bytes into local objects, executes function, marshals result back

**RPC Drawbacks**
* Slower than local calls — network overhead on every call
* Contract changes require all clients to be updated
* Contracts must be exchanged before development can begin
* Reduces client independence — moves load to server, can hurt scalability
* Async programming required or client blocks waiting for response
_Lecture 12_

## 4.2 gRPC
**gRPC** is a modern, high-performance RPC framework using **HTTP/2** for transport and **Protocol Buffers (protobuf)** as the IDL (interface definition language) and serialisation format.
**Protocol Buffers (protobuf)**
The contract file (.proto) defines services, remote functions, and message formats. It is compiled into client and server stubs automatically. Both sides must have the proto file.
Field numbers in proto messages are used during binary encoding. They allow the parser to skip unknown fields, enabling backwards-compatible contract evolution without breaking old clients.

**Advantages of gRPC**
* Extremely compact binary format — much smaller than JSON or XML
* HTTP/2 supports multiplexing (multiple calls on one connection) and server-push
* Language-independent — proto file compiles to C#, Java, Python, Go, etc.
* Auto-generated type-safe stubs reduce boilerplate
* **Streaming:** supports server streaming, client streaming, and bidirectional streaming

**Disadvantages of gRPC**
* Binary format is not human-readable — harder to debug without tools
* Requires the proto file before messages can be deserialised
* Browser support is limited (not all browsers support HTTP/2 gRPC natively)
* More upfront setup than REST

**gRPC vs REST vs SOAP**

  | gRPC | REST | SOAP
-- | -- | -- | --
Format | Binary (protobuf) | JSON / XML | XML
Contract | proto file (required) | Optional (OpenAPI) | WSDL (required)
Performance | Fastest | Fast | Slowest
Human-readable | No | Yes | Yes
Browser support | Limited | Full | Full
Best for | Internal microservices, high-throughput | Public APIs, CRUD | Enterprise / legacy

_Lecture 12; Lab: gRPC_

# Section 5: Real-Time Services & SignalR

## 5.1 Real-Time vs Request-Response

**Real-time services** push data to clients immediately as it is produced, without waiting for the client to request it. The connection stays open.

  | Request–Response | Real-Time / Persistent Connection
-- | -- | --
Connection | Opened per request, then closed | Kept open for the session
Scalability | High — freed resources per closed connection | Lower — each open connection uses server resources
Latency | Higher — new connection overhead per request | Lower — connection already open
Use case | Fetching data on demand; infrequent updates | Chat, live feeds, gaming, collaborative editing
Server load | Manageable for large numbers of clients | Each connection consumes resources; capped at lower numbers

**When to keep connections open:** few clients who need data frequently and fast. When NOT to: many clients who only occasionally need data.
_Lecture 11_
## 5.2 SignalR
**SignalR** is a Microsoft library that abstracts WebSocket connections (and fallback protocols). It enables **Remote Procedure Calls (RPC)** between server and client over a persistent, bidirectional connection.

**Key Concepts**
* **Hub:** the server-side class that clients connect to. Inherits from Microsoft.AspNetCore.SignalR.Hub
* **Server → Client:** server calls a method on connected clients using Clients.All.SendAsync("MethodName", args)
* **Client → Server:** client calls a server method using connection.InvokeAsync("MethodName", args)
* **connection.On:** client registers handlers for server-initiated method calls
* **Groups:** you can target specific groups of clients rather than all; useful for chat rooms or scoped broadcasts

**Under the Hood**
* **WebSockets:** preferred protocol (full-duplex over TCP); low overhead
* **Fallbacks:** Server-Sent Events, Long Polling if WebSockets unavailable
* **Not remoting:** SignalR is message-based (handlers called by name), not a transparent proxy like .NET Remoting

**Scalability Considerations**
Each open SignalR connection consumes server memory and a thread/async context. Servers are typically capped at thousands of concurrent connections per machine. For large-scale systems, use a backplane (e.g. Redis) to share state across multiple server instances.

_Lecture 11; Lab: Realtime Communication with SignalR_

## 5.3 Real-Time Protocols
* **UDP vs TCP:** real-time services prefer UDP for lower overhead (no guaranteed delivery, no ordering). TCP-based solutions add retry/acknowledgement overhead.
* **WebRTC:** uses a STUN server to discover public IP, then establishes P2P connection. Falls back to TURN server if P2P fails. Excellent for two-party video/audio.
* **RTP:** Real-time Transport Protocol. Adds timestamps and sequence numbers to UDP to help synchronise streams.

**Synchronisation Challenges**
* **Timestamps:** agreed clock; sent with data so audio/video/messages can be aligned
* **Sequence numbers:** identifies ordering of packets; allows re-insertion of out-of-order packets
* **Buffers:** incoming data is buffered and played back slightly delayed to smooth over temporary slowdowns and reorder packets
* **Frames:** video and audio broken into equal-length frames; synchronised by frame number
* **Adaptive compression:** if client buffer is draining fast, reduce quality (compress more) to send less data

# Section 6: Data Storage

## 6.1 Loosely vs Tightly Coupled Data

**Strongly coupled:** one-to-one mapping between database tables and what the consumer sees. Simple to build but any DB change breaks consumers. No validation layer during CRUD.
**Loosely coupled:** service layer translates between internal DB schema and what consumers receive. Consumer changes don’t force a DB rewrite. Data can be validated/transformed during insert/extract. Preferred approach.
_Lecture 9_

## 6.2 Database Types

Type | Structure | Strengths | Weaknesses | Best For
-- | -- | -- | -- | --
SQL / Relational | Tables with rows and columns; schema-defined; FK relationships | ACID transactions; mature tooling; great for flat/structured data; SQL is universal | Schema rigidity; complex joins can be slow; vertical scaling only | Business applications, financial data, anything with well-known structure
NoSQL (e.g. MongoDB) | Documents, key-value, wide-column; schema-less | Flexible schema; easy to add new fields; good horizontal scale | Weaker ACID guarantees; less mature; harder queries | Rapidly evolving data models; large-scale web apps
Graph (e.g. Neo4j) | Nodes, edges, properties; relationships are first-class | Extremely fast relationship traversal; no schema needed; flexible links | Complex to query; harder to design and maintain | Social networks, recommendation engines, highly connected data
Distributed DB (e.g. CockroachDB) | Data spread across multiple physical machines | High availability; no single point of failure; scalable reads/writes | Complex replication; costly synchronisation overhead | Global applications needing geo-distribution and resilience

**SQL vs NoSQL — Key Exam Point**
SQL databases require schema migration when you add new columns. Graph/NoSQL databases allow new properties to appear on some nodes without affecting others. This makes NoSQL ideal when the data structure is not fully known at design time. Use loosely-coupled data access so that the consumer is not broken by schema changes.

_Lecture 9_
## 6.3 Entity Framework Core
**Entity Framework (EF) Core** is an ORM (Object-Relational Mapper) that translates between C# objects and SQL database tables, eliminating the need to write raw SQL for standard CRUD operations.

**Code-First Approach**
* Define C# model classes (one class = one table)
* Create a DbContext subclass listing DbSet<T> properties
* Run migrations to generate/update the database schema
* Use LINQ to query data as if it were C# collecti
* Call ctx.SaveChanges() to flush all tracked changes to the database

**Loading Strategies**
* **Lazy loading:** related objects loaded on demand when first accessed. Easy to use but can cause many small database queries. Enable with .UseLazyLoadingProxies() and virtual keywords on navigation properties.
* **Eager loading:** related objects loaded upfront with .Include(). Predictable but potentially loads more data than needed.
* **Explicit loading:** manually load a specific related entity with ctx.Entry(obj).Reference("Prop").Load(). Precise control.

**Thread Safety**
**DbContext is not thread-safe.** Create a new instance per request (transient lifetime) or, in ASP.NET Core, register it as a scoped service — the framework creates one per HTTP request and disposes it when done. Never share a single DbContext across multiple threads.

_Lectures 8–9; Lab: Entity Framework Core_

## 6.4 Data Serialisation: JSON vs XML

|---|---|---|
||**JSON**|**XML**|
|Verbosity|Less verbose|More verbose (opening and closing tags)|
|Readability|Easy for developers to read|Very human-readable|
|Web support|Native to JavaScript; default for REST APIs|Used in SOAP, older enterprise systems|
|Relationships|Easy to represent via nested objects|Can be difficult (e.g. circular references)|
|Best for|REST APIs, web and mobile apps|SOAP web services, config files, enterprise|

_Lecture 9_
