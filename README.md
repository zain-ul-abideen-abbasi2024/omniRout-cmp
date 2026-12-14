# OmniRoute MCP on GitHub Codespaces

This repository is a lightweight Codespaces setup guide for running the upstream [OmniRoute](https://github.com/cheaper-inference/OmniRoute) gateway.

> **Important:** OmniRoute is a router, not a source of free model tokens. You must configure provider credentials and obey each provider's pricing, quota, and terms. This does not bypass Claude.ai's own usage limits. GitHub Codespaces is temporary and subject to your account's included usage.

## Start a Codespace

1. Open this repository on GitHub.
2. Choose **Code → Codespaces → Create codespace on main**.
3. Wait for the environment to finish creating.
4. In the terminal, run:

```bash
npm install --global omniroute
omniroute
```

5. Open a **second terminal** and enable the HTTP MCP transport:

```bash
omniroute mcp enable --transport streamable-http
omniroute mcp status
```

The default MCP endpoint inside the Codespace is:

```
http://localhost:20128/api/mcp/stream
```

In the Codespaces **Ports** tab, forward port **20128**. Keep its visibility **Private**. Use the forwarded HTTPS address as the public base URL, with `/api/mcp/stream` appended.

## Remote MCP security

OmniRoute documents `/api/mcp/*` as local-only by default. Remote clients require the configured MCP remote-access bypass and an API key with `mcp:connect` plus the scopes for the tools being used (or a key with `manage` / `admin`). Configure this in OmniRoute's supported settings/dashboard and follow the upstream security documentation. Do not expose the port publicly without authentication.

For Claude or another hosted MCP client, use the Codespaces forwarded HTTPS URL only after remote access and authentication are configured. Never paste API keys into this repository, README, chat, or source control.

## Official documentation

- [OmniRoute repository](https://github.com/cheaper-inference/OmniRoute)
- [MCP server documentation](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/frameworks/MCP-SERVER.md)
- [Setup guide](https://github.com/cheaper-inference/OmniRoute/blob/main/docs/guides/SETUP_GUIDE.md)
- [GitHub Codespaces documentation](https://docs.github.com/en/codespaces)

## Limitations

A Codespace is not an always-on free server. It can stop when idle, and included free usage is limited by GitHub's current plan allowance. Starting it again may require reopening the Codespace and rerunning the server commands above.
