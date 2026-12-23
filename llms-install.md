# Installing the Zmanim MCP server

Nothing to install: this is a hosted, remote MCP server with no authentication.

Add this server to your MCP settings:

```json
{
  "mcpServers": {
    "zmanim": {
      "type": "streamableHttp",
      "url": "https://api.zmanim.site/mcp"
    }
  }
}
```

No API key, environment variables or local process are needed. To verify, call the `find_place` tool with
`{"query": "Jerusalem"}` — it should return Jerusalem with its id.
