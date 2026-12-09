# nsdub

nsdub is a test copy of Dub: short links you can share and track. Use your own domain, sort links into folders and tags, see clicks, leads and sales, and run a partner program. Its assistant does this for you when you ask in plain words, and asks you first before big changes like deleting links.

This file tells a coding agent how to use nsdub, the product: connect, sign in, call its tools. It is not about changing nsdub's code.

## Connect

- MCP server (streamable HTTP, OAuth): https://www.nsdub.company/api/neutral-state/mcp
- Claude Code: `claude mcp add --transport http nsdub https://www.nsdub.company/api/neutral-state/mcp`
- Codex: `codex mcp add nsdub --url https://www.nsdub.company/api/neutral-state/mcp`
- A client that starts a local command (STDIO): `npx -y nsdub-mcp`, after signing in once with `npx -y nsdub-mcp login --email you@example.com`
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

## Install

```sh
npm install nsdub-sdk
npm install -g nsdub-cli
npx -y nsdub-mcp   # the MCP server, over STDIO
```

## Sign in

An agent with no browser signs in by code, as https://www.nsdub.company/auth.md describes: it asks for a sign-in, a person opens the link and types the 6-digit code, and the agent gets a 15-minute access token and a refresh token.

With the CLI: `nsdub login --email you@example.com` keeps the token for later commands.

## Call the API

```sh
curl -sS -X POST https://www.nsdub.company/api/neutral-state/tools/<tool> -H "Authorization: Bearer $TOKEN" -H "content-type: application/json" -d '{}'
curl -sS https://www.nsdub.company/api/neutral-state/tools -H "Authorization: Bearer $TOKEN"   # the tools your token may call
```

```js
import { createClient } from "nsdub-sdk";

const client = createClient({ token: process.env.TOKEN });
const result = await client.call("analytics", {});
```

## Tools

- `analytics` (group): How links perform: click, lead and sale numbers for links, folders and the whole workspace, the individual events behind them, customers (people who signed up or bought through a tracked link), shared stats pages and the workspace's API request logs. Use it for any question about clicks, leads, sales or customers, and give numbers only from what it returns, never estimates. Deleting a customer or a shared stats page always waits for a person's approval.
- `automation` (group): Small helpers Dub's own screens use: writing suggestions, the support chat, help guides, favicon and workspace-name checks, Unsplash image search and the list of payout countries. An AI rarely needs them; use the other areas (links, domains, analytics, workspaces) for real tasks. Sending a message to Dub's support team always waits for a person's approval.
- `billing` (group): What partners in the partner program earned and were paid: commissions (list, look up, count, chart, export, add by hand, change status or amount) and payouts (list, look up, count, export). Use it when someone asks about a partner's earnings or payments. Nothing here sends money, but adding or changing a commission changes what a partner is paid, so it always waits for a person's approval.
- `domains` (group): The domains short links live on: custom domains, Dub's own domains, the free .link domain, and the email domain a partner program sends from. It works in the person's current workspace, so do not ask which; if they have several, the answer lists them to choose from. New links go on the primary domain unless the person names another, so an ordinary link task needs nothing here. Adding, registering, editing, moving or deleting a domain, or making one primary, always waits for a person's approval.
- `integrations` (group): Apps installed in the workspace (such as Slack, Stripe, Zapier or HubSpot) and the webhooks that send link and conversion events to other systems. Use it to see what is connected and what a webhook has delivered. Uninstalling an app or deleting a webhook always waits for a person's approval. An AI cannot list or read webhooks, because those answers include secret keys; creating or editing webhooks is done in Dub's settings.
- `library` (group): Organize links with folders (and who may see or edit them), tags and saved UTM templates. Make the folder or tag here, then put links in it with the short link tools. It works in the person's current workspace, so do not ask which; if they have several, the answer lists them to choose from. Deleting a folder or tag keeps its links. Deleting a folder, tag or UTM template always waits for a person's approval.
- `links` (group): Short links: create, find, edit, tag, move and delete them. Use it for any task about a link, its destination or its short key. It works in the person's current workspace, so do not ask which; if they have several, the answer lists them to choose from. A new link goes on the primary domain unless the person names another. Creating a link checks its own result, so do not repeat it. Deleting links and moving one to another workspace always wait for a person's approval. links_count_list and links_list with no folder or filter cover only links outside folders; to count every link, call links_count_list with {"query":{"groupBy":"folderId"}} and add up the _count values. A delete or move that waits answers PROPOSAL_PENDING and has not happened: tell the person it is waiting for their approval in Dub, give them the reviewUrl that get_proposal returns for it, and do not send it again. Name things as the person does (the short link, the folder's or tag's name), never by id or tool name.
- `partner-account` (group): For a person who is a partner in another company's program, acting on their own partner account: the programs they joined, their links, earnings, referrals, customers, bounties, payouts and messages, their team and invites, and their postbacks. Use it only when the signed-in person is a partner; a program owner managing their partners uses Partners and affiliates. Inviting, changing or removing team members, accepting an invite, deleting a partner link and changing or deleting a postback always wait for a person's approval.
- `partners` (group): The program owner's side of the partner program: partners and their applications, partner groups, rewards, discount codes, partner links, fraud alerts, and finding new partners in the Dub network. Use it when the person runs a partner program and asks about its partners. Approving, rejecting, adding, banning or deactivating a partner, moving partners between groups, changing or deleting a group or its default links, changing fraud rules and deleting a discount code always wait for a person's approval.
- `programs` (group): Running the partner program: its settings and brand kit, bounties (create, edit, review partner submissions), email campaigns to partners (draft, test, schedule), partner messages, leads partners submitted, and payouts ready to pay. Use it for bounties, campaigns, messages and program settings. Creating, editing or deleting a bounty, approving or rejecting a submission (approving creates a commission), refreshing a bounty's social stats, sending a test email, and changing or deleting a campaign (scheduling one emails real people) always wait for a person's approval.
- `workspaces` (group): The signed-in person's own account and their workspaces: profile, members and invites, roles, workspace API keys, OAuth apps, plan, invoices and payment methods, usage, and importing links from Bitly, Rebrandly or Short.io. Use it for settings and team questions, not for links. Most changes need the workspace owner, and every account, member, invite, API key, OAuth app and billing change needs a person's approval. SAML, SCIM and referral reads are not available to agents.

## Rules

- Every answer that is not a success is RFC 9457 problem+json: branch on its `code`, follow its `next`.
- A `429` carries `Retry-After`: wait that long. `RateLimit` says how many calls are left.
- Send an `Idempotency-Key` on a write you may retry: the same key never runs it twice.
- A write can be held until a person approves it in the app; the answer says so.
