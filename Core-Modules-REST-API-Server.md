# REST API Server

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
10. [Appendices](#appendices)

## Introduction
This document describes the optional `HsBaSlicerRestServer` process, a desktop-only RESTful HTTP service that exposes HsBaSlicer slicing pipelines over HTTP. It is built behind the `HSBA_BUILD_REST_API` CMake option and depends on the cpp-httplib package exposed as `httplib::httplib`. The server:

- Parses command-line arguments and loads runtime settings from `restapi.ini`.
- Registers HTTP routes under `/api/*`.
- Supports JSON and XML responses with content negotiation.
- Exposes synchronous metadata/configuration endpoints and an asynchronous job queue for pipeline execution.
- Bridges to `DllHsBaSlicer` through its C ABI for configuration creation, pipeline execution, result handling, and parameter persistence.

The implementation is intentionally layered: HTTP routing is separate from job scheduling, which is separate from pipeline execution, which is separate from configuration serialization. This keeps the REST layer thin and reusable across different transport or deployment models.

## Project Structure
The REST API lives under `restapi/`. The build target is `HsBaSlicerRestServer`, linked against cpp-httplib, `DllHsBaSlicer`, utility libraries, and pipeline type definitions. A default `restapi.ini` is copied next to the executable at build time so the server can start without explicit configuration.

```mermaid
graph TB
CLI["CLI Arguments<br/>--config / --host / --port"] --> Main["main.cpp"]
Main --> Config["LoadServerConfig<br/>restapi.ini"]
Config --> Server["RunServer<br/>cpp-httplib Server"]
Server --> Routes["RegisterRoutes<br/>/api/* handlers"]
Routes --> JobMgr["JobManager<br/>worker pool + TTL"]
Routes --> Exec["PipelineExecutor<br/>kind dispatch"]
Exec --> Dll["DllHsBaSlicer C ABI"]
Routes --> Bridge["ConfigBridge<br/>JSON/XML reflection bridge"]
```

## Core Components
The REST server is composed of six core components:

| Component | Responsibility | Key Interfaces |
|---|---|---|
| Entry point | Parse arguments, load config, start server | `main`, `RunServer` |
| Route layer | Register HTTP endpoints and translate requests into domain calls | `RegisterRoutes`, handler functions |
| Job manager | Thread-safe async job queue with worker pool, progress, TTL, pagination | `Submit`, `Status`, `Outcome`, `List`, `Remove`, `SetProgress` |
| Pipeline executor | Kind-dispatched wrapper around `DllHsBaSlicer` C ABI | `CreateDefaultConfig`, `RunPipeline`, `DestroyConfig`, `ConfigFromProto`, `ConfigToProto` |
| Config bridge | Reflection-driven JSON/XML serialization for flat C config structs | `SerializeConfig`, `DeserializeConfig` |
| Server configuration | Load `restapi.ini` into `ServerConfig` with defaults and validation | `LoadServerConfig`, `ServerConfig` fields |

## Architecture Overview
The server follows a request → route → domain-layer pattern. Synchronous endpoints return immediately; asynchronous pipeline jobs are submitted to `JobManager`, which runs them on a fixed-size worker pool. Progress updates flow back through a callback bridge. Results may be returned inline (for example, G-code text) or served as downloadable files.

```mermaid
sequenceDiagram
participant Client as "HTTP Client"
participant Http as "cpp-httplib Server"
participant Routes as "Route Handlers"
participant Jobs as "JobManager"
participant Exec as "PipelineExecutor"
participant Dll as "DllHsBaSlicer C ABI"
Client->>Http : POST /api/jobs?kind=fdm
Http->>Routes : HandleSubmitJob
Routes->>Exec : CreateDefaultConfig(kind)
Routes->>Routes : DeserializeConfig(body)
Routes->>Jobs : Submit(kind, config, arena)
Jobs-->>Routes : id
Routes-->>Client : 202 {Job}
Note over Jobs,Exec : Worker thread executes pipeline
Jobs->>Exec : RunPipeline(config, progress_cb)
Exec->>Dll : HsBaRun*Pipeline(...)
Dll-->>Exec : Result
Exec-->>Jobs : SliceOutcome
Jobs-->>Jobs : Update state, progress, outcome
Client->>Http : GET /api/jobs/{id}/result
Http->>Routes : HandleJobResult
Routes->>Jobs : Outcome(id)
Jobs-->>Routes : SliceOutcome
Routes-->>Client : Inline text or file download
```

## Detailed Component Analysis

### Entry Point and Server Lifecycle
`main.cpp` parses `--config`, `--host`, `--port`, and `--help`. It loads `ServerConfig` from `restapi.ini`, applies host/port overrides, and calls `RunServer`. `RunServer` initializes the slicer, creates `JobManager`, registers routes, installs signal handlers, and starts listening.

Key behaviors:
- Missing `restapi.ini` is not fatal; built-in defaults are used.
- Invalid numeric port values are normalized to safe defaults.
- SIGINT/SIGTERM stop the httplib server gracefully.

```mermaid
flowchart TD
Start(["Process Start"]) --> ParseArgs["Parse CLI Arguments"]
ParseArgs --> LoadCfg["LoadServerConfig(restapi.ini)"]
LoadCfg --> ApplyOverrides{"Host/Port Override?"}
ApplyOverrides --> |Yes| UseOverride["Use CLI Values"]
ApplyOverrides --> |No| UseIni["Use INI Values"]
UseOverride --> Run["RunServer(cfg)"]
UseIni --> Run
Run --> Listen["Listen on host:port"]
Listen --> Ready(["Server Ready"])
```

### HTTP Routes and Content Negotiation
`routes.cpp` registers all `/api/*` endpoints. Each handler determines the response format using `TargetFormat`, which implements the documented precedence:

1. Explicit `?format=` query parameter.
2. `Accept` header containing XML without a stronger JSON preference.
3. Server default format from `restapi.ini`.

Registered endpoints include:

| Method | Path | Behavior |
|---|---|---|
| GET | `/` | Machine-readable index with service name and endpoint hints |
| GET | `/api/health` | Liveness probe returning status and uptime |
| GET | `/api/version` | Version information in JSON or XML via `DllHsBaSlicer` |
| GET | `/api/pipelines` | List of supported pipeline kinds |
| GET | `/api/kinds` | Alias for `/api/pipelines` |
| GET | `/api/pipelines/{kind}/default-config` | Default configuration for a pipeline kind |
| GET | `/api/config/default/{kind}` | Spec-verbatim alias for default config |
| POST | `/api/config/convert` | Convert between proto bytes and JSON/XML |
| POST | `/api/jobs` | Submit a pipeline job |
| POST | `/api/jobs/{kind}` | Submit a pipeline job with kind in path |
| GET | `/api/jobs` | List jobs with optional `state`, `offset`, `limit` |
| GET | `/api/jobs/{id}` | Get job status |
| GET | `/api/jobs/{id}/result` | Download result or inline content |
| DELETE | `/api/jobs/{id}` | Delete queued or finished job |
| PUT | `/api/params/{kind}/{key}` | Save pipeline parameters |
| POST | `/api/params/{kind}?key=...` | Upsert pipeline parameters |
| GET | `/api/params/{kind}/{key}` | Load pipeline parameters |

Content negotiation helpers live in `content_negotiate.{hpp,cpp}` and provide `RequestBodyFormat`, `ResponseFormat`, and `ContentType`.

```mermaid
flowchart TD
Req["Incoming Request"] --> CheckQuery{"?format= present?"}
CheckQuery --> |xml| XmlResp["Return XML"]
CheckQuery --> |json| JsonResp["Return JSON"]
CheckQuery --> |absent| CheckAccept{"Accept contains xml?"}
CheckAccept --> |yes| XmlResp
CheckAccept --> |no| CheckDefault{"Server default_format == xml?"}
CheckDefault --> |yes| XmlResp
CheckDefault --> |no| JsonResp
```

### Asynchronous Job Queue
`JobManager` implements a bounded, thread-safe job queue with:

- Fixed number of worker threads.
- Maximum tracked jobs (`max_jobs`).
- Finished-job retention controlled by `result_ttl_seconds`.
- Stable creation-order listing based on generated job IDs.
- Non-blocking status/result queries.
- Safe deletion of queued or terminal jobs; running jobs are rejected.

Lifecycle states:

| State | Meaning |
|---|---|
| `queued` | Accepted but not yet started |
| `running` | Currently executing on a worker thread |
| `success` | Completed successfully with usable result |
| `failed` | Completed with error or exception |

```mermaid
stateDiagram-v2
[*] --> Queued
Queued --> Running : "Worker picks up job"
Running --> Success : "Pipeline returns success"
Running --> Failed : "Pipeline failure or exception"
Success --> Retained : "Result retained for TTL"
Failed --> Retained : "Error retained for TTL"
Retained --> [*] : "TTL expired or deleted"
```

### Pipeline Executor and Configuration Serialization
`PipelineExecutor` maps wire names such as `fdm`, `sla`, `sls`, `slm`, `lom`, `tdp`, `waam`, `custom`, and `filetransfer` to concrete `DllHsBaSlicer` C ABI functions. It normalizes per-kind results into `SliceOutcome`, which is then serialized uniformly by the REST layer.

`ConfigBridge` converts flat C config structs into JSON or XML using reflection metadata from `fileoperator/param_reflect.hpp`. It converges field types through `FieldToAny`/`AnyToField`, uses rapidjson for JSON and tinyxml2 for XML, and manages string ownership through `StringArena`.

```mermaid
classDiagram
class PipelineExecutor {
+IsValidKind(kind) bool
+KindName(kind) string_view
+ParseKind(name) HsBaPipelineKind
+ConfigTypeInfo(kind) TypeInfo*
+CreateDefaultConfig(kind) void*
+DestroyConfig(kind, config) void
+RunPipeline(kind, config, callback, user_data) SliceOutcome
+ConfigFromProto(kind, data, size, fmt) string
+ConfigToProto(kind, text, inFmt) vector<unsigned char>
}
class SliceOutcome {
+int success
+int total_layers
+string output_path
+string inline_content
+string error_message
+double elapsed_seconds
+int files_transferred
+int total_files
}
class ConfigBridge {
+SerializeConfig(typeInfo, cfg, fmt) string
+DeserializeConfig(typeInfo, body, fmt, cfg, arena) void
}
PipelineExecutor --> SliceOutcome : "produces"
PipelineExecutor --> ConfigBridge : "uses for JSON/XML"
```

### Parameter Store Integration
The `/api/params` endpoints persist and retrieve pipeline configurations through `DllHsBaSlicer`'s parameter store. When `paramstore_enabled` is false, these endpoints return `503`. When enabled, connection details are filled from `ServerConfig` and passed to `HsBaSavePipelineParams` and `HsBaLoadPipelineParams`.

Supported backend values:

| Backend Value | Mapped Backend |
|---|---|
| `sqlite` | SQLite |
| `mysql` | MySQL |
| `postgresql` | PostgreSQL |
| `postgres` | PostgreSQL |
| empty or `none` | Disabled |

## Dependency Analysis
The REST server depends on several layers:

- **HTTP transport**: cpp-httplib.
- **Business logic**: `DllHsBaSlicer` C ABI for pipeline execution, version info, and parameter store.
- **Serialization**: `HsBaSlicerUtils` for `struct_json`/`struct_xml`; `HsBaSlicerFileOperator` for reflection, INI parsing, and param conversion.
- **Types**: `HsBaPipelineTypes` for pipeline kind enumerations.
- **Threading**: C++ standard library threading primitives.

```mermaid
graph LR
Rest["HsBaSlicerRestServer"] --> Httplib["httplib::httplib"]
Rest --> Dll["DllHsBaSlicer"]
Rest --> FileOp["HsBaSlicerFileOperator"]
Rest --> Utils["HsBaSlicerUtils"]
Rest --> Base["HsBaSlicerBase"]
Rest --> Types["HsBaPipelineTypes"]
```

## Performance Considerations
- **Concurrent workers**: `max_concurrent_jobs` controls how many slicing jobs run simultaneously. Increase it only if CPU and memory allow; each worker holds a full pipeline configuration and may produce large outputs.
- **Job cap**: `max_jobs` prevents unbounded memory growth. Once reached, submissions receive HTTP 429.
- **Result retention**: `result_ttl_seconds` limits how long finished results stay in memory. Shorter TTL reduces memory pressure but requires clients to download results promptly.
- **Payload limit**: The server sets a generous payload maximum for embedded model configurations; very large uploads will still consume memory during deserialization.
- **Progress callbacks**: Progress updates are invoked synchronously on the worker thread through a trampoline; heavy logging or blocking operations inside callbacks can delay pipeline completion.
- **File downloads**: Large exported files are read into memory before being sent; consider external storage or streaming for very large outputs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Server Fails to Start
- Verify `restapi.ini` exists or pass `--config <path>`.
- Check that `port` is within `1..65535`; invalid values are normalized to `8080`.
- Ensure no other process binds the same address.
- On Windows, UTF-8 code page support is applied automatically.

### Endpoint Returns 400 Bad Request
- Unknown pipeline kind in path or query.
- Invalid JSON/XML configuration body.
- Missing required query parameters, such as `key` for POST `/api/params/{kind}`.

### Endpoint Returns 404 Not Found
- Job ID does not exist.
- Parameter key does not exist.
- No downloadable result for a pipeline that does not produce one.

### Endpoint Returns 409 Conflict
- Attempting to delete a running job.
- Requesting result for a job that did not finish successfully.

### Endpoint Returns 429 Too Many Requests
- The tracked job count reached `max_jobs`.
- Reduce concurrent workloads or increase `max_jobs`.

### Endpoint Returns 503 Service Unavailable
- Parameter store is not configured.
- Enable a backend in `[paramstore]` and restart the server.

## Conclusion
`HsBaSlicerRestServer` provides a clean, layered REST interface to HsBaSlicer’s slicing pipelines. It separates HTTP concerns from job scheduling and pipeline execution, supports both JSON and XML, and integrates with the existing `DllHsBaSlicer` C ABI and parameter store. For production use, tune concurrency, job capacity, and result TTL according to workload characteristics, and configure the parameter store backend when persistent configuration management is required.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### REST API Endpoint Reference

| Method | Path | Query Parameters | Request Body | Response | Notes |
|---|---|---|---|---|---|
| GET | `/` | None | None | Index object | Machine-readable service index |
| GET | `/api/health` | None | None | Health object | Always `ok` while serving |
| GET | `/api/version` | None | None | Version JSON or XML | Uses `DllHsBaSlicer` version functions |
| GET | `/api/pipelines` | None | None | Pipeline kind list | Also available as `/api/kinds` |
| GET | `/api/pipelines/{kind}/default-config` | None | None | Default config JSON or XML | Validates kind |
| GET | `/api/config/default/{kind}` | None | None | Default config JSON or XML | Alias for previous endpoint |
| POST | `/api/config/convert` | `kind`, `to=proto` | JSON/XML or protobuf | Text or protobuf | Converts between formats |
| POST | `/api/jobs` | `kind` | Pipeline config JSON/XML | Job status (202) | Accepts `kind` in query |
| POST | `/api/jobs/{kind}` | None | Pipeline config JSON/XML | Job status (202) | Kind from path |
| GET | `/api/jobs` | `state`, `offset`, `limit` | None | Job list | Pagination supported |
| GET | `/api/jobs/{id}` | None | None | Job status | Poll until success or failed |
| GET | `/api/jobs/{id}/result` | None | None | Inline text or file | Depends on pipeline result |
| DELETE | `/api/jobs/{id}` | None | None | 204 on success | Cannot delete running jobs |
| PUT | `/api/params/{kind}/{key}` | None | Pipeline config JSON/XML | Param result | Requires enabled paramstore |
| POST | `/api/params/{kind}` | `key` | Pipeline config JSON/XML | Param result | Upsert mode |
| GET | `/api/params/{kind}/{key}` | None | None | Pipeline config JSON/XML | Returns 404 when missing |

### Runtime Configuration Reference

| Section | Key | Type | Default | Description |
|---|---|---|---|---|
| `[server]` | `host` | String | `127.0.0.1` | Bind address |
| `[server]` | `port` | Integer | `8080` | TCP port |
| `[server]` | `default_format` | String | `json` | Response format fallback |
| `[server]` | `max_concurrent_jobs` | Integer | `2` | Worker thread count |
| `[server]` | `max_jobs` | Integer | `128` | Tracked job limit |
| `[server]` | `result_ttl_seconds` | Integer | `3600` | Finished result retention |
| `[paramstore]` | `backend` | String | Empty | `sqlite`, `mysql`, `postgresql` |
| `[paramstore]` | `sqlite_path` | String | `hsba_params.db` | SQLite database file |
| `[paramstore]` | `host` | String | Empty | Database host |
| `[paramstore]` | `user` | String | Empty | Database user |
| `[paramstore]` | `password` | String | Empty | Database password |
| `[paramstore]` | `database` | String | Empty | Database name |
| `[paramstore]` | `port` | Integer | `0` | Database port |
| `[paramstore]` | `crypto_password` | String | Empty | Optional encryption password |
| `[auth]` | Reserved | N/A | N/A | Future use; not read currently |