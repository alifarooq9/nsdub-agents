# nsdub agent kit

nsdub is a test copy of Dub: short links you can share and track. Use your own domain, sort links into folders and tags, see clicks, leads and sales, and run a partner program. Its assistant does this for you when you ask in plain words, and asks you first before big changes like deleting links.

Packages and files for working with nsdub from code and from coding agents.

## Contents

- `AGENTS.md`: how a coding agent uses this product.
- `plugin.json`, `mcp.json`: an Agent Plugins 1.0.0 plugin and its MCP server.
- `skills/nsdub/`: the app's skill.
- `packages/sdk/`: the JavaScript SDK (`nsdub-sdk`).
- `packages/cli/`: the `nsdub` command (`nsdub-cli`).
- `packages/mcp/`: the `nsdub-mcp` MCP server, over STDIO (`nsdub-mcp`).

## Install

```sh
npm install nsdub-sdk
npm install -g nsdub-cli
npx -y nsdub-mcp   # the MCP server, over STDIO
```

## Links

- [nsdub](https://www.nsdub.company)
- [llms.txt](https://www.nsdub.company/llms.txt)
- [MCP server](https://www.nsdub.company/api/neutral-state/mcp): Streamable HTTP MCP endpoint. A person signs in with OAuth and approves the connection.
- [Ask](https://www.nsdub.company/api/neutral-state/ask): Questions about this app, answered from its published content (NLWeb 0.55). POST JSON, or GET ?query=; a stream on request; a browser gets a search page.
- [Ask over MCP](https://www.nsdub.company/api/neutral-state/ask/mcp): Streamable HTTP MCP endpoint with one read-only tool, ask. No sign-in.
- [OAuth protected-resource metadata](https://www.nsdub.company/.well-known/oauth-protected-resource/api/neutral-state/mcp): RFC 9728. Names this app's OAuth authorization server.
- [A2A agent card](https://www.nsdub.company/.well-known/agent-card.json): A2A 1.0 and 0.3. Hands a task to this app's own assistant; a person signs in with OAuth and allows delegation.
- [auth.md](https://www.nsdub.company/auth.md): How an agent signs in by code, or starts without an account, to get its own token.
- [Poppy](https://www.nsdub.company/.well-known/poppy.json): Personal Agent Protocol discovery: a person's own agent signs in as them.
- [OpenAPI document](https://www.nsdub.company/api/neutral-state/openapi.json): OpenAPI 3.1. Every operation an agent can call over HTTPS with its own token.
- [Developer guide](https://www.nsdub.company/developers): How an agent or a script gets access, a quickstart, the sandbox and every endpoint, in one page; markdown by Accept: text/markdown or at /developers.md.
- [Home page as markdown](https://www.nsdub.company/index.md): This app's home page, or its public description, as markdown.
- [WebMCP tools](https://www.nsdub.company/api/neutral-state/webmcp.js): The in-page tools every page registers for a browser agent through WebMCP, as one script a reader can read without running the page.
- [Developer index (llms.txt)](https://www.nsdub.company/developers/llms.txt): The developer section's own llms.txt: how to get access, and every endpoint.
- [MCP server page](https://www.nsdub.company/mcp): The MCP server: its address, how to add it to a client, and its public tools; markdown at /mcp.md.
- [SDK](https://www.nsdub.company/sdk): The TypeScript client for the API: install it and call a tool; markdown at /sdk.md.
- [CLI](https://www.nsdub.company/cli): The command line client: install it, sign in and call a tool; markdown at /cli.md.
- [MCP server index (llms.txt)](https://www.nsdub.company/mcp/llms.txt): The MCP server's own llms.txt: its address, how to add it to a client, its package and its public tools.
- [SDK index (llms.txt)](https://www.nsdub.company/sdk/llms.txt): The SDK's own llms.txt: how to install it and call a tool.
- [CLI index (llms.txt)](https://www.nsdub.company/cli/llms.txt): The CLI's own llms.txt: how to install it, sign in and call a tool.
- [Public pages index (llms.txt)](https://www.nsdub.company/pages/llms.txt): The pages anyone may open signed out, as their own llms.txt.
