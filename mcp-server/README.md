# rewind-mcp-server

[![CI](https://github.com/pdugan20/rewind/actions/workflows/mcp-server.yml/badge.svg)](https://github.com/pdugan20/rewind/actions/workflows/mcp-server.yml)
[![npm version](https://img.shields.io/npm/v/rewind-mcp-server?logo=npm)](https://www.npmjs.com/package/rewind-mcp-server)
[![docs](https://img.shields.io/badge/docs-Rewind-blue)](https://dinakar-rewind.docs.pageloop.app/mcp/overview)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?logo=opensourceinitiative&logoColor=white)](https://opensource.org/licenses/MIT)

MCP server for the [Rewind](https://dinakar-rewind.docs.pageloop.app) personal data API. Gives AI assistants access to your listening, running, watching, collecting, reading, places, and event-attendance data.

Full reference: [Rewind docs](https://dinakar-rewind.docs.pageloop.app/mcp/overview).

## Setup

### Desktop apps

Add to your MCP client config (Claude Desktop, ChatGPT, Gemini, etc.):

```json
{
  "mcpServers": {
    "rewind": {
      "command": "npx",
      "args": ["-y", "rewind-mcp-server"],
      "env": {
        "REWIND_API_KEY": "rw_live_your_key_here"
      }
    }
  }
}
```

### Mobile and web

Add as a remote integration in your client's settings:

- **URL**: `https://mcp.dinakartumu.com/mcp`
- **Authorization**: `Bearer rw_live_your_key_here`

<details>
<summary>Claude Code</summary>

```bash
claude mcp add rewind -- npx -y rewind-mcp-server
```

</details>

Requires a [Rewind API key](https://dinakar-rewind.docs.pageloop.app/authentication). Set `REWIND_API_URL` to `https://rewind.dinakartumu.com`.

## Tools

Rewind exposes two general-purpose SQL primitives plus a small set of rich, card-rendering tools. For most questions, call `get_schema` then `query_rewind` with a SELECT.

| Category               | Tools                                                                                                       |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| **SQL (any question)** | `get_schema` (annotated tables + conventions), `query_rewind` (read-only SELECT against the whole database) |
| **Listening**          | `get_now_playing`, `get_top_artists`, `get_top_albums`, `get_top_tracks`, `get_artist_details`              |
| **Watching**           | `get_recent_watches`                                                                                        |
| **Reading**            | `get_recent_reads`, `get_article` (full body, cached even for paywalled sources)                            |
| **Attending**          | `get_attended_season`, `get_attended_event`, `get_attended_player`                                          |
| **Cross-domain**       | `search` (keyword/semantic/hybrid), `semantic_search` (reading), `get_health`                               |

The SQL tools cover running, collecting, places, feeds, and any ad-hoc or cross-domain question — join watches to check-ins, rank sources by article count, compute streaks. `query_rewind` is read-only: writes, DDL, multi-statement input, and secret tables (API keys, OAuth tokens) are rejected server-side, and a LIMIT is applied automatically.

The specialized tools return images, click-through resource links, and structured JSON; pass `include_images: false` to keep responses compact.

On clients that support [MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/) (Claude Desktop, Claude web, VS Code Copilot, Goose), `get_recent_watches`, `get_recent_reads`, `get_article`, `get_artist_details`, `get_top_albums`, `get_top_artists`, `get_top_tracks`, `get_attended_season`, `get_attended_event`, and `get_attended_player` render interactive cards inline; other clients see the standard text + image response.

## Example queries

- "What albums have I been listening to the most recently?"
- "Compare my mile splits from this month vs last month"
- "When was the last time I watched a film by Wes Anderson?"
- "What Beastie Boys records are missing from my vinyl collection?"
- "How many articles did I read last year and stack-rank the top 10 sources"
- "Can you give me a quick summary of everything I did last week?"

## Prompts

Slash-command prompts that orchestrate multiple tools: `weekly-summary`, `year-in-review`, `compare-periods`, `letterboxd-review-draft`, `training-report`, `film-diet`, `find-article`. See the [docs](https://dinakar-rewind.docs.pageloop.app/mcp/overview) for argument shapes.

## Authentication

Desktop apps use the `REWIND_API_KEY` env var passed to the server process; the server uses it as a Bearer token to the Rewind API.

Mobile and web clients connect to `mcp.dinakartumu.com` and authenticate via OAuth 2.1 with GitHub as the identity provider (1h access tokens, 90d refresh, PKCE S256).

The server is **read-only**. No write or admin operations are exposed.

## Privacy and support

- [Documentation](https://dinakar-rewind.docs.pageloop.app/mcp/overview)
- [Report an issue](https://github.com/pdugan20/rewind/issues)
