# Foundation Layer (base/)

## Update Summary
**Changes Made**
- Added comprehensive C++26 contract support foundation documentation
- Documented HSBA_PRE and HSBA_POST macros for compile-time contract enforcement
- Added reusable predicate functions (not_null, in_range, not_empty, valid_index, is_positive, etc.)
- Updated InplaceVector and PolygonFill examples showing contract usage
- Enhanced compile-time safety section with contract enforcement patterns

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [C++26 Contract Support Foundation](#c26-contract-support-foundation)
7. [UTF-8 Path Support System](#utf-8-path-support-system)
8. [Dependency Analysis](#dependency-analysis)
9. [Performance Considerations](#performance-considerations)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Conclusion](#conclusion)
12. [Appendices](#appendices)

## Introduction
The `base/` directory is the foundation layer for HsBaSlicer. It provides type-erased object handling, reflection-style dispatch, memory and object pools, a thread pool with coroutine integration, a singleton helper, C++20 concepts for compile-time constraints, **C++26 contract enforcement**, coroutine primitives, a delegate/event system, and comprehensive UTF-8 path support for cross-platform Unicode compatibility. These components are reused by higher-level slicing modules such as model processing, path generation, support generation, and pipeline orchestration.

This document explains how these building blocks work together, how to use them safely, and what performance and safety trade-offs they introduce. The C++26 contract support provides compile-time contract enforcement through pre/post specifiers, while the UTF-8 path support system ensures proper Unicode handling across all platforms, particularly addressing Windows ANSI code page limitations through manifest-based configuration.

## Project Structure
The foundation layer is organized around focused headers:

- Type erasure and reflection: `any_object.hpp`, `any_object.cpp`
- Memory and object lifetime: `memory_pool.hpp`, `object_pool.hpp`
- Concurrency: `thread_pool.hpp`, `coroutine.hpp`
- Global state: `singleton.hpp`
- Compile-time type contracts: `concepts.hpp`
- **New**: C++26 contract enforcement: `contracts.hpp`
- Callback and event patterns: `delegate.hpp`
- **New**: UTF-8 path encoding and conversion: `encoding_convert.hpp`, `encoding_convert.cpp`
- **New**: Windows UTF-8 manifest integration: `hsba_utf8.manifest`, `HsBaWindowsUtf8.cmake`

```mermaid
graph TB
base["base/ Foundation Layer"]
any["AnyObject<br/>Type Erasure + Reflection"]
mem["MemoryPool / StaticMemoryPool<br/>Fixed-Pool Allocators"]
objpool["NamedObjectPool<br/>Named Shared Object Pool"]
tp["ThreadPool<br/>Task Queue + Workers"]
coro["Coroutines<br/>Task / Generator / Executors"]
sing["Singleton<br/>Thread-Safe Global Access"]
concepts["Concepts<br/>Compile-Time Constraints"]
contracts["Contracts<br/>C++26 Pre/Post Specifiers"]
del["Delegate / Event / EventSource<br/>Callback Aggregation"]
enc["Encoding Convert<br/>UTF-8 Path Support"]
win["Windows UTF-8 Manifest<br/>Process Code Page Configuration"]
base --> any
base --> mem
base --> objpool
base --> tp
base --> coro
base --> sing
base --> concepts
base --> contracts
base --> del
base --> enc
base --> win
any --> concepts
tp --> coro
tp --> concepts
del --> concepts
enc --> concepts
contracts --> concepts
```

## Core Components
This section summarizes the foundational primitives and their roles.

| Component | Responsibility | Key Interfaces | Typical Use in HsBaSlicer |
|---|---|---|---|
| `AnyObject` | Type-erased wrapper with runtime method dispatch and field traversal | `cast<T>()`, `Invoke()`, `ForeachField()` | Dynamic typing, scripting bridges, generic serialization |
| `TypeInfo` | Runtime metadata for a registered type | `Name`, `destroy`, `copy`, `move`, `fields`, `methods` | Enables reflection-like behavior for `AnyObject` |
| `MemoryPool` / `StaticMemoryPool` | Fixed-capacity allocators compatible with STL containers | `allocate`, `deallocate`, `construct`, `destroy` | Performance-critical allocations during mesh or polygon processing |
| `NamedObjectPool` | Named shared-object registry with capacity limits | `emplace`, `get`, `remove`, `Cleanup` | Reusable models, caches, or pipeline stage objects |
| `ThreadPool` | Worker-thread task queue with futures | `submit`, `WaitAll`, `PendingTasks`, `ActiveTasks` | Parallel slicing, path optimization, I/O-bound work |
| `Task` / `Generator` | C++20 coroutine abstractions | `then`, `catching`, `finally`, `yield_value` | Asynchronous pipelines and streaming generators |
| `IExecutor` / `AsyncExecutor` / `NoopExecutor` | Execution policy for coroutines | `execute(func)` | Control where coroutine continuations run |
| `Singleton` | Thread-safe global instance access | `GetInstance(args...)` | Configuration, logging, or shared resources |
| `Concepts` | Compile-time type requirements | `String`, `StdHash`, `TAllocator`, `Addable`, etc. | Enforce API contracts without runtime checks |
| **`HSBA_PRE` / `HSBA_POST`** | **C++26 contract enforcement macros** | **pre/post function contract specifiers** | **Compile-time contract validation** |
| **`Contracts::` predicates** | **Reusable contract conditions** | `not_null`, `in_range`, `valid_index`, `is_positive`, etc. | **Contract condition expressions** |
| `Delegate` / `Event` / `EventSource` | Multicast callbacks and events | `Add`, `Invoke`, `RaiseEvent` | Pipeline events, progress notifications, plugin hooks |
| **`utf8_to_path` / `path_to_utf8`** | **Cross-platform UTF-8 path conversion** | **UTF-8 ↔ std::filesystem::path** | **Unicode file paths across all platforms** |
| **`utf8_to_local` / `local_to_utf8`** | **Local encoding conversion for narrow APIs** | **UTF-8 ↔ Local narrow encoding** | **Third-party library compatibility (libigl, CGAL, OpenCASCADE)** |

## Architecture Overview
The foundation layer forms a layered base:

- Concepts define compile-time contracts used across the layer.
- **Contracts provide C++26 language-level contract enforcement** using pre/post specifiers.
- `AnyObject` depends on concepts and error types to provide dynamic typing.
- `ThreadPool` integrates with coroutines through an executor interface.
- `NamedObjectPool` manages long-lived shared objects that may be wrapped in `AnyObject`.
- `Singleton` provides controlled global access to configuration or services.
- `Delegate` and `EventSource` enable decoupled communication between pipeline stages.
- **Encoding conversion utilities provide cross-platform Unicode path handling**, with Windows-specific manifest integration for full UTF-8 support.

```mermaid
classDiagram
class TypeInfo {
+string Name
+void destroy(void*)
+void* copy(const void*)
+void* move(void*)
+map fields
+map methods
}
class AnyObject {
+cast<T>() T&
+cast_new<T>() T
+Invoke(method_name, args) AnyObject
+ForeachField(callback) void
+get_type_info() TypeInfo*
+get_data() void*
}
class ThreadPool {
+submit(f, args) future
+WaitAll() void
+PendingTasks() size_t
+ActiveTasks() size_t
}
class Task_T_Executor {
+then(func) Task&
+catching(func) Task&
+finally(func) Task&
+get_result() T
}
class IExecutor {
<<interface>>
+execute(func) void
}
class AsyncExecutor {
+execute(func) void
}
class NoopExecutor {
+execute(func) void
}
class Delegate_R_Args {
+Add(cb) void
+Invoke(args) R
+operator()(args) R
+size() size_t
+empty() bool
+Clear() void
}
class Event_R_Args {
-delegate_ Delegate_R_Args
-Invoke(args) R
}
class EventSource_Derived_R_Args {
+Add(cb) void
+RaiseEvent(args) R
}
class Contracts {
+not_null(T*) bool
+not_null(P&) bool
+in_range(T,T,T) bool
+not_empty(C) bool
+valid_index(size_t,size_t) bool
+is_positive(T) bool
+is_non_negative(T) bool
+is_finite(double) bool
}
class EncodingConvert {
+utf8_to_path(utf8Str) filesystem : : path
+path_to_utf8(path) string
+utf8_to_local(str) string
+local_to_utf8(str) string
+windows_chcp_utf8() bool
}
AnyObject --> TypeInfo : "uses"
ThreadPool --> IExecutor : "optional coroutine executor"
AsyncExecutor ..|> IExecutor
NoopExecutor ..|> IExecutor
Event_R_Args --> Delegate_R_Args : "wraps"
EventSource_Derived_R_Args --> Event_R_Args : "exposes"
Contracts --> concepts : "uses"
EncodingConvert --> concepts : "uses"
```

## Detailed Component Analysis

### AnyObject and TypeInfo
`AnyObject` is a type-erased wrapper that stores a `TypeInfo*` and an opaque `void*`. `TypeInfo` holds destruction, copy, move, field, and method descriptors. Construction from arbitrary values registers the type information and owns the underlying data when the ownership flag indicates so.

Key behaviors:
- `cast<T>()` performs a runtime-checked cast and throws on mismatch.
- `Invoke()` dispatches by method name using `TypeInfo::methods`.
- `ForeachField()` iterates over `TypeInfo::fields` and constructs temporary `AnyObject` views into subobjects.
- A mock registry can intercept `Invoke()` calls when test macros are detected.

```mermaid
flowchart TD
Start(["AnyObject::Invoke"]) --> CheckTypeInfo{"type_info present?"}
CheckTypeInfo --> |No| ThrowEmpty["Throw RuntimeError"]
CheckTypeInfo --> |Yes| TryMock["Try Mock Registry"]
TryMock --> MockHit{"Mock served call?"}
MockHit --> |Yes| ReturnMock["Return mocked result"]
MockHit --> |No| LookupMethod["Lookup method in TypeInfo::methods"]
LookupMethod --> Found{"Method found?"}
Found --> |No| ThrowMissing["Throw RuntimeError"]
Found --> |Yes| CallMethod["Call method(data, args)"]
CallMethod --> ReturnResult["Return AnyObject result"]
```

Practical usage pattern:
- Wrap a domain object in `AnyObject` to pass it through generic pipelines.
- Register `TypeInfo` for custom types so fields and methods become discoverable.
- Use `cast<T>()` at boundaries where the concrete type is known.
- In tests, enable mocking to replace expensive or external-dependent methods.

### MemoryPool and StaticMemoryPool
`MemoryPool<T, PoolSize>` is a per-instance fixed-size allocator. `StaticMemoryPool<T, PoolSize>` is a process-wide static allocator. Both implement the standard allocator interface (`allocate`, `deallocate`, `construct`, `destroy`) and can be used with STL containers.

Important characteristics:
- Allocations scan aligned positions in a byte buffer until enough contiguous free bytes are found.
- Allocation failures throw `std::bad_alloc`.
- Deallocations validate pointer bounds and mark bytes as unused.
- Both classes are mutex-protected; concurrent allocation is safe but serialized.

```mermaid
flowchart TD
Enter(["allocate(n)"]) --> ZeroCheck{"n == 0?"}
ZeroCheck --> |Yes| ReturnNull["return nullptr"]
ZeroCheck --> |No| Lock["Lock mutex"]
Lock --> CapacityCheck{"Enough space?"}
CapacityCheck --> |No| ThrowBadAlloc["throw std::bad_alloc"]
CapacityCheck --> |Yes| Scan["Scan aligned positions"]
Scan --> Contiguous{"Contiguous free block?"}
Contiguous --> |No| MoreScanning["Continue scanning"]
MoreScanning --> Contiguous
Contiguous --> |Yes| MarkUsed["Mark bytes used"]
MarkUsed --> UpdateCount["Update used_count"]
UpdateCount --> ReturnPtr["Return aligned pointer"]
```

Best practices:
- Choose `PoolSize` based on measured peak allocation sizes.
- Prefer `StaticMemoryPool` when multiple containers should share one pool.
- Avoid storing pointers across reallocation boundaries if the pool reallocates its backing storage.
- Monitor `UsedCount()` or pool utilization in performance-sensitive paths.

### NamedObjectPool
`NamedObjectPool<T, MaxSize>` maintains named `std::shared_ptr<T>` entries. When adding an object at capacity, inactive entries are cleaned up before insertion.

Key operations:
- `emplace(name, args...)` constructs and inserts.
- `insert(name, shared_ptr)` inserts an existing object.
- `get(name)` returns a shared pointer or null.
- `Cleanup()` removes inactive objects whose only owner is the pool itself.

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant Pool as "NamedObjectPool"
Caller->>Pool : emplace(name, args...)
Pool->>Pool : lock unique
Pool->>Pool : check duplicate name
alt pool full
Pool->>Pool : CleanupInactiveObjects()
Pool->>Pool : check capacity again
end
Pool->>Pool : construct shared_ptr<T>(args...)
Pool->>Pool : insert into map
Pool-->>Caller : shared_ptr<T>
```

Usage guidance:
- Use named pools for reusable models, geometry caches, or pipeline-stage objects.
- Ensure callers release `shared_ptr` references promptly so cleanup can reclaim memory.
- Treat `get(name)` returning null as a missing-object case rather than assuming existence.

### ThreadPool and Coroutine Executor Integration
`ThreadPool` manages worker threads, a task queue, futures, and completion signaling. Tasks are submitted via `submit`, which wraps callable arguments in a `packaged_task` and returns a `future`.

Coroutine integration:
- When C++20 coroutines are available and `HSBA_ENABLE_THREAD_POOL_COROUTINE` is defined, `Utils::ThreadPoolExecutor` implements `IExecutor`.
- The executor submits tasks to a `ThreadPool`, allowing coroutine continuations to run on worker threads.
- A default pool can be set globally or created lazily.

```mermaid
sequenceDiagram
participant User as "User Code"
participant TP as "ThreadPool"
participant Worker as "Worker Thread"
participant Coro as "Coroutine Executor"
User->>TP : submit(task)
TP->>TP : enqueue packaged_task
TP-->>User : future
Worker->>Worker : pop task
Worker->>Worker : execute task
Note over Worker : task may schedule coroutine continuation
Coro->>TP : submit continuation
Worker->>Worker : execute continuation
```

Recommended patterns:
- Construct `ThreadPool` once per application or per major subsystem.
- Use `WaitAll()` when you need to synchronize all submitted work.
- For coroutine-heavy code, configure `ThreadPoolExecutor` to avoid blocking the main thread.

### Coroutines: Task, Generator, and Executors
The coroutine layer defines:
- `IExecutor`: abstract execution policy.
- `NoopExecutor`: runs synchronously.
- `AsyncExecutor`: uses `std::async`.
- `Task<T, Executor>`: coroutine-based asynchronous computation with `then`, `catching`, `finally`, and result retrieval.
- `CustomAllocatorTask`: coroutine task backed by a custom allocator constrained by concepts.
- `Generator<T>`: lazy generator coroutine yielding values.

```mermaid
classDiagram
class IExecutor {
<<interface>>
+execute(func) void
}
class NoopExecutor {
+execute(func) void
}
class AsyncExecutor {
+execute(func) void
}
class Task_T_Executor {
+then(func) Task&
+catching(func) Task&
+finally(func) Task&
+get_result() T
}
class CustomAllocatorTask_T_Executor_Allocator {
+SetAllocator(allocator) void
+then(func) Task&
+catching(func) Task&
+finally(func) Task&
+get_result() T
}
class Generator_T {
+yield_value(value) Generator
}
NoopExecutor ..|> IExecutor
AsyncExecutor ..|> IExecutor
Task_T_Executor --> IExecutor : "executor"
CustomAllocatorTask_T_Executor_Allocator --> IExecutor : "executor"
```

Design notes:
- `Task` uses a promise with initial suspension through `DispatchAwaiter`, ensuring continuations run on the configured executor.
- Exceptions are captured and rethrown when retrieving results.
- Generators suspend and resume to produce sequences, useful for streaming geometry or path data.

### Singleton
`Singleton<T>` provides thread-safe global access through `GetInstance(args...)`. Construction is guarded by `std::call_once`, and instances are managed as `std::shared_ptr`.

Usage guidance:
- Derive your service class from `Singleton` or use composition with a singleton factory.
- Keep constructors minimal because initialization happens lazily.
- Avoid holding mutable global state without explicit synchronization beyond the singleton mechanism.

### Concepts
`concepts.hpp` defines reusable compile-time constraints:
- Streamability: `CharStream`, `WCharStream`
- String handling: `StdString`, `CStyleString`, `String`, `StringView`
- Hashing and equality: `StdHash`, `Hash`, `EqualAndStdHash`, `EqualAndHash`
- Pointers and iterators: `PointerLike`, `PointerOrIt`, `CStylePointer`
- Optional-like types: `OptionalLike`
- Allocators: `TAllocator`, `NoStateAllocator`
- Arithmetic operations: `Addable`, `Subtractable`, `Multipliable`, `Dividable`

These concepts constrain templates and improve error messages at compile time. They are used by other foundation components, including delegates, coroutine utilities, and contract predicates.

### Delegate, Event, and EventSource
`Delegate<R, Args...>` aggregates multiple callbacks with the same signature:
- `Add` appends a callback.
- `Invoke` calls all callbacks; for additive return types, results are summed; otherwise, the last result wins.
- Thread-safe read/write access is protected by a shared mutex.

`Event<R, Args...>` encapsulates a private `Delegate`, while `EventSource<Derived, R, Args...>` exposes registration and raising APIs.

```mermaid
flowchart TD
AddCB["Add callback"] --> Store["Store in vector"]
Invoke["Invoke(args...)"] --> CopyCallbacks["Copy callbacks under lock"]
CopyCallbacks --> Loop{"Has callbacks?"}
Loop --> |No| DefaultResult["Return default result"]
Loop --> |Yes| Accumulate["Accumulate or overwrite result"]
Accumulate --> Next["Next callback"]
Next --> Loop
```

Best practices:
- Use `+=` to subscribe and prefer explicit unsubscribe patterns where possible.
- Be aware that `Remove` is deprecated because `std::function` does not support equality comparison.
- Use `EventSource` to expose publish-subscribe semantics to consumers.

## C++26 Contract Support Foundation

**Updated** Added comprehensive C++26 contract support foundation providing compile-time contract enforcement through pre/post specifiers and reusable predicate functions.

The C++26 contract support foundation provides a feature-macro-gated interface to the C++26 contract specifiers `pre` and `post` (P2900 / function contract specifiers). These are language keywords that attach to the END of a function declarator - after the parameter list, cv/ref qualifiers, trailing-noexcept and requires-clause, and before the body or semicolon.

### Contract Enforcement Macros

The primary interface provides two key macros for contract specification:

- **`HSBA_PRE(...)`**: Specifies preconditions that must hold before function entry
- **`HSBA_POST(...)`**: Specifies postconditions that must hold after function exit

These macros expand to native `pre`/`post` specifiers when the compiler supports C++26 contracts (detected via `__cpp_contracts`), and expand to nothing on toolchains without support, ensuring backward compatibility.

```mermaid
flowchart TD
CompilerCheck{"Compiler supports<br/>C++26 contracts?"}
CompilerCheck --> |Yes| NativePath["HSBA_PRE → pre<br/>HSBA_POST → post"]
CompilerCheck --> |No| FallbackPath["HSBA_PRE → empty<br/>HSBA_POST → empty"]
NativePath --> ContractEnforcement["Contract Enforcement"]
FallbackPath --> NoOp["No Runtime Overhead"]
```

### Reusable Predicate Functions

The `HsBa::Slicer::Contracts` namespace provides a comprehensive set of reusable predicate functions for common contract conditions:

#### Pointer and Resource Management
- **`not_null(T* p)`**: Checks raw pointers for non-null
- **`not_null(P& p)`**: Checks smart-pointer-like objects with `.get()` member

#### Range and Bounds Checking
- **`in_range(value, lo, hi)`**: Validates value within inclusive range [lo, hi]
- **`valid_index(index, size)`**: Validates array/vector indices
- **`not_empty(container)`**: Checks container-like objects for non-empty state

#### Numeric Validation
- **`is_positive(value)`**: Strictly greater than zero
- **`is_non_negative(value)`**: Greater than or equal to zero
- **`is_finite(x)`**: Floating-point finite check (no NaN/infinity)

```mermaid
classDiagram
namespace HsBa : : Slicer : : Contracts {
class Contracts {
+not_null(T*) bool
+not_null(P&) bool
+in_range(T,T,T) bool
+not_empty(C) bool
+valid_index(size_t,size_t) bool
+is_positive(T) bool
+is_non_negative(T) bool
+is_finite(double) bool
}
}
Contracts --> concepts : "uses"
```

### Usage Examples in HsBaSlicer

The contract system is actively used throughout the codebase to enforce API contracts:

#### InplaceVector Contract Usage
```cpp
// Index access with contract enforcement
constexpr reference operator[](size_type idx) noexcept 
    HSBA_PRE(Contracts::valid_index(idx, size_))
{
    return *ptr_at(idx);
}

// Internal pointer access with contract validation
constexpr pointer ptr_at(size_type idx) noexcept 
    HSBA_PRE(Contracts::valid_index(idx, N))
{
    return reinterpret_cast<pointer>(&storage_[idx]);
}
```

#### Polygon Fill Contract Usage
```cpp
// All fill functions enforce positive spacing constraint
Polygons OffsetFill(const Polygons& poly, double spacing, ...)
    HSBA_PRE(Contracts::is_positive(spacing));

Polygons LineFill(const Polygons& poly, double spacing, ...)
    HSBA_PRE(Contracts::is_positive(spacing));
```

### Platform Compatibility

The contract system provides seamless compatibility across different compiler capabilities:

| Compiler Support | Behavior | Use Case |
|-----------------|----------|----------|
| C++26 contracts enabled | Full contract enforcement | Development, testing, production with modern compilers |
| C++26 contracts disabled | No runtime overhead, no enforcement | Legacy compilers, performance-critical builds |

### Design Principles

The contract system follows several key design principles:

1. **Zero-cost abstraction**: Contracts expand to nothing on unsupported compilers
2. **Composability**: Predicates can be combined in complex contract expressions
3. **Type safety**: All predicates are constexpr and template-based
4. **Documentation**: Contracts serve as executable specifications
5. **Debugging**: Contract violations provide clear failure points

## UTF-8 Path Support System

**Updated** Added comprehensive UTF-8 path support system for cross-platform Unicode compatibility, addressing Windows ANSI code page limitations through manifest-based configuration.

The UTF-8 path support system provides robust Unicode file path handling across all platforms, with special attention to Windows platform limitations. The system consists of three main components:

### Core Encoding Conversion Functions

The primary interface provides four key functions for path and string encoding conversion:

- **`utf8_to_path`**: Converts UTF-8 strings to native `std::filesystem::path`
  - On Windows: Decodes UTF-8 to wide (UTF-16) representation, bypassing ANSI code page limitations
  - On POSIX/Android/iOS: Pass-through since native encoding is already UTF-8
  
- **`path_to_utf8`**: Converts native paths back to UTF-8 strings
  - On Windows: Encodes wide (UTF-16) paths to UTF-8
  - On other platforms: Equivalent to `path.string()`

- **`utf8_to_local` / `local_to_utf8`**: Convert between UTF-8 and local narrow encoding
  - Used for third-party libraries that only accept narrow `char*` parameters
  - Becomes pass-through when process code page is UTF-8 (via manifest)

```mermaid
flowchart TD
UTF8["UTF-8 String"] --> Converter["Encoding Converter"]
Converter --> WinPath["Windows Wide Path (UTF-16)"]
Converter --> PosixPath["POSIX Native Path (UTF-8)"]
WinPath --> ThirdParty["Third-party Libraries<br/>(libigl, CGAL, OpenCASCADE)"]
PosixPath --> ThirdParty
ThirdParty --> FileOps["File Operations<br/>(fopen, CreateFileA)"]
```

### Windows UTF-8 Manifest Integration

The system addresses Windows-specific limitations through an embedded application manifest that sets the process code page to UTF-8:

**Manifest Configuration** (`cmake/hsba_utf8.manifest`):
```xml
<activeCodePage xmlns="http://schemas.microsoft.com/SMI/2019/WindowsSettings">UTF-8</activeCodePage>
<longPathAware xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">true</longPathAware>
```

**Build Integration** (`cmake/HsBaWindowsUtf8.cmake`):
- Provides `hsba_apply_utf8_codepage(target)` function
- Embeds manifest via MSVC linker options `/MANIFEST:EMBED` and `/MANIFESTINPUT:`
- Applied automatically to desktop executables in root CMakeLists.txt

**Effect**: Sets `GetACP()` to 65001 (UTF-8), making `utf8_to_local()` a pass-through and enabling full Unicode support for all narrow-API formats.

### Platform-Specific Behavior

| Platform | Native Encoding | `utf8_to_path` Behavior | `utf8_to_local` Behavior |
|----------|----------------|------------------------|-------------------------|
| Windows | UTF-16 (wide) | UTF-8 → UTF-16 conversion | UTF-8 → ANSI (unless manifest active) |
| Linux/macOS | UTF-8 | Pass-through | Pass-through |
| Android/iOS | UTF-8 | Pass-through | Pass-through |

### Usage Patterns and Best Practices

**Correct Usage**:
```cpp
// For std::filesystem APIs (recommended)
std::filesystem::path fsPath = utf8_to_path("model_with_中文文件名.stl");
std::ifstream file(fsPath);

// For third-party libraries requiring narrow char*
std::string narrowPath = utf8_to_local("model_with_中文文件名.stl");
some_library_function(narrowPath.c_str());

// Converting back to UTF-8 for storage/logging
std::string utf8Path = path_to_utf8(fsPath);
```

**Anti-patterns to Avoid**:
- ❌ `std::filesystem::path(utf8Str).string()` - Double-corrupts non-ASCII paths on Windows
- ❌ Mixing conversion functions unnecessarily
- ❌ Assuming `path.string()` works correctly on Windows for non-ASCII paths

### Integration Across HsBaSlicer

The UTF-8 path support is applied throughout the codebase:

**Model Reading**: `IglModel`, `CgalModel`, `OcctModel`, `OpenVdbModel` use `utf8_to_local` for narrow backends.

**Result Saving**: `Zipper`/`Bit7zZipper` archives, `ImagesPath`/`LayersPath` result savers, and export functions in `LibHsBaSlicer` properly handle Unicode paths.

**Testing**: Comprehensive unit tests verify encoding conversion correctness and round-trip integrity.

## Dependency Analysis
The foundation layer has clear internal dependencies:

- `AnyObject` depends on `concepts.hpp` and `error.hpp`.
- `ThreadPool` depends on `coroutine.hpp` and `error.hpp`.
- `Delegate` and `EventSource` depend on `concepts.hpp`.
- `coroutine.hpp` depends on `template_helper.hpp` and standard library coroutine facilities.
- Pools and singletons have minimal cross-dependencies, keeping them reusable.
- **Contracts depend on `concepts.hpp` and standard library headers**.
- **Encoding conversion depends on `concepts.hpp` and platform-specific headers**.

```mermaid
graph LR
concepts["concepts.hpp"] --> any_object["any_object.hpp"]
concepts --> delegate["delegate.hpp"]
concepts --> thread_pool["thread_pool.hpp"]
concepts --> contracts["contracts.hpp"]
concepts --> encoding_convert["encoding_convert.hpp"]
error["error.hpp"] --> any_object
error --> thread_pool
template_helper["template_helper.hpp"] --> coroutine["coroutine.hpp"]
coroutine --> thread_pool
```

## Performance Considerations
- `AnyObject` introduces runtime type checks and method dispatch. Reserve it for boundaries where dynamic typing is necessary.
- `MemoryPool` and `StaticMemoryPool` reduce heap fragmentation and allocation overhead, but misconfigured `PoolSize` can cause frequent `std::bad_alloc`.
- `NamedObjectPool` avoids repeated construction of large objects, but excessive growth can delay cleanup; ensure short-lived references are released.
- `ThreadPool` parallelizes work, but too many workers can increase contention; tune `num_threads` based on workload characteristics.
- Coroutines add abstraction overhead compared to direct function calls; use them where asynchronous control flow improves clarity.
- `Delegate::Invoke` copies the callback list under lock; keep callback counts reasonable and avoid heavy work inside hot-path callbacks.
- **C++26 contracts provide compile-time contract enforcement with zero runtime overhead on unsupported compilers**.
- **UTF-8 conversions add minimal overhead but provide critical Unicode support; prefer `utf8_to_path` for `std::filesystem` operations to avoid double-conversion issues**.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| `RuntimeError("Bad AnyObject cast: type mismatch")` | Casting `AnyObject` to an unexpected type | Verify the stored type matches `T`; inspect `GetTypeInfo` registration |
| `RuntimeError("Method not found: ...")` | Invoking an unregistered method name | Register the method in `TypeInfo::methods` for the type |
| `std::bad_alloc` from pool allocator | `PoolSize` too small or fragmented allocation request | Increase pool size or adjust allocation strategy |
| `std::invalid_argument("Pointer out of pool bounds")` | Deallocating a pointer not returned by the pool | Only deallocate pointers obtained from the same allocator instance |
| `RuntimeError("Pool is full ...")` | `NamedObjectPool` reached capacity with no inactive objects | Release `shared_ptr` references or increase `MaxSize` |
| `InvalidArgumentError("Number of threads must be greater than 0")` | Constructing `ThreadPool` with zero threads | Pass a positive thread count |
| `RuntimeError("Cannot submit task to stopped ThreadPool")` | Submitting after destructor began shutdown | Do not submit new tasks after stopping or destroying the pool |
| Coroutine continuation never resumes | Executor not configured or default pool unavailable | Configure `ThreadPoolExecutor` or set a default pool |
| **Contract violation errors** | **Precondition/postcondition not satisfied** | **Fix input parameters or function logic to satisfy contract conditions** |
| **Non-ASCII file paths fail on Windows** | Missing UTF-8 manifest or incorrect conversion usage | Apply `hsba_apply_utf8_codepage()` and use `utf8_to_path`/`utf8_to_local` appropriately |
| **Chinese/emoji characters corrupted in filenames** | Using `path.string()` instead of proper conversion functions | Replace with `path_to_utf8()` for UTF-8 APIs or `utf8_to_local()` for narrow APIs |

## Conclusion
The `base/` foundation layer provides the essential primitives for HsBaSlicer: dynamic typing through `AnyObject`, efficient memory management through pools, concurrency through `ThreadPool` and coroutines, global state through `Singleton`, compile-time safety through `Concepts` and **C++26 contract enforcement**, decoupled communication through `Delegate` and `EventSource`, and comprehensive UTF-8 path support for cross-platform Unicode compatibility. The C++26 contract support provides compile-time contract enforcement through pre/post specifiers, while the UTF-8 path support system ensures proper Unicode handling across all platforms, particularly addressing Windows ANSI code page limitations through manifest-based configuration. Higher-level slicing functionality builds on these components to manage models, compute paths, generate supports, and export outputs. Correct usage requires respecting ownership semantics, sizing pools appropriately, tuning concurrency, preferring compile-time constraints where possible, using contract enforcement for API validation, and employing the appropriate encoding conversion functions for file path handling.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Concrete Usage Examples

#### Using AnyObject for Dynamic Typing
- Construct `AnyObject` from a value to wrap it.
- Use `cast<T>()` when the concrete type is known.
- Use `Invoke()` for string-keyed method dispatch.
- Use `ForeachField()` to traverse fields registered in `TypeInfo`.

Reference locations:
- `any_object.hpp:71-115`
- `any_object.cpp:76-87`

#### Using MemoryPool for Performance-Critical Allocations
- Define a container with `std::vector<T, MemoryPool<T, PoolSize>>`.
- Ensure `PoolSize` accommodates expected peak usage.
- Handle `std::bad_alloc` when capacity is exceeded.

Reference locations:
- `memory_pool.hpp:43-208`

#### Using ThreadPool for Parallel Processing
- Create a `ThreadPool` with an appropriate worker count.
- Submit tasks with `submit` and collect results via futures.
- Call `WaitAll()` to synchronize completion.

Reference locations:
- `thread_pool.hpp:37-90`
- `thread_pool.hpp:107-111`

#### Using Concepts for Compile-Time Type Checking
- Constrain template parameters with concepts like `String`, `StdHash`, `TAllocator`, `Addable`.
- Use concept errors to guide API design and improve diagnostics.

Reference locations:
- `concepts.hpp:17-267`

#### Using C++26 Contracts for Compile-Time Contract Enforcement
- Use `HSBA_PRE` to specify preconditions for function parameters.
- Use `HSBA_POST` to specify postconditions for function results.
- Leverage reusable predicates like `Contracts::valid_index`, `Contracts::is_positive`, `Contracts::not_null`.
- Contracts automatically adapt to compiler capabilities with zero overhead on unsupported compilers.

Reference locations:
- `contracts.hpp:28-39`
- `contracts.hpp:44-117`
- `InplaceVector.hpp:137-145`
- `PolygonFill.hpp:31-64`

#### Using UTF-8 Path Conversion Functions
- Use `utf8_to_path()` for `std::filesystem` operations with Unicode paths.
- Use `utf8_to_local()` for third-party libraries requiring narrow `char*`.
- Use `path_to_utf8()` to convert paths back to UTF-8 for storage or logging.
- Apply Windows UTF-8 manifest via `hsba_apply_utf8_codepage()` for full Unicode support.

Reference locations:
- `encoding_convert.hpp:32-53`
- `encoding_convert.cpp:101-144`
- `HsBaWindowsUtf8.cmake:30-57`