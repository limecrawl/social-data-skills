---
name: repurpose-one-video-everywhere
description: "Repurpose one YouTube video into a week of shorts and posts, from public YouTube and TikTok data. Produces 5 timestamped clip picks with hooks and captions for TikTok, Reels and Shorts, plus an X thread and a LinkedIn post, chosen with the moments viewers mention in comments. Use when the user asks for this or something close to it (typical users: youTubers, podcasters, coaches and B2B founders with long-form content). Calls the Limecrawl API, about 5 credits a run."
---

# Repurpose one YouTube video into a week of shorts and posts

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** 5 timestamped clip picks with hooks and captions for TikTok, Reels and Shorts, plus an X thread and a LinkedIn post, chosen with the moments viewers mention in comments.

**For:** YouTubers, podcasters, coaches and B2B founders with long-form content. **Data:** public YouTube and TikTok. **Cost:** about 5 credits a run; failed calls cost nothing.

## Ask the user first

- `youtube_url` (youtube url): required
- `platforms` (platforms): optional, default TikTok, Instagram Reels, YouTube Shorts, X, LinkedIn

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `youtube.video.get` | `GET /v1/youtube/videos` |
| `youtube.video.transcript.get` | `GET /v1/youtube/videos/transcript` |
| `youtube.video.comments.list` | `GET /v1/youtube/videos/comments` |
| `tiktok.search.keyword` | `GET /v1/tiktok/search/keyword` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Video: <youtube_url>. Where I post: <platforms>.
> 
> 1. Call youtube.video.get for <youtube_url> (title, chapters, views, keywords).
> 2. Call youtube.video.transcript.get for <youtube_url> (each segment has startTimeText).
> 3. Call youtube.video.comments.list with order=top, 1 page. Note comments that quote a line or mention a timestamp, and the most-liked reactions.
> 4. Call tiktok.search.keyword with query = the video's main topic (2-4 words) (no date or sort filter: TikTok refuses them in some regions, so filter and sort the results yourself): 1 page. Keep videos from the last 30 days (createTime) and look at the most-liked, to see how this topic is packaged on short-form right now.
> 5. Pick 5 self-contained moments of 20-60 seconds. Prefer moments viewers mention in comments, strong opinions, numbers, a story with a payoff, or a step-by-step.
> 6. Output:
>    a) A table: clip # | start-end timestamp | why this moment (cite the comment or transcript line) | on-screen hook (under 10 words) | first spoken line | caption with 3 hashtags | best platform.
>    b) A note on how the top TikToks on this topic open, and which of my clips matches that style.
>    c) An X thread (6-8 posts) and a LinkedIn post (under 200 words) built from the transcript, quoting me accurately.
> Use only words that are in the transcript for quotes.
> Budget rule: stay under 8 Limecrawl credits. Make only the calls listed; do not fetch extra pages unless I say so. If a call fails or returns nothing, say so in the output instead of guessing numbers.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
