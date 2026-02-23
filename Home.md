# KVMemo — A high performance, cross-platform in-memory key-value store

KVMemo is a high-performance, in-memory key-value store written in modern C++ (C++20). It is designed to explore and demonstrate core systems engineering concepts such as concurrency control, memory management, eviction strategies, TTL-based expiration, and modular architecture.

The project focuses on building a production-style storage engine from scratch, with clear separation of concerns, SOLID design principles, and scalable low-level design (LLD). It implements features such as shard-based storage, LRU eviction, time-based expiration (TTL), thread pooling, and a custom protocol layer.

KVMemo is built using:
  - C++20
  - CMake
  - STL data structures
  - Multi-threading (std::thread, synchronization primitives)
  - Custom networking layer (TCP-based)
  - Modular architecture (core, protocol, server, eviction, metrics)

The primary goal of KVMemo is to deeply understand how real-world systems manage memory, concurrency, and performance — while keeping the implementation clean, extensible, and production-oriented.

Author: Gagan Bansal