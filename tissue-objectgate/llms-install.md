# Install Tissue Objectgate in Cline

Add Tissue Objectgate as a remote Streamable HTTP MCP server in Cline. Merge this entry into the existing MCP settings and preserve other servers.

~~~json
{
  "mcpServers": {
    "tissue-objectgate": {
      "type": "streamableHttp",
      "url": "https://tissue.systems/mcp/objectgate"
    }
  }
}
~~~

Let the user sign in to Tissue in their browser. Check that the consent page requests only objectgate:read and objectgate:write. Never paste credentials into settings or chat.

Run whoami to check the account, then try “List my shares.” Confirm the folder and recipients before sharing. Anyone with a capability link can open it.

Remove the server from MCP settings to disconnect.
