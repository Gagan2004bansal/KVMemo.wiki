# TTL Index – Expiration Scheduling Engine

## Overview

`TTLIndex` is responsible for tracking key expiration in KVMemo.

It provides:

- Efficient expiration scheduling
- Time-ordered key tracking
- Fast retrieval of expired keys

It **does not delete entries**.  
It only identifies which keys should expire.

Actual deletion is performed by the `Shard`.

---

## Why TTL Index Is Needed

A naïve approach would scan all entries to check expiration.

That results in:

- **O(n)** per cleanup cycle
- Poor scalability beyond 1M+ keys
- High CPU overhead under write-heavy workloads
- Weak real-time expiration guarantees

Instead, `TTLIndex` maintains keys ordered by expiration time.

This allows:

- Efficient lookup of earliest expiration
- Expired key collection without scanning the entire dataset
- Predictable and scalable cleanup behavior

---

## Data Structure Design

Internally, `TTLIndex` maintains:

- A sorted structure keyed by expiration timestamp
- A hash index mapping key → expiration timestamp

### Why This Combination?

#### 1. Sorted Timestamp Structure

- Maintains expiration times in ascending order
- Earliest expiration always accessible
- O(log n) insert/remove

#### 2. Key-to-Timestamp Index

- O(1) lookup of a key’s expiration
- Enables efficient TTL updates
- Allows direct removal without scanning buckets

Together, these ensure deterministic performance.

---

## Time Complexity

| Operation        | Complexity |
|-----------------|------------|
| Upsert TTL       | O(log n)   |
| Remove TTL       | O(log n)   |
| Collect Expired  | O(k log n) |

Where:

- n = number of TTL-enabled keys
- k = number of expired keys collected

This is significantly better than O(n) full scans.

---

## Responsibilities

### TTLIndex is responsible for:

- Tracking expiration timestamps
- Updating expiration entries
- Identifying expired keys

### TTLIndex is NOT responsible for:

- Storing values
- Managing memory
- Capacity-based eviction
- Thread synchronization

This keeps Single Responsibility Principle intact.

---

**Used by**

- core::Shard
- eviction::TTLManager (future orchestration layer)

### Expiration Flow

1. Entry created with TTL
2. Shard inserts key into TTLIndex
3. Cleanup cycle calls expiration collection
4. Shard deletes returned keys
5. Metrics updated

---

## SOLID Principles Applied

### Single Responsibility Principle

Handles expiration ordering only.

### Open/Closed Principle

Expiration strategy can evolve independently of Shard.

### Dependency Inversion Principle

Shard depends on expiration abstraction rather than raw dataset scanning.

---

## Why Not Store Expiration Only Inside Entry?

`Entry` does store `expire_at`, but:

- It does not provide global ordering
- It cannot efficiently identify earliest expiration
- Scanning all entries would be expensive

TTLIndex complements Entry:

- Entry = metadata holder
- TTLIndex = scheduling engine

---

## Thread Safety Model

TTLIndex is intentionally **not thread-safe**.

Reason:

- Shard owns synchronization
- Avoids redundant locking
- Improves scalability

Concurrency boundary is clearly defined at shard level.

---

## Memory Characteristics

- Stores keys only
- No value duplication
- Memory overhead proportional to TTL-enabled keys
- Keys without TTL are not tracked

Lightweight and efficient.

---

## Interview Explanation

If asked:

**Why use ordered structure instead of priority queue?**

Strong answer:

Because we need efficient removal and update of arbitrary keys.
Priority queues do not support efficient deletion of arbitrary elements.
Using ordered timestamps + key index guarantees deterministic O(log n) updates.

---

## Relationship With Other Core Components

TTLIndex integrates with:

- core::Entry → provides expire_at metadata
- core::Shard → performs actual deletion
- core::LRUCache → handles memory eviction

Important:

TTL-based expiration and memory-based eviction are independent concerns.

This separation is intentional and architecturally clean.