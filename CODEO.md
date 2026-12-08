# Codeo Contributor Guide

## Scope

This guide describes repository conventions for building and changing Codeo.

## Primary areas

- `src/`: Rust engine, CLI, terminal UI, AI bridge, and analysis modules.
- `ai/`: Python agent runtime and integration assets.
- `android/`: Android application implemented with Kotlin and Jetpack Compose.
- `web/`: Shared React, TypeScript, and Vite interface.
- `desktop/`: Tauri and native desktop integration resources.
- `skills/`: Bundled agent skills.
- `tools/`: Platform setup and maintenance scripts.
- `examples/`: Configuration and provider examples.

## Development principles

- Keep provider behavior compatible with OpenAI-style APIs where practical.
- Preserve configuration and chat compatibility when introducing storage changes.
- Make network, shell, and file operations visibly authorized.
- Keep platform-specific code isolated from core Rust modules.
- Avoid hidden background actions that modify files or credentials.
- Add tests for parsing, state transitions, and platform-independent behavior.

## Validation

Run the core Rust checks:

```bash
cargo test --lib
cargo build --release --bin kryptx
```

Validate the web interface:

```bash
npm --prefix web install
npm --prefix web run build
```

For Android changes:

```bash
cd android
gradle test assembleDebug
```

For cross-platform changes, test each affected surface before opening a pull request.

## Pull requests

Include:

- A focused summary of the behavior change.
- The affected platform or platforms.
- Build and test commands executed.
- Screenshots for meaningful UI changes.
- Migration or compatibility notes for storage or configuration changes.

## Security

Do not commit:

- API keys or access tokens
- Signing passwords or keystores
- Private chat logs
- Local environment files
- Machine-specific absolute paths

Report suspected vulnerabilities using `SECURITY.md` rather than public issue discussions.
