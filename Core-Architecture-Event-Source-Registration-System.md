# Event Source Registration System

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
This document explains the Event Source Registration System used by HsBaSlicer to expose internal events (such as Zipper compression progress and Database operations) to host applications. It covers how C-style callbacks are registered, how they are bridged into the library’s C++ event system, and how consumers can integrate with these events safely across threads.

## Project Structure
The event registration spans three layers:
- C API surface for external hosts (DllHsBaSlicer)
- C++ callback registry (LibHsBaSlicer Extends)
- Event sources that raise events (fileoperator zip implementations and database adapters)

```mermaid
graph TB
Host["Host Application"] --> CAPI["C API<br/>event_source_register.h/.cpp"]
CAPI --> Registry["Callback Registry<br/>EventSourceFunction.hpp/.cpp"]
Registry --> Sources["Event Sources<br/>Zipper classes"]
Sources --> Raise["RaiseEvent()<br/>Delegate-based invocation"]
```

## Core Components
- C API for registering callbacks:
  - HsBaAddZipperEventCallback(event_name, func)
  - HsBaAddDBEventCallback(event_name, func)
- C++ callback registry:
  - AddZipperEventCallback(func), GetZipperEventCallback()
  - AddDBEventCallback(func), GetDBEventCallback()
- Event sources raising events:
  - Zipper and Bit7zZipper derive from a delegate-based EventSource and call RaiseEvent during compression steps.

Key responsibilities:
- The C API provides a stable, language-neutral entry point for hosts.
- The registry stores std::function callbacks and exposes them via getters.
- Event sources invoke registered callbacks at meaningful points (e.g., per-file progress).

## Architecture Overview
The system uses a layered design:
- Host calls C functions to register callbacks.
- C wrappers convert C function pointers into C++ lambdas and store them in global vectors.
- Internal components (e.g., Zipper) raise events through a delegate-based mechanism.
- Registered callbacks are invoked synchronously on the worker thread; hosts must marshal UI updates if needed.

```mermaid
sequenceDiagram
participant Host as "Host App"
participant CAPI as "C API<br/>event_source_register.*"
participant Reg as "Registry<br/>EventSourceFunction.*"
participant Zip as "Zipper<br/>fileoperator/*"
participant Del as "Delegate<br/>base/delegate.hpp"
Host->>CAPI : HsBaAddZipperEventCallback("zipper.on_add", func)
CAPI->>Reg : AddZipperEventCallback(lambda)
Note over Reg : Stores lambda in global vector
Zip->>Zip : Save()/AddAllToZip()
Zip->>Del : RaiseEvent(progress, name)
Del-->>Reg : Invoke stored Zipper callbacks
Reg-->>CAPI : Lambda invokes original C func
CAPI-->>Host : func(progress, message)
```

## Detailed Component Analysis

### C API Layer (DllHsBaSlicer)
- Exposes two functions for registering C-style callbacks.
- Wraps user-provided function pointers into C++ lambdas and forwards them to the registry.
- Filters events by event_name strings (e.g., "zipper.on_add", "db.on_query").

Implementation highlights:
- HsBaAddZipperEventCallback registers a lambda that matches the expected signature and forwards progress and message.
- HsBaAddDBEventCallback registers a lambda that matches query/result signatures.

### Callback Registry (LibHsBaSlicer Extends)
- Maintains static vectors of std::function callbacks for Zipper and DB events.
- Provides Add* methods to append callbacks and Get* methods to retrieve them.
- Simple, efficient storage suitable for synchronous invocation from worker threads.

Design notes:
- No synchronization is applied in the registry itself; callers should ensure registration occurs before use or handle concurrency appropriately.
- Accessors return references to allow iteration and invocation by event sources.

### Event Sources (Zipper Implementations)
- Both miniz-based Zipper and bit7z-based Bit7zZipper inherit from a delegate-based EventSource.
- During compression, they compute progress and call RaiseEvent with current percentage and file name.
- The delegate invokes all registered callbacks in order.

Usage pattern:
- Register callbacks early (e.g., after initialize()).
- Ensure callbacks copy any string data they need beyond the callback scope.

### Delegate and EventSource (base)
- Delegate holds multiple callbacks and invokes them with thread-safe access using shared_mutex.
- EventSource provides a CRTP base to add/remove callbacks and raise events.
- Supports void-returning callbacks and additive result types.

Thread model:
- Invocation is synchronized internally to avoid concurrent modification while iterating.
- Callbacks themselves run on the caller’s thread (typically a worker thread).

### Integration Points
- SLA floor pipeline passes GetZipperEventCallback() to ImagesPath construction, enabling progress reporting during packaging.
- Documentation outlines threading expectations and marshaling requirements for UI integration.

## Dependency Analysis
The following diagram shows key dependencies among modules involved in event registration and invocation.

```mermaid
classDiagram
class CAPI {
+HsBaAddZipperEventCallback(event_name, func)
+HsBaAddDBEventCallback(event_name, func)
}
class Registry {
+AddZipperEventCallback(func)
+AddDBEventCallback(func)
+GetZipperEventCallback() ref
+GetDBEventCallback() ref
}
class Zipper {
+Save(filePath)
+AddFile(name, path)
+AddByteFile(name, data)
<<EventSource>>
}
class Bit7zZipper {
+Save(filePath)
+AddFile(name, path)
+AddByteFile(name, data)
<<EventSource>>
}
class Delegate {
+Add(callback)
+Invoke(args...)
+empty() bool
+Clear()
}
CAPI --> Registry : "registers lambdas"
Zipper --> Delegate : "inherits EventSource"
Bit7zZipper --> Delegate : "inherits EventSource"
Registry --> Delegate : "invoked via stored callbacks"
```

## Performance Considerations
- Callback storage is O(1) push_back; iteration is O(n) per event raise.
- Delegate uses shared_mutex for safe concurrent access; keep callback count reasonable to minimize lock contention.
- Avoid heavy work inside callbacks; prefer lightweight processing and offload to background tasks when necessary.
- String views passed to callbacks are valid only during the callback; copy required data immediately.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Callback not triggered:
  - Ensure registration happens before starting operations.
  - Verify event_name matches the filter used by the C wrapper (e.g., "zipper.on_add", "db.on_query").
- UI freezes or crashes:
  - Callbacks execute on worker threads; marshal UI updates back to the UI thread.
  - Copy UTF-8 strings within the callback; do not retain string_view beyond the callback scope.
- Missing progress updates:
  - Confirm that the event source actually raises events (e.g., Zipper.Save/AddAllToZip loops).
  - Check that GetZipperEventCallback() is passed where needed (e.g., ImagesPath construction).

## Conclusion
The Event Source Registration System provides a clean separation between host-facing C APIs and internal C++ event mechanisms. By registering simple C callbacks, hosts can observe Zipper compression progress and database operations without deep coupling to internal implementation details. Proper attention to threading and string lifetimes ensures robust integration across diverse host environments.

[No sources needed since this section summarizes without analyzing specific files]