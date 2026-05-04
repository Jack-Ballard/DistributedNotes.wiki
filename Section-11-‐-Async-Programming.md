# Section 11 - Async Programming
Definitions
Synchronous: tasks run sequentially, blocking execution.
Asynchronous: non-blocking; starts a task and continues, resumes when complete.
Multithreading: multiple threads executing concurrently (parallel work).
Async vs Multithreading
Async: best for waiting on external operations (I/O).
Multithreading: best for CPU-intensive parallel work.

Summary:

Async = avoid waiting
Multithreading = do work in parallel
When to Use What
Use Async when:
Network requests (APIs, HTTP)
Database access
File I/O
Keeping UI responsive
Handling many requests (server)
Use Multithreading when:
Heavy computation
Tasks need true parallel execution
Use Both when:
Background processing + non-blocking flow needed
Avoid Async when:
Task is quick and non-blocking already
Where It’s Used
Client
Prevent UI freezing
Fetch data in background while user interacts
Server
Handle multiple operations efficiently
Non-blocking DB/API calls
C# Key Concepts
async: marks method as asynchronous
await: pauses method without blocking
Task: represents async operation
Task<T>: returns a value
Execution Patterns
Start async task:
await GetData();
Force synchronous (blocking):
GetData().Wait();
Multiple tasks:
Task t1 = GetData();
Task t2 = GetData();
Task.WaitAll(t1, t2);
Exam Triggers
UI freezing → Async
Network/database delay → Async
Heavy computation → Multithreading
Many concurrent requests → Async (server)