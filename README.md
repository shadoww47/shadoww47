# Codeo

**Codeo** is a cross-platform AI coding agent for Android and desktop computers.

It combines a Rust-powered terminal engine with native Android and desktop experiences, plus a shared React interface. The agent can read and modify project files, run tools and commands, inspect application packages, and work with AI skills, plugins, MCP servers, and reusable projects.

## Platforms

| Platform | Implementation | Main features |
| --- | --- | --- |
| Android | Kotlin, Jetpack Compose | Chat, Code, Terminal, Build, projects, file sharing, voice dictation, previews, and saved chats |
| Desktop | Rust, Tauri, React, TypeScript | Native desktop window for chat and agent workflows on Windows, Linux, and macOS |
| Terminal | Rust CLI and TUI | Interactive project-focused chat, slash commands, streamed responses, and direct tool usage |
| Web UI | React, TypeScript, Vite | Shared interface used by desktop and Android preview surfaces |

## Highlights

- AI chat for coding, analysis, debugging, and project work
- Project-aware conversations with persistent memory
- Configurable model providers and API profiles
- Permission prompts for commands, file writes, downloads, plugins, and setup changes
- Streaming responses with retries and automatic recovery
- Skills, plugins, MCP servers, hooks, macros, and custom commands
- Chat search, saved conversations, notes, exports, and usage tracking
- File browser, code viewer, syntax highlighting, and in-chat file attachments
- Project templates and reusable project instructions
- APK and DEX inspection tools
- Lua formatting, cleaning, strings, deobfuscation, and cryptography helpers
- Secret scanning and manifest analysis
- Markdown rendering and HTML export
- Local and private workflow support through configurable providers

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/` | Core Rust engine, CLI, terminal UI, AI bridge, tools, and analysis modules |
| `android/` | Kotlin and Jetpack Compose Android application |
| `web/` | Shared React, TypeScript, and Vite interface |
| `desktop/` | Tauri desktop integration and application resources |
| `ai/` | AI runtime and agent-related assets |
| `skills/` | Bundled reusable agent skills |
| `tools/` | Platform setup and maintenance scripts |
| `examples/` | Example configurations and usage samples |
| `installer/` | Platform installer assets |
| `assets/` | Images and packaged project resources |

## Requirements

- **Rust:** 1.75 or newer is recommended for building the engine
- **Node.js and npm:** required for web and Tauri development
- **Android:** Android Studio or Gradle with a configured Android SDK
- **Desktop:** Rust, Node.js, and platform-specific Tauri dependencies

An AI provider and API key are usually required for hosted models. Codeo can also be configured for compatible OpenAI-style endpoints and local model providers.

## Build and run

### Terminal engine

Build and run the Rust CLI:

```bash
cargo build --release --bin kryptx
cargo run --release --bin kryptx
```

Build with the embedded Python feature:

```bash
cargo build --release --features embedded-python --bin kryptx
```

Run tests:

```bash
cargo test --lib
```

### Android app

```bash
cd android
gradle assembleRelease
```

The generated APK will be under the Android module's `build/outputs/apk/release/` directory.

### Desktop app

Install the web dependencies and build the UI:

```bash
npm --prefix web install
npm --prefix web run build
```

Then build the desktop application:

```bash
cargo build --release --features desktop,embedded-python --bin kryptx-gui --bin kryptx
```

For desktop development:

```bash
npm --prefix web run dev
```

## First run

On first launch, Codeo may ask you to configure an AI provider and add a model or API key.

Supported setup styles include:

- OpenAI-compatible hosted providers
- NVIDIA and Groq presets
- OpenRouter
- Compatible local providers such as Ollama or LM Studio
- Custom provider endpoints and model profiles

API keys are stored locally and can be imported or exported through the application settings.

## Terminal commands

Codeo provides an interactive terminal chat and a set of slash commands for common actions.

Examples:

```text
/help
/models
/providers
/keys
/project
/files
/search
/skills
/plugins
/mcp
/plan
/resume
/notes
/export
/usage
/status
/exit
```

Command availability may differ between the terminal, Android, and desktop interfaces.

## Project instructions

Codeo can read a `CODEO.md` file from a project root. Use it to document:

- Build and test commands
- Repository conventions
- Architecture constraints
- File ownership or generated-file rules
- Preferred libraries and coding style
- Tasks that require explicit approval

Project instructions are loaded as part of the agent context.

## Safety

Codeo can execute commands and modify files. Review tool permissions carefully, especially for:

- Shell commands
- File writes and deletions
- Downloads and package installation
- MCP tools and plugins
- Project hooks and custom commands

Use project trust controls before enabling tools or hooks from an unfamiliar repository.

## Documentation

Additional repository documents:

- [Terms of Service](TERMS_OF_SERVICE.md)
- [Privacy Policy](PRIVACY_POLICY.md)
- [Security Policy](SECURITY.md)

## Contributing

Contributions are welcome.

Before submitting changes:

1. Create a focused branch for the change.
2. Run the relevant Rust, Android, and web checks.
3. Test changes on the smallest affected platform set.
4. Do not commit API keys, signing passwords, keystores, private data, or generated credentials.

## License

This project is distributed under the terms of the MIT License.

## Author

Maintained by [shadoww47](https://github.com/shadoww47).
