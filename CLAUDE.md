# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## About This Project

MeyerRemote is a customized version of RustDesk, an open-source remote desktop application. The Rust backend handles screen capture, input handling, and network communication, while Flutter provides the cross-platform UI.

## Development Commands

### Build Commands
- `python3 build.py --flutter` - Build Flutter version (desktop)
- `python3 build.py --flutter --hwcodec` - Build with hardware codec support
- `python3 build.py --flutter --portable` - Build Windows portable version
- `python3 build.py --skip-cargo --flutter` - Skip Rust build (Linux only, for Flutter-only changes)
- `cargo build --release` - Build Rust binary only
- `cargo run` - Build and run with Sciter UI (legacy, requires libsciter)

### Testing
- `cargo test` - Run all Rust tests
- `cargo test <test_name>` - Run a single test by name
- `cargo test -p <package>` - Run tests for a specific workspace package (e.g., `cargo test -p hbb_common`)
- `cd flutter && flutter test` - Run Flutter tests

### Flutter Development
- `cd flutter && flutter run` - Run Flutter app in development mode
- `cd flutter && flutter pub get` - Install Flutter dependencies

## Project Architecture

### Core Architecture Flow
1. **Client connects** via `src/rendezvous_mediator.rs` → rustdesk-server for ID/relay
2. **Peer connection established** in `src/client.rs` (handles all remote session logic)
3. **Services provide data streams** from `src/server/`:
   - `video_service.rs` - Screen capture and encoding
   - `audio_service.rs` - Audio capture/playback
   - `input_service.rs` - Mouse/keyboard events
   - `clipboard_service.rs` - Clipboard sync
4. **Flutter UI** receives data via `flutter_rust_bridge` FFI layer

### Key Source Files
- `src/client.rs` - Main peer connection logic (150k+ lines, central to remote sessions)
- `src/flutter_ffi.rs` - All Rust functions exposed to Flutter
- `src/rendezvous_mediator.rs` - Server connection and peer discovery
- `src/ui_interface.rs` - UI abstraction layer used by both Sciter and Flutter
- `libs/hbb_common/src/config.rs` - All configuration management

### Workspace Libraries (libs/)
- `hbb_common` - Shared utilities: protobuf, config, encryption, file transfer
- `scrap` - Screen capture (platform-specific implementations)
- `enigo` - Input simulation (keyboard/mouse control)
- `clipboard` - Cross-platform clipboard
- `virtual_display` - Virtual display driver (Windows)
- `remote_printer` - Remote printing (Windows)
- `pulsectl` - PulseAudio control (Linux)

### Flutter Structure
- `flutter/lib/desktop/` - Desktop-specific pages and widgets
- `flutter/lib/mobile/` - Mobile-specific UI
- `flutter/lib/common/` - Shared widgets and utilities
- `flutter/lib/models/` - State management and data models

### Rust-Flutter Bridge
The Flutter UI communicates with Rust via `flutter_rust_bridge` v1.80:
- `src/flutter_ffi.rs` - Rust FFI functions (source of truth)
- `src/bridge_generated.rs` - Auto-generated (do not edit)
- `flutter/lib/generated_bridge.dart` - Auto-generated Dart bindings

Regenerate bridge after modifying `flutter_ffi.rs`:
```bash
flutter_rust_bridge_codegen --rust-input ./src/flutter_ffi.rs --dart-output ./flutter/lib/generated_bridge.dart
```

### Platform-Specific Code
- `src/platform/linux.rs` - Linux-specific (X11, Wayland, PAM auth)
- `src/platform/windows.rs` - Windows-specific (services, virtual display)
- `src/platform/macos.rs` + `macos.mm` - macOS-specific (Objective-C interop)

## Build Dependencies

### vcpkg Dependencies
Set `VCPKG_ROOT` environment variable. Required packages (from `vcpkg.json`):
- `aom`, `libvpx`, `libyuv` - Video codecs
- `opus` - Audio codec
- `libjpeg-turbo` - Image processing
- `ffmpeg` - Hardware codec support (with `--hwcodec` flag)

### Feature Flags (Cargo)
- `hwcodec` - Hardware video encoding/decoding (requires ffmpeg)
- `vram` - VRAM optimization (Windows only)
- `flutter` - Enable Flutter UI (default for Flutter builds)
- `unix-file-copy-paste` - Unix file clipboard support
- `screencapturekit` - macOS ScreenCaptureKit API
- `mediacodec` - Android MediaCodec support

## Configuration

All config in `libs/hbb_common/src/config.rs`. Key globals:
- `APP_NAME` - Application name ("MeyerRemote")
- `CONFIG` / `CONFIG2` - Persisted settings
- `LOCAL_CONFIG` - Local-only settings
- `DEFAULT_SETTINGS` / `OVERWRITE_SETTINGS` / `HARD_SETTINGS` - Setting overrides

## Ignore Patterns
- `target/` - Rust build artifacts
- `flutter/build/` - Flutter build output
- `flutter/.dart_tool/` - Flutter tooling
- `src/bridge_generated.rs` - Auto-generated
- `flutter/lib/generated_bridge.dart` - Auto-generated
- `flutter/lib/generated_bridge.freezed.dart` - Auto-generated
