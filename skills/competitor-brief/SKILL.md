---
name: competitor-brief
description: "Competitor content brief in one prompt, from public X, TikTok, Instagram, YouTube, link-in-bio pages and Meta Ad Library data. Produces one brief per competitor: reach per platform, posting cadence, engagement, top 3 posts, where their link-in-bio sends traffic, and whether they run Meta ads, with 3 openings to exploit. Use when the user asks for this or something close to it (typical users: agencies pitching a client, brand marketers, founders sizing up a rival). Calls the Limecrawl API, about 8 credits per competitor."
---

# Competitor content brief in one prompt

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** One brief per competitor: reach per platform, posting cadence, engagement, top 3 posts, where their link-in-bio sends traffic, and whether they run Meta ads, with 3 openings to exploit.

**For:** Agencies pitching a client, brand marketers, founders sizing up a rival. **Data:** public X, TikTok, Instagram, YouTube, link-in-bio pages and Meta Ad Library. **Cost:** about 8 credits per competitor; failed calls cost nothing.

## Ask the user first

- `competitor` (competitor): required
- `tiktok` (tiktok): required
- `instagram` (instagram): required
- `youtube` (youtube): required
- `x` (x): required
- `linkinbio_url` (linkinbio url): required
- `max_credits` (max credits): optional, default 16 credits

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `x.profile.full` | `GET /v1/x/profiles/full` |
| `tiktok.profile.videos.list` | `GET /v1/tiktok/profiles/videos` |
| `instagram.profile.reels.list` | `GET /v1/instagram/profiles/reels` |
| `youtube.channel.videos.list` | `GET /v1/youtube/channels/videos` |
| `linkpages.page.get` | `GET /v1/linkpages/pages` |
| `facebook.adlibrary.companies.search` | `GET /v1/facebook/adlibrary/search/companies` |
| `facebook.adlibrary.company.ads.list` | `GET /v1/facebook/adlibrary/company/ads` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Competitor: <competitor> (handles: TikTok @<tiktok>, Instagram @<instagram>, YouTube @<youtube>, X @<x>, Linktree or Link.me page <linkinbio_url>).
> 1. x.profile.full (computed metrics; posts_per_week only when cadence_window_days is 7 or more), tiktok.profile.videos.list sort_by=popular (1 page), instagram.profile.reels.list require_play_counts=true (1 page; skip reels with is_pinned true), youtube.channel.videos.list sort=popular (1 page).
> 2. linkpages.page.get on their link-in-bio: list every link and what it sells.
> 3. facebook.adlibrary.companies.search with query=<competitor>, then facebook.adlibrary.company.ads.list with its pageId and status=ACTIVE (1 page): are they running ads, since when (start_date_string), which offer.
> 4. Brief: per platform reach, posts per week, median views, top 3 posts with links and why they worked; funnel (bio links, ad offers); 3 gaps I can exploit.
> Use the Limecrawl MCP tools: describe_endpoint before the first call to each endpoint, call_endpoint to fetch, get_request if a call is still running. Keep the whole run under <max_credits> credits; stop and ask me before going over. End with one line: "What this run cost: N credits", the sum of usage.credits_charged.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
