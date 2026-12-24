<p align="center"><img src="logo.png" width="120" alt="Zmanim logo"></p>

# Zmanim — Jewish prayer times for AI assistants (MCP)

**zmanim.site** as a remote [Model Context Protocol](https://modelcontextprotocol.io) server: ask your AI assistant for
Jewish prayer times (zmanim), Shabbat and holiday candle-lighting and havdalah, the Hebrew date, holidays and daily
learning — for Israel and about 17,000 cities worldwide.

| | |
|---|---|
| **Endpoint** | `https://api.zmanim.site/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | None — free, public, read-only |
| **MCP Registry** | [`site.zmanim/zmanim`](https://registry.modelcontextprotocol.io/v0/servers?search=site.zmanim) |
| **Docs** | https://zmanim.site/mcp |

This repository holds only the connection details and listing files. The server itself is hosted by zmanim.site —
there is nothing to install or run.

## Tools

| Tool | What it answers |
|---|---|
| `find_place` | Find a city or settlement and its id |
| `get_zmanim` | The day's times: dawn, sunrise, latest Shema and prayer, midday, sunset, nightfall |
| `get_shabbat_times` | Candle lighting and havdalah for this (or a given) Shabbat, with a ready calendar event |
| `get_daily_brief` | A short summary of today: date, times, and what's coming up |
| `get_hebrew_date` | The Hebrew date for a civil date |
| `get_calendar` | Times for a range of days (up to 42) |
| `get_holidays` | Holidays and fasts in a period |
| `get_daily_learning` | Daf Yomi and other daily learning |
| `list_cities` | The Israeli cities and settlements with their own local tables |

Prompts: `start`, `shabbat_plan`, `month_table`.

Every answer cites its source and links to the matching page on zmanim.site.

## Connect

**Claude** (claude.ai / Desktop): Customize → Connectors → *Add* → *Add custom connector* → choose *No sign-in* → `https://api.zmanim.site/mcp`.
**Claude Code:** `claude mcp add --transport http zmanim https://api.zmanim.site/mcp`

**ChatGPT:** Plugins → **+** → *Add custom MCP server* → URL above, authentication *No authentication*.

**Gemini CLI:** `gemini extensions install https://github.com/Meilopi/zmanim-mcp`
or `gemini mcp add --transport http zmanim https://api.zmanim.site/mcp`

**VS Code** (`.vscode/mcp.json`):
```json
{ "servers": { "zmanim": { "type": "http", "url": "https://api.zmanim.site/mcp" } } }
```

**Cursor / LM Studio / JetBrains** (`mcp.json`):
```json
{ "mcpServers": { "zmanim": { "url": "https://api.zmanim.site/mcp" } } }
```

**Cline** (`cline_mcp_settings.json` — the `type` is required; without it Cline falls back to the old SSE transport, which this server does not serve):
```json
{ "mcpServers": { "zmanim": { "type": "streamableHttp", "url": "https://api.zmanim.site/mcp" } } }
```
or from the Cline CLI: `cline mcp add zmanim https://api.zmanim.site/mcp --transport http`

**Windsurf:**
```json
{ "mcpServers": { "zmanim": { "serverUrl": "https://api.zmanim.site/mcp" } } }
```

More assistants (Grok, Le Chat, Perplexity, …): https://zmanim.site/mcp

## Try asking

- *When is candle lighting in Jerusalem this Friday, and when does Shabbat end?*
- *What time is sunrise and the latest Shema in Brooklyn tomorrow?*
- *Make me a table of sunset and nightfall times in Haifa for next month.*
- *What's today's Hebrew date, and is there a holiday this week?*

## Links

- Website: https://zmanim.site · Privacy: https://zmanim.site/privacy · Terms: https://zmanim.site/terms
- Contact: https://zmanim.site/contact · office@zmanim.site

The files in this repository are MIT-licensed. Use of the service is subject to the zmanim.site terms.
