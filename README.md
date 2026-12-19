# RelayDesk MCP

RelayDesk is a hosted, OAuth-protected MCP server that lets supported AI assistants work with Windows, macOS, and Linux computers, servers, and VMs that you explicitly pair.

## MCP endpoint

```text
https://getrelaydesk.space/mcp-v2
```

Transport: Streamable HTTP

Authentication: OAuth 2.1

## What it can do

After you sign in to RelayDesk and pair a device, supported AI clients can use the permitted RelayDesk tools to work with real machine state, including files, commands, logs, processes, and troubleshooting workflows.

RelayDesk is designed around explicit pairing and authenticated access rather than an anonymous remote shell.

## Connect from an MCP client

Add RelayDesk as a remote Streamable HTTP MCP server using the endpoint above. On first connection, your client should open the RelayDesk OAuth authorization flow in the browser.

Example configuration for clients that accept a remote URL:

```json
{
  "mcpServers": {
    "relaydesk": {
      "url": "https://getrelaydesk.space/mcp-v2"
    }
  }
}
```

No API key should be pasted into configuration files. Authentication happens through OAuth.

## Setup

1. Create or sign in to your RelayDesk account.
2. Pair the Windows, macOS, or Linux computer, server, or VM you want to use.
3. Add the hosted MCP endpoint to your compatible AI client.
4. Complete RelayDesk OAuth when the client opens the authorization page.
5. Use the permitted tools from the AI conversation.

Product: https://getrelaydesk.space

How it works: https://getrelaydesk.space/how-it-works

## Official MCP Registry

Registry identity: `io.github.Lakshay-24/relaydesk`

The repository's `server.json` is the source of truth for the published remote endpoint. The workflow `.github/workflows/publish-mcp-registry.yml` can be run manually to publish a validated version using GitHub Actions OIDC.

## Repository scope

This repository is the public integration/discovery package for RelayDesk's hosted MCP service. It intentionally does not contain the RelayDesk backend, dashboard, control plane, or native agent source code.
