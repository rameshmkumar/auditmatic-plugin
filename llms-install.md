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

Sign-in does not start on its own, and calling a tool does not start it. The user has to do this step:

1. Open **MCP Servers** in Cline, then the **Installed** tab.
2. Expand **auditmatic**. It says the server requires authentication.
3. Click **Authenticate** and approve access in the browser with your Auditmatic account.

The server uses OAuth, so no API key is needed. A free account is at https://auditmatic.app.

## 3. Check it works

Ask: "List my Auditmatic projects." The `list_projects` tool should answer. If there is no project yet, create one with your website's domain.

## What costs money

Site audits and Search Console reads use no credits. Keyword, backlink, rank and AI visibility lookups need a paid plan.
