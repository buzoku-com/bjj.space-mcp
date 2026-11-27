# Installing the bjj.space MCP server

bjj.space is a hosted, remote MCP server. There is nothing to clone, build or install, and it needs no API key or account.

- Endpoint: `https://bjj.space/mcp`
- Transport: streamable HTTP
- Authentication: none

## Cline

Add this entry to `cline_mcp_settings.json` (MCP Servers → Installed → Configure MCP Servers):

```json
{
  "mcpServers": {
    "bjj-space": {
      "type": "streamableHttp",
      "url": "https://bjj.space/mcp",
      "disabled": false
    }
  }
}
```

## Check it works

Ask: "Where can I go to an open mat in Lisbon?" The server should answer through `find_classes`, with links to bjj.space gym pages. It exposes 16 read-only tools (`find_gyms`, `find_classes`, `get_gym`, `get_place`, `find_events`, `find_camps`, `get_event`, `get_series`, `find_people`, `get_person`, `get_team`, `get_event_results`, `compare_people`, `find_content`, `search`, `read_page`).

If a client supports only stdio, bridge it with `npx mcp-remote https://bjj.space/mcp`.
