---
name: cross-platform-trend-radar
description: "This week's trend radar for your niche (TikTok, Reels, YouTube, Reddit), from public TikTok, Instagram, YouTube and Reddit data. Produces a short list of topics, formats and sounds rising in your niche this week, with the evidence from each platform and an 'act by' urgency. Use when the user asks for this or something close to it (typical users: social media managers, trend-jacking brand accounts, creators who post daily). Calls the Limecrawl API, about 5 credits a run."
---

# This week's trend radar for your niche (TikTok, Reels, YouTube, Reddit)

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A short list of topics, formats and sounds rising in your niche this week, with the evidence from each platform and an 'act by' urgency.

**For:** Social media managers, trend-jacking brand accounts, creators who post daily. **Data:** public TikTok, Instagram, YouTube and Reddit. **Cost:** about 5 credits a run; failed calls cost nothing.

## Ask the user first

- `niche` (niche): required
- `my_main_platform` (my main platform): required
- `region` (region): optional, default US

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `tiktok.search.suggestions` | `GET /v1/tiktok/search/suggestions` |
| `tiktok.search.keyword` | `GET /v1/tiktok/search/keyword` |
| `instagram.reels.search` | `GET /v1/instagram/reels/search` |
| `youtube.search` | `GET /v1/youtube/search` |
| `reddit.search` | `GET /v1/reddit/search` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Niche: <niche>. Region: <region>.
> 
> 1. tiktok.search.suggestions with query=<niche> and region=<region> (what people type right now).
> 2. tiktok.search.keyword with query=<niche> and region=<region> (no date or sort filter: TikTok refuses them in some regions, so filter and sort the results yourself): 1 page. Keep videos from the last 7 days (createTime) and rank them by likes (stats.diggCount). Count the sounds they use (music.title): a sound used by several of them is a rising sound.
> 3. instagram.reels.search with query=<niche>: 1 page. Use like_count and taken_at; reels older than 30 days are background, not trends.
> 4. youtube.search with query=<niche>, uploadDate=this_week, sortBy=popular, region=<region>: 1 page.
> 5. reddit.search with the niche in double quotes as the query (exact phrase), filter=posts, sort=top, timeframe=week: 1 page. Skip posts that are not about the niche.
> 6. Find themes that appear in at least 2 of these sources (same topic, same format, same sound or the same question). For each theme, list the evidence from each source with numbers (views, likes, upvotes, uses) and dates.
> 7. Output:
>    a) A table of up to 8 trends: trend | type (topic/format/sound/meme/question) | evidence (platform: example + number) | platforms seen on | momentum (new this week / growing / peaking) | act by (today / this week / evergreen).
>    b) For the top 3 trends: a 1-paragraph brief for a post we could publish within 48 hours on <my_main_platform>, with hook, format and sound if any.
>    c) One line on anything that looks big on one platform only (could be early).
> Do not call something a trend if only one post supports it.
> Budget rule: stay under 8 Limecrawl credits. Make only the calls listed; do not fetch extra pages unless I say so. If a call fails or returns nothing, say so in the output instead of guessing numbers.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
