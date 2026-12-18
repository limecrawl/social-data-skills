---
name: voice-of-customer-language-bank
description: "Voice-of-customer language bank from reviews, comments and Reddit, from public Reddit, TikTok and YouTube data. Produces a bank of verbatim customer phrases grouped into pains, desires, objections and outcomes, with ready hooks built only from real words. Use when the user asks for this or something close to it (typical users: copywriters, DTC founders, media buyers writing ad and landing-page copy). Calls the Limecrawl API, about 17 credits a run."
---

# Voice-of-customer language bank from reviews, comments and Reddit

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A bank of verbatim customer phrases grouped into pains, desires, objections and outcomes, with ready hooks built only from real words.

**For:** Copywriters, DTC founders, media buyers writing ad and landing-page copy. **Data:** public Reddit, TikTok and YouTube. **Cost:** about 17 credits a run; failed calls cost nothing.

## Ask the user first

- `category` (category): required
- `tiktok_shop_product_url` (tiktok shop product url): required
- `tiktok_video_url` (tiktok video url): required
- `youtube_review_url` (youtube review url): required

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `reddit.search` | `GET /v1/reddit/search` |
| `reddit.post.comments.list` | `GET /v1/reddit/posts/comments` |
| `tiktok.shop.product.reviews.list` | `GET /v1/tiktok/shop/products/reviews` |
| `tiktok.video.comments.list` | `GET /v1/tiktok/videos/comments` |
| `youtube.video.comments.list` | `GET /v1/youtube/videos/comments` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Product category: <category>. Competitor product on TikTok Shop: <tiktok_shop_product_url>. Competitor's best TikTok video: <tiktok_video_url>. A YouTube review of the category: <youtube_review_url>.
> 1. reddit.search with filter=comments and sort=top for the category in double quotes followed by each of: frustrating, I wish, worth it (e.g. "standing desk" I wish), 1 page each. Comment search spans all years: prefer comments from the last 2 years (created_at_iso).
> 2. reddit.search with filter=posts, sort=top, timeframe=year for the category in double quotes followed by recommendation, 1 page; read reddit.post.comments.list (sort=top, 1 page) for the 2 posts with the most comments.
> 3. tiktok.shop.product.reviews.list with url=<tiktok_shop_product_url>: pages 1-3 (US products only).
> 4. tiktok.video.comments.list with url=<tiktok_video_url>: 3 pages.
> 5. youtube.video.comments.list with url=<youtube_review_url> and order=top: 2 pages.
> 6. Output:
>    a) Language bank: for each theme (pain, desired outcome, objection/doubt, trigger moment, comparison to alternatives), the 5-8 most repeated phrases quoted verbatim with source platform and a count of how often the idea appears.
>    b) The 5 top objections and a proof point or guarantee that would answer each.
>    c) 10 ad hooks, each built from a real quoted phrase (show the phrase it came from).
> Rule: never paraphrase inside quotes and never invent a customer quote.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
