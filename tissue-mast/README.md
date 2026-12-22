# Tissue Mast

Check probes and incidents, see who is on call and send test pages.

You need a Tissue account. See the [connection guide](https://tissue.systems/mast/docs/ai-assistants/).

## Cursor

Install this plugin or merge [mcp.json](mcp.json) into .cursor/mcp.json. Connect in MCP settings and complete sign-in in your browser.

## Cline

Open Cline’s MCP settings. Add this entry to mcpServers and keep any other servers you already use.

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

Sign in to Tissue in your browser. Check that you’re granting access only to Mast.

Try “Which probes are failing?” Test pages ring phones. Confirm the source before sending.

To disconnect, remove Tissue Mast from Cline’s MCP settings.

[Support](mailto:support@tissue.systems)
