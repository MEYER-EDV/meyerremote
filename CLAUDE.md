# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Build Commands
- `cargo run` - Build and run the desktop application (requires libsciter library)
- `python3 build.py --flutter` - Build Flutter version (desktop)
- `python3 build.py --flutter --release` - Build Flutter version in release mode
- `python3 build.py --hwcodec` - Build with hardware codec support
- `python3 build.py --vram` - Build with VRAM feature (Windows only)
- `python3 build.py --portable` - Build Windows portable version
- `python3 build.py --unix-file-copy-paste` - Build with Unix file copy/paste feature
- `cargo build --release` - Build Rust binary in release mode
- `cargo build --features hwcodec` - Build with specific features

### Flutter Commands
- `cd flutter && flutter run` - Run Flutter app in development mode
- `cd flutter && flutter build android` - Build Android APK
- `cd flutter && flutter build ios` - Build iOS app

### Testing
- `cargo test` - Run all Rust tests
- `cargo test <test_name>` - Run a single test by name
- `cargo test -p <package>` - Run tests for a specific workspace package (e.g., `cargo test -p hbb_common`)
- `cd flutter && flutter test` - Run Flutter tests

### Platform-Specific Build Scripts
- `flutter/build_android.sh` - Android build script
- `flutter/build_ios.sh` - iOS build script
- `flutter/build_fdroid.sh` - F-Droid build script

## Project Architecture

### Directory Structure
- **`src/`** - Main Rust application code
  - `src/ui/` - Legacy Sciter UI (deprecated, use Flutter instead)
  - `src/server/` - Audio/clipboard/input/video services and network connections
  - `src/client.rs` - Peer connection handling
  - `src/platform/` - Platform-specific code
- **`flutter/`** - Flutter UI code for desktop and mobile
- **`libs/`** - Core libraries (workspace members)
  - `libs/hbb_common/` - Video codec, config, network wrapper, protobuf, file transfer utilities
  - `libs/scrap/` - Screen capture functionality
  - `libs/enigo/` - Platform-specific keyboard/mouse control
  - `libs/clipboard/` - Cross-platform clipboard implementation
  - `libs/portable/` - Portable build utilities
  - `libs/virtual_display/` - Virtual display driver (Windows)
  - `libs/remote_printer/` - Remote printing support (Windows)
  - `libs/pulsectl/` - PulseAudio control (Linux)

### Key Components
- **Remote Desktop Protocol**: Custom protocol implemented in `src/rendezvous_mediator.rs` for communicating with rustdesk-server
- **Screen Capture**: Platform-specific screen capture in `libs/scrap/`
- **Input Handling**: Cross-platform input simulation in `libs/enigo/`
- **Audio/Video Services**: Real-time audio/video streaming in `src/server/`
- **File Transfer**: Secure file transfer implementation in `libs/hbb_common/`

### UI Architecture
- **Legacy UI**: Sciter-based (deprecated) - files in `src/ui/`
- **Modern UI**: Flutter-based - files in `flutter/`
  - Desktop: `flutter/lib/desktop/`
  - Mobile: `flutter/lib/mobile/`
  - Web: `flutter/lib/web/`
  - Shared: `flutter/lib/common/` and `flutter/lib/models/`
  - FFI bridge: `flutter/lib/native/` and `src/flutter_ffi.rs`

### Rust-Flutter Bridge
The Flutter UI communicates with Rust via `flutter_rust_bridge`. Key files:
- `src/flutter_ffi.rs` - Rust FFI functions exposed to Flutter
- `src/bridge_generated.rs` - Auto-generated bridge code
- `flutter/lib/generated_bridge.dart` - Dart side of the bridge

## Important Build Notes

### Dependencies
- Requires vcpkg for C++ dependencies: `libvpx`, `libyuv`, `opus`, `aom`
- Set `VCPKG_ROOT` environment variable
- Download appropriate Sciter library for legacy UI support

### Ignore Patterns
When working with files, ignore these directories:
- `target/` - Rust build artifacts
- `flutter/build/` - Flutter build output
- `flutter/.dart_tool/` - Flutter tooling files

### Cross-Platform Considerations
- Windows builds require additional DLLs and virtual display drivers
- macOS builds need proper signing and notarization for distribution
- Linux builds support multiple package formats (deb, rpm, AppImage)
- Mobile builds require platform-specific toolchains (Android SDK, Xcode)

### Feature Flags
- `hwcodec` - Hardware video encoding/decoding
- `vram` - VRAM optimization (Windows only)
- `flutter` - Enable Flutter UI
- `unix-file-copy-paste` - Unix file clipboard support
- `screencapturekit` - macOS ScreenCaptureKit (macOS only)

### Configuration System
All configurations are in `libs/hbb_common/src/config.rs`. Config types:
- **Config/Config2** - Main application settings (persisted)
- **LocalConfig** - Local-only settings not synced
- **UserDefaultConfig** - User default preferences
- **Status** - Runtime status information

Key global statics: `DEFAULT_SETTINGS`, `OVERWRITE_SETTINGS`, `HARD_SETTINGS`, `BUILTIN_SETTINGS`

### Binary Targets
- `rustdesk` (default) - Main application binary
- `naming` - Naming service utility (`src/naming.rs`)
- `service` - Background service (`src/service.rs`)
