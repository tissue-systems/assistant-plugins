# Install Tissue Mast in Cline

Add Tissue Mast as a remote Streamable HTTP MCP server in Cline. Merge this entry into the existing MCP settings and preserve other servers.

~~~json
{
  "mcpServers": {
    "tissue-mast": {
      "type": "streamableHttp",
      "url": "https://tissue.systems/mcp/mast"
    }
  }
}
~~~

Let the user sign in to Tissue in their browser. Check that the consent page requests only mast:read and mast:write. Never paste credentials into settings or chat.

Run whoami to check the account, then try “Which probes are failing?” Test pages ring phones. Confirm the source before sending.

Remove the server from MCP settings to disconnect.
