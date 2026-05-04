# Section 10: Deployment, Cloud & Containers

## 10.1 Tiers vs Layers
**Layers** are logical groupings in code (Presentation, Business Logic, Data Access). **Tiers** are the physical machines those layers run on.

Architecture | Description | Pros | Cons
-- | -- | -- | --
2-Tier | Client talks directly to data server | Simple; low latency | Client has too much trust; hard to scale; concurrency issues
3-Tier | Client → Application server → Data server | Separation of concerns; each tier has its own security context; scalable | More complex; application server can be bottleneck
4-Tier | Client → Web tier → App tier → Data tier | Web tier outside DMZ; app tier inside; maximal security separation | Higher cost and complexity

_Lecture 19_
## 10.2 Cloud Service Models (XaaS)

Model | Provider manages | Customer manages | Example
-- | -- | -- | --
IaaS (Infrastructure as a Service) | Hardware, networking, virtualisation | OS, runtime, middleware, data, application | AWS EC2, Google Compute Engine
PaaS (Platform as a Service) | Everything up to and including runtime | Data and application | Azure Web Apps, Heroku, AWS Elastic Beanstalk
SaaS (Software as a Service) | Entire stack | Nothing (just use the app) | Google Docs, Office 365, Salesforce
FaaS (Function as a Service) | Infrastructure, platform, runtime | Only the function code | AWS Lambda, Azure Functions
BaaS (Backend as a Service) | Common API infrastructure (auth, DB, push, etc.) | Business logic and front-end | Firebase, AWS Amplify

aaS (Serverless Functions)

Each function is **stateless**. Spun up on demand, destroyed when done. Pay per execution. Functions can be chained. **Cold start** delays can be significant if a function has not run recently.
## Selecting a Service Model

* **IaaS:** full control needed (custom OS, frameworks, security policies)
* **PaaS:** just want to deploy code without managing infrastructure; good for standard web apps
* **FaaS:** event-driven, infrequent, short-running functions; cost-effective for variable load
* **SaaS:** need an entire application without any server management

_Lectures 19–20_

## 10.3 Containers
**Containers** package an application together with all its dependencies (runtime, libraries, config) into a portable unit. Unlike a Virtual Machine, a container does not include an entire OS — it shares the host kernel. This makes containers:

* Much faster to start than VMs (seconds vs minutes)
* Lighter on resources (many containers per host vs few VMs)
* Consistent across environments — works the same in dev, staging, and production
* Easy to scale horizontally by spinning up more instances

**Container management:** Docker (single host), Kubernetes (orchestrating many containers across many hosts). Kubernetes handles load balancing, rolling updates, self-healing (restart failed containers), and service discovery.

**Why containers matter for PaaS/FaaS:** these platforms don’t give you a VM. Containers solve the dependency problem — each function or app arrives as a self-contained runnable unit with no setup required on the host.

_Lecture 20_

## 10.4 Edge Computing & The Fog
**Cloud:** centralised data centres, high compute, high latency (data must travel far).
**Edge:** computing performed close to the data source (e.g. on the device, or in roadside servers). Very low latency but limited computation.
**Fog:** an intermediate layer between Edge and Cloud. More powerful than Edge; lower latency than Cloud. Often deployed in nearby infrastructure (e.g. mobile base stations).
**Use case:** self-driving cars. The vehicle makes basic decisions onboard (millisecond latency). Sends relevant data to Edge (roadside servers for nearby vehicle coordination). Fog aggregates area-wide data. Cloud handles global analysis, model updates, and non-time-critical tasks.
**Benefits:** reduces data sent to cloud; faster responses; enables IoT at scale; privacy (sensitive data can stay local).

_Lecture 20_

## 10.5 Cloud Benefits & Risks

Benefits | Risks
-- | --
Cost — pay as you go; no hardware procurement | Reliability — provider outages affect all customers
Unlimited scalability (automatic or manual) | Security — who can see your data? Provider is a high-value target
Speed of deployment — no hardware setup | Unpredictable costs if demand spikes unexpectedly
Managed maintenance and updates | Vendor lock-in — hard to migrate between providers
Global reach — deploy in any region | Latency — data centre may be geographically distant
Built-in backup and redundancy options | Compliance — data sovereignty issues with some jurisdictions

 _Lecture 20_
