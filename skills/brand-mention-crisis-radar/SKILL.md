---
name: brand-mention-crisis-radar
description: "Daily brand-mention and crisis radar, from public Reddit, Threads, Bluesky, TikTok, YouTube and web search data. Produces a daily triage of new mentions of your brand across Reddit, Threads, Bluesky, TikTok, YouTube and the news with a green/amber/red crisis level and suggested responses. Use when the user asks for this or something close to it (typical users: PR and brand teams, community managers, founders). Calls the Limecrawl API, about 15 credits a day."
---

# Daily brand-mention and crisis radar

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A daily triage of new mentions of your brand across Reddit, Threads, Bluesky, TikTok, YouTube and the news with a green/amber/red crisis level and suggested responses.

**For:** PR and brand teams, community managers, founders. **Data:** public Reddit, Threads, Bluesky, TikTok, YouTube and web search. **Cost:** about 15 credits a day; failed calls cost nothing.

## Ask the user first

- `brand` (brand): required
- `product_names` (product names): required
- `founder_name` (founder name): required

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `reddit.search` | `GET /v1/reddit/search` |
| `threads.search` | `GET /v1/threads/search` |
| `bluesky.search` | `GET /v1/bluesky/search` |
| `tiktok.search.keyword` | `GET /v1/tiktok/search/keyword` |
| `youtube.search` | `GET /v1/youtube/search` |
| `web.news` | `GET /v1/web/news` |
| `reddit.post.comments.list` | `GET /v1/reddit/posts/comments` |
| `tiktok.video.comments.list` | `GET /v1/tiktok/videos/comments` |
| `youtube.video.comments.list` | `GET /v1/youtube/videos/comments` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Brand: <brand>. Also watch: <product_names>, <founder_name>. Risk words: refund, scam, lawsuit, recall, broken, allergic, rash, fake, boycott, sick, never again.
> Check mentions from the last 24 hours. Search <brand> in every step; also search <product_names> and <founder_name> in steps 1 and 6.
> 1. reddit.search with sort=new and timeframe=day, once with filter=posts and once with filter=comments; keep comments whose created_at_iso is in the last 24 hours.
> 2. threads.search with sort=recent.
> 3. bluesky.search with sort=latest.
> 4. tiktok.search.keyword (no date or sort filter: TikTok refuses them in some regions, so filter and sort the results yourself): keep videos whose createTime is in the last 48 hours.
> 5. youtube.search with uploadDate=today.
> 6. web.news with period=1d: press coverage.
> Then:
> - For any post with unusual engagement (much higher likes/comments/views than the others) or containing a risk word, read its comments (reddit.post.comments.list, tiktok.video.comments.list or youtube.video.comments.list, 1 page) to see whether the crowd agrees.
> Output:
>  a) Crisis level GREEN / AMBER / RED with the reason. RED = the same complaint appears on 2+ platforms, or one post with risk words is gaining fast.
>  b) Table: platform | link | author | time | engagement | sentiment | risk words | issue cluster.
>  c) Clusters: the same issue described by different people, counted.
>  d) For each AMBER/RED item: a suggested reply in our brand voice and the team that should own it (support, product, legal, founder).
>  e) Positive mentions worth reposting or thanking.
> Keep a short 'baseline' line (mention counts per platform) so I can compare tomorrow. X is not covered: its search is not sorted by date.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
