# Entry – Shard-Level Key-Value Record

## Overview

`Entry` represents a single stored value inside a shard of the KVMemo storage engine.

It encapsulates:

- Binary-safe value storage  
- Creation timestamp  
- Expiration timestamp (TTL support)  
- Lightweight metadata hooks  

`Entry` is intentionally minimal and performance-focused. It is designed to be fast, compact, and free of unnecessary abstraction overhead.

---

# Design Intent

## Lightweight by Design

`Entry` does **not** store the key.

The key is owned by the shard’s internal hash table. This avoids:

- Key duplication  
- Unnecessary memory overhead  
- Cache inefficiency  

This separation keeps memory usage proportional and predictable.

---

## Binary-Safe Storage

Values are stored as strings, enabling:

- Binary-safe payloads  
- Arbitrary byte sequences  
- Flexible protocol support  

No encoding assumptions are made at this layer.

---

## TTL Support (Expiration Model)

Each entry optionally supports TTL (Time-To-Live).

### Expiration Model

- `expire_at = 0` → No expiration  
- `expire_at > 0` → Expiration timestamp (epoch millis)  

Expiration is evaluated using the centralized clock module.

TTL is implemented as **absolute expiration time**, not relative time.  
This avoids recalculation overhead and simplifies expiry checks.

---

# Timestamp Fields

Each entry tracks:

| Field | Purpose |
|-------|---------|
| Creation Timestamp | When the value was inserted or last updated |
| Expiration Timestamp | When the value becomes invalid |

All timestamps use **epoch milliseconds** for consistency across the system.

---

# Core Responsibilities

`Entry` is responsible for:

- Holding the value
- Tracking creation time
- Tracking expiration time
- Reporting expiration state
- Calculating remaining TTL

`Entry` is NOT responsible for:

- Memory limits
- Eviction decisions
- Concurrency control
- Background expiration sweeps
- Metrics tracking

Those responsibilities belong to higher-level components (Shard, TTL manager, Eviction manager).

---

# Expiration Semantics

## Has TTL
Indicates whether expiration is configured.

## Is Expired
Checks current time against expiration timestamp.

## Remaining TTL
Returns:

- `0` → No TTL configured  
- `0` → Already expired  
- Remaining milliseconds → If active  

This makes TTL queries safe and deterministic.

---

# Update Behavior

Updating an entry:

- Replaces the stored value
- Resets the creation timestamp
- Recalculates expiration if TTL is provided

If TTL is not specified during update, the entry becomes non-expiring.

This ensures clear and predictable lifecycle semantics.

---

# Thread Safety Model

`Entry` is **not internally synchronized**.

Synchronization is handled at the shard level.

### Why?

- Avoids per-entry locking overhead
- Prevents lock duplication
- Maintains higher throughput
- Keeps object size small

This follows proper concurrency layering principles.

---

# Memory Layout Considerations

The class is structured to:

- Keep frequently accessed fields close together
- Avoid virtual functions
- Avoid dynamic polymorphism
- Minimize heap fragmentation beyond the value string

This improves:

- Cache locality
- Access latency
- Predictable memory behavior

---

# Architectural Placement

Located in the core storage layer.

It is:

- Owned by shards
- Independent of networking
- Independent of eviction logic
- Independent of metrics

This keeps it a pure storage record abstraction.

---

# Design Principles Applied

## Single Responsibility Principle
Manages only value and lifecycle metadata.

## Encapsulation
Internal timestamps and value storage are not directly mutable from outside.

## Performance-First Design
No unnecessary abstraction layers or runtime overhead.

---

# Design Summary

`Entry` is the fundamental data unit of KVMemo.

It provides:

- Binary-safe value storage
- Efficient TTL handling
- Deterministic expiration checks
- Minimal memory footprint
- High-performance access characteristics

It is intentionally simple, predictable, and production-oriented — forming the core storage primitive of the KV engine.