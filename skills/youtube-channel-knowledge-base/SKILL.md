---
name: youtube-channel-knowledge-base
description: "Turn a YouTube channel into a searchable markdown knowledge base (reusable script), from public YouTube data. Produces a script that pulls every new video's transcript from a YouTube channel into one markdown file per video plus a JSONL index, skipping videos it already has, ready for Claude, Obsidian or a vector store. Use when the user asks for this or something close to it (typical users: developers building RAG apps, Obsidian users, course and content researchers). Calls the Limecrawl API, about 50 credits, then about 3 a day."
---

# Turn a YouTube channel into a searchable markdown knowledge base (reusable script)

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A script that pulls every new video's transcript from a YouTube channel into one markdown file per video plus a JSONL index, skipping videos it already has, ready for Claude, Obsidian or a vector store.

**For:** Developers building RAG apps, Obsidian users, course and content researchers. **Data:** public YouTube. **Cost:** about 50 credits, then about 3 a day; failed calls cost nothing.

## Ask the user first

- `channel_handle` (channel handle): optional, default @mkbhd

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `youtube.channel.videos.list` | `GET /v1/youtube/channels/videos` |
| `youtube.video.transcript.get` | `GET /v1/youtube/videos/transcript` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Write a Python 3 script, kb_youtube.py, that builds a local knowledge base from YouTube channels. Use the REST API, not the MCP server, inside the script: base URL https://api.limecrawl.com, API key from the env var LIMECRAWL_API_KEY sent as the x-api-key header, arguments as query parameters. If a call answers 202, poll its status_url (free) honouring Retry-After until 200. Follow pagination.next_cursor by passing it as cursor. Send an Idempotency-Key header built from the endpoint + arguments + today's date so a retried run never pays twice. Log usage.credits_charged per call and print the run total at the end.
> 
> Endpoints: GET /v1/youtube/channels/videos (handle or channelId, sort=latest, cursor) and GET /v1/youtube/videos/transcript (url, language).
> Behaviour:
> - CLI: python kb_youtube.py --channel <channel_handle> [--max-videos 50] [--language en] [--out ./kb].
> - List the channel's videos newest first, page by page, until --max-videos or until it reaches a video already in ./kb/index.jsonl (incremental runs cost only the new videos).
> - For each new video, fetch the transcript. Write ./kb/<channel>/<video_id>-<slug-of-title>.md with YAML front matter (title, url, video_id, published: the list's publishedTimeText and the date fetched, duration: lengthSeconds, views: viewCountInt) and the transcript split into paragraphs with [mm:ss] timestamps (from each segment's startMs) every ~60 seconds, so a citation can link to url&t=Ns.
> - Append one line per video to ./kb/index.jsonl (id, title, url, published, path, word_count).
> - A video without captions: record it in the index with transcript: null and continue; a failed call costs nothing, so do not retry more than twice.
> - Use only the standard library plus requests. Add a README section with the run command and a sample cron line.
> Then run it once for <channel_handle> with --max-videos 5 and show me the files it wrote and the credits used. After that, read the 5 transcripts and give me a 10-bullet summary of the channel's recurring advice, each bullet citing a file and timestamp.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
