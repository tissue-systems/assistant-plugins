# Tissue Objectgate

Share files from a connected S3 bucket and check recent downloads.

You need a Tissue account. See the [connection guide](https://tissue.systems/objectgate/docs/ai-assistants/).

## Cursor

Install this plugin or merge [mcp.json](mcp.json) into .cursor/mcp.json. Connect in MCP settings and complete sign-in in your browser.

## Cline

Open Cline’s MCP settings. Add this entry to mcpServers and keep any other servers you already use.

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

Sign in to Tissue in your browser. Check that you’re granting access only to Objectgate.

Try “List my shares.” Confirm the folder and recipients before sharing. Anyone with a capability link can open it.

To disconnect, remove Tissue Objectgate from Cline’s MCP settings.

[Support](mailto:support@tissue.systems)
