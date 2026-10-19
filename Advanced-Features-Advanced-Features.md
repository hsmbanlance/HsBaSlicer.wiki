# Advanced Features

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This document explains HsBaSlicer’s advanced features with a focus on performance, memory management, type safety, and Lua integration. It covers:

- Parallel processing through a thread pool and C++20 coroutine-based async execution.
- Memory management using custom allocators, object pooling, and memory pools.
- Type safety through C++20 concepts and generic programming constraints.
- Lua integration including dynamic loading, type conversion, and event registration.
- Practical guidance for benchmarking, profiling, optimization, and troubleshooting.

The content is grounded in the repository’s core base utilities, DLL extension interface, and Lua bridge components.

## Project Structure
The advanced features are primarily implemented in:

- `base/`: concurrency, coroutines, memory pools, object pools, and C++20 concepts.
- `DllHsBaSlicer/`: C ABI for registering external Lua functions and events into the pipeline runtime.
- `utils/`: Lua type adapters, dynamic library loader, and Lua-visible helpers.
- `ModuleHsBaSlicer/`: module-level API surface exposing registration and event callback functions.

```mermaid
graph TB
subgraph "Base Utilities"
TP["ThreadPool<br/>base/thread_pool.hpp"]
Coro["Coroutines & Task<br/>base/coroutine.hpp"]
MemPool["Memory Pool Allocators<br/>base/memory_pool.hpp"]
ObjPool["Named Object Pool<br/>base/object_pool.hpp"]
Concepts["C++20 Concepts<br/>base/concepts.hpp"]
end
subgraph "DLL Extension Layer"
LuaRegABI["Lua Registration C ABI<br/>DllHsBaSlicer/lua_register.*"]
end
subgraph "Lua Bridge"
AnyObj["AnyObject Adapters<br/>utils/LuaAnyObject.hpp"]
DllLoad["Dynamic Loader<br/>utils/LuaDllLoader.*"]
end
subgraph "Module Surface"
ModAPI["Module API<br/>ModuleHsBaSlicer/hsba_slicer.cppm"]
end
TP --> Coro
Coro --> MemPool
MemPool --> ObjPool
Concepts --> Coro
Concepts --> MemPool
LuaRegABI --> ModAPI
AnyObj --> DllLoad
DllLoad --> LuaRegABI
```

## Core Components
This section summarizes the key building blocks used across advanced features.

- ThreadPool: A bounded worker-thread pool that submits tasks via futures, tracks active/pending work, supports graceful shutdown, and optionally integrates with C++20 coroutines through an executor interface.
- Coroutines: A Task abstraction over C++20 coroutines with executors (noop, async, thread pool), awaiters, result handling, callbacks, and optional custom allocator support for coroutine promise allocation.
- Memory Pools: Fixed-size allocators (`MemoryPool`, `StaticMemoryPool`) providing predictable allocation behavior, alignment guarantees, and per-pool or static shared state.
- Named Object Pool: A named registry of shared objects with capacity limits, inactive-object cleanup, and concurrent access protection.
- Concepts: Reusable C++20 concepts for streamability, hashing, string types, allocators, arithmetic operations, and more, enabling compile-time checks and generic APIs.
- Lua Integration: C ABI entry points to register 2D/3D/File Lua functions and event callbacks; AnyObject adapters bridging native values to Lua; dynamic loader exposing function resolution and invocation from Lua.

## Architecture Overview
The advanced feature architecture connects parallel execution, memory management, type safety, and Lua scripting into a cohesive system.

```mermaid
sequenceDiagram
participant App as "Application Code"
participant TP as "ThreadPool"
participant Coro as "Task/Coroutine"
participant Mem as "MemoryPool/StaticMemoryPool"
participant Obj as "NamedObjectPool"
participant Lua as "Lua Runtime"
participant Ext as "External DLL"
App->>TP : submit(task)
TP-->>App : future
App->>Coro : co_await task()
Coro->>Mem : allocate small objects
Mem-->>Coro : aligned pointers
App->>Obj : emplace(name, args)
Obj-->>App : shared_ptr<T>
Lua->>Ext : get_<signature>(name)
Ext-->>Lua : function pointer
Lua->>Ext : call_<signature>(args...)
Ext-->>Lua : return value
Lua-->>App : typed result or AnyObject
```

## Detailed Component Analysis

### Parallel Processing: Thread Pool and Coroutine Executors
HsBaSlicer provides a robust thread pool and coroutine infrastructure suitable for high-throughput slicing pipelines.

Key behaviors:
- Worker threads pull tasks from a queue protected by a mutex and condition variable.
- Tasks are wrapped in packaged tasks returning futures.
- Active and pending task counts are tracked atomically and via queue size.
- Shutdown sets a stop flag, notifies all workers, and joins threads.
- Optional coroutine executor integrates with Task via IExecutor.

```mermaid
classDiagram
class ThreadPool {
+submit(f, args) future
+PendingTasks() size_t
+ActiveTasks() size_t
+WaitAll() void
-WorkerLoop() void
-workers_ vector<thread>
-tasks_ queue<function<void()>>
-queue_mutex_ mutex
-condition_ condition_variable
-finished_condition_ condition_variable
-stop_ atomic<bool>
-active_tasks_ atomic<size_t>
}
class IExecutor {
<<interface>>
+execute(func) void
}
class ThreadPoolExecutor {
+execute(func) void
+SetDefaultPool(pool) void
-default_pool_ ThreadPool*
-pool_ ThreadPool*
-get_pool() ThreadPool*
}
ThreadPoolExecutor --> ThreadPool : "uses"
ThreadPoolExecutor ..|> IExecutor : "implements"
```

Practical usage patterns:
- Submit CPU-bound slices or path computations concurrently.
- Use WaitAll to synchronize completion before exporting results.
- Configure thread count based on hardware concurrency and workload characteristics.

Best practices:
- Avoid submitting extremely fine-grained tasks to reduce overhead.
- Prefer batching independent work units.
- Monitor ActiveTasks and PendingTasks to detect bottlenecks.

### Coroutine-Based Async Operations
The coroutine layer abstracts asynchronous execution with customizable executors and strong result semantics.

Highlights:
- Task<T, Executor> encapsulates coroutine state, result, and lifecycle.
- DispatchAwaiter ensures initial suspension on the configured executor.
- Finalization hooks allow cleanup after completion.
- CustomAllocatorTask enables allocator-aware coroutine promises.

```mermaid
flowchart TD
Start(["Coroutine Entry"]) --> InitialSuspend["initial_suspend()<br/>DispatchAwaiter"]
InitialSuspend --> RunBody["Execute coroutine body"]
RunBody --> AwaitTask{"co_await another Task?"}
AwaitTask --> |Yes| SuspendAndResume["executor.execute(resume)"]
AwaitTask --> |No| ReturnResult["return_value / return_void"]
ReturnResult --> FinalSuspend["final_suspend()"]
FinalSuspend --> Cleanup["finally callbacks<br/>destroy handle"]
Cleanup --> End(["Coroutine Exit"])
```

Integration with ThreadPool:
- ThreadPoolExecutor implements IExecutor and forwards execution to ThreadPool::submit.
- SetDefaultPool allows global default executor configuration.

Error handling:
- Result wraps exceptions and values; get_or_throw rethrows stored exceptions.
- catching and then provide callback-based error and success handling.

### Memory Management Strategies
HsBaSlicer offers multiple strategies to control allocation patterns and resource lifetimes.

#### Custom Allocators and Memory Pools
- MemoryPool<T, PoolSize>: Per-instance fixed-size pool with alignment-safe scanning and usage tracking.
- StaticMemoryPool<T, PoolSize>: Shared static buffer with identical allocation semantics but process-wide state.

```mermaid
classDiagram
class MemoryPoolState {
+char[] pool
+bool[] used
+size_t used_count
}
class MemoryPool {
+allocate(n) T*
+deallocate(p, n) void
+construct(p, args) void
+destroy(p) void
+max_size() size_t
+get_state() shared_ptr<MemoryPoolState>
-state_ shared_ptr<MemoryPoolState>
-mutex_ mutex
}
class StaticMemoryPool {
+allocate(n) T*
+deallocate(p, n) void
+construct(p, args) void
+destroy(p) void
+max_size() size_t
+UsedCount() size_t
-buffer char[]
-used bool[]
-used_count size_t
-mutex_ mutex
}
MemoryPool --> MemoryPoolState : "owns"
```

Usage guidance:
- Use MemoryPool when you need isolated pools per algorithm or stage.
- Use StaticMemoryPool for globally shared buffers where identity equality is expected.
- Ensure PoolSize accommodates peak allocations; otherwise, bad_alloc is thrown.

#### Object Pooling
NamedObjectPool manages named shared objects with capacity limits and inactive-object cleanup.

Key capabilities:
- emplace/insert/allocate create pooled objects.
- get/operator[] retrieve shared pointers.
- CleanupInactiveObjects removes entries whose use count equals one.
- InactiveCount/ActiveCount expose pool health metrics.

```mermaid
flowchart TD
Add["emplace(name, args)"] --> CheckCapacity{"size >= MaxSize?"}
CheckCapacity --> |Yes| Cleanup["CleanupInactiveObjects()"]
CheckCapacity --> |No| Create["make_shared<T>(args...)"]
Cleanup --> CheckCapacityAgain{"size >= MaxSize?"}
CheckCapacityAgain --> |Yes| Throw["throw RuntimeError"]
CheckCapacityAgain --> |No| Create
Create --> Insert["objects_.emplace(name, PooledObject{ptr})"]
Insert --> Return["return shared_ptr<T>"]
```

Resource management patterns:
- Prefer shared ownership for long-lived resources.
- Trigger cleanup only when necessary to avoid thrashing.
- Monitor ActiveCount/InactiveCount to tune MaxSize.

### Type Safety with C++20 Concepts
Concepts enforce compile-time requirements and improve generic code readability.

Important concepts:
- Streamability: CharStream, WCharStream.
- String handling: StdString, CStyleString, String, StringView.
- Hashing: StdHash, Hash, EqualAndStdHash, EqualAndHash.
- Allocator traits: TAllocator, NoStateAllocator.
- Arithmetic operations: Addable, Subtractable, Multipliable, Dividable.
- Pointer-like behavior: PointerLike, PointerOrIt.
- Enumerations and references: Enum, LvalueRef, RvalueRef, Ref.

Generic programming patterns:
- Functions can constrain parameters with concepts to fail early at compile time.
- Allocator-aware algorithms can require TAllocator and NoStateAllocator for predictable behavior.
- String abstractions unify std::string variants and C-style strings.

Example application areas:
- Serialization/deserialization helpers requiring streamable types.
- Config mapping requiring hashable keys.
- Custom allocators for containers and coroutine promises.

### Lua Integration Architecture
HsBaSlicer exposes a flexible Lua integration surface for extending pipeline stages and interacting with native code.

#### Dynamic Loading
Lua sees a DllLoader object that can load, reload, and unload native libraries. It also exposes typed get_/call_ functions generated per signature.

```mermaid
sequenceDiagram
participant Lua as "Lua Script"
participant Loader as "DllLoader"
participant Native as "Native DLL"
Lua->>Loader : new("path/to/dll")
Lua->>Loader : get_<Ret(Args...)>("symbol_name")
Loader->>Native : resolve symbol
Native-->>Loader : function pointer
Loader-->>Lua : lightuserdata function
Lua->>Loader : call_<Ret(Args...)>("symbol_name", args...)
Loader->>Native : invoke function
Native-->>Loader : return value
Loader-->>Lua : push number/string/AnyObject
```

#### Type Conversion
AnyObject adapters bridge native values to Lua and back.

- New functions wrap native values into Lua userdata representing AnyObject.
- Cast functions extract native values from AnyObject with type checking and exception propagation.
- Built-in adapters exist for int, long, long long, size_t, float, double, bool, string, cstring.

```mermaid
flowchart TD
FromLua["Lua value"] --> Wrap["NewLuaObject<AnyObject, name>(L, value)"]
Wrap --> AnyObj["AnyObject userdata"]
AnyObj --> Cast["cast_new<T>()"]
Cast --> ToLua["Push T onto Lua stack"]
```

#### Event System
The C ABI exposes registration functions for 2D/3D/File Lua functions and named event callbacks.

- HsBaAdd2DFunction/HsBaAdd3DFunction/HsBaAddFileFunction register Lua functions into pipeline stages.
- HsBaAddEventCallback registers a Lua function for a named event such as zipper or database events.
- Module-level API mirrors these registrations for higher-level consumers.

```mermaid
sequenceDiagram
participant Host as "Host Application"
participant ABI as "HsBaAdd* C ABI"
participant Runtime as "Pipeline Runtime"
participant Lua as "Lua State"
Host->>ABI : HsBaAdd2DFunction(func)
ABI->>Runtime : Add2DFunctions(func)
Host->>ABI : HsBaAddEventCallback("zipper.on_add", func)
ABI->>Runtime : AddEventCallback("zipper.on_add", func)
Runtime->>Lua : invoke registered function(event_data)
```

## Dependency Analysis
The following diagram shows how advanced features depend on each other.

```mermaid
graph LR
Concepts["concepts.hpp"] --> ThreadPool["thread_pool.hpp"]
Concepts --> Coroutines["coroutine.hpp"]
Concepts --> MemoryPools["memory_pool.hpp"]
ThreadPool --> Coroutines
Coroutines --> MemoryPools
MemoryPools --> ObjectPool["object_pool.hpp"]
LuaAnyObject["LuaAnyObject.hpp"] --> Coroutines
LuaDllLoader["LuaDllLoader.*"] --> LuaAnyObject
LuaRegister["lua_register.*"] --> ModuleAPI["hsba_slicer.cppm"]
```

## Performance Considerations
Guidance derived from the implementation details:

- Parallelism tuning:
  - Size ThreadPool according to hardware_concurrency and workload type.
  - Batch independent tasks to amortize scheduling overhead.
  - Use ActiveTasks/PendingTasks to detect saturation and adjust batch sizes.

- Coroutines:
  - Prefer executor-driven dispatch to avoid blocking the calling thread.
  - Use finally hooks for deterministic cleanup.
  - For heavy data paths, consider CustomAllocatorTask with a NoStateAllocator to localize allocations.

- Memory pools:
  - Choose PoolSize to cover peak allocations; repeated bad_alloc indicates undersized pools.
  - Prefer MemoryPool for isolation and StaticMemoryPool for shared state.
  - Validate alignment-sensitive allocations; the pool scans by alignment.

- Object pooling:
  - Tune MaxSize based on typical concurrent usage.
  - Monitor InactiveCount/ActiveCount to ensure timely cleanup without thrashing.

- Lua integration:
  - Minimize cross-boundary calls; batch data transfers where possible.
  - Use typed get_/call_ functions to avoid reflection overhead.
  - Validate argument counts and types before invoking native functions.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:

- ThreadPool submission errors:
  - Submitting to a stopped pool throws a runtime error. Ensure the pool remains alive while tasks are submitted.
  - Verify num_threads > 0 during construction.

- Coroutine failures:
  - Exceptions inside coroutines are captured; use catching to inspect errors or let get_or_throw propagate them.
  - If awaiting tasks never resume, verify the executor is correctly set and not blocked.

- Memory pool exhaustion:
  - bad_alloc indicates insufficient PoolSize or incorrect deallocation patterns.
  - Ensure every allocated block is destroyed and deallocated exactly once.

- Object pool full:
  - RuntimeError occurs if the pool is full and no inactive objects are available. Increase MaxSize or trigger Cleanup proactively.

- Lua dynamic loading:
  - Invalid DllLoader object or mismatched signatures cause Lua errors. Confirm the DLL path and function signatures match get_/call_ templates.
  - Argument count mismatches raise errors; validate stack length before calling.

- Event callbacks:
  - Ensure event names match exactly (e.g., zipper.on_add).
  - Register callbacks before triggering events.

## Conclusion
HsBaSlicer’s advanced features combine high-performance parallelism, efficient memory management, strong type safety, and extensible Lua scripting. By leveraging ThreadPool and coroutine executors, custom allocators and pools, C++20 concepts, and a robust Lua bridge, developers can build scalable slicing pipelines that are both fast and safe. The provided diagrams and source references offer concrete pathways for implementing custom algorithms, optimizing memory usage, and extending functionality through Lua scripts.

[No sources needed since this section summarizes without analyzing specific files]