---
name: daily-niche-digest-job
description: "Daily niche digest from Reddit, YouTube and Bluesky (scheduled job), from public Reddit, YouTube and Bluesky data. Produces a scheduled job that each morning writes digests/<date>.md: the top Reddit threads, new YouTube videos (summarized from transcripts) and Bluesky posts about your topic, de-duplicated against previous days. Use when the user asks for this or something close to it (typical users: builders who follow a fast-moving niche (AI agents, local LLMs, indie SaaS) and want one morning read). Calls the Limecrawl API, about 13 credits a day."
---

# Daily niche digest from Reddit, YouTube and Bluesky (scheduled job)

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A scheduled job that each morning writes digests/<date>.md: the top Reddit threads, new YouTube videos (summarized from transcripts) and Bluesky posts about your topic, de-duplicated against previous days.

**For:** Builders who follow a fast-moving niche (AI agents, local LLMs, indie SaaS) and want one morning read. **Data:** public Reddit, YouTube and Bluesky. **Cost:** about 13 credits a day; failed calls cost nothing.

## Ask the user first

- `topic` (topic): required
- `subreddits` (subreddits): required
- `min_score` (min score): required

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `reddit.subreddit.posts.list` | `GET /v1/reddit/subreddits/posts` |
| `reddit.post.comments.list` | `GET /v1/reddit/posts/comments` |
| `youtube.search` | `GET /v1/youtube/search` |
| `youtube.video.transcript.get` | `GET /v1/youtube/videos/transcript` |
| `bluesky.search` | `GET /v1/bluesky/search` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Build a daily digest job for the topic <topic>. Two parts:
> A) fetch_digest.py (Python, requests only). Use the REST API, not the MCP server, inside the script: base URL https://api.limecrawl.com, API key from the env var LIMECRAWL_API_KEY sent as the x-api-key header, arguments as query parameters. If a call answers 202, poll its status_url (free) honouring Retry-After until 200. Follow pagination.next_cursor by passing it as cursor. Send an Idempotency-Key header built from the endpoint + arguments + today's date so a retried run never pays twice. Log usage.credits_charged per call and print the run total at the end.
>    - Reddit: GET /v1/reddit/subreddits/posts for each subreddit in <subreddits> with sort=top and timeframe=day, 1 page each; keep posts with score >= <min_score>. For the top 3 posts overall, GET /v1/reddit/posts/comments (sort=top, 1 page).
>    - YouTube: GET /v1/youtube/search with query=<topic> and uploadDate=today, 1 page; for the 3 most-viewed videos (viewCountInt) GET /v1/youtube/videos/transcript.
>    - Bluesky: GET /v1/bluesky/search with query=<topic> and sort=top, 1 page.
>    - Skip any item whose URL is in seen.json (keep 30 days of URLs). Write raw/<date>.json.
> B) A digest prompt digest.md for `claude -p` that reads raw/<date>.json and writes digests/<date>.md: 'Top 5 things that happened', then sections per source with one-line summaries and links, then 'Worth trying today' (tools, repos, techniques named in the content). Video summaries come only from the transcript text.
> Then give me: (1) a crontab line and a macOS launchd plist that run both steps at 07:00 local time, (2) a GitHub Actions workflow alternative with LIMECRAWL_API_KEY and ANTHROPIC_API_KEY as secrets. Run part A once now and show me the credits used.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
