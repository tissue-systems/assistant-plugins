# Tissue plugins for Cursor and Cline

Two plugins, one per product. Each one adds a remote MCP server to your editor, so there's
nothing to run locally. You sign in to Tissue in the browser when you connect, and there's no
key to paste.

| Plugin | What you can ask |
|---|---|
| [Tissue Mast](tissue-mast/) | Which probes are failing, who is on call, what happened in an incident. It can also send a test page. |
| [Tissue Objectgate](tissue-objectgate/) | What you've shared from your S3 bucket and who downloaded it. It can also create a share. |

You need a Tissue account. [Tissue Mast](https://tissue.systems/mast/) is uptime monitoring
that rings your phone until you answer. [Tissue Objectgate](https://tissue.systems/objectgate/)
puts a sign-in in front of files in your own S3 bucket.

## Install

Each folder's README has the steps for Cursor and for Cline. In any other client that speaks
MCP over HTTP, add the URL:

- Mast: `https://tissue.systems/mcp/mast`
- Objectgate: `https://tissue.systems/mcp/objectgate`

The connection guides cover Claude, ChatGPT and the rest:
[Mast](https://tissue.systems/mast/docs/ai-assistants/),
[Objectgate](https://tissue.systems/objectgate/docs/ai-assistants/).

## Support

[support@tissue.systems](mailto:support@tissue.systems)

MIT licensed.
