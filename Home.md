Welcome to the DistributedNotes wiki!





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

