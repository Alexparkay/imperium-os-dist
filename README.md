# Imperium OS — Distribution Artifacts

Public release assets for Imperium OS:

- **Agent SDK tarballs** (release tag `agent-sdk-claude-<version>`) — downloaded on first run
  by the desktop app (wired via `product.agentSdks`). Repackaged from the public
  `@anthropic-ai/claude-agent-sdk` npm package; contains no proprietary Imperium code.
- **Installers** (release tag `imperium-os-<version>`) — Windows `.exe` and macOS `.dmg`,
  published by the release CI.

This repo is intentionally **public** so the desktop app can download these assets without
authentication. The Imperium OS application source stays in a separate private repository.
