# File Transfer Pipeline System

## Update Summary
**Changes Made**
- Added comprehensive event handling system documentation for Zipper and Database events
- Enhanced Lua integration section with new function registration capabilities
- Updated architecture diagrams to reflect the new event callback system
- Added detailed sections on C++ and C API event registration mechanisms
- Integrated event handling into the overall file transfer pipeline workflow

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Enhanced Event Handling System](#enhanced-event-handling-system)
6. [Detailed Component Analysis](#detailed-component-analysis)
7. [Dependency Analysis](#dependency-analysis)
8. [Performance Considerations](#performance-considerations)
9. [Troubleshooting Guide](#troubleshooting-guide)
10. [Conclusion](#conclusion)

## Introduction
This document explains the File Transfer Pipeline System used by HsBaSlicer to send files to a remote executor service. The system provides:
- A high-level C++ API for configuring and executing file transfers with progress callbacks
- A C API for synchronous and asynchronous execution suitable for integration from other languages or environments
- A robust, cross-platform TCP-based transport with connection pooling and chunked streaming
- Protocol buffer definitions for interoperable configuration and results
- **Enhanced event handling system** for Zipper compression and Database operations
- **Improved Lua integration** with flexible function registration capabilities

The pipeline is designed to be simple to use while offering performance through connection reuse and efficient network I/O, now enhanced with comprehensive event monitoring and extensibility.

## Project Structure
The file transfer functionality spans three layers with enhanced event handling:
- LibHsBaSlicer layer: Core C++ implementation of the transfer logic, networking, and event management
- DllHsBaSlicer layer: C API wrappers exposing synchronous and asynchronous entry points with event registration
- Proto definitions: Cross-language message types for configuration and results

```mermaid
graph TB
subgraph "C API (DllHsBaSlicer)"
CAPI["file_transfer_pipeline.h/.cpp"]
EventReg["event_source_register.h/.cpp"]
LuaReg["lua_register.h/.cpp"]
Types["pipeline_types.h"]
end
subgraph "Core Library (LibHsBaSlicer)"
CoreAPI["Transfer/file_transfer.hpp/.cpp"]
Net["fileoperator/RemoteExecutor.hpp/.cpp"]
Coro["base/coroutine.hpp"]
Err["base/error.hpp"]
EventSys["Extends/EventSourceFunction.hpp/.cpp"]
LuaExt["Extends/LuaAddFunction.hpp/.cpp"]
end
subgraph "Interop"
Proto["proto/file_transfer_pipeline.proto"]
end
Client["Client Code"] --> CAPI
CAPI --> CoreAPI
CAPI --> EventReg
CAPI --> LuaReg
CoreAPI --> Net
CoreAPI --> Coro
CoreAPI --> Err
CoreAPI --> EventSys
CoreAPI --> LuaExt
EventReg --> EventSys
LuaReg --> LuaExt
CAPI -.-> Types
Proto -. "config/result schema" .-> CAPI
```

## Core Components
- FileTransferConfig and FileTransferResult define the input and output of the core transfer function.
- TransferFiles orchestrates validation, connection pool setup, and sequential file sending with progress reporting.
- RemoteExecutorConnection and RemoteExecutorConnectionPool implement the TCP transport and connection pooling.
- C API functions expose synchronous and asynchronous execution via HsBaRunFileTransferPipeline and HsBaRunFileTransferPipelineAsync.
- **Enhanced Event System**: ZipperEventCallback and DBEventCallback provide granular event monitoring for compression and database operations.
- **Lua Integration**: Flexible function registration system supporting 2D, 3D, and File operation stages.
- Coroutine utilities provide async task management and callback chaining.

Key responsibilities:
- Validation: host/port/files presence and existence checks
- Connection management: pool creation and round-robin selection
- Data transfer: chunked binary streaming over TCP
- **Event handling**: Zipper compression progress and database operation monitoring
- **Lua extension**: Dynamic function registration for custom operations
- Progress reporting: percentage and stage updates
- Error handling: structured exceptions mapped to result messages

## Architecture Overview
The system follows a layered design with enhanced event handling:
- C API layer exposes stable interfaces for external callers with event registration
- Core library implements business logic, networking, and event management
- Transport uses TCP sockets with chunked streaming and connection pooling
- Async support leverages coroutines for non-blocking execution
- **Event system** provides unified interface for Zipper and Database operations
- **Lua integration** enables dynamic function registration across pipeline stages

```mermaid
sequenceDiagram
participant Caller as "Caller"
participant CAPI as "HsBaRunFileTransferPipeline"
participant Core as "TransferFiles"
participant Pool as "RemoteExecutorConnectionPool"
participant Conn as "RemoteExecutorConnection"
participant EventSys as "Event System"
participant LuaExt as "Lua Extensions"
participant Net as "TCP Socket"
Caller->>CAPI : Call with config and optional progress
CAPI->>Core : Build internal config and call TransferFiles
Core->>Core : Validate host/port/files
Core->>EventSys : Register event callbacks
Core->>LuaExt : Initialize Lua extensions
Core->>Pool : Create pool(host,port,size)
loop For each file
Core->>Pool : SendFile(file)
Pool->>Conn : Acquire connection (round-robin)
Conn->>Net : Connect if needed
Conn->>EventSys : Emit Zipper events
Conn->>EventSys : Emit Database events
Conn->>Net : Send filename length + name
Conn->>Net : Send file size
Conn->>Net : Stream chunks until EOF
end
Core-->>CAPI : Return result with success and counts
CAPI-->>Caller : Convert to C result and return
```

## Enhanced Event Handling System

### Zipper Event System
The enhanced event handling system provides comprehensive monitoring for Zipper compression operations through a unified callback mechanism.

```mermaid
flowchart TD
Start(["Zipper Operation"]) --> EventCheck{"Event Type?"}
EventCheck --> |Compression| ZipperEvents["ZipperEventCallback<br/>(progress%, stage)"]
EventCheck --> |Database| DBEvents["DBEventCallback<br/>(query, result)"]
ZipperEvents --> CallbackList["Registered Callbacks"]
DBEvents --> CallbackList
CallbackList --> Execute["Execute All Callbacks"]
Execute --> End(["Operation Complete"])
```

### C API Event Registration
The C API provides straightforward event registration for both Zipper and Database operations:

```c
// Register Zipper compression events
void HsBaAddZipperEventCallback(const char* event_name, void (*func)(double, const char*));

// Register Database operation events  
void HsBaAddDBEventCallback(const char* event_name, void (*func)(const char*, const char*));
```

### Lua Extension System
The improved Lua integration enables dynamic function registration across different pipeline stages:

```mermaid
classDiagram
class LuaExtensionSystem {
+Add2DFunctions(func) void
+Add3DFunctions(func) void
+AddFileFunctions(func) void
+AddEventCallback(name, func) void
+Get2DFunctions() vector~LuaRegFunc~
+Get3DFunctions() vector~LuaRegFunc~
+GetFileFunctions() vector~LuaRegFunc~
+GetEventCallbacks(name) vector~LuaRegFunc~
}
class StageRegistration {
+SliceStage : 3D Functions
+SupportStage : 2D + 3D Functions
+FillStage : 2D Functions
+OutputStage : File Functions
}
LuaExtensionSystem --> StageRegistration : "manages"
```

## Detailed Component Analysis

### Core Transfer Logic (LibHsBaSlicer)
The core transfer function validates inputs, establishes a connection pool, and sends files sequentially while reporting progress. It maps low-level errors into structured results and integrates with the enhanced event system.

```mermaid
flowchart TD
Start(["Entry: TransferFiles(config, progress)"]) --> Validate["Validate host/port/files<br/>Check file existence"]
Validate --> Valid{"All valid?"}
Valid --> |No| Fail["Set error_message and return"]
Valid --> |Yes| Connect["Create RemoteExecutorConnectionPool"]
Connect --> EventInit["Initialize Event System"]
EventInit --> LuaInit["Setup Lua Extensions"]
LuaInit --> TransferLoop["For each file:<br/>pool.SendFile(file)<br/>Update progress"]
TransferLoop --> Success["Set success=true<br/>Report 100% complete"]
Success --> End(["Return result"])
Fail --> End
```

### Networking Layer (RemoteExecutor)
The networking layer manages TCP connections and streams files in chunks. It supports cross-platform socket operations, ensures reliable transmission, and emits events for Zipper and Database operations.

Key behaviors:
- Lazy connection establishment per connection instance
- Chunked reading and sending with 64KB buffers
- Network byte order conversion for multi-byte fields
- Robust error reporting using custom exception types
- **Event emission** for compression progress and database queries

```mermaid
classDiagram
class RemoteExecutorConnection {
+SendFile(filePath) void
-EnsureConnected() void
-CloseSocket() void
-RaiseEvent(progress, name) void
-socket_ : SocketHandle
-host_ : string
-port_ : string
-connected_ : bool
}
class RemoteExecutorConnectionPool {
+SendFile(filePath) void
+SendFiles(filePaths) void
-AcquireConnection() ConnectionPtr
-connections_ : InplaceVector<ConnectionPtr>
-connectionMutex_ : mutex
-host_ : string
-port_ : string
-poolSize_ : size_t
-nextConnection_ : size_t
}
class EventSystem {
+AddZipperEventCallback(func) void
+AddDBEventCallback(func) void
+GetZipperEventCallback() vector
+GetDBEventCallback() vector
}
RemoteExecutorConnectionPool --> RemoteExecutorConnection : "manages multiple"
RemoteExecutorConnection --> EventSystem : "emits events"
```

### C API Layer (DllHsBaSlicer)
The C API provides both synchronous and asynchronous execution modes with enhanced event registration capabilities:
- Synchronous: HsBaRunFileTransferPipeline blocks until completion
- Asynchronous: HsBaRunFileTransferPipelineAsync returns immediately and invokes a result callback when done
- **Event Registration**: HsBaAddZipperEventCallback and HsBaAddDBEventCallback for monitoring operations
- **Lua Integration**: HsBaAdd2DFunction, HsBaAdd3DFunction, HsBaAddFileFunction for dynamic extensions

Memory management:
- Results contain allocated strings that must be freed using HsBaFreeFileTransferPipelineResult
- Configuration structs are provided via HsBaCreateDefaultFileTransferConfig

```mermaid
sequenceDiagram
participant App as "Application"
participant CAPI as "HsBaRunFileTransferPipelineAsync"
participant EventReg as "Event Registration"
participant Task as "Coroutine Task"
participant Core as "TransferFiles"
participant CB as "Result Callback"
App->>CAPI : Call with config, progress_cb, user_data
CAPI->>EventReg : Register event callbacks
CAPI->>Task : Create coroutine task
Task->>Core : Execute TransferFiles with progress wrapper
Core-->>Task : Return InternalFileTransferResult
Task-->>CB : Invoke result_callback with converted result
App->>App : Free result using HsBaFreeFileTransferPipelineResult
```

### Protocol Buffer Definitions
Protocol buffer messages define the schema for configuration and results, enabling interoperability across different programming languages and systems.

Fields include:
- Host and port for remote service connection
- Connection pool size configuration
- Array of file paths to transfer
- Result status, counts, error messages, and elapsed time

## Dependency Analysis
The file transfer system has clear dependency relationships with enhanced event handling:

```mermaid
graph LR
CAPI["file_transfer_pipeline.cpp"] --> CoreAPI["file_transfer.cpp"]
CoreAPI --> Net["RemoteExecutor.cpp"]
CoreAPI --> Coro["coroutine.hpp"]
CoreAPI --> Err["error.hpp"]
CAPI --> Types["pipeline_types.h"]
CAPI --> Proto["file_transfer_pipeline.proto"]
CAPI --> EventReg["event_source_register.cpp"]
EventReg --> EventSys["EventSourceFunction.cpp"]
CoreAPI --> EventSys
CoreAPI --> LuaExt["LuaAddFunction.cpp"]
Net --> Err
CoreAPI --> Net
```

## Performance Considerations
- Connection pooling: Reuses TCP connections to avoid repeated handshake overhead
- Chunked transfer: Uses 64KB buffers for efficient memory usage and throughput
- Round-robin distribution: Balances load across multiple connections
- Progress reporting: Minimal overhead with direct callback invocation
- Memory management: Efficient string handling with automatic cleanup
- **Event system optimization**: Batched event processing with minimal overhead
- **Lua extension caching**: Registered functions cached for rapid access

Optimization opportunities:
- Adjust pool size based on network conditions and file sizes
- Implement retry logic for transient network failures
- Add compression for large text files
- Support parallel file transfers within the pool
- **Implement event filtering** to reduce callback overhead
- **Optimize Lua function lookup** with intelligent caching strategies

## Troubleshooting Guide
Common issues and their solutions:

**Validation Errors:**
- Empty host or port: Ensure proper configuration values
- Missing files: Verify file paths exist before transfer
- No files specified: Provide at least one file path

**Network Issues:**
- Connection failures: Check remote service availability and firewall settings
- Socket errors: Verify network connectivity and port accessibility
- Timeout issues: Increase timeout values if needed

**Event System Issues:**
- Event callbacks not firing: Verify event registration before pipeline execution
- Memory leaks in callbacks: Ensure proper cleanup of event handler resources
- Thread safety: Use thread-safe data structures in event handlers

**Lua Integration Issues:**
- Function registration failures: Check function pointer validity and lifetime
- Stage-specific functions: Ensure correct registration for target pipeline stage
- Lua state management: Properly handle Lua stack operations in custom functions

**Resource Management:**
- Memory leaks: Always free results using HsBaFreeFileTransferPipelineResult
- Connection limits: Monitor pool size and adjust based on system capabilities
- Event callback cleanup: Remove unused event handlers to prevent memory growth

Error handling patterns:
- Structured exceptions map to result messages
- Progress callbacks provide real-time feedback
- Comprehensive error messages aid debugging
- **Event error propagation**: Events can carry error information for better diagnostics

## Conclusion
The File Transfer Pipeline System provides a robust, efficient solution for transferring files to remote services with enhanced event handling and Lua integration capabilities. Its layered architecture separates concerns between networking, business logic, API exposure, event management, and extensibility. The system supports both synchronous and asynchronous execution patterns, making it suitable for various integration scenarios.

**Key Enhancements:**
- **Comprehensive Event System**: Unified interface for Zipper compression and Database operation monitoring
- **Flexible Lua Integration**: Dynamic function registration across all pipeline stages
- **Enhanced Extensibility**: Plugin architecture supporting custom operations and monitoring
- **Improved Performance**: Optimized event processing and function caching

With comprehensive error handling, progress reporting, connection pooling, event monitoring, and extensibility features, it delivers reliable performance for file transfer operations while providing developers with powerful tools for customization and monitoring.

The design emphasizes simplicity of use while providing advanced features like connection pooling, async execution, event-driven monitoring, and dynamic Lua extensions. The protocol buffer definitions ensure interoperability across different platforms and programming languages, while the enhanced event system provides deep insights into pipeline operations.