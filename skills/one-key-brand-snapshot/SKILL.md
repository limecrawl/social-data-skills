---
name: one-key-brand-snapshot
description: "Your agent can now read TikTok, Instagram, YouTube, Reddit and X with one key, from public TikTok, Instagram, YouTube, X and Reddit data. Produces a one-page snapshot of any brand or creator across 5 platforms in one prompt: audience size per platform, engagement and the best recent post on X, and what Reddit said about them this week. Use when the user asks for this or something close to it (typical users: agent builders and developers trying Limecrawl for the first time). Calls the Limecrawl API, about 7 credits a run."
---

# Your agent can now read TikTok, Instagram, YouTube, Reddit and X with one key

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A one-page snapshot of any brand or creator across 5 platforms in one prompt: audience size per platform, engagement and the best recent post on X, and what Reddit said about them this week.

**For:** Agent builders and developers trying Limecrawl for the first time. **Data:** public TikTok, Instagram, YouTube, X and Reddit. **Cost:** about 7 credits a run; failed calls cost nothing.

## Ask the user first

- `brand` (brand): required
- `tiktok_handle` (tiktok handle): required
- `instagram_handle` (instagram handle): required
- `youtube_handle` (youtube handle): required
- `x_handle` (x handle): required
- `max_credits` (max credits): optional, default 14 credits

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `tiktok.profile.get` | `GET /v1/tiktok/profiles` |
| `instagram.profile.get` | `GET /v1/instagram/profiles` |
| `youtube.channel.get` | `GET /v1/youtube/channels` |
| `x.profile.full` | `GET /v1/x/profiles/full` |
| `reddit.search` | `GET /v1/reddit/search` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Build a cross-platform snapshot of <brand> (TikTok @<tiktok_handle>, Instagram @<instagram_handle>, YouTube @<youtube_handle>, X @<x_handle>).
> 1. tiktok.profile.get, instagram.profile.get, youtube.channel.get: followers, posts and bio on each.
> 2. x.profile.full: use its computed block (avg_views, avg_engagement_rate, top_post). posts_per_week is measured over cadence_window_days: when that window is under 7 days, say the cadence is unknown.
> 3. reddit.search with query="<brand>", sort=new, timeframe=week: what people said about them, with links.
> 4. One table (platform, followers, posts, and X's top post) and 3 sentences: where they are strongest, where they are absent, what Reddit thinks.
> If a handle is unknown, find it with tiktok.search.users, instagram.search or youtube.search first.
> Use the Limecrawl MCP tools: describe_endpoint before the first call to each endpoint, call_endpoint to fetch, get_request if a call is still running. Keep the whole run under <max_credits> credits; stop and ask me before going over. End with one line: "What this run cost: N credits", the sum of usage.credits_charged.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
