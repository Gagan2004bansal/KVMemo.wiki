# Config – Global Runtime Settings

## Overview

The configuration module defines the **central runtime configuration object** for KVMemo.

It is designed to:

- Keep configuration strongly typed and centralized
- Avoid global mutable state
- Validate values at startup
- Provide safe development defaults
- Scale cleanly for production environments

The configuration must be validated once during startup before constructing core components.

---

## Design Philosophy

The configuration system follows these core principles:

### 1. Strong Typing Over Macros
All configuration values are expressed using explicit types (`std::size_t`, `std::uint64_t`, etc.), avoiding ambiguous macros or string-based configs.

### 2. No Global Mutable State
Configuration is passed explicitly to components. This improves:

- Testability  
- Predictability  
- Dependency clarity  

### 3. Early Validation
Invalid configurations fail fast at startup rather than causing undefined runtime behavior.

### 4. Stable Interface
The configuration object is referenced across many modules. It must remain stable and backwards-compatible as the system evolves.

---

# Eviction Policy

## Purpose

Defines how the system evicts keys when memory capacity is exceeded.

### Supported Policies

| Policy | Description |
|--------|------------|
| `None` | No eviction. Writes may fail when memory is exhausted. |
| `LRU`  | Least Recently Used eviction policy. |

> TTL is not considered an eviction policy. It is expiration logic handled separately.

Default policy: **LRU**

---

# Configuration Parameters

## Storage & Memory

### Shard Count
Number of independent shards in the in-memory store.

- Must be greater than zero
- Must be a **power of two**

**Why power of two?**  
Allows fast shard selection using bit-masking instead of modulo operations.

Default: `64`

---

### Maximum Memory (Bytes)
Global memory limit across all shards.

- Triggers eviction when exceeded
- Must be greater than zero

Default: `256 MB`  
(Safe for development machines and laptops)

---

### Maximum Value Size (Bytes)
Maximum allowed size of a single stored value.

Protects against:

- Pathological memory usage
- Malicious oversized payloads

Constraints:

- Must be greater than zero
- Must be less than or equal to total max memory

Default: `8 MB`

---

## Networking

### Listen Port
TCP port used by the KVMemo server.

- Must be a valid non-zero port

Default: `8080`

---

### Maximum Connections
Soft limit for simultaneous client connections.

- Enforced at the server layer
- Exceeding this results in connection rejection

Default: `4096`

---

### Worker Threads
Number of worker threads handling client requests.

- `0` means auto-detect (decided at runtime)
- If explicitly set, must be ≤ 1024

Default: `0` (auto-detect)

---

## TTL (Time-To-Live)

### Enable TTL
Enables automatic key expiration.

If disabled:

- Keys never expire automatically
- TTL-related commands may return errors

Default: `Enabled`

---

### TTL Sweep Interval (ms)
Interval for the background expiry sweep thread.

- Must be greater than zero if TTL is enabled
- Controls how frequently expired keys are cleaned up

Default: `250 ms`

Balanced for responsiveness without excessive CPU usage.

---

## Metrics

### Enable Metrics
Enables lightweight, thread-safe metrics tracking.

Metrics may include:

- QPS (Queries Per Second)
- Memory usage
- Eviction counts
- TTL expiry counts
- Latency percentiles (future support)

Default: `Enabled`

Metrics must remain low-overhead and production-safe.

---

# Validation Model

The configuration object provides a validation mechanism that ensures:

- No zero-capacity systems
- No invalid memory bounds
- No invalid ports
- No unsafe shard layouts
- No logically inconsistent settings

Validation rules enforce:

- `shard_count > 0`
- `shard_count` is power-of-two
- `max_memory_bytes > 0`
- `max_value_bytes > 0`
- `max_value_bytes ≤ max_memory_bytes`
- `listen_port > 0`
- `max_connections > 0`
- `worker_threads ≤ 1024` (if explicitly set)
- `ttl_sweep_interval_ms > 0` when TTL enabled
- Eviction policy must be recognized

This guarantees that all downstream components operate under safe assumptions.

---

# Architectural Role

The configuration system:

- Is shared across core, networking, and metrics layers
- Is independent of protocol logic
- Is constructed and validated during server initialization
- Is treated as immutable after startup

This ensures deterministic behavior and avoids runtime reconfiguration hazards.

---

# Design Benefits

- Clear separation of concerns
- Predictable startup behavior
- Easy test configuration injection
- Safe defaults for development
- Scalable for production workloads
- Future-ready for additional policies and features

---

# Design Summary

The configuration module acts as the **single source of truth** for system behavior.

It enforces:

- Safety through validation
- Performance through constrained design
- Clarity through explicit types
- Stability through immutability

This foundation ensures KVMemo remains reliable, scalable, and production-ready.