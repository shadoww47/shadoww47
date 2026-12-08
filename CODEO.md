# Codeo Development

This file provides project-specific guidance for Codeo contributors.

## Repository areas

- `src/`: Rust engine, terminal chat, CLI, analysis tools, and platform integrations.
- `android/`: Kotlin and Jetpack Compose Android application.
- `web/`: React, TypeScript, and Vite shared interface.
- `desktop/`: Tauri desktop shell and platform resources.
- `skills/`: Bundled skill definitions.
- `tools/`: Setup and maintenance utilities.

## Common checks

```bash
cargo test --lib
npm --prefix web run build
```

For Android changes, run Gradle checks from `android/`.

## Conventions

- Keep hosted-provider setup compatible with OpenAI-style APIs unless there is a provider-specific reason to diverge.
- Preserve existing local storage and configuration file formats when possible.
- Keep secrets and signing material out of source control.
- Add or update tests when behavior changes.
- Treat shell execution, file modification, plugin loading, and MCP calls as privileged actions.
