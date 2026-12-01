# GakuActors Repository Guide

This repository (`main` branch, single-branch layout in `git-work/GakuActors/main`) contains the `GakuActors.dll` GakuLoader plugin, integrated `camera-core/`, Slint desktop client (`desktop-rust/`), and resource library backend (`resource-backend/`).

## Architecture & Boundary Rules

### Hosted-Only `camera-core` Integration (`GakuActors.dll`)

- `camera-core/hosted/CMakeLists.txt` supports **only** `LOCALIFY_BUILD_MODE=Hosted` (`Standalone` fails closed at CMake configure time).
- `GakuActors.dll` compiles `camera-core` directly into the plugin with `GKMS_HOSTED=1`, `GKMS_WINDOWS=1`, `GKMS_CAMERA_ONLY=1`, and `GKMS_ACTORS_INTEGRATED=1` — no separate Loader plugin entry and no MinHook include/link dependency.
- At runtime, `camera-core/src/host/HostedPlugin.cpp` uses `GakuLoader-API 0.1.0` Camera Authority (`gakuloader.camera`, `gakuloader.camera-authority`) when available, falling back to `gakulocalify.camera-write` and `gakulocalify.camera-render` on older hosts.

### `GakuLoader-API` Header Parity

- When `LOCALIFY_LOADER_SDK_DIR` is passed to `camera-core/hosted/CMakeLists.txt`, CMake enforces SHA-256 parity for:
  - `GakuPlugin.h`
  - `GakuPaths.h`
  - `GakuLanguage.h`
  - `GakuLifecycle.h`
  - `GakuCamera.h`
  - `GakuCameraAuthority.h`
  against both `camera-core/src/host/<header>` and `include/<header>` (for headers present in `include/`).
- Keep all vendored headers in `include/` and `camera-core/src/host/` byte-identical (canonical LF) to the upstream `GakuLoader-API` headers.

## Build & Test Commands

All scripts write only to `build/` and `desktop-rust/target/` and do not modify game directories.

- **C++ test suite** (compiles and runs `core_tests.exe`, `desktop_listener_tests.exe`, `startup_policy_tests.exe`, `desktop_transport_tests.exe`, and `abi_tests.exe` when `build/GakuActors.dll` is present):
  ```powershell
  ./build.ps1 -Target Tests
  ```
  (Pass `-RustDesktopExe <path>` to also run `desktop_rust_transport_tests.exe`.)
- **Hosted `GakuActors.dll` runtime build** (requires Conan toolchain generated from `camera-core/hosted/conanfile.py`):
  ```powershell
  ./build.ps1 -Target Runtime -ConanToolchain <path-to-conan_toolchain.cmake>
  # Or run Tests + Runtime + ABI verification together:
  ./build.ps1 -Target All -ConanToolchain <path-to-conan_toolchain.cmake>
  ```
  `build.ps1` delegates CMake build of `camera-core/hosted` to `build-camera-core.ps1` and emits `build/GakuActors.dll` and `build/GakuActors-GPL-3.0.txt`. Both `build.ps1` and `build-camera-core.ps1` support `-Cmake`, `-PortableVisualStudio` / `-VisualStudio`, `-WindowsSdkRoot`, and `-CmakeVisualStudio`.
- **Direct DLL ABI check**:
  ```powershell
  ./build/abi_tests.exe ./build/GakuActors.dll
  ```
- **Slint desktop client (`GakuActors.Desktop.exe`)**:
  ```powershell
  ./build-desktop.ps1
  ```
  Builds `desktop-rust/Cargo.toml` in Release (`--locked`, supports `-Offline`) and packages `GakuActors.Desktop.exe` plus Cargo license notices into `build/slint-desktop/`.
- **Rust unit tests & visual checks**:
  ```powershell
  cargo test --locked --manifest-path desktop-rust/Cargo.toml
  ./Test-DesktopVisuals.ps1
  ```
- **Headless HTML preview checks**:
  ```powershell
  python tests/preview_test.py
  ```

## Documentation & Handoff Conventions

- Store ephemeral handoff notes, session artifacts, and superseded point-in-time validation logs in local `DevAgents/handoffs/` (gitignored via `DevAgents/`). Do **not** create `docs/history/` or commit historical incident/validation logs into `docs/`.
- Keep persistent documentation in `README.md`, `RESOURCE-LIBRARY.md`, `release/*.md`, and `docs/*.md`, and keep all relative Markdown links valid.

## Deployment & Git Rules

- **No auto-deploy**: Never copy build outputs into game directories automatically.
- **No auto-push**: Commit cleanly on `main` when requested, and do **not** run `git push` unless explicitly instructed.
