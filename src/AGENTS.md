# src

Worker entry point and error types.

- `auth/`: OAuth consent, GitHub sign-in and access policy. Security-sensitive.
- `calendars/`: Calendar registry, availability, slot finding and time handling.
- `mcp/`: MCP server, tool schemas and output formatting.
- `security/`: Outbound fetch policy and redaction. Security-sensitive: add tests with every change.
- Commands and rules: [`../AGENTS.md`](../AGENTS.md).
