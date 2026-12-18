---
name: tiktok-creator-vetting-scorecard
description: "Vet a TikTok creator before you pay them, from public TikTok data. Produces a red/amber/green scorecard covering views per follower, engagement, consistency, comment quality, follower sample and audience country, with a 0-100 score and a verdict. Use when the user asks for this or something close to it (typical users: brands, influencer marketing agencies, social media managers booking creators). Calls the Limecrawl API, about 11 credits a run."
---

# Vet a TikTok creator before you pay them

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A red/amber/green scorecard covering views per follower, engagement, consistency, comment quality, follower sample and audience country, with a 0-100 score and a verdict.

**For:** Brands, influencer marketing agencies, social media managers booking creators. **Data:** public TikTok. **Cost:** about 11 credits a run; failed calls cost nothing.

## Ask the user first

- `handle` (handle): required
- `niche` (niche): required
- `target_country` (target country): optional, default US

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `tiktok.profile.get` | `GET /v1/tiktok/profiles` |
| `tiktok.profile.videos.list` | `GET /v1/tiktok/profiles/videos` |
| `tiktok.audience.get` | `GET /v1/tiktok/audience` |
| `tiktok.user.followers.list` | `GET /v1/tiktok/profiles/followers` |
| `tiktok.video.comments.list` | `GET /v1/tiktok/videos/comments` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Creator: <handle> on TikTok. The campaign targets: <target_country> audience, <niche> niche.
> 
> 1. Call tiktok.profile.get for <handle>.
> 2. Call tiktok.profile.videos.list with sort_by=latest and include_pinned=false, first page only (about 30 videos). Ignore videos younger than 3 days (createTime).
> 3. Call tiktok.audience.get for <handle> (the countries of up to 500 recent followers).
> 4. Call tiktok.user.followers.list for 2 pages (about 60 recent followers).
> 5. Pick the 3 most recent videos with at least 20 comments and call tiktok.video.comments.list once for each (first page).
> 6. Compute and show your working:
>    - Median views per video and median views / followers.
>    - Engagement rate per video = (likes + comments + shares) / views; show the median.
>    - Consistency: the spread of views across videos. Flag it if almost every video has nearly the same engagement rate (possible pods) or if one video carries most of the views.
>    - Sponsored vs organic: videos whose caption has #ad, #sponsored, 'paid partnership' or a brand tag, versus the rest; compare median views.
>    - Comment quality: share of comments that are emoji-only or generic ('nice', 'wow', 'love this'), and any accounts commenting on more than one of the 3 videos.
>    - Follower sample: share of the ~60 followers that look empty (no avatar, auto-generated username like user123456789, 0 videos in stats.videoCount).
>    - Audience fit: the percentage of audienceLocations with countryCode <target_country>, with sample_size.
> 7. Output: a scorecard table with one row per check: metric | value | benchmark | status (green/amber/red). Use these benchmarks: engagement rate on views 4-10% is typical; views/followers below 5% is weak; empty-looking followers above 25% is red; audience in <target_country> below 40% is red for a local campaign. Then a 0-100 score, a one-line verdict (book / test with a small paid post / avoid), and 3 questions to ask the creator before signing (for example, a screenshot of their own analytics).
> These are public-data estimates, not proof of fraud: say so in one line.
> Budget rule: stay under 15 Limecrawl credits. Make only the calls listed; do not fetch extra pages unless I say so. If a call fails or returns nothing, say so in the output instead of guessing numbers.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
