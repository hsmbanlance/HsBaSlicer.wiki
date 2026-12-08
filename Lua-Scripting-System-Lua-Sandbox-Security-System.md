# Lua Sandbox Security System

## Table of Contents

1. [Introduction](#introduction)
2. [Security Model Overview](#security-model-overview)
3. [Policy Configuration Surface](#policy-configuration-surface)
4. [Trust Classification and State Stamping](#trust-classification-and-state-stamping)
5. [Standard Library Confinement](#standard-library-confinement)
6. [File Domain Enforcement](#file-domain-enforcement)
7. [C ABI Bridge Layer](#c-abi-bridge-layer)
8. [REST Server Integration](#rest-server-integration)
9. [Test Coverage and Verification](#test-coverage-and-verification)
10. [Design Trade-offs and Failure Modes](#design-trade-offs-and-failure-modes)
11. [Operational Checklist](#operational-checklist)
12. [Conclusion](#conclusion)

## Introduction

The Lua sandbox security system is the boundary that separates trusted host code from untrusted script input inside HsBaSlicer. A pipeline run can receive its Lua source from two very different origins:

- **Trusted origin**: scripts written by the host application, samples, tests, or preset deployment directories.
- **Untrusted origin**: script text or script paths supplied through a network request body.

Before this system existed, every `lua_State` was created with the full standard library surface, including `os.execute`, `io`, `package.loadlib`, and related entry points. In a server process, that meant any caller could obtain the privileges of the running process. The sandbox does not replace the Lua interpreter; it replaces the state-creation seam so that the same interpreter can serve both trusted presets and confined request-supplied scripts without leaking capabilities.

The design has three responsibilities:

1. Decide, once per process, which capability bits are removed from untrusted scripts.
2. Classify each incoming script as trusted or untrusted at the point where the `lua_State` is created.
3. Enforce the decision when opening standard libraries and when touching files, archives, databases, or DLLs.

The policy is intentionally **not** part of a pipeline configuration struct. Config structs are caller-controlled, so they cannot be a policy channel. Instead, the host sets the policy before the first job runs, and the REST server reads it only from `restapi.ini` and environment variables.

## Security Model Overview

The sandbox uses two independent dimensions:

| Dimension | Decision point | Who decides | Scope |
|---|---|---|---|
| Process policy | Set once by the host | Operator / server startup | All future states in the process image |
| Script trust | At state creation | Origin of the script being loaded | One `lua_State` |

The process policy is expressed as bit flags rather than an enum class because the same values must be mirrored by the C ABI and by `[lua] policy` in `restapi.ini`. Plain integers are easier to serialize, compare, and report than a typed enum.

```mermaid
flowchart TD
Host["Host Application"] --> Policy["Process Policy Store<br/>flags + preset_dirs + denied_dirs"]
Request["Network Request"] --> TrustCheck["ClassifyLuaTrust<br/>script_path + inline_source"]
Policy --> OpenStdLibs["OpenStdLibs(L, trust)"]
TrustCheck --> OpenStdLibs
OpenStdLibs --> Stamp["Stamp registry:<br/>LUA_REG_TRUST<br/>LUA_REG_FLAGS<br/>LUA_REG_SCOPE"]
Stamp --> Bindings["Bindings read stamp<br/>readFile / writeFile / Zipper / DB / DLL loader"]
Bindings --> Allowed{"Path allowed?"}
Allowed --> |Yes| Run["Run script"]
Allowed --> |No| Deny["Reject access"]
```

### Capability Flags

| Flag | Meaning | Removed for untrusted scripts when set |
|---|---|---|
| `HSBA_LUA_R_NONE` | No restriction | Nothing; pre-policy behaviour |
| `HSBA_LUA_R_STD` | Standard library surface | `os`, `io`, `debug`, `package`; also `require`, `load`, `dofile`, `loadstring` |
| `HSBA_LUA_R_FS` | Filesystem access | `HsBa.readFile` / `HsBa.writeFile` confined to run scope |
| `HSBA_LUA_R_PACK` | Archive access | Zipper/Bit7z `AddFile` / `Save` confined to run scope |
| `HSBA_LUA_R_DB` | Database access | SQL adapters and ParamStore registration skipped |
| `HSBA_LUA_R_DLL` | Plugin loading | Runtime DLL loader registration skipped |
| `HSBA_LUA_R_STANDARD` | REST default | `STD \| FS \| PACK` |
| `HSBA_LUA_R_STRICT` | Full confinement | `STANDARD \| DB \| DLL` |

The `STANDARD` and `STRICT` presets are cumulative supersets. `NONE` is the escape hatch for single-machine consumers that never call the policy API.

## Policy Configuration Surface

The policy has exactly one legitimate owner: the host process. It is configured through three mechanisms, in descending precedence order.

| Mechanism | Source | Fallback rule |
|---|---|---|
| `restapi.ini` `[lua]` section | Operator-written file | Always wins when present |
| `HSBA_LUA_POLICY` | Environment variable | Only fills what the ini left empty |
| `HSBA_LUA_PRESET_DIRS` | Environment variable | Only fills what the ini left empty |

The environment fallback follows the same rule as `HSBA_REST_AUTH_TOKEN`: an operator who wrote a value down means it. An empty ini field is treated as "the operator said nothing", not "the operator wants open".

### Policy Name Resolution

`ParseLuaPolicyName` accepts four kinds of input:

| Input form | Result |
|---|---|
| `open`, `none`, `off` | `HSBA_LUA_R_NONE` |
| `standard`, `default` | `HSBA_LUA_R_STANDARD` |
| `strict` | `HSBA_LUA_R_STRICT` |
| Decimal digits only | Parsed integer flag value |
| Anything else | `-1`, no change |

Case is normalized before comparison, so `Strict` and `STRICT` behave identically. A name that matches nothing is rejected rather than silently falling back to `open`, because a misconfigured server must fail loudly instead of exposing a full interpreter.

### Preset Directory Parsing

Preset directories use `;` or `:` as separators. The parser must handle Windows drive prefixes such as `D:\LuaScripts` without splitting them into `D` and `\LuaScripts`. Each entry is canonicalized immediately, so later containment checks compare stable, absolute Unicode paths rather than raw user text.

```mermaid
flowchart TD
Raw["Policy string"] --> Parse["ParseLuaPolicyName"]
Parse --> Valid{"Recognized?"}
Valid --> |No| Reject["Return -1<br/>no change"]
Valid --> |Yes| Flags["Flag bits"]
Dirs["preset_dirs string"] --> Split["LuaSplitDirs"]
Split --> Normalize["LuaCanonForCompare<br/>canonical → weakly_canonical → raw"]
Normalize --> Case["LuaFoldCase"]
Normalize --> Sep["LuaUniformSeparators"]
Flags --> Apply["SetLuaPolicy(flags, preset_dirs)"]
Normalize --> Apply
```

## Trust Classification and State Stamping

Trust is decided at the exact place where a `lua_State` is created. Two inputs participate:

- `script_path`: path handed to the stage, empty when only inline text is used.
- `inline_source`: inline Lua text, empty when only a path is given.

The verdict is the weaker of the two sources. If a run carries both a preset path and inline request text, the whole state becomes untrusted, because both execute in the same interpreter.

```mermaid
flowchart TD
Start(["ClassifyLuaTrust"]) --> Unrestricted{"Policy == NONE?"}
Unrestricted --> |Yes| Trusted["Trusted"]
Unrestricted --> |No| Scope{"LuaPresetScopeActive?"}
Scope --> |Yes| Trusted
Scope --> |No| Inline{"inline_source non-empty?"}
Inline --> |Yes| Untrusted["Untrusted"]
Inline --> |No| Preset{"IsLuaPresetScript(path)?"}
Preset --> |Yes| Trusted
Preset --> |No| Untrusted
```

### Preset Scope Propagation

When a host preset file is read, the reading stage calls the inline overload after verifying the file itself. Without a marker, the inner load would be classified by its inline text and lose the exemption the path already earned. `LuaPresetScope` increments a thread-local counter on construction and decrements it on destruction, so nested preset loads stay trusted even inside a per-layer worker pool.

A denied directory always loses, even if it appears in the preset list. This prevents an uploaded `.lua` file whose absolute path is named as `pipeline_lua_script` from gaining full access.

## Standard Library Confinement

`OpenStdLibs` replaces every `luaL_openlibs` call in the pipeline codebase. Its behaviour depends entirely on the effective flags for the current trust level.

| Effective flags | Behaviour |
|---|---|
| `HSBA_LUA_R_NONE` | Calls `luaL_openlibs`; every library available |
| Non-zero | Opens only safe base libraries; removes dangerous globals |

The kept set is deliberately minimal: `_G`, `coroutine`, `table`, `string`, `math`, and `utf8` when available. These are the libraries ordinary pipeline scripts need. Everything that can reach the process or the registry is excluded.

Removing `package` alone would be insufficient, because `package` can re-require `io` out of `_LOADED`. Removing `debug` alone would be insufficient, because `debug` can reach the registry and rewrite upvalues. Both are dropped together with `os` and `io`.

The four dynamic-loading globals are explicitly nulled even when `package` is absent, because `load`, `loadfile`, `dofile`, and `loadstring` live in the base library, not in `package`.

After opening libraries, the state is stamped with three registry entries:

| Registry key | Type | Meaning |
|---|---|---|
| `LUA_REG_TRUST` | Integer | `1` for untrusted, `0` for trusted |
| `LUA_REG_FLAGS` | Integer | Policy flags applied to this state |
| `LUA_REG_SCOPE` | Table | Allowed directories for filesystem/archive access |

These stamps travel with the state, so bindings that only receive a `lua_State*` can still determine their own confinement without threading a policy argument through every function signature.

```mermaid
classDiagram
class LuaPolicyStore {
+mutex mutex
+int flags
+vector~string~ preset_dirs
+vector~string~ denied_dirs
}
class LuaStateStamp {
+int trust
+int flags
+table scope
}
class OpenStdLibs {
+effective_flags(trust) int
+kept_libraries() LibEntry[]
+dropped_globals() string[]
+stamp_registry(L, trust, flags) void
}
class GetLuaStateFlags {
+read_registry(L, LUA_REG_FLAGS) int
}
class GetLuaStateTrust {
+read_registry(L, LUA_REG_TRUST) bool
}
LuaPolicyStore --> OpenStdLibs : "provides flags"
OpenStdLibs --> LuaStateStamp : "writes"
GetLuaStateFlags --> LuaStateStamp : "reads"
GetLuaStateTrust --> LuaStateStamp : "reads"
```

## File Domain Enforcement

Filesystem and archive access are confined only when the state carries `HSBA_LUA_R_FS` or `HSBA_LUA_R_PACK`. Both bits apply the same domain to reads and writes, because an archive entry staged from a host file is a read and the written archive is a write; escaping through the packaging API would defeat the purpose.

The allowed set is evaluated in priority order:

1. **Registered run scopes** — directories the host registered for this specific job. These always win, because they contain the job's uploaded model and declared output.
2. **Denied directories** — checked next. Any match rejects the path immediately.
3. **Preset directories** — readable for untrusted scripts, but never writable.
4. **Working directory fallback** — if no scope was registered, the process working directory is the confinement. A run cannot widen itself by simply never calling `AddLuaFsScope`.

Path comparison is normalization-heavy for good reason. `LuaCanonForCompare` tries `canonical()` first, falls back to `weakly_canonical()`, then falls back to the raw path. This matters because output files may not exist yet, and stale config entries must still be classifiable. On Windows, UTF-8 strings are converted through Unicode APIs rather than the ANSI code page, so non-ASCII filenames do not collide.

```mermaid
flowchart TD
Entry(["IsLuaPathAllowed(L, path, for_write)"]) --> Bits{"FS or PACK set?"}
Bits --> |No| Allow["Allow"]
Bits --> |Yes| Empty{"path empty?"}
Empty --> |Yes| Deny["Deny"]
Empty --> |No| Scopes["Read LUA_REG_SCOPE table"]
Scopes --> HasScopes{"Any scope?"}
HasScopes --> |No| Cwd["Use current working directory"]
HasScopes --> |Yes| CheckScope["Check each scope"]
Cwd --> CheckScope
CheckScope --> InScope{"Inside registered scope?"}
InScope --> |Yes| Allow
InScope --> |No| Denied["Check denied_dirs"]
Denied --> IsDenied{"Inside denied dir?"}
IsDenied --> |Yes| Deny
IsDenied --> |No| WriteOnly{"for_write?"}
WriteOnly --> |Yes| Deny
WriteOnly --> |No| Preset["Check preset_dirs"]
Preset --> InPreset{"Inside preset dir?"}
InPreset --> |Yes| Allow
InPreset --> |No| Deny
```

### Boundary Rules

| Scenario | Verdict | Reason |
|---|---|---|
| `/LuaScriptsEvil` under `/LuaScripts` | Deny | Exact prefix match required; boundary matters |
| `../escape.bin` | Deny | Canonicalization collapses `..` before comparison |
| Sibling path sharing a prefix | Deny | Not a child of the root |
| Nonexistent path | Classified by resolved location | `weakly_canonical` fallback |
| Relative path without scope | Resolved against CWD | Same fallback as domain check |
| Job-scoped upload directory | Allow | Registered scope outranks denial |
| Preset file, read-only | Allow | Preset roots are readable |
| Preset file, write | Deny | Preset roots are never writable |
| Trusted state | Allow | No flags, domain check short-circuits |

## C ABI Bridge Layer

`utils/LuaSandbox.hpp` is header-only and keeps the policy store in a function-local static object. That means there is one copy per binary image. Every `lua_State` of a pipeline run is created inside `LibHsBaSlicer`, so the copy consulted by the pipeline lives there. A host living in another image — `DllHsBaSlicer`'s C ABI or the REST executable — must reach it through exported bridges rather than configuring a local copy nobody reads.

The bridge layer has three responsibilities:

1. Accept `const char*` policy names and preset directory lists.
2. Convert them into the C++ policy store.
3. Return stable literals for status reporting.

`DllHsBaSlicer/lua_policy.cpp` contains no policy logic. It forwards every call to `LibHsBaSlicer/Extends/lua_pipeline.hpp`. With `BUILD_SHARED_LIBS=OFF`, both images collapse into one and the indirection costs nothing.

| C ABI function | Purpose |
|---|---|
| `HsBaSetLuaPolicy(policy, preset_dirs)` | Set flags and replace preset list |
| `HsBaAddLuaPresetDir(dir)` | Append one trusted script directory |
| `HsBaAddLuaDeniedDir(dir)` | Mark a directory as never trusted |
| `HsBaGetLuaPolicyFlags()` | Read current flag bits |
| `HsBaGetLuaPolicyName()` | Read human-readable policy name |
| `HsBaGetLuaPresetDirCount()` | Count registered preset directories |

`SetLuaPipelinePolicy` preserves the existing preset directory list when only the policy name changes, and preserves the existing flags when only the preset list changes. This asymmetry exists because the string form of `SetLuaPolicy` installs the list it parses, so the current one must be carried over explicitly.

```mermaid
sequenceDiagram
participant Host as "Host / REST Server"
participant ABI as "DllHsBaSlicer lua_policy.cpp"
participant Bridge as "LibHsBaSlicer lua_pipeline.cpp"
participant Store as "LuaPolicyStore"
participant State as "New lua_State"
Host->>ABI : HsBaSetLuaPolicy("standard", dirs)
ABI->>Bridge : SetLuaPipelinePolicy(...)
Bridge->>Bridge : ParseLuaPolicyName(policy)
Bridge->>Store : SetLuaPolicy(flags, GetLuaPresetDirs())
Store-->>Bridge : updated flags + preset_dirs
Bridge-->>ABI : 0 accepted
ABI-->>Host : 0 accepted
Note over State : Later, state creation
State->>Bridge : SetupLuaPipelineEnvironment(L, ctx)
Bridge->>Store : GetLuaPolicyFlags()
Store-->>Bridge : flags
Bridge->>State : OpenStdLibs(L, trust)
State->>State : Stamp registry TRUST/FLAGS/SCOPE
```

## REST Server Integration

The REST server is the primary consumer of the sandbox. It calls `HsBaSetLuaPolicy()` once after initialization and before starting to listen. An unrecognized policy name is a startup error with exit code 2, not a silent fall back to `open`.

The `[lua]` section supports two keys:

| Key | Example | Effect |
|---|---|---|
| `policy` | `standard` | Selects flag preset or decimal value |
| `preset_dirs` | `C:\HsBa\pipelines;/srv/hsba/pipelines` | Replaces the trusted script directory list |

The server exposes the resulting policy through `/api/health`, which reports the canonical name: `open`, `standard`, `strict`, or `custom`. A custom value means the operator assembled a flag set that does not match one of the three presets.

Because the policy is set before any job runs, a second copy of the policy store cannot leak into a job. The test suite verifies that `HsBaSetLuaPolicy("strict", …)` in the host process is visible to a job run through `HsBaRunCustomPipeline()`.

```mermaid
graph TB
Ini["restapi.ini<br/>[lua]"] --> Config["ServerConfig"]
Env["HSBA_LUA_POLICY<br/>HSBA_LUA_PRESET_DIRS"] --> Config
Config --> Startup["initialize()"]
Startup --> Policy["HsBaSetLuaPolicy()"]
Policy --> Store["LuaPolicyStore"]
Store --> Jobs["Job queue"]
Jobs --> Pipeline["HsBaRunCustomPipeline()"]
Pipeline --> State["lua_State with stamped trust"]
State --> Health["GET /api/health"]
Health --> PolicyName["LuaPolicyName(flags)"]
```

## Test Coverage and Verification

Two test suites verify complementary halves of the design.

### `tests/LuaSandbox/lua_sandbox_test.cpp`

This suite creates real `lua_State` objects exactly the way pipeline sites do: `luaL_newstate`, then `OpenStdLibs` with a classification. It proves that:

- An unrestricted process keeps every library for both trusted and untrusted origins.
- A restricted untrusted state has no shell, no file access, no `require`, no `load`, no `dofile`, no `loadstring`.
- A restricted trusted state is the unmodified environment.
- An unstamped state reads as unrestricted.
- File domain follows registered scopes.
- Absent scopes fall back to the working directory.
- Preset roots are read-only and registered directories win.
- A confined script can still run ordinary Lua.

The most important assertion is indirect: the kept libraries are asserted by name, and the removed set is asserted by effect. This catches bypasses where `package` alone could re-require `io`, or `debug` alone could reach the registry.

### `tests/RestApi/lua_policy_test.cpp`

This suite verifies the configuration surface and path classification without creating Lua states. It proves that:

- A missing `[lua]` section still defaults to `standard`.
- Policy names map onto flags and back.
- The ini section is parsed trimmed and lower cased.
- Environment variables only fill what the ini left empty.
- Policy flag presets are stable across headers.
- Preset roots use resolved containment.
- Separators and drive case do not change the verdict.
- Preset directory lists split without breaking drive prefixes.
- Uploaded scripts are never preset scripts.
- Trust takes the weaker of two sources in one state.

```mermaid
flowchart TD
SuiteA["LuaSandbox test suite"] --> States["Real lua_State objects"]
SuiteA --> Libraries["Library presence assertions"]
SuiteA --> Domains["File domain assertions"]
SuiteB["RestApi lua_policy test suite"] --> Config["ini + env parsing"]
SuiteB --> Names["Policy name ↔ flags round trip"]
SuiteB --> Paths["Resolved path containment"]
SuiteB --> Weaker["Weaker-source trust rule"]
States --> Regression["Regression caught before REST job"]
Config --> Startup["Startup failure on bad policy"]
```

## Design Trade-offs and Failure Modes

### Why the policy is not a config field

Pipeline config structs are filled by whoever submits the job. Making policy configurable would make the sandbox negotiable by the caller, which defeats it. The policy is instead set by the host once, before any job runs.

### Why the store is per-image, not per-process

`LuaPolicyStore` is a function-local static inside a header. In a shared build, the copy every pipeline reads is the one inside `LibHsBaSlicer`, because all `lua_State` objects are created there. A host in another image reaches it through the exported bridge. A direct `SetLuaPolicy()` call from a host that links the header configures its own copy, which is why the C ABI is the supported way to configure a pipeline library.

### Why `package` and `debug` are dropped together with `os` and `io`

Dropping `package` alone leaves a confined script able to compile a file the host holds, because `load`, `dofile`, and `loadfile` are globals of the base library. Dropping `debug` alone lets a script reach the registry and rewrite upvalues. Both must go together.

### Why preset roots are read-only

A confined run must not be able to replace a script the host will trust on the next launch. Preset directories are readable so preset modules can be loaded, but never writable.

### Known failure modes

| Failure mode | Detection | Mitigation |
|---|---|---|
| Unknown policy name | Returns `-1` from `SetLuaPipelinePolicy` | REST server exits with code 2 |
| Upload directory listed as preset root | Denied check runs first | `AddLuaDeniedDir` blocks promotion |
| Relative preset path | Resolved against CWD | Caller cannot guess a host script name |
| Nonexistent script path | Falls back to raw path | Classified by intended location |
| Missing `[lua]` section | Defaults to `standard` | Never silently opens everything |
| Unstamped state | Reads as unrestricted | Embedding applications keep working |
| Thread race on policy update | Mutex guards store | Snapshot taken under lock |

## Operational Checklist

Before deploying a REST server with the sandbox enabled:

1. Build with `HSBA_BUILD_REST_API=ON` and `VCPKG_MANIFEST_FEATURES=rest-api`.
2. Add a `[lua]` section to `restapi.ini`.
3. Choose `standard` for normal operation or `strict` when database and plugin loading must also be confined.
4. List host preset directories in `preset_dirs` using `;` or `:` separation.
5. Call `HsBaAddLuaDeniedDir()` for the upload pool before starting jobs.
6. Verify `/api/health` reports the expected policy name.
7. Confirm that preset scripts still load successfully.
8. Confirm that request-supplied inline Lua fails on `os`, `io`, `require`, `load`, `dofile`, and `package.loadlib`.
9. Confirm that job-scoped output paths remain writable.
10. Confirm that preset directories remain read-only.

## Conclusion

The Lua sandbox security system isolates untrusted script input by controlling two independent dimensions: a process-wide capability bitmap and a per-state trust classification. The policy is configured only by the host, through `restapi.ini` and environment variables, never through pipeline configs. Trust is classified at state creation from the weaker of script path and inline source, and the result is stamped into the Lua registry.

Standard library confinement removes the dangerous half of `luaL_openlibs` while preserving the safe half. File domain enforcement confines reads and writes to registered run scopes, denies uploaded directories outright, allows preset directories to be read but not written, and falls back to the working directory when no scope is registered. The C ABI bridge ensures that hosts in separate binary images configure the same store that the pipeline consults.

The design trades simplicity for safety: the policy is a small integer bitmap, the trust decision is a short function, and the file check is a deterministic sequence of canonicalizations and prefix comparisons. The cost is paid in careful normalization and explicit boundary checks, which the test suites exercise directly. The result is a sandbox that lets preset pipelines keep full power while request-supplied scripts run in a confined environment with no path back to the host process.