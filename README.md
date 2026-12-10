<div align="center">

<a href="https://auditmatic.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/logo-dark.svg">
    <img alt="Auditmatic" src=".github/assets/logo-light.svg" width="120">
  </picture>
</a>

# Auditmatic

**SEO your AI agent can run.** A hosted SEO MCP server with 70 tools and 13 skills.

[![MCP Registry](https://img.shields.io/badge/MCP_Registry-app.auditmatic%2Fseo-5B4BE8?style=flat-square)](https://registry.modelcontextprotocol.io/v0/servers?search=app.auditmatic/seo)
[![Tools](https://img.shields.io/badge/tools-70-0875F9?style=flat-square)](https://auditmatic.app/docs/mcp)
[![Skills](https://img.shields.io/badge/skills-13-7837EE?style=flat-square)](plugins/auditmatic/skills)
[![License](https://img.shields.io/badge/license-MIT-2EA44F?style=flat-square)](LICENSE)

[**Website**](https://auditmatic.app) · [**Free site audit**](https://auditmatic.app) · [**Setup guide**](https://auditmatic.app/docs/agents) · [**Tool reference**](https://auditmatic.app/docs/mcp) · [**Pricing**](https://auditmatic.app/pricing)

[![Add to Cursor](https://img.shields.io/badge/Add_to_Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)](https://cursor.com/en/install-mcp?name=auditmatic&config=eyJ1cmwiOiJodHRwczovL2F1ZGl0bWF0aWMuYXBwL21jcCJ9)
[![Add to VS Code](https://img.shields.io/badge/Add_to_VS_Code-0078D4?style=for-the-badge)](https://insiders.vscode.dev/redirect/mcp/install?name=auditmatic&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fauditmatic.app%2Fmcp%22%7D)

### Works with your AI agent

![Claude](https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claudecode&logoColor=white)
![ChatGPT](https://img.shields.io/badge/ChatGPT-10A37F?style=for-the-badge)
![Codex](https://img.shields.io/badge/Codex-412991?style=for-the-badge)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=for-the-badge&logo=cursor&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)
![GitHub Copilot](https://img.shields.io/badge/Copilot-24292F?style=for-the-badge&logo=githubcopilot&logoColor=white)
![Windsurf](https://img.shields.io/badge/Windsurf-0B100F?style=for-the-badge&logo=windsurf&logoColor=white)

</div>

---

## What your agent can do

| | |
|---|---|
| 🔍 **Site audits** | Crawl a site, list what to fix first, and fix it in your code |
| 🔑 **Keyword research** | Volume, difficulty, intent and live results |
| 🏁 **Competitors and backlinks** | See what they rank for and who links to them |
| 📈 **Rank tracking** | Track keywords, including local map grids |
| 🤖 **AI visibility** | Check whether ChatGPT, Gemini and AI Overviews mention you |
| 📊 **Search Console** | Read your real clicks, impressions and indexing status |
| 📝 **Reports** | Write a shareable report from the findings |

## Install

Server URL: `https://auditmatic.app/mcp` (Streamable HTTP, sign in with OAuth).

<details open>
<summary><b>Claude Code</b></summary>

With the skills:

```
claude plugin marketplace add rameshmkumar/auditmatic-plugin
claude plugin install auditmatic@auditmatic
```

Server only:

```
claude mcp add --transport http auditmatic https://auditmatic.app/mcp
```
</details>

<details>
<summary><b>Codex</b></summary>

```
codex mcp add auditmatic --url https://auditmatic.app/mcp
codex mcp login auditmatic
```
</details>

<details>
<summary><b>Cursor</b></summary>

Use the **Add to Cursor** button above, or add this to `mcp.json`:

```json
{ "mcpServers": { "auditmatic": { "url": "https://auditmatic.app/mcp" } } }
```
</details>

<details>
<summary><b>VS Code and GitHub Copilot</b></summary>

Use the **Add to VS Code** button above, or run:

```
code --add-mcp '{"name":"auditmatic","type":"http","url":"https://auditmatic.app/mcp"}'
```
</details>

<details>
<summary><b>Gemini CLI</b></summary>

```
gemini mcp add --transport http auditmatic https://auditmatic.app/mcp
```
</details>

<details>
<summary><b>Windsurf</b></summary>

Add this to `~/.codeium/windsurf/mcp_config.json`:

```json
{ "mcpServers": { "auditmatic": { "serverUrl": "https://auditmatic.app/mcp" } } }
```
</details>

<details>
<summary><b>Claude, ChatGPT and the Gemini app</b></summary>

Add a custom connector with the server URL.
</details>

## Try asking

```
Audit my website and tell me the three things to fix first.
Fix the SEO issues on my website in this repo, then re-check the score.
Research keywords for my website and shortlist the best opportunities.
Which pages are close to ranking in Google Search Console?
```

## Skills

[Audit and fix](plugins/auditmatic/skills/auditmatic-audit-fix) · [SEO audit](plugins/auditmatic/skills/auditmatic-seo-audit) · [Keyword research](plugins/auditmatic/skills/auditmatic-keyword-research) · [Keyword clustering](plugins/auditmatic/skills/auditmatic-keyword-clustering) · [Competitor analysis](plugins/auditmatic/skills/auditmatic-competitor-analysis) · [Competitive landscape](plugins/auditmatic/skills/auditmatic-competitive-landscape) · [Link prospecting](plugins/auditmatic/skills/auditmatic-link-prospecting) · [Local SEO](plugins/auditmatic/skills/auditmatic-local-seo) · [AI visibility audit](plugins/auditmatic/skills/auditmatic-ai-visibility-audit) · [AI prompt research](plugins/auditmatic/skills/auditmatic-ai-prompt-research) · [SEO report](plugins/auditmatic/skills/auditmatic-seo-report) · [SEO coach](plugins/auditmatic/skills/auditmatic-seo-coach) · [Project setup](plugins/auditmatic/skills/auditmatic-seo-project-setup)

## Cost

Connecting is free. Site audits and Search Console reads use no credits. Keyword, backlink, ranking and AI answer lookups need a paid plan, from $5 a month.

---

<div align="center">

If Auditmatic helps you, star the repo ⭐

[Support](https://auditmatic.app/support) · Built on the open-source work of [OpenSEO](https://github.com/every-app/open-seo) · MIT

</div>
