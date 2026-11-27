<p align="center"><img src="icon.png" width="96" height="96" alt="bjj.space"></p>

# bjj.space MCP server

[![bjj.space MCP connector](https://glama.ai/mcp/connectors/space.bjj/bjj-space/badges/score.svg)](https://glama.ai/mcp/connectors/space.bjj/bjj-space)

A public, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for Brazilian Jiu-Jitsu: gyms and their weekly timetables, open mats, competitions, camps, seminars, superfights, athletes with records and lineage, teams, event series and BJJ media, worldwide. The data comes from [bjj.space](https://bjj.space), the worldwide BJJ directory.

| | |
|---|---|
| Endpoint | `https://bjj.space/mcp` |
| Transport | Streamable HTTP |
| Authentication | None: no account, no API key |
| Access | Read-only. Every tool is annotated `readOnlyHint: true` |
| Rate limit | 60 calls a minute per IP |
| Official MCP Registry | [`space.bjj/bjj-space`](https://registry.modelcontextprotocol.io/v0/servers?search=space.bjj) |
| Landing page | https://bjj.space/ai |
| Tool reference | https://bjj.space/ai/tools |

This repository holds only the listing: this README, [`server.json`](server.json) (the registry manifest) and the icon. The server is hosted by bjj.space, so there is nothing to install or run.

## Connect

### Claude (web, desktop, mobile)

Settings → Connectors → **Add custom connector**. Name it `bjj.space`, paste `https://bjj.space/mcp` and leave authentication empty.

### Claude Code

```sh
claude mcp add --transport http bjj-space https://bjj.space/mcp
```

### ChatGPT

Plugins (older versions: Settings → Apps & Connectors → Advanced → Developer mode) → **+** → **Add custom MCP server**. Name it `bjj.space`, paste `https://bjj.space/mcp` and pick **No authentication**. Custom MCP servers depend on your ChatGPT plan.

### Cursor

Install the bjj-space plugin from the Cursor Marketplace once it's listed. This repo is the plugin: `.cursor-plugin/plugin.json` and `mcp.json`. Or add the server by hand in `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "bjj-space": {
      "url": "https://bjj.space/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json`:

```json
{
  "servers": {
    "bjj-space": {
      "type": "http",
      "url": "https://bjj.space/mcp"
    }
  }
}
```

### Gemini CLI

Install it as an extension:

```sh
gemini extensions install https://github.com/buzoku-com/bjj.space-mcp
```

Or add the server by hand in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "bjj-space": {
      "httpUrl": "https://bjj.space/mcp"
    }
  }
}
```

### Cline

`cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "bjj-space": {
      "type": "streamableHttp",
      "url": "https://bjj.space/mcp"
    }
  }
}
```

### Any other client

Point a streamable-HTTP MCP client at `https://bjj.space/mcp`. For clients that only speak stdio, use a bridge such as `npx mcp-remote https://bjj.space/mcp`.

## Tools

| Tool | What it does |
|---|---|
| `find_gyms` | Find BJJ gyms near a place, in a country, by name or by team, with drop-in, free trial and price filters |
| `find_classes` | Find classes on gyms' weekly timetables: open mats, no-gi, kids, fundamentals, tonight or on any weekday |
| `get_gym` | One gym's facts, prices, timetable, coaches, this week's changes and freshness |
| `get_place` | A city's BJJ overview for trip planning: gyms, open mats by weekday and upcoming events |
| `find_events` | Find competitions, seminars and superfights by place, dates, price or open registration |
| `find_camps` | Find training camps by destination, month, theme or level |
| `get_event` | One event's dates, place, organiser, registration, prices, people and fight card |
| `get_series` | An event series (league, championship, tour) and its editions |
| `find_people` | Find athletes and instructors by name, belt, nationality or team |
| `get_person` | One athlete's belt, teams, record, results and lineage |
| `get_team` | A team (affiliation) and its gyms by country |
| `get_event_results` | Who won: champions per division, brackets, a fight card's bouts, live state |
| `compare_people` | Head-to-head: every meeting between two athletes that bjj.space holds |
| `find_content` | BJJ podcasts, videos, articles, guides and products |
| `search` | Free-text search across everything on bjj.space |
| `read_page` | Read any public bjj.space page as Markdown |

The server also offers prompts and resources. The full reference with schemas and examples is at https://bjj.space/ai/tools.

## Try asking

- Where can I go to an open mat in Lisbon?
- BJJ gyms in Austin, TX that take drop-ins
- Who won the absolute at ADCC 2026?
- What's Gordon Ryan's record?
- Any BJJ seminars in the UK this weekend?
- BJJ training camps in Southeast Asia coming up
- I'm visiting Kraków next week. Where can I train?

Every answer links back to the bjj.space page it came from.

## Data use

The data is free to use in answers with a link to bjj.space. It is not for copying or rebuilding the database. See the [terms](https://bjj.space/terms) and the [privacy policy](https://bjj.space/privacy) (MCP calls are logged and kept for 90 days).

## Support

https://bjj.space/support · support@bjj.space
