---
name: influencer-sourcing
description: "Build an influencer shortlist in 11 minutes: median views per follower, from public TikTok and Instagram data. Produces a ranked shortlist of 15 creators in your niche with followers, median views, median views / followers (real reach), posting cadence and, for the top 5 on TikTok, where their followers are. Use when the user asks for this or something close to it (typical users: brands and agencies sourcing creators; n8n and automation builders). Calls the Limecrawl API, about 45 credits a run."
---

# Build an influencer shortlist in 11 minutes: median views per follower

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A ranked shortlist of 15 creators in your niche with followers, median views, median views / followers (real reach), posting cadence and, for the top 5 on TikTok, where their followers are.

**For:** Brands and agencies sourcing creators; n8n and automation builders. **Data:** public TikTok and Instagram. **Cost:** about 45 credits a run; failed calls cost nothing.

## Ask the user first

- `brand` (brand): required
- `niche` (niche): required
- `min_followers` (min followers): required
- `max_followers` (max followers): required
- `min_share` (min share): required
- `country` (country): optional, default US
- `max_credits` (max credits): optional, default 90 credits

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `tiktok.search.users` | `GET /v1/tiktok/search/users` |
| `instagram.search` | `GET /v1/instagram/search` |
| `instagram.profile.get` | `GET /v1/instagram/profiles` |
| `tiktok.profile.videos.list` | `GET /v1/tiktok/profiles/videos` |
| `instagram.profile.reels.list` | `GET /v1/instagram/profiles/reels` |
| `tiktok.audience.get` | `GET /v1/tiktok/audience` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Find creators for <brand> in <niche>, <min_followers>-<max_followers> followers, audience in <country>.
> 1. tiktok.search.users with query "<niche>" and region=<country> when it is one of its allowed regions (else US), and instagram.search with "<niche>": 2 pages each. Drop accounts outside the follower range (TikTok user_info.follower_count; Instagram follower_count_text, or instagram.profile.get when it is missing).
> 2. For each candidate: tiktok.profile.videos.list with include_pinned=false (1 page) or instagram.profile.reels.list with require_play_counts=true (1 page; skip reels with is_pinned true). Compute median views over the last 12 posts, median views / followers, and posts per week from the post dates.
> 3. For the top 5 TikTok creators call tiktok.audience.get (4 credits each): the percentage of audienceLocations with countryCode <country>; drop those under <min_share>%. Instagram has no audience data: say so.
> 4. Table sorted by median views / followers: handle, platform, followers, median views, ratio, posts per week, top post link, audience share in <country>.
> Use the Limecrawl MCP tools: describe_endpoint before the first call to each endpoint, call_endpoint to fetch, get_request if a call is still running. Keep the whole run under <max_credits> credits; stop and ask me before going over. End with one line: "What this run cost: N credits", the sum of usage.credits_charged.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
