# Section 9: Concurrency

## 9.1 Why Concurrency Matters
Distributed applications are inherently concurrent: many clients hit one server, clients use multiple servers simultaneously. Without concurrency control, data can be corrupted.

_Lectures 17–18_
## 9.2 Problems with Simultaneous Access

**Lost Updates**
Two processes read the same value, both compute a change, both write back — only the last write survives. The first write is lost. Example: two bank deposits to the same account.

**Inconsistent Retrieval**
One process reads many related values whilst another is in the middle of updating them. The reader sees a mixture of old and new values, producing an incorrect result.

**Dirty Read**
Process A partially updates data. Process B reads the partially-updated data. Process A aborts and rolls back. Process B now has data that never officially existed.

## 9.3 Transactions & ACID

**Transactions** are sequences of operations that must all succeed or all fail together.
* **Atomicity:** all-or-nothing; if any step fails the whole transaction rolls back
* **Consistency:** transaction moves the system from one valid state to another
* **Isolation:** each transaction executes without interference from others
* **Durability:** once committed, changes survive crashes

## 9.4 Serial Equivalence

Concurrent transactions are safe if their combined effect is the same as if they had run serially (one after the other). If Read/Write or Write/Write operations on the same objects are interleaved in a way that produces a different result from any serial ordering, the transactions are NOT serially equivalent and can cause errors.
* **Read/Read:** no conflict. Safe to execute concurrently.
* **Read/Write:** possible conflict. Order of execution matters.
* **Write/Write:** conflict. Last write wins; earlier write lost.
## 9.5 Locking
**Pessimistic approach:** assume conflicts will happen; lock the resource before accessing it.

**Simple Locking**
* Place a lock on an object before accessing it; release when done
* Other processes that need the locked object must wait in a queue
* Locks must be set atomically (only one process can set a lock at a time)
* In C#: lock (myLockObject) { /* critical section */ }

**Mutex (System-Wide Lock)**
A Mutex extends locking across multiple applications or processes. Use Mutex.WaitOne() to acquire and ReleaseMutex() to release. Useful when multiple services on the same machine share a resource.

**Semaphore**
Allows a configurable number of concurrent accesses (not just 1). Semaphore(initial, max). Useful for rate-limiting database connections or thread pool management.

**ReaderWriter Lock**
Optimises for the common case: many readers, few writers. Multiple threads can hold the read lock simultaneously. Write lock is exclusive. Upgrade path from read to write exists but can deadlock if two threads both hold read and both request write.

**Hierarchical Locking**
Locks exist at different levels of granularity (whole database → table → row → field). Lock at the appropriate level to balance concurrency (fine-grained) vs. overhead (coarse-grained).

**Deadlocks**
Process A holds lock X and waits for lock Y. Process B holds lock Y and waits for lock X. Neither can proceed.

_Lecture 18_

## 9.6 Optimistic Concurrency Control (OCC)
**Optimistic approach:** assume conflicts are rare; let transactions proceed freely. Check for conflicts only when committing.

**Three Phases**
* Working: transaction reads and modifies data in local memory
* Validation: before committing, check whether any conflicting transactions have been committed since this transaction started. If yes: abort and retry. If not: proceed.
* Update: write changes to the data store

**OCC in Entity Framework (Row Versioning)**

Add a [Timestamp] byte[] RowVersion property to each entity class. EF automatically checks the RowVersion before saving. If the version has changed since the entity was loaded, a DbUpdateConcurrencyException is thrown. The application must catch this, reload fresh data, re-apply changes, and retry the save.

**OCC vs Locking Comparison**

  | Locking (Pessimistic) | OCC (Optimistic)
-- | -- | --
Assumption | Conflicts are common | Conflicts are rare
Blocking | Yes — other processes wait | No — processes run freely
Deadlock risk | Yes | No
Overhead on no-conflict | Lock acquisition overhead even if no conflict | Only small version check at save time
Overhead on conflict | Waiting time; then resumes | Complete restart of transaction
Best for | High-conflict, many writes | Low-conflict, mostly reads, occasional writes

## 9.6 Timestamping

Each transaction is given a unique timestamp. Each object tracks the timestamp of its last read and last write. An operation is only valid if the object’s timestamps are older than the current transaction’s timestamp. Otherwise the transaction is aborted and restarted with a new timestamp.

**No deadlocks** (a transaction is aborted rather than waiting). No lock overhead. **Drawback:** long-running transactions are frequently aborted and restarted if there is high write activity.

_Lectures 17–18; Lab: Optimistic Concurrency Control_