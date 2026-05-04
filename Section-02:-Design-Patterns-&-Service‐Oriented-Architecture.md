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