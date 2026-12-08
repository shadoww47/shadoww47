<div align="center">

# Codeo

**A workspace-native AI coding agent for Android and desktop.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Rust](https://img.shields.io/badge/Built%20with-Rust-orange.svg)](https://www.rust-lang.org/)
[![Kotlin](https://img.shields.io/badge/Android-Kotlin-purple.svg)](https://kotlinlang.org/)

Codeo brings an interactive AI engineering assistant to your terminal, phone, and desktop.

</div>

## Overview

Codeo is a cross-platform AI coding environment built around project context. It can hold conversations, inspect source files, execute approved actions, apply code changes, run analysis tools, and work across a structured set of projects.

The project consists of:

- A Rust command-line and terminal engine
- A Kotlin and Jetpack Compose Android application
- A Tauri desktop shell
- A shared React and TypeScript interface
- Python, Lua, binary analysis, and reverse-engineering utilities
- An extensible skill and tool system

## Capabilities

### AI-assisted development

- Streamed, interactive responses
- Project-aware prompts and persistent memory
- Model and provider profiles
- OpenAI-compatible API support
- Automatic retry and recovery workflows
- Usage estimation and conversation limits
- Plan-and-review mode for privileged work

### Engineering workflows

- Read, search, create, edit, and attach project files
- Inspect APK, DEX, ELF, ZIP, Lua, and manifest structures
- Scan source for secrets and suspicious patterns
- Format and clean Lua code
- Compare outputs and generated reports
- Export conversations and analysis results
- Open or copy files into the platform shell

### Extensibility

Codeo supports:

- Skills in `SKILL.md` or Markdown format
- Reusable macros and slash commands
- Plugins with hooks and tool integrations
- MCP servers using standard JSON configuration
- Project-specific instructions in `CODEO.md`
- Custom provider presets and local model configurations

## Supported surfaces

| Surface | Technology | Typical use |
| --- | --- | --- |
| Terminal | Rust | Fast project work from Linux, macOS, Windows, or Termux |
| Android | Kotlin, Jetpack Compose, Termux | Mobile chat, terminal commands, previews, and file sharing |
| Desktop | Rust, Tauri, React, TypeScript | Native chat and agent workflows on Windows, Linux, and macOS |
| Shared web UI | React, TypeScript, Vite | Embedded previews and desktop interface components |

## Architecture

```text
codeo/
├── src/          Rust engine, terminal UI, AI bridge, tools, and inspectors
├── ai/           Python agent and runtime integration
├── android/      Android application and Gradle configuration
├── web/          React, TypeScript, and Vite interface
├── desktop/      Tauri desktop integration and resources
├── skills/       Bundled and imported agent skills
├── examples/     Configuration and provider examples
├── tools/        Setup and platform maintenance utilities
└── installer/    Packaging and installer assets
```

### Rust engine

The core engine provides chat, provider configuration, tool execution, project state, file operations, package analysis, and terminal interaction. It is exposed both as a library and as the `kryptx` executable.

### Android application

The Android app presents chat and engineering workflows using Jetpack Compose. Commands and Python execution run through the Termux environment, while binary and static analysis modules remain available directly from the native app.

### Desktop application

The desktop client uses Tauri for native window integration and a React interface for chat, files, settings, previews, and project management.

## Getting started

### Prerequisites

Install the tools required for the target platform:

- Rust and Cargo
- Node.js and npm
- Android Studio and an Android SDK, for Android builds
- Platform-specific Tauri dependencies, for desktop builds

A provider API key or a compatible local model endpoint is required for hosted AI responses.

### Clone

```bash
git clone https://github.com/shadoww47/codeo.git
cd codeo
```

### Build the terminal engine

```bash
cargo test --lib
cargo build --release --bin kryptx
```

Run it:

```bash
cargo run --release --bin kryptx
```

### Build with embedded Python

```bash
cargo build --release --features embedded-python --bin kryptx
```

On Android, Python tooling is provisioned through Termux rather than embedded in the APK.

### Build the web interface

```bash
npm --prefix web install
npm --prefix web run build
```

Start the development server:

```bash
npm --prefix web run dev
```

### Build the Android app

```bash
cd android
gradle assembleRelease
```

The resulting APK is written beneath the Android module's release output directory.

## Configuration

Codeo stores local configuration, chat history, profiles, and generated settings outside the source tree.

A typical setup includes:

1. Selecting a model provider.
2. Adding an API key or local endpoint.
3. Selecting a default model.
4. Reviewing permission behavior.
5. Optionally adding project instructions and trusted plugins.

Example provider configuration templates are available in `examples/`.

## Project instructions

Place a `CODEO.md` file in a project root to give Codeo repository-specific context.

A useful instructions file defines:

- Setup and build commands
- Test and lint procedures
- Directory responsibilities
- Architectural constraints
- Formatting conventions
- Generated or protected files
- Required approval steps

Codeo reads project instructions at the beginning of a session and combines them with the active conversation and workspace state.

## Interactive commands

The terminal interface is usable directly by typing natural language. Slash commands are available for repeatable actions.

| Command | Purpose |
| --- | --- |
| `/help` | Show available commands |
| `/models` | List or switch models |
| `/providers` | Configure providers |
| `/keys` | Manage API credentials |
| `/project` | View or select project context |
| `/files` | Browse project files |
| `/search` | Search within the workspace |
| `/skills` | Manage skills |
| `/plugins` | Install or remove plugins |
| `/mcp` | Manage MCP servers |
| `/plan` | Start or review plan mode |
| `/usage` | View usage estimates |
| `/resume` | Continue a saved chat |
| `/export` | Export chat or analysis output |
| `/exit` | Leave the terminal session |

Availability depends on the active platform and feature set.

## Safety and permissions

Codeo is designed to operate on real files and run real tools. Sensitive actions should remain under explicit control.

Review permission prompts for:

- Shell commands
- File creation and deletion
- Downloads and package installation
- External plugins and MCP servers
- Project hooks and custom commands
- API keys and credential exports

Only enable projects and extensions that come from trusted sources.

## Testing

Run the core Rust test suite:

```bash
cargo test --lib
```

Build the web interface:

```bash
npm --prefix web install
npm --prefix web run build
```

Android module checks run through Gradle:

```bash
cd android
gradle test
```

When changing shared behavior, test the Rust engine and every platform that consumes it.

## Contributing

Contributions should be small, reproducible, and scoped to one behavior.

1. Fork the repository.
2. Create a feature or fix branch.
3. Follow the existing language and module conventions.
4. Add or update tests.
5. Run the relevant build and test commands.
6. Open a pull request with a clear description and verification steps.

Never commit:

- API keys or provider credentials
- Android signing keys or passwords
- Private chat exports
- Generated local settings
- Device-specific configuration

## Policies

- [Terms of Service](TERMS_OF_SERVICE.md)
- [Privacy Policy](PRIVACY_POLICY.md)
- [Security Policy](SECURITY.md)

## License

Codeo is released under the [MIT License](LICENSE).

## Maintainer

Created and maintained by [shadoww47](https://github.com/shadoww47).
