# Postqued agent plugin

The official [Postqued](https://postqued.com) plugin for Hermes Agent, OpenClaw, and other clients that read [Agent Plugins](https://agent-plugins.org) packages. Plan, review, schedule, publish, and analyze social content on TikTok, Instagram, LinkedIn, YouTube, X, Facebook, Threads, Pinterest, Bluesky, and Mastodon through Postqued's hosted Model Context Protocol server.

It is a portable Agent Plugins v1 package: `plugin.json`, `mcp.json` (the hosted MCP server at `https://mcp.postqued.com/mcp`, Streamable HTTP) and one `postqued` skill. There is no plugin code and no API key: you sign in with your Postqued account through OAuth in the browser.

## What you need

- A Postqued account on a plan that includes API and MCP access
- At least one connected social account for publishing

## Hermes Agent

Hermes needs MCP support; with a pip install that is the `mcp` extra (`pip install "hermes-agent[mcp]"`).

```bash
hermes plugins install postqued          # from the Hermes plugin catalog
hermes plugins enable postqued
```

Then add the server with OAuth to `~/.hermes/config.yaml` and sign in:

```yaml
mcp_servers:
  postqued:
    url: "https://mcp.postqued.com/mcp"
    auth: oauth
```

```bash
hermes mcp login postqued
hermes mcp test postqued
```

The package marks the server untrusted, so Hermes asks before every tool the server does not mark read-only.

## OpenClaw

```bash
openclaw plugins install clawhub:postqued
openclaw mcp add postqued --url https://mcp.postqued.com/mcp --transport streamable-http
openclaw mcp login postqued
```

OpenClaw loads the skill from the plugin. The `mcp add` line registers the same server so `mcp login` can reach it.

## Other agents

Any client that reads Agent Plugins packages can use this folder as is. Otherwise, add `https://mcp.postqued.com/mcp` as a Streamable HTTP MCP server with OAuth and copy `skills/postqued`.

## Safe publishing workflow

1. Resolve the intended workspace with `list_workspaces`.
2. Resolve connected account IDs and current provider constraints.
3. Upload any required media through the MCP upload tools.
4. Call `publish_content` with `dryRun: true`.
5. Confirm the exact copy, destinations, and timing before a real publish or schedule.
6. Use a fresh UUID idempotency key for the approved live request.
7. Read the durable publish status instead of assuming provider success.

## Disclosure

- Every tool call goes to Postqued's hosted server (`mcp.postqued.com`), which uses Postqued's API at `api.postqued.com`, and acts on the signed-in user's Postqued account with their own workspace role. The tool set is served by that server at runtime.
- Published and scheduled posts go out publicly to the user's connected social accounts. Engagement tools reply to, like, hide, or delete comments from those accounts. Collaboration tools send real invitation emails and can remove collaborators or reviewers. Account tools can disconnect social accounts.
- OAuth tokens are stored by the agent client (for example Hermes's own credential store). This package stores no credentials, reads no environment variables or local files, runs no hooks, scripts, or background processes, and sends no telemetry.

## Links

- [Postqued MCP guide](https://postqued.com/mcp)
- [Privacy policy](https://postqued.com/privacy)
- [Terms](https://postqued.com/terms)

## License

The plugin files are licensed under the [MIT License](LICENSE). Use of the Postqued service is governed by Postqued's terms and privacy policy.
