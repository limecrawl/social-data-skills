---
name: tiktok-top-ads-creative-board
description: "TikTok top-ads creative board for your product, from public TikTok data. Produces a ranked inspiration board of the best-performing TikTok ads in your markets for products like yours, with a breakdown of hook, format and why it works, ready to brief creators. Use when the user asks for this or something close to it (typical users: creative strategists, UGC producers, media buyers running TikTok). Calls the Limecrawl API, about 4 credits a run."
---

# TikTok top-ads creative board for your product

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A ranked inspiration board of the best-performing TikTok ads in your markets for products like yours, with a breakdown of hook, format and why it works, ready to brief creators.

**For:** Creative strategists, UGC producers, media buyers running TikTok. **Data:** public TikTok. **Cost:** about 4 credits a run; failed calls cost nothing.

## Ask the user first

- `product` (product): required
- `country_codes` (country codes): optional, default US, GB
- `period` (period): optional, default 30

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `tiktok.ads.top.list` | `GET /v1/tiktok/ads/top` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Markets: <country_codes>. Period: the last <period> days (7, 30 or 180). My product: <product>.
> 1. For each market, call tiktok.ads.top.list with country=<the market>, period=<period> and order_by=ctr, then again with order_by=like (up to 20 ads each).
> 2. Keep the ads whose title (ad_title) or brand_name is about products like <product>. brand_name is often empty and industry_key is a code, so judge from the title. If fewer than 8 remain, keep the 8 nearest.
> 3. Output a creative board as a table: rank | brand | market | objective (objective_key) | CTR | likes | video link (video_info.video_url) | hook (what the first 3 seconds say or show, from the title/caption) | format (talking head UGC, green screen, demo, before/after, unboxing, skit, slideshow) | why it works (1 line).
> 4. Then write 5 creator briefs for <product>, each adapting one pattern from the board: hook script (max 12 words), shot list (4-6 shots), on-screen text, CTA, and which ad inspired it.
> Quote metrics exactly as returned; say when a field is missing.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
