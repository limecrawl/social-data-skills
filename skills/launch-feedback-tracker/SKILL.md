---
name: launch-feedback-tracker
description: "Collect and triage feedback from your launch posts across Reddit, X and Bluesky, from public Reddit, X and Bluesky data. Produces a triaged feedback board in markdown and CSV: bugs, feature requests, objections, praise for testimonials and unanswered questions, each linked to the comment, with draft replies for the unanswered ones. Use when the user asks for this or something close to it (typical users: indie hackers and founders the day after a launch). Calls the Limecrawl API, about 20 credits a run."
---

# Collect and triage feedback from your launch posts across Reddit, X and Bluesky

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A triaged feedback board in markdown and CSV: bugs, feature requests, objections, praise for testimonials and unanswered questions, each linked to the comment, with draft replies for the unanswered ones.

**For:** Indie hackers and founders the day after a launch. **Data:** public Reddit, X and Bluesky. **Cost:** about 20 credits a run; failed calls cost nothing.

## Ask the user first

- `reddit_urls` (reddit urls): required
- `x_urls` (x urls): required
- `bluesky_urls` (bluesky urls): required
- `product` (product): required
- `domain` (domain): required
- `my_handles` (my handles): required

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `reddit.post.get` | `GET /v1/reddit/posts` |
| `reddit.post.comments.list` | `GET /v1/reddit/posts/comments` |
| `x.post.get` | `GET /v1/x/posts` |
| `x.search` | `GET /v1/x/search` |
| `bluesky.post.get` | `GET /v1/bluesky/posts` |
| `bluesky.post.quotes.list` | `GET /v1/bluesky/posts/quotes` |
| `bluesky.search` | `GET /v1/bluesky/search` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl MCP tools: call describe_endpoint once for each endpoint id below before you use it, so you pass only valid argument values, then call_endpoint. Endpoint ids: reddit.post.get, reddit.post.comments.list, x.post.get, x.search, bluesky.post.get, bluesky.post.quotes.list, bluesky.search.
> 
> My launch posts: <reddit_urls>, <x_urls>, <bluesky_urls>. Product: <product>, site <domain>.
> 1. Reddit: reddit.post.get for each URL (score, upvote ratio, comment count), then reddit.post.comments.list with sort=top until there are no more pages (max 5 pages per post).
> 2. X: x.post.get for each URL (likes, reposts, quotes, views; X shows no replies without an account). x.search for "<domain>" and "<product>", 1 page each: it is a web search of x.com, not sorted by date, so keep only posts dated after the launch and expect few.
> 3. Bluesky: bluesky.post.get (the post and its direct replies) and bluesky.post.quotes.list for each URL; bluesky.search for "<domain>", sort=latest, 1 page.
> 4. Classify every piece of feedback: bug, feature_request, objection (price, trust, 'why not just use X'), confusion (the landing page did not explain it), praise, question. Mark whether I (handle <my_handles>) already replied.
> 5. Write ./launch/feedback-<date>.csv (platform, url, author, text, category, already_replied, likes) and ./launch/feedback-<date>.md with: engagement per channel, top 5 objections with counts, bugs as a checklist for GitHub issues, praise quotes I could use as testimonials (ask permission first), and draft replies for each unanswered question. Do not post anything.
> Report the credits used. Re-running tomorrow with the same URLs should only add new comments to the CSV.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
