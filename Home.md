Welcome to the DistributedNotes wiki!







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

