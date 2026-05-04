Welcome to the DistributedNotes wiki!

# Section 1: Architecture & Network Topologies
## 1.1 What is a Distributed System?
### Definition
A system in which components located at networked computers communicate and coordinate solely by passing messages. Key characteristics: resource sharing, transparency (appears as a whole), concurrency is the norm, fault tolerance is critical, and scalability is essential.
### Why distribute? 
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

### Ad-hoc and MANET
When topology is unknown at design time (e.g. sensor networks, self-driving cars), protocols must handle dynamic routing. Mobile Ad-hoc Networks (MANETs) add the complication of devices moving and changing their connections.
### Exam tip
topology selection: Mesh is often the answer for high-reliability requirements (emergency services, IoT sensors). Star is the answer when central coordination is needed. A tree suits hierarchical organisations. Always justify in terms of the scenario constraints (redundancy, cost, number of nodes, mobility).
_Lecture 3_

# 1.3 Architectural Models
The high-level architectural model describes the relationship between components, not the physical wiring.

### Client–Server
The most common model. **Servers **provide services; **clients **consume them. From the client’s perspective it is a 1-1 connection; from the server’s perspective it is a star. The server must be multi-threaded to handle concurrent clients.
* Thick client: application logic on client, server provides data
* Thin client: client is UI only, server does processing (SaaS-style)

### Peer-to-Peer
No fixed client/server distinction. Peers take on temporary roles. Provides natural redundancy. Hard to manage and audit. Good for: BitTorrent-style data distribution, direct video calls (WebRTC P2P).

### Multi-tier / Microservices
A combination of client–server and P2P. A gateway (controller) distributes work to multiple independent services. Each service can fail or scale independently.
### Centralised vs Decentralised vs Distributed
* Centralised: single hub, all connections go through it. Simple, easy to manage, single point of failure. Example: web server and its clients.
* Decentralised: central hub with secondary sub-hubs that have their own connections. Shared responsibility, more resilient. Example: intranet with routers.
* Distributed (fully): no central point; all nodes route. Most resilient, hardest to manage. Example: cryptocurrency blockchain.

_Lectures 2–3, 20_

