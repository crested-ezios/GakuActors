# GakuActors 仓库指南

本仓库（`main` 分支，位于 `git-work/GakuActors/main` 的单分支布局）包含 GakuLoader 插件 `GakuActors.dll`、集成的 `camera-core/`、Slint 桌面客户端（`desktop-rust/`）以及资源库后端（`resource-backend/`）。

## 架构与边界规则

### 仅限 Hosted 模式的 `camera-core` 集成（`GakuActors.dll`）

- `camera-core/hosted/CMakeLists.txt` **仅**支持 `LOCALIFY_BUILD_MODE=Hosted`（`Standalone` 会在 CMake 配置阶段直接报错失败）。
- `GakuActors.dll` 使用 `GKMS_HOSTED=1`、`GKMS_WINDOWS=1`、`GKMS_CAMERA_ONLY=1` 与 `GKMS_ACTORS_INTEGRATED=1` 将 `camera-core` 直接编译进插件本体——不再有独立的 Loader 插件入口，也不依赖 MinHook 头文件或链接库。
- 运行时，`camera-core/src/host/HostedPlugin.cpp` 在可用时会使用 `GakuLoader-API 0.1.0` Camera Authority（`gakuloader.camera`、`gakuloader.camera-authority`），在较旧的宿主上则回退至 `gakulocalify.camera-write` 与 `gakulocalify.camera-render`。

### `GakuLoader-API` 头文件一致性

- 向 `camera-core/hosted/CMakeLists.txt` 传入 `LOCALIFY_LOADER_SDK_DIR` 时，CMake 会强制校验以下头文件与 `camera-core/src/host/<header>` 及 `include/<header>`（针对存在于 `include/` 中的头文件）的 SHA-256 一致性：
  - `GakuPlugin.h`
  - `GakuPaths.h`
  - `GakuLanguage.h`
  - `GakuLifecycle.h`
  - `GakuCamera.h`
  - `GakuCameraAuthority.h`
- 保持 `include/` 与 `camera-core/src/host/` 中的所有内置上游头文件与上游 `GakuLoader-API` 头文件在字节级别完全一致（规范 LF 换行）。

## 构建与测试命令

所有脚本均仅写入 `build/` 与 `desktop-rust/target/`，不会修改游戏目录。

- **C++ 测试套件**（编译并运行 `core_tests.exe`、`desktop_listener_tests.exe`、`startup_policy_tests.exe`、`desktop_transport_tests.exe`，并在存在 `build/GakuActors.dll` 时运行 `abi_tests.exe`）：
  ```powershell
  ./build.ps1 -Target Tests
  ```
  （传入 `-RustDesktopExe <path>` 可一并运行 `desktop_rust_transport_tests.exe`。）
- **Hosted 版 `GakuActors.dll` 运行时构建**（需要基于 `camera-core/hosted/conanfile.py` 生成的 Conan 工具链）：
  ```powershell
  ./build.ps1 -Target Runtime -ConanToolchain <path-to-conan_toolchain.cmake>
  # 或同时执行 Tests + Runtime + ABI 校验：
  ./build.ps1 -Target All -ConanToolchain <path-to-conan_toolchain.cmake>
  ```
  `build.ps1` 会将 `camera-core/hosted` 的 CMake 构建委托给 `build-camera-core.ps1`，并输出 `build/GakuActors.dll` 与 `build/GakuActors-GPL-3.0.txt`。`build.ps1` 与 `build-camera-core.ps1` 均支持 `-Cmake`、`-PortableVisualStudio` / `-VisualStudio`、`-WindowsSdkRoot` 与 `-CmakeVisualStudio`。
- **直接检查 DLL ABI**：
  ```powershell
  ./build/abi_tests.exe ./build/GakuActors.dll
  ```
- **Slint 桌面客户端（`GakuActors.Desktop.exe`）**：
  ```powershell
  ./build-desktop.ps1
  ```
  以 Release 模式构建 `desktop-rust/Cargo.toml`（使用 `--locked`，支持 `-Offline`），并将 `GakuActors.Desktop.exe` 及 Cargo 许可证声明打包至 `build/slint-desktop/`。
- **Rust 单元测试与视觉检查**：
  ```powershell
  cargo test --locked --manifest-path desktop-rust/Cargo.toml
  ./Test-DesktopVisuals.ps1
  ```
- **无头 HTML 预览检查**：
  ```powershell
  python tests/preview_test.py
  ```

## 文档与交接规范

- 临时交接说明、会话产物以及已被取代的阶段性验证日志，请存放在本地 `DevAgents/handoffs/`（通过 `DevAgents/` 在 Git 中忽略）。**禁止**创建 `docs/history/`，也不要将历史故障或验证日志提交到 `docs/` 中。
- 长期持久化文档请保留在 `README.md`、`RESOURCE-LIBRARY.md`、`release/*.md` 与 `docs/*.md` 中，并确保所有相对 Markdown 链接有效。

## 上游同步与 PR 规范

- **上游同步优先**：`GakuActors` 含上游派生模块（如 `camera-core/`、`vendor/localify-camera/`），操作时若具备同步条件应优先同步上游变更。
- **PR 过滤本地治理文档**：向任何上游仓库提交 PR 时，默认**不得**将 `AGENTS.md`、`DevAgents/` 等本地治理或工作流文档一并带入。

## 部署与 Git 规则

- **实机部署与验收边界**：
  - 构建脚本自身仅输出至本地 `build/` 与 `desktop-rust/target/`，不得擅自修改游戏目录。
  - 当具备自动化实机验收条件（如已知游戏目录与 `GakuAutoTools`）时，可先将游戏目录中待替换的目标文件备份至 `backup/{timestamp}/`（切勿将备份纳入源码仓库追踪），再部署至游戏目录自行执行实机验收。
  - **不稳定新功能探索**：验收完毕后默认应从备份还原游戏环境；**已知问题修复**：实机验收通过后可默认保留在游戏目录。
  - 若不具备自动化实机验收条件，严禁擅自部署或控制游戏。
- **检查点提交边界**：
  - `feat/<name>` 与 `fix/<name>` 分支：每完成一轮修改即自动本地提交作为检查点，保持工作区干净。
  - 主干（`main`）涉及实机运行期行为的改动：若仅通过离线测试、尚未经过实机验收，则保留在工作区；待实机验收通过（或属于纯文档、构建契约等已授权修改）后再执行本地提交。
- **禁止自动推送**：提交时请在 `main` 分支（或当前目标分支）上整洁提交；除非收到明确指令，否则**不要**执行 `git push`。

## 第三方代码与发布许可

- 参考其他项目时，先核对具体版本的授权范围。在 THIRD_PARTY_NOTICES.md 记录作者、上游链接、提交或版本、原文件、本地用途与修改。区分独立实现、格式参考、复制、移植和二进制依赖。只参考原理时说明独立实现边界。
- 未获许可的代码不得复制、翻译移植或随包分发。保留原版权、许可全文、NOTICE 和必要修改说明。审查组合许可与再分发条件，资源、字体、模型和 SDK 另行核权。
- 新增或升级依赖同步修改许可清单、打包脚本和测试。每个独立发布包均核对最终归档内的声明和全文，不能只检查构建目录。发布页给出同版本对应源码、构建脚本和第三方源码获取方式。AGPL 修改版支持远程交互时向使用者显著提供对应源码入口。
- 插件和桌面端分别使用 Package-Release.ps1 的 plugin 和 desktop 模式生成 ZIP，不得手选 DLL 或覆盖旧版归档。
