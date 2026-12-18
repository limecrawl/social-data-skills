---
name: comment-goldmine-content-calendar
description: "Turn your competitors' comment sections into a 2-week content calendar, from public YouTube and TikTok data. Produces the questions, requests and objections viewers keep leaving under a competitor's best videos, grouped and counted, each turned into a scheduled video idea. Use when the user asks for this or something close to it (typical users: youTubers, TikTokers, educators and SaaS/brand social teams). Calls the Limecrawl API, about 14 credits a run."
---

# Turn your competitors' comment sections into a 2-week content calendar

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** The questions, requests and objections viewers keep leaving under a competitor's best videos, grouped and counted, each turned into a scheduled video idea.

**For:** YouTubers, TikTokers, educators and SaaS/brand social teams. **Data:** public YouTube and TikTok. **Cost:** about 14 credits a run; failed calls cost nothing.

## Ask the user first

- `youtube_handle` (youtube handle): required
- `tiktok_handle` (tiktok handle): required
- `my_niche` (my niche): required

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `youtube.channel.videos.list` | `GET /v1/youtube/channels/videos` |
| `youtube.video.comments.list` | `GET /v1/youtube/videos/comments` |
| `tiktok.profile.videos.list` | `GET /v1/tiktok/profiles/videos` |
| `tiktok.video.comments.list` | `GET /v1/tiktok/videos/comments` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Competitor on YouTube: <youtube_handle>. Competitor on TikTok: <tiktok_handle>. My niche: <my_niche>.
> 
> 1. Call youtube.channel.videos.list for <youtube_handle> with sort=popular (first page). Take the top 3 videos from the last 12 months (publishedTimeText).
> 2. For each of those 3, call youtube.video.comments.list with order=top for 2 pages (about 40 comments each).
> 3. Call tiktok.profile.videos.list for <tiktok_handle> with sort_by=popular (first page). Take the 3 most-viewed videos.
> 4. For each of those 3, call tiktok.video.comments.list for 2 pages (about 40 comments each).
> 5. From all comments, keep only: questions, requests ('do a video on ...', 'part 2'), objections or disagreements, and confusion ('I don't get ...'). Ignore praise and emojis.
> 6. Group them into themes. For each theme count the comments and sum their likes.
> 7. Output:
>    a) A table sorted by total likes: theme | type (question/request/objection/confusion) | comments | total likes | 2 verbatim quotes with platform | already answered by the competitor? (yes/no/partly, judged from the video titles).
>    b) A 2-week calendar (10 posting slots): day | platform | working title | hook under 12 words | which theme and quotes it answers.
> Use only real comments; never invent audience questions.
> Budget rule: stay under 20 Limecrawl credits. Make only the calls listed; do not fetch extra pages unless I say so. If a call fails or returns nothing, say so in the output instead of guessing numbers.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
