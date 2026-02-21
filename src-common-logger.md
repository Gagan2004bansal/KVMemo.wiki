# Logger Module

## Overview

The **Logger module** provides a centralized, thread-safe logging mechanism for KVMemo.  
It ensures consistent formatting, minimal runtime overhead, and production-ready observability support.

The logger is designed to:

- Provide structured log output  
- Support multiple log levels  
- Be thread-safe  
- Minimize performance impact  
- Be easy to extend (file logging, async logging, JSON logging, etc.)

---

## Why a Centralized Logger?

In distributed or concurrent systems, logging is critical for:

- Debugging production issues  
- Monitoring system health  
- Tracing request flow  
- Performance analysis  
- Failure diagnostics  

Without a centralized logger:

- Logs become inconsistent  
- Log levels vary across modules  
- Debugging multi-threaded issues becomes difficult  
- Log formatting becomes fragmented  

KVMemo enforces a single logging abstraction to maintain consistency across all layers.

---

## Design Goals

### 1. Thread Safety

KVMemo is multi-threaded.  
The logger ensures:

- Atomic log writes  
- No interleaved log messages  
- Safe usage across worker threads  

---

### 2. Minimal Overhead

Logging must not degrade:

- Latency  
- Throughput  
- Memory footprint  

Design decisions:

- Log level filtering before formatting  
- No dynamic memory allocation in hot paths (where possible)  
- Lightweight formatting  

---

### 3. Configurable Log Levels

Supported levels:

- `DEBUG`
- `INFO`
- `WARN`
- `ERROR`
- `FATAL`

Each level represents increasing severity.

---

### 4. SOLID Principles Applied

#### Single Responsibility Principle (SRP)

Logger is responsible only for:

- Formatting  
- Level filtering  
- Output handling  

It does not:

- Handle metrics  
- Manage files externally  
- Control application lifecycle  

---

#### Open/Closed Principle (OCP)

Logger can be extended to:

- File logging  
- JSON structured logs  
- Syslog  
- Remote logging  

Without modifying existing logic.

---

#### Dependency Inversion Principle (DIP)

Higher-level modules depend on the Logger abstraction, not concrete implementation details.

---

## Log Format

Standard log format: [YYYY-MM-DD HH:MM:SS.mmm] [LEVEL] [THREAD_ID] message

Example: [2026-02-21 20:15:33.124] [INFO] [139912883283712] Server started on port 8080


This ensures:

- Timestamp precision (milliseconds)  
- Thread visibility  
- Readability  
- Production traceability  

---

## Architectural Placement

**Location:** 

src/common/logger.h


**Reason:**

Logger is:

- Used across `core`, `protocol`, `net`, `server`, `metrics`  
- A cross-cutting concern  
- Not domain-specific  

Hence placed under `common`.

---

## Usage Example

```cpp
LOG_INFO("Server initialized");
LOG_DEBUG("Accepted connection from ", client_ip);
LOG_ERROR("Shard lookup failed for key=", key);
```
***

### **Log Level Strategy in Production**

Recommended:

- Development: DEBUG
- Staging: INFO
- Production: INFO or WARN
- Performance Benchmark: ERROR only

This ensures minimal logging overhead in high-performance runs.
