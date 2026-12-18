---
name: reddit-pain-point-validator
description: "Validate a product idea from Reddit pain points, from public Reddit data. Produces a ranked markdown report of the problems people in your niche complain about, with verbatim quotes, permalinks and willingness-to-pay signals, plus a go/no-go verdict on your idea. Use when the user asks for this or something close to it (typical users: indie hackers and founders choosing what to build next). Calls the Limecrawl API, about 35 credits a run."
---

# Validate a product idea from Reddit pain points

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A ranked markdown report of the problems people in your niche complain about, with verbatim quotes, permalinks and willingness-to-pay signals, plus a go/no-go verdict on your idea.

**For:** Indie hackers and founders choosing what to build next. **Data:** public Reddit. **Cost:** about 35 credits a run; failed calls cost nothing.

## Ask the user first

- `niche` (niche): required
- `idea` (idea): required
- `job` (job): required
- `competitor` (competitor): required

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `reddit.search` | `GET /v1/reddit/search` |
| `reddit.subreddit.search` | `GET /v1/reddit/subreddits/search` |
| `reddit.post.comments.list` | `GET /v1/reddit/posts/comments` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl MCP tools: call describe_endpoint once for each endpoint id below before you use it, so you pass only valid argument values, then call_endpoint. Endpoint ids: reddit.search, reddit.subreddit.search, reddit.post.comments.list.
> 
> Goal: test whether people in <niche> have the problem my idea solves. Idea: <idea>.
> 1. Build 6 search phrases people use when they have this problem (e.g. "how do I <job>", "<competitor> alternative", "frustrated with <job>", "is there a tool for <job>"). Run reddit.search for each with sort=top and timeframe=year, 1 page each.
> 2. From the results, list the 3-5 subreddits that appear most. Run reddit.subreddit.search in each with my 2 strongest phrases, sort=top and timeframe=year.
> 3. Pick the 15 posts with the most comments that are really about the problem (skip memes, self-promotion and off-topic). For each, read 1 page of reddit.post.comments.list (sort=top).
> 4. Extract every distinct pain point. Cluster them into themes. For each theme give: a one-line statement, the number of posts and comments that mention it, 3 verbatim quotes with permalinks, the tools people say they use today, and willingness-to-pay signals (mentions of prices paid, 'I would pay', hiring someone, spreadsheets or manual workarounds).
> 5. Write ./research/<short-name>-pain-points.md with: summary, themes ranked by frequency x intensity, a table of existing solutions and their complaints, and a final section 'Verdict on <idea>' (build / reshape / drop, with the reasons). Never invent a quote: every quote must come from a response you received.
> Stop at 60 credits; tell me the total from usage.credits_charged.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
