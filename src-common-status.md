# Status & Error Handling (status.h)

### Overview

KVMemo is a performance-focused, concurrent key-value store. To keep the codebase reliable, maintainable, and production-friendly, we use a unified error-handling mechanism across all modules.

The file src/common/status.h defines the foundational Status type and the StatusCode enum, which together provide a consistent way to represent the outcome of any operation.

***

### Why We Need a Status Type

In production systems, error handling must be :
 - Consistent across networking, parsing, storage, eviction, and metrics.
 - Fast (minimal overhead).
 - Readable for developers.
 - Easy to log.
 - Cross-platform.
 - Stable API (to avoid breaking changes later).

We intentionally avoid exceptions as a core control-flow mechanism because :
 - They can introduce overhead in performance-critical code paths.
 - They complicate error propagation in multi-threaded systems.
 - Many production systems prefer explicit error handling for reliability.


***

### Design Goals

The Status implementation is designed with the following goals :

1) Lightweight and efficient
Status is small, cheap to copy, and contains only:
 - a StatusCode
 - an optional human-readable message

2) Explicit success/failure semantics
A Status is always in one of two states:
 - OK (StatusCode::kOk)
 - Error (any other code)


3) Stable, production-ready API

The API is intentionally minimal and stable.
Once committed, `status.h` should not require frequent changes.

***

### StatusCode Enum

StatusCode provides standardized categories of failures.
It is intentionally kept small to avoid unnecessary complexity.

Categories

1. Generic failures
 - kUnknown
 - kInvalidArgument
 - kNotFound
 - kAlreadyExists
 - kPermissionDenied

2. Networking / protocol
 - kProtocolError
 - kNetworkError
 - kTimeout

3. System/resource failures
 - kResourceExhausted
 - kInternalError

***

### Status Class

The Status class is the main return type for operations across KVMemo.

Core API
 - Status::Ok()
 - Status::Error(code, message)
 - Named helpers:
     - Status::InvalidArgument(...)
     - Status::NotFound(...)
     - Status::NetworkError(...) etc

***

### Logging & Debugging

The method ToString() produces a consistent log-friendly representation:
 - "OK" for success
 - "CODE: message" for failures

Example output:
` - INVALID_ARGUMENT: key cannot be empty`
 `- NETWORK_ERROR: connection reset by peer`

***

### Usage Guidelines

To keep the codebase consistent, all modules should follow these rules:
Prefer named helper constructors

Instead of:
`return Status::Error(StatusCode::kInvalidArgument, "bad input");`
Use:
`return Status::InvalidArgument("bad input");`


Keep messages clear and actionable

A good message:
 - explains what went wrong
 - includes the key/command when possible
 - avoids vague text like “failed”

Example: `return Status::InvalidArgument("SET requires key and value");`

Do not embed sensitive data in messages
Even though KVMemo can store passwords/images/blobs, status messages must never log raw values.

***

### Testing

Status supports equality comparison, which is useful in unit tests:
`EXPECT_EQ(status, Status::NotFound("missing key"));`

***

### Engineering Notes

Why not `std::expected<T, E>?`
std::expected is a C++23 feature and is not consistently available across all compilers/toolchains.

KVMemo targets C++20 for maximum cross-platform compatibility.
