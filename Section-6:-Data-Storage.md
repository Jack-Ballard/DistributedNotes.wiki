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

  | JSON | XML
-- | -- | --
Verbosity | Less verbose | More verbose (opening and closing tags)
Readability | Easy for developers to read | Very human-readable
Web support | Native to JavaScript; default for REST APIs | Used in SOAP, older enterprise systems
Relationships | Easy to represent via nested objects | Can be difficult (e.g. circular references)
Best for | REST APIs, web and mobile apps | SOAP web services, config files, enterprise

_Lecture 9_
