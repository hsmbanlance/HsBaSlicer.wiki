# CI/CD流水线增强

## 更新摘要
**变更内容**   
- 新增 `release-binaries` 工作流，实现 Windows/Linux/macOS 桌面三平台、Android arm64、iOS arm64 的统一发布流水线
- 引入 `scripts/pack_binary_dist.ps1` 分发包组装脚本，基于 `cmake --install` 安装树打包二进制产物、第三方运行时、协议与许可证文件
- CMake 安装树完善：头文件按 `include/HsBaSlicer/<模块>` 组织，proto 源文件与生成代码分别进入 `share/HsBaSlicer/proto` 与 `include/HsBaSlicer/proto`，REST API 服务端与 `restapi.ini` 随 Linux 构建一并安装
- Android 与 iOS 目标在发布流程中复用既有构建逻辑，统一输出带 manifest 的 zip 分发包；Linux 额外产出 deb 与 Arch pkg.tar.zst
- 所有平台配置步骤沿用“最多 5 次重试 + 清理构建目录 + 等待 30 秒”的网络容错策略，确保 vcpkg 依赖下载失败不会导致构建中断
- GitHub Release 在推送 `v*` 标签或手动触发时一次性上传全部平台产物，未填写 tag 的手动触发仅上传 artifact 并跳过发布

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与资源特性](#性能与资源特性)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 引言
本仓库的持续集成与持续交付体系围绕 C++ 多平台构建、Node.js WebUI 控制台、Docker REST API 镜像以及覆盖率门禁四个维度组织。根 `CMakeLists.txt` 通过 vcpkg 管理依赖，按桌面/移动/游戏机平台切换可选能力；`.github/workflows` 下每个工作流对应一个明确的职责：矩阵编译、平台构建、覆盖率门禁、WebUI 语法与冒烟测试、Docker 镜像静态检查与冒烟、Wiki 发布，以及本次新增的二进制分发包发布流水线。

作者意图是把"CI/CD 流水线增强"拆成可独立验证的阶段：先保证多平台构建和测试全绿，再叠加 REST API 端到端测试、覆盖率门禁与 Docker 镜像冒烟，最后通过统一的 release 工作流把各平台产物打包为可直接使用的分发包。文档严格依据源码与工作流实现说明设计取舍，例如 Linux 矩阵单独启用 REST API、macOS 保持默认关闭；覆盖率门禁对 core 模块与其他模块分别设置阈值；Docker 工作流仅在手动触发时执行完整构建，避免 PR 中冷编译拖慢反馈。

**更新** 随着 `release-binaries` 工作流与 `pack_binary_dist.ps1` 分发包脚本的引入，项目现在具备从多平台构建到 GitHub Release 的完整 CD 能力；CMake 安装树同时服务于 `find_package` 消费者与二进制分发包，使开发者与终端用户都能获得一致的安装体验。

## 项目结构
CI/CD 相关代码集中在以下位置：
- 顶层 `CMakeLists.txt` 和 `CMakePresets.json`：定义编译器标准、可选功能（REST API、Copyleft 内核、测试、文档）、vcpkg 工具链、安装规则与子目录装配，以及标准化的构建预设。
- `.github/workflows/`：GitHub Actions 工作流，覆盖 Windows/Linux/macOS/iOS/Android 构建、覆盖率、WebUI、Docker 镜像、Wiki 发布与二进制分发包发布。
- `.github/actions/macos-toolchain/`：macOS 专用工具链安装复合动作，统一管理 Homebrew 依赖安装。
- `scripts/pack_binary_dist.ps1`：PowerShell 分发包组装脚本，由 CMake `dist` 目标调用，也可手动运行。

```mermaid
graph TB
Root["根 CMake 配置<br/>CMakeLists.txt"]
Presets["CMake 预设配置<br/>CMakePresets.json"]
VcpkgConfig["vcpkg 基线配置<br/>vcpkg-configuration.json"]
GHActions[".github/workflows/<br/>GitHub Actions 工作流"]
MacToolchain[".github/actions/macos-toolchain/<br/>macOS 工具链复合动作"]
PackScript["scripts/pack_binary_dist.ps1<br/>分发包组装脚本"]
Multi["cmake-multi-platform.yml<br/>三平台矩阵 + REST 端到端"]
BuildWin["build-windows.yml<br/>Windows 手动构建"]
BuildLinux["build-linux.yml<br/>Linux 手动构建 + 测试"]
BuildMac["build-macos.yml<br/>macOS 手动构建 + 测试"]
BuildAndroid["build-android.yml<br/>Android 专用构建"]
BuildIOS["build-ios.yml<br/>iOS 专用构建"]
Coverage["test-coverage.yml<br/>gcov 覆盖率门禁"]
WebUI["rest-webui.yml<br/>Node 语法 + 冒烟"]
Docker["docker-rest-api.yml<br/>镜像静态检查 + 冒烟"]
Wiki["publish-wiki.yml<br/>repowiki → GitHub Wiki"]
Release["release-binaries.yml<br/>多平台分发包 + GitHub Release"]
Root --> GHActions
Presets --> GHActions
VcpkgConfig --> GHActions
MacToolchain --> BuildMac
PackScript --> Release
GHActions --> Multi
GHActions --> BuildWin
GHActions --> BuildLinux
GHActions --> BuildMac
GHActions --> BuildAndroid
GHActions --> BuildIOS
GHActions --> Coverage
GHActions --> WebUI
GHActions --> Docker
GHActions --> Wiki
GHActions --> Release
```

**图表来源**
- `CMakeLists.txt:182-216`
- `CMakePresets.json:1-353`
- `vcpkg-configuration.json:1-21`
- `action.yml:1-21`
- `pack_binary_dist.ps1:1-128`
- `cmake-multi-platform.yml:1-564`
- `build-android.yml:1-144`
- `build-ios.yml:1-140`
- `rest-webui.yml:1-79`
- `docker-rest-api.yml:1-153`
- `release-binaries.yml:1-564`

**章节来源**
- `CMakeLists.txt:1-958`
- `CMakePresets.json:1-353`
- `vcpkg-configuration.json:1-21`
- `action.yml:1-21`
- `pack_binary_dist.ps1:1-128`
- `cmake-multi-platform.yml:1-564`

## 核心组件
本节聚焦 CI/CD 体系中真正影响构建、测试与交付的关键开关与步骤。

| 组件 | 位置 | 作用 | 关键约束 |
|---|---|---|---|
| 根 CMake 配置 | `CMakeLists.txt` | 设定 C++20/C11、可选 REST API、Copyleft 内核、测试、安装目标 | REST API 必须同时开启 `-DHSBA_BUILD_REST_API=ON` 且启用 vcpkg `rest-api` 特性 |
| CMake 预设 | `CMakePresets.json` | 标准化构建配置，包含 windows-base、x64-debug/release、linux-debug/release/coverage、android-release、macos-debug/release、ios-release | 完整的多平台预设系统，支持所有目标平台 |
| vcpkg 基线 | `vcpkg-configuration.json` | 固定 vcpkg git 基线为 `93ad765c7b66ab9ce97469ec23a90b15c3a14ee5`，确保依赖版本可重现 | 可通过 Docker 工作流的 `vcpkg_baseline` 参数覆盖 |
| 网络重试机制 | 所有 CMake 配置步骤 | 自动重试最多 5 次，每次间隔 30 秒，清理构建目录以消除陈旧缓存 | 解决 vcpkg 将连接失败视为非瞬态错误的问题 |
| macOS 工具链 | `.github/actions/macos-toolchain/action.yml` | 统一安装 Homebrew 依赖，说明 CMake 4.5.x 问题已通过 vcpkg baseline 修复 | 无需额外 CMake 版本固定 |
| 多平台矩阵 | `cmake-multi-platform.yml` | push/PR 到 master 时在 Windows/Linux/macOS 构建 Release，并在 Linux 额外跑 REST API 单元测试与 Node 端到端测试 | Linux 才加 `-DVCPKG_MANIFEST_FEATURES=rest-api` |
| 平台构建工作流 | `build-windows.yml` / `build-linux.yml` / `build-macos.yml` | 提供 `workflow_dispatch` 触发的单平台构建脚本 | Windows 显式关闭线程池协程选项 |
| Android 构建工作流 | `build-android.yml` | 专门的 Android arm64 构建，生成 APK 并部署原生库 | 需要 Android SDK 和 NDK r27d |
| iOS 构建工作流 | `build-ios.yml` | 专门的 iOS arm64 构建，验证静态库和桥接头 | 需要 macOS 环境和 Xcode 工具链 |
| 覆盖率门禁 | `test-coverage.yml` | 使用 gcov/gcovr 在 Linux 上强制 core ≥ 45%、other ≥ 25% | 并行度限制为 2，避免 CAD 模块 Debug 构建 OOM |
| WebUI 控制台 | `rest-webui.yml` | 对 webui 下 JS 做语法检查并运行 `node --test` | 仅监听 `webui/**` 变更，不依赖 C++ 工具链 |
| Docker REST API | `docker-rest-api.yml` | 静态检查 Dockerfile 与忽略规则，手动触发时构建镜像并访问 `/api/health`、`/api/version` | 非 Dispatch 时 build job 跳过是预期行为 |
| Wiki 发布 | `publish-wiki.yml` | 把 `.qoder/repowiki` 转换为 GitHub Wiki 页面 | 需要预先初始化 wiki 仓库 |
| **二进制分发包发布** | `release-binaries.yml` | 三平台桌面 + Android + iOS 统一构建，调用 `pack_binary_dist.ps1` 打包，推送 `v*` 标签时创建 GitHub Release | 手动触发未填 tag 时仅上传 artifact |
| **分发包组装脚本** | `scripts/pack_binary_dist.ps1` | 基于 `cmake --install` 安装树，复制第三方运行时、主程序、日志配置、调试符号与测试可执行文件，生成 manifest 并可选压缩 | 需传入有效 `BuildDir`，动态三元组才携带第三方 DLL/SO/DYLIB |

**更新** 新增的 `release-binaries` 工作流与 `pack_binary_dist.ps1` 脚本补齐了从构建到发布的完整链路；CMake 安装树同时服务 `find_package` 消费者与二进制分发包，使安装体验保持一致。

**章节来源**
- `CMakeLists.txt:182-216`
- `CMakePresets.json:4-292`
- `vcpkg-configuration.json:1-21`
- `action.yml:1-21`
- `cmake-multi-platform.yml:131-188`
- `build-android.yml:1-144`
- `build-ios.yml:1-140`
- `test-coverage.yml:1-151`
- `rest-webui.yml:1-79`
- `docker-rest-api.yml:1-153`
- `publish-wiki.yml:1-110`
- `release-binaries.yml:1-564`
- `pack_binary_dist.ps1:1-128`

## 架构总览
CI/CD 架构不是单一流水线，而是由多个相互解耦的工作流组成：

```mermaid
flowchart TD
Dev["开发者提交代码"] --> Trigger{"触发条件"}
Trigger --> |push/PR to master| Matrix["多平台矩阵构建<br/>Windows/Linux/macOS"]
Trigger --> |修改 webui| WebUIJob["WebUI 语法与测试"]
Trigger --> |修改 docker| DockerLint["Docker 静态检查"]
Trigger --> |PR/Dispatch| Coverage["覆盖率门禁"]
Trigger --> |推送 v* 标签| Release["release-binaries 发布流水线"]
Trigger --> |手动触发| DockerBuild["Docker 镜像构建 + 冒烟"]
Trigger --> |推送 repowiki| Wiki["Wiki 发布"]
Matrix --> VcpkgBase["vcpkg 基线固定<br/>依赖版本可重现"]
VcpkgBase --> Retry["网络重试机制<br/>最多5次重试"]
Retry --> Test["ctest 单元测试"]
Matrix --> RestTest["REST API 单元测试"]
Matrix --> E2E["Node 端到端测试"]
Matrix --> AndroidBuild["Android 构建"]
Matrix --> IOSBuild["iOS 构建"]
Release --> Pack["pack_binary_dist.ps1 组装分发包"]
Pack --> Manifest["生成 dist-manifest.json"]
Manifest --> Zip["压缩为 ZIP"]
Zip --> DebArch["Linux 额外打包 deb + Arch"]
DebArch --> Upload["上传 artifact"]
Upload --> GHRelease["推送 v* 标签时创建 GitHub Release"]
WebUIJob --> Syntax["node --check 六个 JS 文件"]
WebUIJob --> NodeTest["node --test"]
DockerLint --> CheckDocker["docker build --check"]
DockerLint --> ContextCheck["忽略规则与 ini host 检查"]
Coverage --> Gcov["gcov-instrumented 构建 + ctest + gcovr 门限"]
AndroidBuild --> APK["生成 APK 并上传"]
IOSBuild --> Verify["验证静态库和符号"]
```

**图表来源**
- `cmake-multi-platform.yml:3-564`
- `vcpkg-configuration.json:1-21`
- `rest-webui.yml:8-79`
- `docker-rest-api.yml:13-80`
- `test-coverage.yml:16-102`
- `build-android.yml:1-144`
- `build-ios.yml:1-140`
- `release-binaries.yml:1-564`
- `pack_binary_dist.ps1:1-128`

## 详细组件分析

### vcpkg 基线固定与依赖管理
**更新** 项目现在通过 `vcpkg-configuration.json` 固定了 vcpkg 的 git 基线，确保依赖版本的可重现性：

- **基线锁定**：固定到 `93ad765c7b66ab9ce97469ec23a90b15c3a14ee5`，避免上游 vcpkg 变更影响构建
- **注册表配置**：使用官方 vcpkg 仓库作为默认注册表，并配置 Microsoft artifact registry
- **覆盖端口**：支持本地 `overlay-ports` 和 `triplets` 自定义
- **Docker 支持**：Docker 工作流新增 `vcpkg_baseline` 输入参数，允许运行时覆盖基线版本

```mermaid
flowchart TD
VcpkgConfig["vcpkg-configuration.json"] --> Baseline["git 基线固定<br/>93ad765c7b66ab9ce97469ec23a90b15c3a14ee5"]
VcpkgConfig --> Registry["默认注册表<br/>microsoft/vcpkg"]
VcpkgConfig --> Artifacts["Microsoft Artifact Registry"]
VcpkgConfig --> OverlayPorts["覆盖端口<br/>./overlay-ports"]
VcpkgConfig --> Triplets["三元组覆盖<br/>./triplets"]
Baseline --> Reproducible["依赖版本可重现"]
Artifacts --> BinaryCache["二进制缓存加速"]
OverlayPorts --> CustomPorts["自定义端口适配"]
Triplets --> PlatformSupport["平台特定配置"]
```

**图表来源**
- `vcpkg-configuration.json:1-21`
- `docker-rest-api.yml:35-38`

**章节来源**
- `vcpkg-configuration.json:1-21`
- `docker-rest-api.yml:35-38`

### 网络失败重试机制
**更新** 所有 CMake 配置步骤都实现了健壮的网络重试机制，解决 vcpkg 将连接失败视为非瞬态错误的问题：

- **重试策略**：最多尝试 5 次，每次失败后清理构建目录并等待 30 秒
- **跨平台实现**：Unix 使用 bash for 循环，Windows 使用 cmd goto 标签
- **统一行为**：Linux、macOS、Windows、Android、iOS 都采用相同策略
- **错误处理**：最终失败时输出清晰的错误信息，便于诊断

```mermaid
flowchart TD
Start["开始 CMake 配置"] --> Attempt1["尝试 1/5"]
Attempt1 --> Success{"配置成功？"}
Success --> |是| Complete["配置完成"]
Success --> |否| Cleanup["清理构建目录"]
Cleanup --> Wait["等待 30 秒"]
Wait --> Attempt2["尝试 2/5"]
Attempt2 --> Success
Attempt2 --> |否| Cleanup
Cleanup --> Wait
Wait --> Attempt3["尝试 3/5"]
Attempt3 --> Success
Attempt3 --> |否| Cleanup
Cleanup --> Wait
Wait --> Attempt4["尝试 4/5"]
Attempt4 --> Success
Attempt4 --> |否| Cleanup
Cleanup --> Wait
Wait --> Attempt5["尝试 5/5"]
Attempt5 --> Success
Attempt5 --> |否| Fail["配置失败，退出"]
```

**图表来源**
- `cmake-multi-platform.yml:142-160`
- `cmake-multi-platform.yml:171-192`
- `cmake-multi-platform.yml:354-375`
- `cmake-multi-platform.yml:457-477`
- `release-binaries.yml:134-151`
- `release-binaries.yml:171-185`
- `release-binaries.yml:357-378`
- `release-binaries.yml:459-479`

**章节来源**
- `cmake-multi-platform.yml:142-160`
- `cmake-multi-platform.yml:171-192`
- `cmake-multi-platform.yml:354-375`
- `cmake-multi-platform.yml:457-477`
- `build-linux.yml:67-82`
- `build-macos.yml:40-55`
- `build-windows.yml:40-58`
- `test-coverage.yml:91-105`
- `release-binaries.yml:134-151`
- `release-binaries.yml:171-185`
- `release-binaries.yml:357-378`
- `release-binaries.yml:459-479`

### macOS 工具链与 CMake 版本管理
**更新** macOS 工具链复合动作中明确了 CMake 版本相关的技术细节：

- **Homebrew CMake 4.5.x**：Homebrew 提供滚动更新的 CMake 4.5.x 版本
- **source_group(TREE) 问题**：新版本 CMake 的严格检查曾导致 vcpkg boost-locale 端口配置失败
- **补丁修复**：vcpkg baseline 中的 `ports/boost-locale/fix-source-group.patch` 已修复该问题
- **无需版本固定**：由于补丁已合并到基线，不再需要额外的 CMake 版本固定

```mermaid
flowchart TD
Brew["brew install cmake"] --> Version["CMake 4.5.x (滚动版本)"]
Version --> StrictCheck["严格的 source_group(TREE) 检查"]
StrictCheck --> BoostLocale["boost-locale 端口配置失败"]
BoostLocale --> Patch["vcpkg baseline 补丁修复"]
Patch --> Fixed["问题已解决，无需版本固定"]
```

**图表来源**
- `action.yml:12-18`

**章节来源**
- `action.yml:1-21`

### 多平台矩阵流水线
`cmake-multi-platform.yml` 是默认分支的主质量闸门：
- 在 Windows、Ubuntu、macOS 上分别用 Ninja 构建 Release。
- Linux 额外启用 REST API，并运行 `restapi_` 前缀的 ctest 用例。
- Linux 还下载示例 STL 模型，启动真实 `HsBaSlicerRestServer`，执行 `webui/test/e2e.test.js`，校验作业路径、结果下载与 HTTP 行为。
- **新增** Android 与 iOS 作为依赖任务，分别验证原生库产物、ABI 符号与桥接头。
- **更新** 所有平台都采用了网络重试机制，显著提升构建稳定性。

```mermaid
sequenceDiagram
participant Git as "Git 事件"
participant Runner as "GitHub Runner"
participant Vcpkg as "vcpkg 基线"
participant CMake as "CMake 配置"
participant Build as "构建"
participant Ctest as "ctest"
participant Server as "HsBaSlicerRestServer"
participant Node as "webui/test/e2e.test.js"
participant Android as "Android 构建"
participant iOS as "iOS 构建"
Git->>Runner : push/PR to master
Runner->>Vcpkg : 加载固定基线
Vcpkg-->>Runner : 可重现的依赖
Runner->>CMake : 配置 + vcpkg (带重试)
CMake-->>Runner : 构建系统
Runner->>Build : cmake --build
Build-->>Runner : 二进制
Runner->>Ctest : 运行单元测试
alt Linux 且启用 REST API
Runner->>Ctest : -R restapi_
Runner->>Server : 启动真实服务
Runner->>Node : node --test e2e
Node-->>Runner : 端到端结果
end
Runner->>Android : 构建 Android arm64
Runner->>iOS : 构建 iOS arm64
Android-->>Runner : APK 产物
iOS-->>Runner : 静态库验证
```

**图表来源**
- `cmake-multi-platform.yml:3-564`
- `vcpkg-configuration.json:1-21`

**章节来源**
- `cmake-multi-platform.yml:10-564`

### 平台专用构建工作流
三个 `build-*.yml` 是 `workflow_dispatch` 触发的轻量构建入口，适合本地复现或人工验证：
- Windows：调用 `vswhere` 定位 Visual Studio，设置 x64 环境，关闭线程池协程。
- Linux：安装大量系统依赖后构建，并运行 ctest。
- macOS：通过 Homebrew 安装依赖后构建并运行测试。

**新增** 两个专用的移动平台构建工作流：
- **Android 构建** (`build-android.yml`)：完整的 Android 开发环境设置，包括 JDK 21、Android SDK、NDK r27d，生成 arm64-v8a 原生库并构建 APK
- **iOS 构建** (`build-ios.yml`)：macOS 环境下的 iOS 构建，验证静态库导出符号和桥接头文件

它们与矩阵流水线的区别在于：不强制启用 REST API，也不执行端到端测试，更适合作为快速回归入口。

**更新** 所有平台构建工作流都集成了网络重试机制，确保在网络不稳定时的构建可靠性。

**章节来源**
- `build-windows.yml:1-67`
- `build-linux.yml:1-95`
- `build-macos.yml:1-68`
- `build-android.yml:1-144`
- `build-ios.yml:1-140`

### 覆盖率门禁
`test-coverage.yml` 是 PR 质量门槛的核心：
- 使用预设 `linux-coverage` 构建带 gcov 插桩的二进制。
- 并行度限制为 2，避免 CGAL/OCCT/VTK 等 CAD 模块在 Debug 下耗尽内存。
- 运行 `ctest --preset linux-coverage` 产生覆盖率数据。
- 通过 `cmake --build --preset linux-coverage-report` 执行 gcovr 门限检查：core 模块 ≥ 45%，其他模块 ≥ 25%。
- 将摘要写入 GitHub Job Summary，并上传 HTML/XML 报告。
- **更新** 同样采用了网络重试机制，确保依赖下载失败不会导致构建中断。

```mermaid
flowchart TD
Checkout["检出代码"] --> Deps["安装系统依赖 + gcovr"]
Deps --> Vcpkg["克隆并引导 vcpkg (带基线)"]
Vcpkg --> Configure["cmake --preset linux-coverage (带重试)"]
Configure --> Build["构建插桩目标"]
Build --> Test["ctest --preset linux-coverage"]
Test --> Report["cmake --build --preset linux-coverage-report"]
Report --> Gate{"是否达到覆盖率门限？"}
Gate --> |否| Fail["工作流失败"]
Gate --> |是| Upload["上传覆盖率报告"]
```

**图表来源**
- `test-coverage.yml:1-151`

**章节来源**
- `test-coverage.yml:1-151`

### Docker REST API 镜像工作流
`docker-rest-api.yml` 的职责是保证容器镜像可构建、可运行，而不是重复验证切片算法正确性：
- push/PR 仅改动 `docker/**` 或本文件时，只做 hadolint 风格检查与上下文完整性检查。
- 检查项包括：Dockerfile 是否启用 `-DHSBA_BUILD_REST_API=ON`、是否包含 `VCPKG_MANIFEST_FEATURES`、忽略规则是否误排 `samples/tests/static_tests/docs/overlay-ports/triplets`、`restapi.ini` 是否保留默认 `host = 127.0.0.1`。
- 完整镜像构建与冒烟仅由 `workflow_dispatch` 触发，支持选择 MIT 或 copyleft 特性集，并可推送到 GHCR。
- **更新** 新增 `vcpkg_baseline` 输入参数，允许运行时覆盖 vcpkg git 基线。
- 冒烟阶段启动容器，轮询 `/api/health`，再访问 `/api/version` 与 `/api/pipelines`。

```mermaid
stateDiagram-v2
[*] --> Lint
Lint --> Skipped : "非 workflow_dispatch"
Lint --> Build : "workflow_dispatch"
Build --> VcpkgBaseline["应用 vcpkg 基线"]
VcpkgBaseline --> Smoke : "镜像构建成功"
Smoke --> Pass : "/api/health 就绪"
Smoke --> Fail : "健康探针超时"
Pass --> Cleanup : "清理容器"
Fail --> Cleanup
Cleanup --> [*]
```

**图表来源**
- `docker-rest-api.yml:13-80`
- `docker-rest-api.yml:82-153`
- `docker-rest-api.yml:35-38`

**章节来源**
- `docker-rest-api.yml:1-153`

### Wiki 发布工作流
`publish-wiki.yml` 负责把 `.qoder/repowiki` 同步到 GitHub Wiki：
- 支持手动选择语言 `en`、`zh`、`both`。
- 当推送 `main` 或 `master` 且 `.qoder/repowiki/**` 变化时自动触发。
- 使用 Python 脚本转换，clone wiki 仓库，删除旧页面后复制新内容并提交。
- 若 wiki 未初始化，clone 失败会明确报错，便于维护者修复权限或初始化状态。

**章节来源**
- `publish-wiki.yml:1-110`

### 二进制分发包发布流水线
**新增** `release-binaries.yml` 是本次更新的核心新增内容，负责把多平台构建产物打包为可直接使用的分发包：

- **触发条件**：推送 `v*` 标签时自动执行；`workflow_dispatch` 可指定既有 tag，留空则仅上传 artifact 不创建 Release。
- **桌面三平台矩阵**：`windows-latest`、`ubuntu-latest`、`macos-latest`，均构建 Release 配置。
- **Android 与 iOS 独立 job**：`dist-android` 在 Ubuntu 上使用 NDK r27d 交叉编译 arm64-v8a 原生库并构建示例 APK；`dist-ios` 在 macOS 上构建全静态 .a 库组并验证 C ABI 导出符号。
- **分发包组装**：所有平台统一调用 `scripts/pack_binary_dist.ps1 -BuildDir <构建目录> -Zip`，生成 `<Config>-<Triplet>.zip` 与 `dist-manifest.json`。
- **Linux 系统包**：额外使用 dpkg 与 zstd 打包 deb 与 Arch pkg.tar.zst，版本号来自 tag 去 `v` 前缀，无 tag 时用 `0.0.0`。
- **发布聚合**：`release` job 依赖 `dist`、`dist-android`、`dist-ios`，下载全部 artifact 后调用 `softprops/action-gh-release@v2` 一次性上传；`note-skipped` job 在未填写 tag 的手动触发时给出说明。

```mermaid
flowchart TD
TagPush["推送 v* 标签"] --> DistJobs["dist / dist-android / dist-ios"]
ManualTrigger["workflow_dispatch"] --> DistJobs
DistJobs --> Configure["CMake 配置 (带重试)"]
Configure --> Build["构建 Release"]
Build --> Pack["pack_binary_dist.ps1 组装"]
Pack --> Manifest["生成 dist-manifest.json"]
Manifest --> Zip["压缩 ZIP"]
Zip --> LinuxPkg["Linux: deb + Arch pkg.tar.zst"]
LinuxPkg --> Upload["上传 artifact"]
Upload --> Release["release job 聚合"]
Release --> GHRelease["创建 GitHub Release"]
ManualNoTag["手动触发未填 tag"] --> Note["note-skipped 说明"]
```

**图表来源**
- `release-binaries.yml:1-564`
- `pack_binary_dist.ps1:1-128`

**章节来源**
- `release-binaries.yml:1-564`
- `pack_binary_dist.ps1:1-128`

### 分发包组装脚本
**新增** `scripts/pack_binary_dist.ps1` 是发布流水线的核心脚本，负责把 CMake 安装树整理为可直接运行的二进制分发包：

- **输入**：必填 `BuildDir`（含 `CMakeCache.txt`），可选 `Config`、`OutDir`、`Triplet`、`Zip`、`IncludeTests`。
- **安装树重建**：先删除目标目录，再执行 `cmake --install $BuildDir --prefix $OutDir`，确保产物干净。
- **第三方运行时**：仅当 `BUILD_SHARED_LIBS=ON` 时，从 `bin/<Config>` 复制 DLL/SO/DYLIB，跳过已存在的同名文件。
- **主程序与配置**：复制 `HsBaSlicer.exe`（Windows）或 `HsBaSlicer`（Unix）、`logcfg.ini`；Debug 配置补入 PDB 调试符号；可选复制 `_test`、`_sample`、`lib_sample*` 可执行文件。
- **分发清单**：生成 `dist-manifest.json`，记录产品名、生成时间、配置、三元组、是否共享库、第三方运行时数量、额外可执行文件、文件数与总字节数。
- **可选压缩**：`-Zip` 时生成 `<OutDir>-<Triplet>.zip`，文件名中的非法字符替换为下划线。

```mermaid
flowchart TD
Start["pack_binary_dist.ps1"] --> ReadCache["读取 CMakeCache.txt"]
ReadCache --> Validate["校验 BuildDir / Config / Triplet"]
Validate --> Clean["清理 OutDir"]
Clean --> Install["cmake --install --prefix"]
Install --> SharedLibs{"是否共享库？"}
SharedLibs --> |是| CopyRT["复制第三方运行时"]
SharedLibs --> |否| SkipRT["跳过"]
CopyRT --> MainExe["复制主程序与 logcfg.ini"]
SkipRT --> MainExe
MainExe --> DebugSymbols{"Debug 配置？"}
DebugSymbols --> |是| CopyPDB["复制 PDB"]
DebugSymbols --> |否| Tests
CopyPDB --> Tests{"IncludeTests？"}
Tests --> |是| CopyTests["复制测试可执行文件"]
Tests --> |否| Manifest
CopyTests --> Manifest["生成 dist-manifest.json"]
Manifest --> Zip{"-Zip？"}
Zip --> |是| Compress["压缩为 ZIP"]
Zip --> |否| Done["完成"]
Compress --> Done
```

**图表来源**
- `pack_binary_dist.ps1:1-128`

**章节来源**
- `pack_binary_dist.ps1:1-128`

### CMake 安装树改进
**更新** 根 `CMakeLists.txt` 中的安装规则经过完善，同时服务 `find_package` 消费者与二进制分发包：

- **头文件组织**：公共头按 `include/HsBaSlicer/<模块>` 安装，如 `DllHsBaSlicer`、`LibHsBaSlicer`、`base`、`logger`、`paths`、`convert`、`pipelinetypes`、`support`、`meshmodel`、`2D`、`version`。
- **协议文件**：`.proto` 源文件安装到 `share/HsBaSlicer/proto`，生成的 `.pb.h` 安装到 `include/HsBaSlicer/proto`，生成的 `.pb.cc` 安装到 `share/HsBaSlicer/proto/cpp`；可选的 C#/Java/Python/PHP 导出文件按 `HSBA_PROTOBUF_OUT` 开关安装。
- **REST API 服务端**：`HSBA_BUILD_REST_API=ON` 时安装 `HsBaSlicerRestServer` 与 `restapi.ini`（`etc/HsBaSlicer`）。
- **许可证与三方声明**：`LICENSE.txt` 与 `THIRD-PARTY-NOTICES.txt` 安装到 `share/HsBaSlicer/licenses`，vcpkg port 的 `copyright` 文本按 port 名称归并到 `thirdparty/<port>/copyright`。
- **库与工具**：`LibHsBaSlicer`、`ModuleHsBaSlicer` 及 `_HSBA_INSTALL_TARGETS` 列表中的目标按 `bin`/`lib` 安装，导出 `HsBaSlicerTargets` 供 `find_package` 消费。

```mermaid
flowchart TD
InstallTree["cmake --install 产物"] --> Bin["bin/<Config><br/>HsBaSlicer, HsBaSlicerRestServer, 工具"]
InstallTree --> Lib["lib/<Config><br/>LibHsBaSlicer, DllHsBaSlicer, ModuleHsBaSlicer"]
InstallTree --> Include["include/HsBaSlicer/<模块><br/>头文件与 proto 生成代码"]
InstallTree --> Share["share/HsBaSlicer/<子目录><br/>proto, licenses, thirdparty"]
InstallTree --> Etc["etc/HsBaSlicer<br/>restapi.ini"]
Bin --> DistZip["pack_binary_dist.ps1 打包"]
Lib --> DistZip
Include --> DistZip
Share --> DistZip
Etc --> DistZip
DistZip --> Manifest["dist-manifest.json"]
Manifest --> Release["GitHub Release"]
```

**图表来源**
- `CMakeLists.txt:619-870`
- `release-binaries.yml:202-210`
- `pack_binary_dist.ps1:57-128`

**章节来源**
- `CMakeLists.txt:619-870`
- `release-binaries.yml:202-210`
- `pack_binary_dist.ps1:57-128`

### Android 构建工作流
**新增** `build-android.yml` 提供完整的 Android 构建环境：
- 安装 JDK 21、Android SDK、NDK r27d 和必要的构建工具
- 使用 CMake 配置 arm64-android 三元组，构建原生库
- 将生成的 .so 文件复制到 Android 应用的 jniLibs 目录
- 使用 Gradle 8.7 构建调试 APK
- 在非 main/master 分支自动提交 Gradle wrapper 文件
- **更新** 集成了网络重试机制，确保依赖下载失败时的构建稳定性

```mermaid
flowchart TD
Start["Android 构建开始"] --> Env["安装 Android 开发环境"]
Env --> SDK["安装 Android SDK 和 NDK"]
SDK --> Vcpkg["Bootstrap vcpkg (带基线)"]
Vcpkg --> Configure["CMake 配置 arm64-android (带重试)"]
Configure --> Build["构建原生库"]
Build --> Copy["复制 .so 到 jniLibs"]
Copy --> Gradle["Gradle 构建 APK"]
Gradle --> Artifact["上传 APK 工件"]
```

**图表来源**
- `build-android.yml:1-144`

**章节来源**
- `build-android.yml:1-144`

### iOS 构建工作流
**新增** `build-ios.yml` 提供完整的 iOS 构建验证：
- 在 macOS 环境中安装必要的构建依赖
- 使用 CMake 配置 iOS arm64 目标，部署目标为 iOS 26.5
- 构建静态库并验证导出的符号
- 检查 iOS 示例应用的文件结构和桥接头声明
- **更新** 集成了网络重试机制，提升构建可靠性

```mermaid
flowchart TD
Start["iOS 构建开始"] --> Env["安装构建依赖"]
Env --> Vcpkg["Bootstrap vcpkg (带基线)"]
Vcpkg --> Configure["CMake 配置 iOS arm64 (带重试)"]
Configure --> Build["构建 iOS 目标"]
Build --> Verify["验证静态库和符号"]
Verify --> Files["验证示例文件"]
Files --> Complete["构建完成"]
```

**图表来源**
- `build-ios.yml:1-140`

**章节来源**
- `build-ios.yml:1-140`

## 依赖关系分析
CI/CD 各工作流之间的耦合并不强，但存在清晰的依赖顺序：

```mermaid
graph LR
Matrix["cmake-multi-platform.yml"] --> VcpkgBase["vcpkg 基线固定"]
VcpkgBase --> Retry["网络重试机制"]
Matrix --> Android["Android 构建"]
Matrix --> iOS["iOS 构建"]
Matrix --> RestUnit["REST API 单元测试"]
Matrix --> E2E["Node 端到端测试"]
Coverage["test-coverage.yml"] -.-> Matrix
WebUI["rest-webui.yml"] -.-> Matrix
Docker["docker-rest-api.yml"] -.-> Matrix
Wiki["publish-wiki.yml"] --- Repo["仓库 Wiki 仓库"]
BuildAndroid["build-android.yml"] -.-> Matrix
BuildIOS["build-ios.yml"] -.-> Matrix
Release["release-binaries.yml"] --> Pack["pack_binary_dist.ps1"]
Pack --> InstallTree["CMake 安装树"]
InstallTree --> DistZip["ZIP 分发包"]
DistZip --> GHRelease["GitHub Release"]
```

- 多平台矩阵是中心节点：它既承担基础构建，又承担 REST API 单元测试与端到端测试，现在还包括 Android 和 iOS 构建。
- **更新** vcpkg 基线固定是所有构建的基础，确保依赖版本的一致性。
- **更新** 网络重试机制贯穿所有平台，显著提升构建稳定性。
- 覆盖率门禁与 WebUI 工作流相对独立，分别关注 C++ 测试覆盖与前端语法。
- Docker 工作流与原生构建互补：前者验证容器化部署，后者验证真实二进制。
- Wiki 发布与代码构建无运行时依赖，只依赖 `.qoder/repowiki` 内容与 wiki 仓库权限。
- **新增** Android 和 iOS 专用工作流提供独立的移动平台构建能力。
- **新增** `release-binaries` 工作流依赖桌面三平台、Android、iOS 构建产物，通过 `pack_binary_dist.ps1` 与 CMake 安装树生成统一格式的分发包，最终汇聚到 GitHub Release。

**图表来源**
- `cmake-multi-platform.yml:10-564`
- `vcpkg-configuration.json:1-21`
- `test-coverage.yml:16-151`
- `rest-webui.yml:8-79`
- `docker-rest-api.yml:13-153`
- `publish-wiki.yml:16-110`
- `build-android.yml:1-144`
- `build-ios.yml:1-140`
- `release-binaries.yml:1-564`
- `pack_binary_dist.ps1:1-128`

**章节来源**
- `cmake-multi-platform.yml:10-564`
- `vcpkg-configuration.json:1-21`
- `test-coverage.yml:16-151`
- `rest-webui.yml:8-79`
- `docker-rest-api.yml:13-153`
- `publish-wiki.yml:16-110`
- `build-android.yml:1-144`
- `build-ios.yml:1-140`
- `release-binaries.yml:1-564`
- `pack_binary_dist.ps1:1-128`

## 性能与资源特性
CI/CD 设计中有几个明显的性能与资源优化点：

| 场景 | 优化手段 | 原因 |
|---|---|---|
| Linux 大磁盘空间 | 使用 `easimon/maximize-build-space` 清理无关环境 | 减少 runner 磁盘压力，提高缓存命中率 |
| vcpkg 依赖下载 | 使用 `actions/cache@v5` 缓存 `vcpkg/downloads` | 避免每次拉取第三方包 |
| vcpkg 二进制缓存 | 设置 `VCPKG_BINARY_SOURCES=clear;x-gha,readwrite` | 复用 GitHub Actions 缓存后端 |
| CAD 模块覆盖率构建 | `CMAKE_BUILD_PARALLEL_LEVEL=2`、`VCPKG_MAX_CONCURRENCY=2` | Debug + gcov 下 CGAL/OCCT/VTK 可能占用数 GB 内存 |
| Docker 镜像构建 | BuildKit 缓存 + GHCR 推送可选 | 增量构建分钟级，推送仅手动触发 |
| WebUI 测试 | 仅监听 `webui/**` | 避免每次 C++ 变更都触发 Node 环境 |
| **CMake 预设** | **标准化构建配置** | **减少重复配置，提高构建一致性** |
| **libigl 依赖优化** | **作为顶层依赖 + 仅启用 cgal 特性** | **减少不必要的依赖，加快构建速度** |
| **Android 构建缓存** | **vcpkg downloads 缓存** | **避免重复下载 Android 依赖** |
| **iOS 构建缓存** | **vcpkg downloads 缓存** | **避免重复下载 iOS 依赖** |
| **vcpkg 基线固定** | **固定 git 基线** | **确保依赖版本可重现，避免上游变更影响** |
| **网络重试机制** | **自动重试最多5次** | **优雅处理网络波动，提升构建稳定性** |
| **分发包增量打包** | **pack_binary_dist.ps1 跳过已存在文件** | **避免重复复制，缩短打包时间** |
| **GitHub Release 一次性上传** | **release job 聚合全部 artifact** | **减少 Release 创建次数，提升用户体验** |
| **Linux 系统包体积优化** | **dpkg-shlibdeps 自动解析依赖** | **避免冗余依赖声明，减小包体积** |

**更新** 新增的 vcpkg 基线固定机制确保了依赖版本的可重现性，网络重试机制显著提升了构建稳定性，特别是在网络不稳定的环境下；`release-binaries` 工作流与 `pack_binary_dist.ps1` 脚本让分发包构建过程更加稳定、可预测。

这些优化共同保证：日常 PR 反馈快，重型构建只在必要路径执行，覆盖率门禁不会因内存不足静默失败，构建过程更加稳定可靠。

**章节来源**
- `cmake-multi-platform.yml:20-32`
- `cmake-multi-platform.yml:106-129`
- `test-coverage.yml:25-33`
- `docker-rest-api.yml:112-127`
- `rest-webui.yml:8-17`
- `CMakePresets.json:1-353`
- `vcpkg.json:52-104`
- `vcpkg-configuration.json:1-21`
- `build-android.yml:73-78`
- `build-ios.yml:36-41`
- `release-binaries.yml:121-126`
- `release-binaries.yml:269-278`
- `pack_binary_dist.ps1:63-77`

## 故障排除指南
以下是 CI/CD 中最常见的失败模式及排查建议：

| 现象 | 可能原因 | 排查步骤 |
|---|---|---|
| Linux 矩阵 REST API 测试未编译 | 未启用 `rest-api` vcpkg 特性 | 确认 Linux 配置命令包含 `-DHSBA_BUILD_REST_API=ON -DVCPKG_MANIFEST_FEATURES=rest-api` |
| REST API 单元测试失败 | httplib 版本不兼容或路由异常 | 查看 `tests/RestApi/` 日志，确认 `routes.cpp` 注册顺序与请求格式 |
| 端到端测试报 `HsBaSlicerRestServer missing` | 构建产物未生成或路径错误 | 检查 `HSBA_REST_SERVER` 环境变量与 `build/bin/Release/HsBaSlicerRestServer` |
| 端到端测试报 `node is not on PATH` | Ubuntu runner 未安装 Node | 检查矩阵中 Node 安装步骤，或使用工作区自带 Node |
| 覆盖率门禁失败 | core 或其他模块覆盖率低于阈值 | 查看 Job Summary 中的 `core_summary.txt` / `other_summary.txt`，补充测试或调整阈值 |
| Docker 静态检查失败 | Dockerfile 未启用 REST API 或忽略规则误删目录 | 检查 `docker/Dockerfile` 与 `docker/Dockerfile.dockerignore` |
| Docker 冒烟失败 | `/api/health` 未就绪 | 查看容器日志，确认 `restapi.ini` 中 host/port 与端口映射 |
| Wiki 发布失败 | wiki 仓库未初始化或 token 无写权限 | 先在仓库 UI 创建至少一个 wiki 页面，检查 `GITHUB_TOKEN` 权限 |
| **CMake 预设构建失败** | **预设配置错误或平台不匹配** | 检查 `CMakePresets.json` 中的预设定义和平台条件 |
| **libigl 依赖问题** | **UWP 平台构建失败** | 确认平台过滤条件 `!uwp` 是否正确应用 |
| **copyleft 特性构建缓慢** | **依赖过多** | 确认是否只需要 `libigl[cgal]` 而非完整 libigl |
| **Android 构建失败** | **NDK 或 SDK 版本不匹配** | 检查 NDK r27d 和 Android SDK 34 是否正确安装 |
| **iOS 构建失败** | **Xcode 工具链问题** | 确认 macOS 环境和 Xcode 命令行工具已正确配置 |
| **APK 构建失败** | **Gradle 版本不兼容** | 检查 Gradle 8.7 是否正确安装和配置 |
| **vcpkg 依赖下载失败** | **网络连接不稳定** | 检查网络重试日志，确认是否达到最大重试次数 |
| **CMake 配置反复失败** | **网络问题或缓存损坏** | 查看重试日志，确认构建目录是否被正确清理 |
| **依赖版本不一致** | **vcpkg 基线未生效** | 检查 `vcpkg-configuration.json` 中的基线配置 |
| **Docker 构建使用错误基线** | **vcpkg_baseline 参数未正确传递** | 检查 workflow_dispatch 输入参数 |
| **分发包缺少第三方运行时** | **静态三元组仍尝试复制 DLL** | 确认 `BUILD_SHARED_LIBS` 缓存值，静态三元组应跳过该步骤 |
| **分发包缺少主程序** | **构建目录或配置名不匹配** | 检查 `bin/<Config>` 是否存在 `HsBaSlicer.exe` 或 `HsBaSlicer` |
| **manifest 文件缺失** | **pack_binary_dist.ps1 提前退出** | 查看脚本输出的 `dist-manifest.json` 生成日志 |
| **deb 包依赖解析失败** | **shlibs:Depends 未展开** | 检查 `dpkg-shlibdeps` 输出与 `substvars.txt` 展开结果 |
| **Arch 包大小异常** | **pkg.tar.zst 未正确归档** | 检查 `.PKGINFO` 中 size 字段与实际目录大小 |
| **GitHub Release 未创建** | **手动触发未填写 tag** | 查看 `note-skipped` job 的说明，重新运行并填写既有 tag |
| **Release 资产缺失** | **artifact 名称不匹配** | 检查 `PKG_NAME` 环境变量与 `upload-artifact` 的 name 参数 |

**更新** 新增了与 vcpkg 基线固定、网络重试机制、`release-binaries` 工作流、`pack_binary_dist.ps1` 脚本以及 CMake 安装树相关的故障排除条目，帮助开发者更快定位和解决问题。

**章节来源**
- `cmake-multi-platform.yml:131-188`
- `cmake-multi-platform.yml:213-230`
- `test-coverage.yml:100-151`
- `docker-rest-api.yml:55-79`
- `docker-rest-api.yml:130-153`
- `publish-wiki.yml:55-93`
- `CMakePresets.json:76-108`
- `vcpkg.json:52-104`
- `vcpkg-configuration.json:1-21`
- `build-android.yml:41-50`
- `build-ios.yml:42-52`
- `release-binaries.yml:202-210`
- `release-binaries.yml:211-268`
- `release-binaries.yml:523-564`
- `pack_binary_dist.ps1:34-50`
- `pack_binary_dist.ps1:63-128`

## 结论
该项目的 CI/CD 体系以 CMake 与 vcpkg 为中心，通过 GitHub Actions 把工作流拆分为多平台构建、覆盖率门禁、WebUI 控制台、Docker 镜像、Wiki 发布与二进制分发包发布六个清晰职责。其设计优点在于：
- 分层验证：基础构建、单元测试、REST API 单元测试、端到端测试、覆盖率、容器镜像、分发包各自有明确入口。
- 平台差异化：Linux 承担 REST API 端到端验证，macOS 保持默认配置，Windows 关闭协程选项。
- 资源可控：覆盖率门禁限制并发，Docker 构建仅手动触发，WebUI 测试独立于 C++。
- 可观测性强：覆盖率摘要写入 Job Summary，Docker 冒烟输出容器日志，Wiki 发布给出变更清单，分发包生成 manifest 与总字节数。

**更新** 随着 `release-binaries` 工作流、`pack_binary_dist.ps1` 脚本与 CMake 安装树的完善，构建系统变得更加稳定和可重现：
- **依赖可重现**：vcpkg 基线固定确保依赖版本一致，避免上游变更影响构建
- **构建稳定性**：网络重试机制优雅处理连接失败，显著提升构建成功率
- **版本管理**：Docker 工作流支持运行时覆盖 vcpkg 基线，提供灵活的版本控制
- **跨平台一致性**：所有平台都采用相同的重试策略，确保构建行为一致
- **发布自动化**：推送 `v*` 标签时自动构建三平台桌面、Android、iOS 产物并创建 GitHub Release
- **安装体验统一**：CMake 安装树同时服务 `find_package` 消费者与二进制分发包，使开发者与终端用户获得一致体验

未来若继续增强 CI/CD，应优先遵循现有范式：新增端点或流水线能力时，先在 CMake 层暴露选项，再在 Linux 矩阵中启用 REST API 测试，最后补充覆盖率与 Docker 冒烟，避免把重型逻辑塞进默认 PR 路径。同时可以利用现有的 CMake 预设系统、vcpkg 基线固定机制、网络重试机制与 `release-binaries` 工作流来简化和标准化新的构建配置，确保构建的稳定性和可重现性。