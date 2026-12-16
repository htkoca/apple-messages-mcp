# Apple Messages MCP

Search and read Messages and Contacts on a Mac, and send or schedule messages with the user's approval.

## Hermes Agent

```sh
hermes plugins install htkoca/apple-messages-mcp/plugins/apple-messages-mcp --no-enable
hermes plugins enable apple-messages-mcp
```

Run Hermes on the Mac that owns the data, with `uvx` on its `PATH`. Grant Full Disk Access to Hermes or the terminal that launched it. macOS can also ask for Contacts and automation access. In a new session, load `apple-messages-mcp:apple-messages`.

The plugin runs the MCP server through `uvx` at a pinned GitHub commit. It reads local Messages and Contacts data and can send through Messages.app or create a contact. Hermes asks for approval before each call. Results can reach the configured model provider.

[Full setup and tool documentation](https://github.com/htkoca/apple-messages-mcp)
