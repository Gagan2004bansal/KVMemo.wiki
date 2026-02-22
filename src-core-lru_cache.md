# LRU Cache – Core Eviction Index

## Overview

`LRUCache` is a lightweight, **O(1)** Least Recently Used (LRU) tracking structure used by the KV engine for eviction decisions.

It **does not store values** — it only tracks **key recency**.

This strict separation keeps the architecture clean and aligned with SOLID principles.

---

## Why LRU?

In an in-memory key-value store, memory is finite.  
When capacity is exceeded, the system must decide:

- Which key should be evicted?
- Based on what policy?

**LRU (Least Recently Used)** is widely adopted because:

- It approximates **temporal locality**
- Frequently accessed keys remain hot
- Stale keys are evicted first
- It provides deterministic and predictable behavior

---

## Design Responsibilities

`LRUCache` is responsible for:

- Tracking key access order
- Returning eviction candidates
- Maintaining strict **O(1)** operations

It is **not responsible for**:

- Storing values  
- Deleting entries  
- Logging  
- Managing memory limits  
- Handling TTL  

Those responsibilities belong to:

- `Shard`
- `EvictionManager`

This enforces **Single Responsibility Principle (SRP)**.

---

## Data Structure Design

The implementation uses:

- `std::list<Key>` → Maintains recency ordering
- `std::unordered_map<Key, iterator>` → Provides O(1) lookup

### Why This Combination?

- `list` allows O(1) move-to-front
- `unordered_map` provides O(1) existence checks
- `splice()` avoids memory reallocation during reordering

---

## Time Complexity

| Operation | Complexity |
|------------|------------|
| Touch      | O(1)       |
| Remove     | O(1)       |
| Evict      | O(1)       |

All operations are constant time.

---

## Recency Ordering

- **Front → Most Recently Used (MRU)**
- **Back → Least Recently Used (LRU)**

Eviction candidate is always taken from the **back**.

---

## Thread Safety Model

`LRUCache` is intentionally **not thread-safe**.

### Reason

Synchronization happens at the **Shard level**.

Adding locks inside LRU would:

- Increase overhead
- Reduce scalability
- Duplicate locking
- Violate concurrency layering

This ensures efficient multithreaded performance without unnecessary contention.

---

## Memory Characteristics

- Stores only keys
- No value duplication
- Memory overhead proportional to tracked keys
- No virtual table overhead
- No dynamic polymorphism

The structure is compact and cache-friendly.

---


### Why in Core?

- Eviction logic belongs to the storage engine
- Used by `Shard` and `EvictionManager`
- Independent of networking and protocol layers

This maintains clean architectural boundaries.

---

## Example Flow

1. Key accessed → `Touch(key)`
2. Capacity exceeded → returns `true`
3. `Shard` calls `PopEvictionCandidate()`
4. Corresponding entry removed from storage
5. Metrics updated

---

## Why Separate LRU from Shard?

Eviction is a **policy concern**, not a storage concern.

This separation:

- Improves testability
- Enables strategy replacement (LFU, ARC, etc.)
- Keeps shard focused on data integrity
- Maintains clear architectural boundaries

---

## SOLID Principles Applied

### Single Responsibility Principle
Manages only recency ordering.

### Open/Closed Principle
Eviction strategies can be replaced without modifying shard logic.

### Liskov Substitution Principle
Future eviction policies can replace LRU transparently.

### Interface Segregation
Minimal, focused API surface.

### Dependency Inversion
High-level modules depend on eviction abstractions, not concrete implementations.

---

## Design Summary

`LRUCache` acts as a **core eviction index**, providing:

- Deterministic O(1) performance
- Clean separation of concerns
- High scalability in multithreaded environments
- Extensible eviction strategy support

It is a deliberate low-level design decision that keeps the KV engine modular, testable, and production-ready.