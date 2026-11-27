<div align="center">
  <img src="https://www.socialcrawl.dev/images/logo.png" alt="SocialCrawl" height="110">

  <h3>Social media data for AI agents and the apps you build</h3>
  <p>One API key for 95 platforms: TikTok, Instagram, YouTube, X, LinkedIn, Reddit and more.<br>802 endpoints, one response shape, a price on every call.</p>

  <a href="https://www.socialcrawl.dev/auth/register?utm_source=github&utm_medium=org-profile"><img src="https://img.shields.io/badge/Get_a_free_key-FFD400?style=for-the-badge" alt="Get a free key"></a>
  <a href="https://www.socialcrawl.dev/docs?utm_source=github&utm_medium=org-profile"><img src="https://img.shields.io/badge/Documentation-3C3201?style=for-the-badge" alt="Documentation"></a>
  <a href="https://github.com/socialcrawl/mcp"><img src="https://img.shields.io/badge/MCP_server-111111?style=for-the-badge" alt="MCP server"></a>
</div>

<br>

<div align="center">
  <a href="https://github.com/socialcrawl/mcp/stargazers"><img src="https://img.shields.io/github/stars/socialcrawl/mcp?style=social&label=mcp" alt="mcp stars"></a>
  <a href="https://www.npmjs.com/package/socialcrawl-mcp"><img src="https://img.shields.io/npm/dm/socialcrawl-mcp?label=npm%20downloads" alt="npm downloads"></a>
  <a href="https://github.com/socialcrawl/skills"><img src="https://img.shields.io/github/stars/socialcrawl/skills?style=social&label=skills" alt="skills stars"></a>
</div>

---

## Why SocialCrawl?

Agents that research a market, track competitors, find creators or watch a brand need what people post. Every platform hides it behind a different login, rate limit and JSON shape. SocialCrawl reads public posts, profiles, comments, transcripts, ads and search results from 95 platforms through one key, returns them in one shape, and tells you what each call cost before and after you make it.

New accounts get 100 free credits, with no card.

## What it does

| Job | What you get |
| --- | --- |
| **Search** | Posts by keyword on TikTok, X, Reddit, YouTube, Instagram, LinkedIn and more, with an optional topic filter that drops the off-topic rows |
| **Profiles and timelines** | An account's details and its posts, walked page by page under a credit cap you set |
| **Comments and replies** | Whole comment trees, with free labels for questions, complaints and sentiment |
| **Transcripts** | The words of a video on TikTok, YouTube, X and Instagram |
| **Ads** | Ad library reads by advertiser |
| **Breakouts** | Each post compared with its creator's own usual reach |

Every response carries `credits_used` and a `request_id`. A free quote tells you a call's price before you spend anything.

## Our ecosystem

### API
<a href="https://www.socialcrawl.dev/docs?utm_source=github&utm_medium=org-profile"><img align="right" src="https://img.shields.io/badge/API-FFD400?style=for-the-badge" alt="API"></a>

**[socialcrawl.dev](https://www.socialcrawl.dev)**: the hosted API. Get a key, then call `https://www.socialcrawl.dev/v1/<platform>/<resource>` with an `x-api-key` header.

<br clear="right"/>

### Workflows
<a href="https://github.com/socialcrawl/workflows"><img align="right" src="https://img.shields.io/github/stars/socialcrawl/workflows?style=for-the-badge&logo=github&label=Stars&color=3C3201" alt="Stars"></a>

**[socialcrawl/workflows](https://github.com/socialcrawl/workflows)**: agent skills that read social media for you and hand back a report with the raw data. What broke out this week on a topic, what TikTok, YouTube or Instagram rewards on a keyword, how two to five brands compare, what changed about a brand since last week, where a person or brand has accounts, and how a post is doing against its author's usual reach. Each post is measured against its own author's earlier posts, and every number links to the request behind it. Each skill is named `socialcrawl-<task>` and installs beside the API skill.

```bash
npx skills add socialcrawl/workflows
```

<br clear="right"/>

### CLI
<a href="https://github.com/socialcrawl/cli"><img align="right" src="https://img.shields.io/github/stars/socialcrawl/cli?style=for-the-badge&logo=github&label=Stars&color=3C3201" alt="Stars"></a>

**[socialcrawl/cli](https://github.com/socialcrawl/cli)**: the `socialcrawl` command the workflow skills run. `init` sets your key and installs the skills into Claude Code, Cursor, Codex and the other agents it finds. Then run any workflow from your agent in plain words, or from a terminal.

```bash
npx -y socialcrawl@latest init
```

<br clear="right"/>

### MCP server
<a href="https://github.com/socialcrawl/mcp"><img align="right" src="https://img.shields.io/github/stars/socialcrawl/mcp?style=for-the-badge&logo=github&label=Stars&color=3C3201" alt="Stars"></a>

**[socialcrawl/mcp](https://github.com/socialcrawl/mcp)**: SocialCrawl in Claude Desktop, Claude Code, Cursor, Windsurf, VS Code and any MCP client.

```bash
npx -y socialcrawl-mcp
```

<br clear="right"/>

### API skill
<a href="https://github.com/socialcrawl/skills"><img align="right" src="https://img.shields.io/github/stars/socialcrawl/skills?style=for-the-badge&logo=github&label=Stars&color=3C3201" alt="Stars"></a>

**[socialcrawl/skills](https://github.com/socialcrawl/skills)**: the `socialcrawl` skill. It teaches Claude Code, Cursor, Codex and 40 other agents every endpoint and its price, for one API call at a time.

```bash
npx skills add socialcrawl/skills
```

<br clear="right"/>

## Who builds with SocialCrawl

- **Agent builders** who need live social context: research agents, creator search, social listening, competitor tracking.
- **Founders and marketers** who want to know what breaks out in their niche and why, from the posts themselves.
- **Data teams** who want one contract for many platforms instead of a scraper per site.

## Support

- Documentation: [socialcrawl.dev/docs](https://www.socialcrawl.dev/docs)
- Email: [socialcrawl@ridio.io](mailto:socialcrawl@ridio.io)
- Bugs and requests: open an issue in the repository it concerns.
