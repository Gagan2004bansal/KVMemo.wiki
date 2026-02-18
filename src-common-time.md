### Time Utilities (src/common/time.h)

***

### Overview

KVMemo is a high-performance, concurrent key-value store that relies heavily on accurate and consistent time handling for multiple subsystems such as:
 - TTL expiration.
 - LRU access tracking.
 - Metrics and latency measurement.
 - Benchmarking and profiling.

The file src/common/time.h defines the centralized time abstraction used across the entire codebase.

***

# Why a Centralized Time Module?


In production systems, time-related logic is often a source of subtle bugs due to:


- inconsistent units (seconds vs milliseconds)
- mixing wall-clock and monotonic time
- incorrect conversions
- system time adjustments (NTP sync, manual changes, DST)


To avoid these issues, **KVMemo** uses a single, well-defined time module that standardizes:


- timestamp types  
- time sources  
- conversions  

---

# Key Design Goals

The time module is designed to be:

## 1) Consistent

All modules use the same unit conventions:

- **epoch time in milliseconds** for TTL timestamps  
- **steady (monotonic) clock** for latency and duration measurement  

## 2) Correct

We explicitly separate:

- wall-clock time (`system_clock`)
- monotonic time (`steady_clock`)

This prevents common production issues where system clock changes break timeouts or latency tracking.


## 3) Minimal and stable


The API is intentionally small and stable to reduce churn in the codebase.

---

### Clock Class
Purpose

The Clock class provides a centralized and consistent API for accessing time.
It is implemented as a static-only utility class:
 - no instances
 - no internal state
 - cross-platform safe

***

### Where This Will Be Used

This module is foundational and will be used across:

- `core/ttl_index.h`
- `eviction/ttl_manager.h`
- `core/lru_cache.h`
- `metrics/latency_tracker.h`
- `benchmarking scripts and load tests`
