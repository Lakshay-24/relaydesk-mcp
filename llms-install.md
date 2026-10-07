# RelayDesk MCP installation for AI agents

RelayDesk is a remote MCP server. Do not clone or run a local MCP process.

Configure the client with this Streamable HTTP endpoint:

```
https://relay-desk-mjq6.vercel.app/mcp
```

Use the server name `relaydesk`.

Do not ask the user for an API key or place credentials in environment variables. RelayDesk authenticates through OAuth. After the MCP client connects, allow the normal browser authorization flow to complete.

The user must have at least one device explicitly paired in RelayDesk before machine tools can operate.

Documentation: https://getrelaydesk.space/how-it-works
