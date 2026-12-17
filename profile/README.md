<p align="center">
  <img src="https://raw.githubusercontent.com/ensemble-agent/.github/main/profile/assets/banner.svg" alt="Ensemble — multi-user ACP & Direct API AI workspace" width="100%" />
</p>

<h2 align="center">Multi-user ACP &amp; Direct API AI workspace</h2>

<p align="center">
  <strong>Ensemble</strong> connects official AI coding harnesses over the Agent Client Protocol (ACP) — alongside OpenAI-compatible and Anthropic API endpoints — inside isolated per-chat Docker containers.
</p>

<p align="center">
  <a href="https://chat.kkuczewski.xyz"><img src="https://img.shields.io/badge/live-chat.kkuczewski.xyz-06B6D4?style=flat-square" alt="Live deployment" /></a>
  <a href="https://github.com/ensemble-agent/ensemble"><img src="https://img.shields.io/badge/repo-ensemble-10B981?style=flat-square" alt="Ensemble repository" /></a>
  <a href="https://github.com/ensemble-agent/ensemble/pkgs/container/ensemble"><img src="https://img.shields.io/badge/GHCR-ensemble-6366F1?style=flat-square" alt="GHCR image" /></a>
</p>

## What we build

- **[Ensemble](https://github.com/ensemble-agent/ensemble)** — a self-hosted, multi-user React + Node workspace with SQLite persistence, an admin panel, account rotation, port forwarding, voice/TTS, MCP support, and a real ACP client for Claude Code, Codex, OpenCode, Gemini, Antigravity, and custom harnesses.
- **Isolated ACP sessions** — every chat session runs in its own lightweight, resource-limited Docker container with scoped workspace mounts, separate credentials, and no host root access.
- **Direct API compatibility** — use your own OpenAI-compatible, OpenRouter, LiteLLM, Ollama, or Anthropic API keys alongside official ACP harnesses.

## Links

- Website / live deployment: [chat.kkuczewski.xyz](https://chat.kkuczewski.xyz)
- Repository: [ensemble-agent/ensemble](https://github.com/ensemble-agent/ensemble)
- Container images: [ghcr.io/ensemble-agent/ensemble](https://github.com/ensemble-agent/ensemble/pkgs/container/ensemble) · [ghcr.io/ensemble-agent/ensemble-acp-session](https://github.com/ensemble-agent/ensemble/pkgs/container/ensemble-acp-session)
- Brand guidelines: [docs/branding.md](https://github.com/ensemble-agent/ensemble/blob/main/docs/branding.md)
