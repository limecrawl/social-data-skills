---
name: tiktok-shop-winning-product-finder
description: "TikTok Shop winning-product finder for a niche, from public TikTok data. Produces a shortlist of 10 TikTok Shop products in a niche scored on demand signals (units sold, rating, reviews, price headroom), with the main buyer complaints for the top 3. Use when the user asks for this or something close to it (typical users: dropshippers, TikTok Shop sellers, DTC founders scouting a new SKU). Calls the Limecrawl API, about 20 credits a run."
---

# TikTok Shop winning-product finder for a niche

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A shortlist of 10 TikTok Shop products in a niche scored on demand signals (units sold, rating, reviews, price headroom), with the main buyer complaints for the top 3.

**For:** Dropshippers, TikTok Shop sellers, DTC founders scouting a new SKU. **Data:** public TikTok. **Cost:** about 20 credits a run; failed calls cost nothing.

## Ask the user first

- `niche` (niche): optional, default lip gloss
- `price_range` (price range): optional, default $15-30

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `tiktok.shop.search` | `GET /v1/tiktok/shop/search` |
| `tiktok.shop.product.get` | `GET /v1/tiktok/shop/products/detail` |
| `tiktok.shop.product.reviews.list` | `GET /v1/tiktok/shop/products/reviews` |
| `tiktok.search.keyword` | `GET /v1/tiktok/search/keyword` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Niche: <niche>. Target retail price: <price_range>. TikTok Shop data is US only.
> 1. tiktok.shop.search with query=<niche>, then again with page=2. If fewer than 15 products come back, search 2 closely related product terms you choose (a synonym or the main use), 1 page each.
> 2. Remove duplicates. Each product carries its price (product_price_info.sale_price_decimal), units sold (sold_info.sold_count), rating and review count (rate_info). Keep the 10 with the most units sold that fit <price_range> or sit near it.
> 3. For the top 5, call tiktok.shop.product.get with url = its seo_url.canonical_url: variants, seller, categories, and related_videos when present (it can be null or empty).
> 4. For the top 3, call tiktok.shop.product.reviews.list with product_id (page 1): the rating breakdown and what buyers complain about.
> 5. tiktok.search.keyword with query=<niche> (no date or sort filter: TikTok refuses them in some regions, so filter and sort the results yourself), 1 page: keep videos from the last 30 days to see organic interest.
> 6. Output:
>    a) Table: product | price | units sold | rating (reviews) | seller | promoting videos (if returned) | link | notes.
>    b) A score 1-10 per product with the reasoning (demand = units sold and reviews; room = price within <price_range>; risk = complaints in reviews).
>    c) For the top 3: the main complaint buyers have, and how my version could fix it.
> Do not estimate revenue; say only what the data shows.
> Budget rule: stay under 25 Limecrawl credits. Make only the calls listed; do not fetch extra pages unless I say so. If a call fails or returns nothing, say so in the output instead of guessing numbers.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
