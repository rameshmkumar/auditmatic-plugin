# Auditmatic: SEO MCP server and skills

[Auditmatic](https://auditmatic.app) gives your AI agent real SEO data: site audits, keyword research, competitors, backlinks, rank tracking, AI visibility and Google Search Console. It is a hosted MCP server with 72 tools, plus 12 skills.

Server URL: `https://auditmatic.app/mcp` (Streamable HTTP, sign in with OAuth). A free account is enough to connect.

## Install

Claude Code, plugin with skills:

```
claude plugin marketplace add OWNER/REPO
claude plugin install auditmatic@auditmatic
```

Claude Code, server only:

```
claude mcp add --transport http auditmatic https://auditmatic.app/mcp
```

Codex:

```
codex mcp add auditmatic --url https://auditmatic.app/mcp
codex mcp login auditmatic
```

Gemini CLI:

```
gemini mcp add --transport http auditmatic https://auditmatic.app/mcp
```

Cursor (`mcp.json`):

```json
{ "mcpServers": { "auditmatic": { "url": "https://auditmatic.app/mcp" } } }
```

Windsurf (`~/.codeium/windsurf/mcp_config.json`):

```json
{ "mcpServers": { "auditmatic": { "serverUrl": "https://auditmatic.app/mcp" } } }
```

Claude, ChatGPT and the Gemini app: add a custom connector with the server URL.

## Ask for the job

- "Audit my website and tell me the three things to fix first."
- "Research keywords for my website and shortlist the best opportunities."
- "Which pages are close to ranking in Google Search Console?"

## Skills

The skills are in [`plugins/auditmatic/skills`](plugins/auditmatic/skills).

## Cost

Connecting is free. Site audits and Search Console reads use no credits. Keyword, backlink, ranking and AI answer lookups need a paid plan, from $5 a month. See [pricing](https://auditmatic.app/pricing).

[Setup guide](https://auditmatic.app/docs/agents) · [Tool reference](https://auditmatic.app/docs/mcp) · [Support](https://auditmatic.app/support)

Built on the open-source work of [OpenSEO](https://github.com/every-app/open-seo). MIT license.
