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
