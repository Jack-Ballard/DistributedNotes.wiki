Welcome to the DistributedNotes wiki!

# Section 1: Architecture & Network Topologies
## 1.1 What is a Distributed System?
Definition: A system in which components located at networked computers communicate and coordinate solely by passing messages. Key characteristics: resource sharing, transparency (appears as a whole), concurrency is the norm, fault tolerance is critical, and scalability is essential.
Why distribute? Efficiency (resource sharing), reliability (fault tolerance), geographical constraints, integration with legacy systems, and the ability to use specialist hardware for specific tasks.

_Lectures 1–2_

## 1.2 Network Topologies
The physical layout of connections between devices determines redundancy, routing options, and failure resilience. Know these for exam questions that ask you to justify topology choice.

Topology | Description | Strengths | Weaknesses | Best For
-|-|-|-|-
Point-to-Point | Direct single link between two nodes | Simple, fast, low latency | No redundancy; breaks if link fails | Sensor-to-sensor, direct device links
Daisy Chain / Linear | Devices linked in a series; data passes through each | Simple to set up | Single link failure severs chain | Small sequential sensor chains

