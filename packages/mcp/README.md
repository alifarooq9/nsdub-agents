# nsdub-mcp

nsdub's MCP server for a client that starts a local command (STDIO). It forwards each message to https://www.nsdub.company/api/neutral-state/mcp with your own sign-in; the package holds no key.

Sign in once, then add it to your client:

```sh
npx -y nsdub-mcp login --email you@example.com
claude mcp add nsdub -- npx -y nsdub-mcp
```

Or in a client's JSON configuration:

```json
{"mcpServers":{"nsdub":{"command":"npx","args":["-y","nsdub-mcp"]}}}
```

A client that speaks streamable HTTP can connect to https://www.nsdub.company/api/neutral-state/mcp directly.

## Links

- [nsdub](https://www.nsdub.company)
- [Developer guide](https://www.nsdub.company/developers)
- [llms.txt](https://www.nsdub.company/llms.txt)
- [Sign in by code (auth.md)](https://www.nsdub.company/auth.md)
- [Source](https://github.com/alifarooq9/nsdub-agents)
