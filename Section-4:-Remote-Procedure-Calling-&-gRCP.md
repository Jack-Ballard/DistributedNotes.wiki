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