---
name: niche-hook-swipe-file
description: "Build a hook swipe file from the last 30 days' top videos in your niche, from public TikTok data. Produces the real spoken opening lines of the 15 most-viewed videos in your niche from the last 30 days, tagged by hook type, plus 10 fill-in-the-blank templates. Use when the user asks for this or something close to it (typical users: creators, scriptwriters, UGC creators, short-form editors). Calls the Limecrawl API, about 17 credits a run."
---

# Build a hook swipe file from the last 30 days' top videos in your niche

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** The real spoken opening lines of the 15 most-viewed videos in your niche from the last 30 days, tagged by hook type, plus 10 fill-in-the-blank templates.

**For:** Creators, scriptwriters, UGC creators, short-form editors. **Data:** public TikTok. **Cost:** about 17 credits a run; failed calls cost nothing.

## Ask the user first

- `niche` (niche): required
- `my_offer` (my offer): required
- `region` (region): optional, default US

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `tiktok.search.keyword` | `GET /v1/tiktok/search/keyword` |
| `tiktok.video.transcript.get` | `GET /v1/tiktok/videos/transcript` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Niche keyword: <niche>. Region: <region>. What I sell or teach: <my_offer>.
> 
> 1. Call tiktok.search.keyword with query=<niche> and region=<region> (no date or sort filter: TikTok refuses them in some regions, so filter and sort the results yourself). Fetch 2 pages (about 60 videos).
> 2. Keep videos posted in the last 30 days (createTime). Drop duplicates and videos under 10,000 views (stats.playCount). Sort by views and keep the top 15.
> 3. For each of the 15, call tiktok.video.transcript.get. The hook is the spoken words of the first ~3 seconds: the transcript_with_timestamp segments that start before 3 seconds (at most ~15 words). If transcript is null, use the caption (desc) and mark it.
> 4. Classify each hook as one of: curiosity gap, contrarian/myth-bust, result-first, demonstration, list/number, storytime, direct call-out ('If you are a ...'), question.
> 5. Output:
>    a) A table: # | hook (verbatim) | hook type | words in hook | views | likes | creator | video URL.
>    b) A count of hook types, with the median views for each type.
>    c) 10 fill-in-the-blank hook templates built from the best-performing structures (for example '7 things nobody tells you about ____'), each followed by one example written for <my_offer>. Keep each under 12 words. Copy structures, never the exact wording.
> Budget rule: stay under 20 Limecrawl credits. Make only the calls listed; do not fetch extra pages unless I say so. If a call fails or returns nothing, say so in the output instead of guessing numbers.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
