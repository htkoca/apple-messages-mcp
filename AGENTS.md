# Agent Instructions

## Start

- Read the [README](README.md), [contribution guide](CONTRIBUTING.md), and [security policy](SECURITY.md).
- `mac_messages_mcp/` contains the macOS MCP server and CLI. `plugins/apple-messages-mcp/` contains the agent plugin. The repository's Claude skill links to the skill in that package.
- Load the owner's git and writing skills before implementing code.

## Implementation constraints

- Open Messages and Contacts databases read-only. Use the existing macOS automation helpers for sends and contact creation.
- Keep Messages, Contacts, and attachment content inside the existing untrusted output boundary. Require the user's approval before sending, scheduling a send, or writing to Contacts.
- Use temporary SQLite fixtures and mock AppleScript in tests. Keep real messages, contacts, attachments, and credentials out of Git.

## Versioning

- Keep `plugins/apple-messages-mcp/plugin.json` and `plugins/apple-messages-mcp/.claude-plugin/plugin.json` on the same plugin version.
- For Python and MCPB releases, use `uv run python scripts/bump_version.py` with `patch`, `minor`, or `major` to keep `pyproject.toml`, `uv.lock`, and `manifest.json` in sync. Update `CHANGELOG.md` and follow [VERSIONING.md](VERSIONING.md) for release checks and publishing.

## Verify changes

- Run `uv sync --frozen --extra dev` and `uv run --frozen --extra dev pytest`. See the [contribution guide](CONTRIBUTING.md) for formatting, typing, and build checks.
- For plugin changes, run `hermes plugins validate plugins/apple-messages-mcp --install-deps` when Hermes is available. Use an isolated profile for discovery or MCP smoke tests.

## Changes

- Pin the portable MCP launcher to a published server commit. Keep Hermes approval gating on `apple-messages`.
- Leave changes uncommitted unless the owner requests a commit. Pushes, releases, and marketplace submissions require the owner's instruction.
