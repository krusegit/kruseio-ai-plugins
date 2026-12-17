# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.1] - 2026-12-17

### Changed

- Support contact is now support@kruseio.com (README, plugin and marketplace metadata).

## [1.0.0] - 2026-12-17

### Added

- `kruseio` marketplace with the `kruseio` plugin.
- The plugin registers Kruseio's remote MCP server `https://kruseio.com/mcp` (HTTP transport, no
  authentication) with the tools `list_services`, `check_availability`, `request_consultation` and
  `apply_for_position`.

[Unreleased]: https://github.com/krusegit/kruseio-claude-plugin/compare/v1.0.1...HEAD
[1.0.1]: https://github.com/krusegit/kruseio-claude-plugin/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/krusegit/kruseio-claude-plugin/releases/tag/v1.0.0
