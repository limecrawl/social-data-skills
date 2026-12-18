---
name: viral-outlier-finder
description: "Find viral outliers in any niche (10x the creator's own median), from public TikTok, Instagram and YouTube data. Produces a ranked table of posts that got at least 10x their creator's own median views over the days you choose, from small accounts, each with its hook, format and angle in one line, plus the 3 patterns that repeat. Use when the user asks for this or something close to it (typical users: short-form creators, social media managers, UGC and content agencies). Calls the Limecrawl API, about 30 credits a run."
---

# Find viral outliers in any niche (10x the creator's own median)

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A ranked table of posts that got at least 10x their creator's own median views over the days you choose, from small accounts, each with its hook, format and angle in one line, plus the 3 patterns that repeat.

**For:** Short-form creators, social media managers, UGC and content agencies. **Data:** public TikTok, Instagram and YouTube. **Cost:** about 30 credits a run; failed calls cost nothing.

## Ask the user first

- `niche` (niche): required
- `region` (region): optional, default US
- `handles` (handles): optional
- `days` (days): optional, default 30
- `max_credits` (max credits): optional, default 60 credits

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `tiktok.search.users` | `GET /v1/tiktok/search/users` |
| `instagram.search` | `GET /v1/instagram/search` |
| `youtube.search` | `GET /v1/youtube/search` |
| `tiktok.profile.videos.list` | `GET /v1/tiktok/profiles/videos` |
| `instagram.profile.reels.list` | `GET /v1/instagram/profiles/reels` |
| `youtube.channel.videos.list` | `GET /v1/youtube/channels/videos` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> My niche is <niche>. Find viral outliers on TikTok, Instagram Reels and YouTube.
> 1. Find 8 creators per platform in this niche with 10K to 200K followers: tiktok.search.users with query "<niche>" and region=<region> (followers: user_info.follower_count), instagram.search with "<niche>" (follower_count_text), youtube.search with "<niche>" and type=channels (subscriberCount). If I give you handles (<handles>), use those instead.
> 2. For each creator, fetch their recent posts, 1 page each: tiktok.profile.videos.list with sort_by=latest and include_pinned=false, instagram.profile.reels.list with require_play_counts=true (skip reels with is_pinned true: often older posts pinned to the top), youtube.channel.videos.list with sort=latest. Keep only posts from the last <days> days (TikTok createTime, Instagram taken_at, YouTube publishedTimeText).
> 3. For each creator compute the median views over those posts. A post is an outlier when its views are at least 10x that median. Never compare across creators; follower count does not matter.
> 4. Table: platform, creator, median, post views, multiple (x), link, and one line each for hook, format and angle (e.g. 'question hook / talking head / saving-money angle').
> 5. Then list the hooks, formats or angles that appear in 2 or more outliers, and flag creators that broke out more than once (one hit on a tiny account can be luck).
> Use the Limecrawl MCP tools: describe_endpoint before the first call to each endpoint, call_endpoint to fetch, get_request if a call is still running. Keep the whole run under <max_credits> credits; stop and ask me before going over. End with one line: "What this run cost: N credits", the sum of usage.credits_charged.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
