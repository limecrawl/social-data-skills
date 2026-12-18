---
name: prospect-research-opener
description: "Research a prospect's public posts before you write to them, from public X, YouTube, TikTok, Instagram and link-in-bio pages data. Produces for each prospect: what they posted about in the last weeks, their recurring themes, one specific post to reference, and a 2-sentence personal opening line. Use when the user asks for this or something close to it (typical users: founders, sales and partnership people, agencies doing outreach). Calls the Limecrawl API, about 4 credits per prospect."
---

# Research a prospect's public posts before you write to them

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** For each prospect: what they posted about in the last weeks, their recurring themes, one specific post to reference, and a 2-sentence personal opening line.

**For:** Founders, sales and partnership people, agencies doing outreach. **Data:** public X, YouTube, TikTok, Instagram and link-in-bio pages. **Cost:** about 4 credits per prospect; failed calls cost nothing.

## Ask the user first

- `prospect_list` (prospect list): required
- `my_offer` (my offer): required
- `max_credits` (max credits): optional, default 8 credits

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `x.profile.posts.list` | `GET /v1/x/profiles/posts` |
| `youtube.channel.videos.list` | `GET /v1/youtube/channels/videos` |
| `tiktok.profile.videos.list` | `GET /v1/tiktok/profiles/videos` |
| `instagram.profile.posts.list` | `GET /v1/instagram/profiles/posts` |
| `linkpages.page.get` | `GET /v1/linkpages/pages` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Prospects (public creator or business accounts): <prospect_list> (name with X, YouTube, TikTok, Instagram handles or a Linktree or Link.me URL).
> For each one:
> 1. x.profile.posts.list with sort=latest (X shows about 5 recent posts for most accounts), then whichever they have: youtube.channel.videos.list sort=latest, tiktok.profile.videos.list, instagram.profile.posts.list. One page each.
> 2. If they have a Linktree or Link.me page, linkpages.page.get: what they sell or promote now.
> 3. Summarise their 3 recurring themes and pick one recent post worth mentioning (link).
> 4. Write a 2-sentence opener for <my_offer> that references that post concretely. No flattery, no claims about them I can't link.
> Use the Limecrawl MCP tools: describe_endpoint before the first call to each endpoint, call_endpoint to fetch, get_request if a call is still running. Keep the whole run under <max_credits> credits; stop and ask me before going over. End with one line: "What this run cost: N credits", the sum of usage.credits_charged.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
