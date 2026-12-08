# REST API Server

## Update Summary
**Changes Made**
- Added comprehensive authentication system supporting Bearer Token and X-API-Key headers with loopback bypass
- Integrated HTTPS support via OpenSSL integration with certificate/key validation
- Implemented file upload management with TTL-based cleanup and retention policies
- Added job cancellation capabilities through dedicated endpoint
- Enhanced geometry export endpoints for layer visualization
- Added Docker containerization support with environment variable injection
- Updated security configuration validation and TLS policy enforcement
- **New**: Integrated reflection-driven configuration JSON system providing ConfigToJson, DefaultConfigJson, and ConfigFromJson functions for dynamic configuration management

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Security and Authentication](#security-and-authentication)
6. [File Upload Management](#file-upload-management)
7. [Job Cancellation and Geometry Export](#job-cancellation-and-geometry-export)
8. [HTTPS and Container Support](#https-and-container-support)
9. [Reflection-Driven Configuration System](#reflection-driven-configuration-system)
10. [Detailed Component Analysis](#detailed-component-analysis)
11. [Dependency Analysis](#dependency-analysis)
12. [Performance Considerations](#performance-considerations)
13. [Troubleshooting Guide](#troubleshooting-guide)
14. [Conclusion](#conclusion)
15. [Appendices](#appendices)

## Introduction
This document describes the optional `HsBaSlicerRestServer` process, a desktop-only RESTful HTTP service that exposes HsBaSlicer slicing pipelines over HTTP. It is built behind the `HSBA_BUILD_REST_API` CMake option and depends on the cpp-httplib package exposed as `httplib::httplib`. The server now includes comprehensive authentication, HTTPS support, file upload management, enhanced job control capabilities, and a reflection-driven configuration JSON system.

The server:

- Parses command-line arguments and loads runtime settings from `restapi.ini`, with environment variable overrides for production deployments.
- Registers HTTP routes under `/api/*` with pre-routing authentication gate.
- Supports JSON and XML responses with content negotiation.
- Exposes synchronous metadata/configuration endpoints and an asynchronous job queue for pipeline execution.
- Bridges to `DllHsBaSlicer` through its C ABI for configuration creation, pipeline execution, result handling, and parameter persistence.
- Provides secure deployment options including Bearer token authentication, X-API-Key support, and HTTPS via OpenSSL.
- **New**: Offers reflection-driven configuration JSON serialization/deserialization for dynamic configuration management without requiring the REST server dependency.

The implementation is intentionally layered: HTTP routing is separate from job scheduling, which is separate from pipeline execution, which is separate from configuration serialization. Security concerns are handled at the pre-routing level to protect all endpoints uniformly.

## Project Structure
The REST API lives under `restapi/`. The build target is `HsBaSlicerRestServer`, linked against cpp-httplib, `DllHsBaSlicer`, utility libraries, and pipeline type definitions. A default `restapi.ini` is copied next to the executable at build time so the server can start without explicit configuration. Docker containerization is supported through dedicated Dockerfiles.

```mermaid
graph TB
CLI["CLI Arguments<br/>--config / --host / --port / --auth-token / --tls-cert / --tls-key"] --> Main["main.cpp"]
Main --> Config["LoadServerConfig<br/>restapi.ini + Environment"]
Config --> Server["RunServer<br/>cpp-httplib Server"]
Server --> AuthGate["Auth Gate<br/>Bearer/X-API-Key Validation"]
AuthGate --> Routes["RegisterRoutes<br/>/api/* handlers"]
Routes --> JobMgr["JobManager<br/>worker pool + TTL"]
Routes --> Exec["PipelineExecutor<br/>kind dispatch"]
Exec --> Dll["DllHsBaSlicer C ABI"]
Routes --> Bridge["ConfigBridge<br/>JSON/XML reflection bridge"]
Routes --> UploadStore["UploadStore<br/>TTL-based cleanup"]
Dll --> JsonCodec["Config JSON Codec<br/>ConfigToJson/DefaultConfigJson/ConfigFromJson"]
```

## Core Components
The REST server is composed of nine core components:

| Component | Responsibility | Key Interfaces |
|---|---|---|
| Entry point | Parse arguments, load config, start server | `main`, `RunServer` |
| Route layer | Register HTTP endpoints and translate requests into domain calls | `RegisterRoutes`, handler functions |
| Authentication gate | Pre-routing security validation for Bearer tokens and API keys | `Authorize`, `IsLoopbackHost`, `ValidateSecurityConfig` |
| Job manager | Thread-safe async job queue with worker pool, progress, TTL, pagination | `Submit`, `Status`, `Outcome`, `List`, `Remove`, `SetProgress` |
| Pipeline executor | Kind-dispatched wrapper around `DllHsBaSlicer` C ABI | `CreateDefaultConfig`, `RunPipeline`, `DestroyConfig`, `ConfigFromProto`, `ConfigToProto` |
| Config bridge | Reflection-driven JSON/XML serialization for flat C config structs | `SerializeConfig`, `DeserializeConfig` |
| Config JSON codec | Reflection-driven JSON-only serialization for dynamic configuration | `ConfigToJson`, `DefaultConfigJson`, `ConfigFromJson` |
| Upload store | File upload management with TTL-based cleanup and retention policies | `Adopt`, `MarkInUse`, `MarkTerminal`, `Sweep`, `EvictLocked` |
| Server configuration | Load `restapi.ini` into `ServerConfig` with defaults and validation | `LoadServerConfig`, `ServerConfig` fields |

## Architecture Overview
The server follows a request → authentication gate → route → domain-layer pattern. Synchronous endpoints return immediately; asynchronous pipeline jobs are submitted to `JobManager`, which runs them on a fixed-size worker pool. Progress updates flow back through a callback bridge. Results may be returned inline (for example, G-code text) or served as downloadable files. All requests pass through the authentication gate before reaching route handlers.

```mermaid
sequenceDiagram
participant Client as "HTTP Client"
participant Http as "cpp-httplib Server"
participant Auth as "Auth Gate"
participant Routes as "Route Handlers"
participant Jobs as "JobManager"
participant Exec as "PipelineExecutor"
participant Dll as "DllHsBaSlicer C ABI"
participant JsonCodec as "Config JSON Codec"
Client->>Http : POST /api/jobs?kind=fdm
Http->>Auth : Pre-routing auth check
Auth->>Auth : Validate Authorization/X-API-Key
Auth-->>Http : Allow/Deny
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

## Security and Authentication
The server implements a comprehensive authentication system that supports both Bearer tokens and X-API-Key headers. Authentication is enforced at the pre-routing level, protecting all endpoints uniformly.

### Authentication Methods
- **Bearer Token**: Standard `Authorization: Bearer <token>` header
- **X-API-Key**: Simple `X-API-Key: <token>` header for legacy clients
- **Loopback Bypass**: Authentication is automatically disabled for loopback addresses (127.0.0.0/8, localhost, ::1)
- **Public Endpoints**: `/` and `/api/health` are always accessible without authentication

### Security Configuration
Authentication can be enabled through:
- `restapi.ini` `[auth]` section with `enabled=true` and `token=<secret>`
- Command-line `--auth-token <token>` flag
- Environment variable `HSBA_REST_AUTH_TOKEN`

```mermaid
flowchart TD
Req["Incoming Request"] --> CheckPath{"Public path?"}
CheckPath --> |Yes| Allow["Allow without auth"]
CheckPath --> |No| CheckLoopback{"Loopback host?"}
CheckLoopback --> |Yes| Allow
CheckLoopback --> |No| CheckEnabled{"Auth enabled?"}
CheckEnabled --> |No| Allow
CheckEnabled --> |Yes| ExtractToken["Extract Bearer/X-API-Key"]
ExtractToken --> ValidateToken{"Valid token?"}
ValidateToken --> |Yes| Allow
ValidateToken --> |No| Deny["401 Unauthorized"]
```

## File Upload Management
The server provides comprehensive file upload management with automatic cleanup and retention policies. Uploads are stored in a directory structure organized by job ID, with background sweeping to maintain storage limits.

### Upload Lifecycle
- **Adoption**: Files are adopted with unique IDs and associated with job IDs
- **Usage Tracking**: Files marked as "in_use" during active processing
- **Terminal State**: Files transition to "terminal" state when jobs complete
- **Cleanup**: Background sweeper removes expired uploads based on TTL policies

### Retention Policies
- **TTL-based**: Automatic expiration after configured seconds
- **Count-based**: Maximum number of files allowed
- **Size-based**: Total storage capacity limits
- **Combined**: Both count and size limits enforced simultaneously

```mermaid
stateDiagram-v2
[*] --> Pending : "File uploaded"
Pending --> InUse : "Job starts processing"
InUse --> Terminal : "Job completes"
Pending --> Terminal : "TTL expires"
Terminal --> [*] : "Cleanup sweep"
```

## Job Cancellation and Geometry Export
The server now supports job cancellation and enhanced geometry export capabilities for visualization.

### Job Cancellation
- **Endpoint**: `POST /api/jobs/{id}/cancel`
- **Behavior**: Requests graceful cancellation of running jobs
- **Response**: Returns cancellation acknowledgment with updated job state
- **Limitations**: Cannot cancel already completed or failed jobs

### Geometry Export
- **Layer Geometry**: `GET /api/jobs/{id}/geometry/{layer}` for individual layer visualization
- **Continuous Path**: `GET /api/jobs/{id}/geometry/path` for spiral path data
- **Overview**: `GET /api/jobs/{id}/geometry` for geometry availability and bounds
- **Data Format**: JSON with layer outlines, fills, supports, and continuous path coordinates

## HTTPS and Container Support
The server supports HTTPS deployment through OpenSSL integration and provides Docker containerization for production environments.

### HTTPS Configuration
- **Certificate/Key**: PEM format certificate and private key files
- **Validation**: Certificate and key files must exist and be readable
- **Build Requirements**: cpp-httplib must be built with OpenSSL support
- **Environment Variables**: `HSBA_REST_TLS_CERT` and `HSBA_REST_TLS_KEY` for container deployment

### Docker Support
- **Base Image**: Linux/amd64 optimized container image
- **Environment Injection**: Secrets injected via environment variables at runtime
- **Build Features**: Configurable feature sets (MIT vs copyleft dependencies)
- **CI Integration**: Automated testing workflow for container builds

## Reflection-Driven Configuration System
**New Feature**: The server now integrates a comprehensive reflection-driven configuration JSON system that provides dynamic configuration management capabilities without requiring the REST server dependency.

### Core Functions
The configuration system provides three primary functions:

- **`ConfigToJson(ParamPipelineKind kind, const void* cfg)`**: Serializes any config struct's reflected fields to pretty JSON
- **`DefaultConfigJson(ParamPipelineKind kind)`**: Generates default configuration JSON for a pipeline kind
- **`ConfigFromJson(ParamPipelineKind kind, std::string_view json, void* cfg)`**: Deserializes JSON into an existing config struct

### Architecture
The system operates across multiple layers:

1. **Lib Layer** (`LibHsBaSlicer/ParamStore/config_json_ops.*`): Core reflection-driven JSON codec
2. **DLL Layer** (`DllHsBaSlicer/config_json_pipeline.*`): C ABI wrapper exposing functions to external consumers
3. **REST Integration**: Existing `config_bridge` continues to provide JSON/XML support for HTTP endpoints

```mermaid
graph TB
Sub["Subscribers<br/>GUI Hosts, External Apps"] --> CABI["C ABI<br/>HsBaGetDefaultConfigJson<br/>HsBaConfigToJson<br/>HsBaConfigFromJson"]
CABI --> LibLayer["Lib Layer<br/>ConfigToJson/DefaultConfigJson/ConfigFromJson"]
LibLayer --> Reflection["Reflection Engine<br/>TypeInfo::fields + FieldToAny/AnyToField"]
Reflection --> Structs["PipelineConfig Structs<br/>HsBaFdmConfig_t, etc."]
REST["REST Server"] --> ConfigBridge["Config Bridge<br/>JSON/XML Support"]
ConfigBridge --> Reflection
```

### Supported Pipeline Kinds
The system supports all pipeline types: FDM, SLA, SLS, SLM, LOM, TDP, WAAM, Custom, and FileTransfer.

### Memory Management
- **String Ownership**: JSON-decoded string fields use `std::malloc` ownership
- **Cleanup**: Use `FreeLoadedConfigStrings` or `HsBaFreeLoadedPipelineConfig` to release allocated strings
- **Thread Safety**: Library-owned string results are valid until next call on same thread

### Benefits
- **Dynamic Configuration**: Generate and modify configurations at runtime
- **Type Safety**: Reflection ensures field names and types match the underlying structs
- **Extensibility**: New pipeline kinds automatically supported through reflection registration
- **Performance**: Direct struct access without intermediate conversion layers

## Detailed Component Analysis

### Entry Point and Server Lifecycle
`main.cpp` parses `--config`, `--host`, `--port`, `--auth-token`, `--tls-cert`, `--tls-key`, and `--require-tls`. It loads `ServerConfig` from `restapi.ini`, applies environment variable fallbacks, and calls `RunServer`. `RunServer` initializes the slicer, creates `JobManager`, registers routes, installs signal handlers, and starts listening.

Key behaviors:
- Missing `restapi.ini` is not fatal; built-in defaults are used.
- Invalid numeric port values are normalized to safe defaults.
- SIGINT/SIGTERM stop the httplib server gracefully.
- Environment variables override ini values for production deployments.
- TLS certificate/key validation ensures secure HTTPS setup.

```mermaid
flowchart TD
Start(["Process Start"]) --> ParseArgs["Parse CLI Arguments"]
ParseArgs --> LoadCfg["LoadServerConfig(restapi.ini)"]
LoadCfg --> ApplyEnv["Apply Environment Fallbacks"]
ApplyEnv --> ApplyOverrides{"Host/Port Override?"}
ApplyOverrides --> |Yes| UseOverride["Use CLI Values"]
ApplyOverrides --> |No| UseIni["Use INI Values"]
UseOverride --> Run["RunServer(cfg)"]
UseIni --> Run
Run --> Listen["Listen on host:port"]
Listen --> Ready(["Server Ready"])
```

### HTTP Routes and Content Negotiation
`routes.cpp` registers all `/api/*` endpoints with pre-routing authentication. Each handler determines the response format using `TargetFormat`, which implements the documented precedence:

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
| POST | `/api/jobs/{id}/cancel` | Request job cancellation |
| GET | `/api/jobs` | List jobs with optional `state`, `offset`, `limit` |
| GET | `/api/jobs/{id}` | Get job status |
| GET | `/api/jobs/{id}/geometry` | Get geometry overview |
| GET | `/api/jobs/{id}/geometry/{layer}` | Get specific layer geometry |
| GET | `/api/jobs/{id}/geometry/path` | Get continuous path data |
| GET | `/api/jobs/{id}/result` | Download result or inline content |
| DELETE | `/api/jobs/{id}` | Delete queued or finished job |
| PUT | `/api/params/{kind}/{key}` | Save pipeline parameters |
| POST | `/api/params/{kind}?key=...` | Upsert pipeline parameters |
| GET | `/api/params/{kind}/{key}` | Load pipeline parameters |

Content negotiation helpers live in `content_negotiate.{hpp,cpp}` and provide `RequestBodyFormat`, `ResponseFormat`, and `ContentType`.

```mermaid
flowchart TD
Req["Incoming Request"] --> Auth["Auth Gate"]
Auth --> CheckQuery{"?format= present?"}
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
| `cancelled` | Job was cancelled by client request |

```mermaid
stateDiagram-v2
[*] --> Queued
Queued --> Running : "Worker picks up job"
Running --> Success : "Pipeline returns success"
Running --> Failed : "Pipeline failure or exception"
Running --> Cancelled : "Client requests cancellation"
Success --> Retained : "Result retained for TTL"
Failed --> Retained : "Error retained for TTL"
Cancelled --> Retained : "Partial results retained for TTL"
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
class ConfigJsonCodec {
+ConfigToJson(kind, cfg) string
+DefaultConfigJson(kind) string
+ConfigFromJson(kind, json, cfg) bool
}
PipelineExecutor --> SliceOutcome : "produces"
PipelineExecutor --> ConfigBridge : "uses for JSON/XML"
PipelineExecutor --> ConfigJsonCodec : "uses for JSON-only"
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

- **HTTP transport**: cpp-httplib with optional OpenSSL support.
- **Business logic**: `DllHsBaSlicer` C ABI for pipeline execution, version info, and parameter store.
- **Serialization**: `HsBaSlicerUtils` for `struct_json`/`struct_xml`; `HsBaSlicerFileOperator` for reflection, INI parsing, and param conversion.
- **Types**: `HsBaPipelineTypes` for pipeline kind enumerations.
- **Threading**: C++ standard library threading primitives.
- **Security**: OpenSSL for HTTPS support and secure token comparison.

```mermaid
graph LR
Rest["HsBaSlicerRestServer"] --> Httplib["httplib::httplib"]
Rest --> OpenSSL["OpenSSL (optional)"]
Rest --> Dll["DllHsBaSlicer"]
Rest --> FileOp["HsBaSlicerFileOperator"]
Rest --> Utils["HsBaSlicerUtils"]
Rest --> Base["HsBaSlicerBase"]
Rest --> Types["HsBaPipelineTypes"]
Dll --> JsonCodec["Config JSON Codec"]
```

## Performance Considerations
- **Concurrent workers**: `max_concurrent_jobs` controls how many slicing jobs run simultaneously. Increase it only if CPU and memory allow; each worker holds a full pipeline configuration and may produce large outputs.
- **Job cap**: `max_jobs` prevents unbounded memory growth. Once reached, submissions receive HTTP 429.
- **Result retention**: `result_ttl_seconds` limits how long finished results stay in memory. Shorter TTL reduces memory pressure but requires clients to download results promptly.
- **Payload limit**: The server sets a generous payload maximum for embedded model configurations; very large uploads will still consume memory during deserialization.
- **Progress callbacks**: Progress updates are invoked synchronously on the worker thread through a trampoline; heavy logging or blocking operations inside callbacks can delay pipeline completion.
- **File downloads**: Large exported files are read into memory before being sent; consider external storage or streaming for very large outputs.
- **Upload cleanup**: Background sweeper thread periodically cleans up expired uploads; tune `sweep_interval_seconds` based on expected upload volume.
- **Authentication overhead**: Pre-routing authentication adds minimal overhead but protects all endpoints uniformly.
- **Configuration serialization**: Reflection-based JSON operations add minimal overhead compared to manual serialization; the shared codec avoids duplicate code paths.

## Troubleshooting Guide

### Server Fails to Start
- Verify `restapi.ini` exists or pass `--config <path>`.
- Check that `port` is within `1..65535`; invalid values are normalized to `8080`.
- Ensure no other process binds the same address.
- On Windows, UTF-8 code page support is applied automatically.
- For HTTPS: verify certificate and key files exist and are readable.
- For authentication: ensure `auth_token` is set when `auth_enabled=true`.

### Endpoint Returns 401 Unauthorized
- Missing credentials when authentication is required.
- Invalid token presented in `Authorization` or `X-API-Key` header.
- Authentication enabled but bound to non-loopback address.

### Endpoint Returns 400 Bad Request
- Unknown pipeline kind in path or query.
- Invalid JSON/XML configuration body.
- Missing required query parameters, such as `key` for POST `/api/params/{kind}`.

### Endpoint Returns 404 Not Found
- Job ID does not exist.
- Parameter key does not exist.
- No downloadable result for a pipeline that does not produce one.
- Upload ID does not exist.

### Endpoint Returns 409 Conflict
- Attempting to delete a running job.
- Requesting result for a job that did not finish successfully.
- Attempting to delete an upload that is currently in use.

### Endpoint Returns 429 Too Many Requests
- The tracked job count reached `max_jobs`.
- Reduce concurrent workloads or increase `max_jobs`.

### Endpoint Returns 503 Service Unavailable
- Parameter store is not configured.
- Enable a backend in `[paramstore]` and restart the server.
- Model upload functionality is disabled.

### HTTPS Configuration Issues
- Certificate or key file not found.
- OpenSSL not enabled in cpp-httplib build.
- Certificate/key pair mismatch.

### Configuration JSON Issues
- **Empty JSON output**: Check if pipeline kind is registered and config pointer is valid.
- **Memory leaks**: Ensure `FreeLoadedConfigStrings` or `HsBaFreeLoadedPipelineConfig` is called for JSON-decoded configs.
- **Invalid JSON**: Verify JSON structure matches the expected schema for the pipeline kind.
- **Thread safety**: Library-owned string results are valid only until next call on same thread.

## Conclusion
`HsBaSlicerRestServer` provides a clean, layered REST interface to HsBaSlicer's slicing pipelines with comprehensive security features. It separates HTTP concerns from job scheduling and pipeline execution, supports both JSON and XML, integrates with the existing `DllHsBaSlicer` C ABI and parameter store, and includes robust authentication, HTTPS support, and file upload management. The new reflection-driven configuration JSON system enables dynamic configuration management without requiring the REST server dependency. For production use, configure authentication tokens, enable HTTPS with proper certificates, tune concurrency and job capacity according to workload characteristics, and set up the parameter store backend when persistent configuration management is required.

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
| POST | `/api/jobs/{id}/cancel` | None | None | Cancellation acknowledgment | Graceful job cancellation |
| GET | `/api/jobs` | `state`, `offset`, `limit` | None | Job list | Pagination supported |
| GET | `/api/jobs/{id}` | None | None | Job status | Poll until success or failed |
| GET | `/api/jobs/{id}/geometry` | None | None | Geometry overview | Includes bounds and layer count |
| GET | `/api/jobs/{id}/geometry/{layer}` | None | None | Layer geometry | Specific layer visualization |
| GET | `/api/jobs/{id}/geometry/path` | None | None | Continuous path | Spiral path coordinates |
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
| `[server]` | `tls_cert` | String | Empty | TLS certificate file path |
| `[server]` | `tls_key` | String | Empty | TLS private key file path |
| `[server]` | `require_tls` | Boolean | `false` | Require HTTPS to start |
| `[auth]` | `enabled` | Boolean | `false` | Enable authentication |
| `[auth]` | `token` | String | Empty | Shared secret token |
| `[paramstore]` | `backend` | String | Empty | `sqlite`, `mysql`, `postgresql` |
| `[paramstore]` | `sqlite_path` | String | `hsba_params.db` | SQLite database file |
| `[paramstore]` | `host` | String | Empty | Database host |
| `[paramstore]` | `user` | String | Empty | Database user |
- `[paramstore]` | `password` | String | Empty | Database password |
- `[paramstore]` | `database` | String | Empty | Database name |
- `[paramstore]` | `port` | Integer | `0` | Database port |
- `[paramstore]` | `crypto_password` | String | Empty | Optional encryption password |
- `[upload]` | `dir` | String | Empty | Upload storage directory |
- `[upload]` | `max_request_mb` | Integer | `100` | Max request size in MB |
- `[upload]` | `max_files` | Integer | `1000` | Maximum upload files |
- `[upload]` | `max_total_mb` | Integer | `10240` | Total storage in MB |
- `[upload]` | `ttl_seconds` | Integer | `86400` | Upload retention time |
- `[upload]` | `evict_mode` | String | `both` | `ttl`, `count`, `both` |
- `[upload]` | `sweep_interval_seconds` | Integer | `60` | Cleanup interval |

### Authentication Headers Reference

| Header | Format | Description |
|---|---|---|
| `Authorization` | `Bearer <token>` | Standard OAuth2-style bearer token |
| `X-API-Key` | `<token>` | Simple API key for legacy clients |

**Notes:**
- `Authorization` takes precedence over `X-API-Key`
- Bearer scheme is case-insensitive
- Loopback addresses bypass authentication
- Public endpoints (`/`, `/api/health`) are always accessible

### Configuration JSON API Reference

| Function | Purpose | Return Type | Memory Management |
|---|---|---|---|
| `ConfigToJson(kind, cfg)` | Serialize config struct to JSON | `std::string` | Caller owns returned string |
| `DefaultConfigJson(kind)` | Generate default config JSON | `std::string` | Caller owns returned string |
| `ConfigFromJson(kind, json, cfg)` | Deserialize JSON into config | `bool` | Allocates string fields in cfg |
| `HsBaGetDefaultConfigJson(kind)` | C ABI default config JSON | `const char*` | Library-owned, thread-local |
| `HsBaConfigToJson(kind, cfg)` | C ABI config serialization | `const char*` | Library-owned, thread-local |
| `HsBaConfigFromJson(kind, json, cfg)` | C ABI JSON deserialization | `int` (0/1) | Allocates string fields in cfg |
| `FreeLoadedConfigStrings(kind, cfg)` | Free allocated string fields | `void` | Required for JSON-decoded configs |
| `HsBaFreeLoadedPipelineConfig(kind, cfg)` | C ABI string cleanup | `void` | Required for JSON-decoded configs |