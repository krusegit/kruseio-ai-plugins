# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.1] - 2026-12-17

### Added

- Plugin icon (`kruseio/assets/icon.png`, 1024x1024 PNG), referenced by `icon` in
  `kruseio/.claude-plugin/plugin.json`, `composerIcon` and `logo` in `kruseio/plugin.json` and `logo`
  in `.antigravity-plugin/plugin.json`.

## [1.1.0] - 2026-12-17

### Added

- Codex marketplace (`.agents/plugins/marketplace.json`) and a portable
  [Agent Plugins](https://agent-plugins.org) 1.0.0 manifest for the plugin (`kruseio/plugin.json`,
  `kruseio/mcp.json`), used by Codex and GitHub Copilot CLI.
- Gemini CLI extension manifest (`gemini-extension.json`).
- Antigravity plugin manifest (`.antigravity-plugin/plugin.json`, `mcp_config.json`).
- README install instructions for Claude Code, Codex, GitHub Copilot CLI, Gemini CLI and Antigravity.

### Changed

- The repository is now `krusegit/kruseio-ai-plugins`, since it serves more clients than Claude Code.
  Links to earlier releases point to the new repository.

## [1.0.1] - 2026-12-17

### Changed

- Support contact is now support@kruseio.com (README, plugin and marketplace metadata).

## [1.0.0] - 2026-12-17

### Added

- `kruseio` marketplace with the `kruseio` plugin.
- The plugin registers Kruseio's remote MCP server `https://kruseio.com/mcp` (HTTP transport, no
  authentication) with the tools `list_services`, `check_availability`, `request_consultation` and
  `apply_for_position`.

[Unreleased]: https://github.com/krusegit/kruseio-ai-plugins/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/krusegit/kruseio-ai-plugins/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/krusegit/kruseio-ai-plugins/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/krusegit/kruseio-ai-plugins/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/krusegit/kruseio-ai-plugins/releases/tag/v1.0.0
