# Installing Auditmatic in Cline

Auditmatic is a hosted (remote) MCP server. There is nothing to clone, build or run, and no environment variables.

## 1. Add the server

Open Cline's MCP settings file (`cline_mcp_settings.json`: MCP Servers, then Configure) and add this entry inside `mcpServers`. Keep any servers already there.

```json
{
  "mcpServers": {
    "auditmatic": {
      "type": "streamableHttp",
      "url": "https://auditmatic.app/mcp"
    }
  }
}
```

## 2. Sign in

The server uses OAuth. When Cline asks you to authenticate, approve it in the browser with your Auditmatic account. A free account is at https://auditmatic.app. No API key is needed.

## 3. Check it works

Ask: "List my Auditmatic projects." The `list_projects` tool should answer. If there is no project yet, create one with your website's domain.

## What costs money

Site audits and Search Console reads use no credits. Keyword, backlink, rank and AI visibility lookups need a paid plan.
