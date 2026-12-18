---
name: competitor-meta-ad-teardown
description: "Competitor Meta ad teardown: angles, hooks, offers and the ads that keep running, from public Meta Ad Library data. Produces a one-page teardown of a competitor's live Meta ads ranked by how long each has run, with the angle, hook, offer and CTA of each, and the 3 concepts most worth testing against it. Use when the user asks for this or something close to it (typical users: DTC founders, media buyers, creative strategists). Calls the Limecrawl API, about 14 credits a run."
---

# Competitor Meta ad teardown: angles, hooks, offers and the ads that keep running

*Powered by [Limecrawl](https://limecrawl.com): public data, minus the scraping.*

**What you get:** A one-page teardown of a competitor's live Meta ads ranked by how long each has run, with the angle, hook, offer and CTA of each, and the 3 concepts most worth testing against it.

**For:** DTC founders, media buyers, creative strategists. **Data:** public Meta Ad Library. **Cost:** about 14 credits a run; failed calls cost nothing.

## Ask the user first

- `competitor_brand` (competitor brand): required
- `country_code` (country code): optional, default US

Ask only for what the user has not already given. Use the defaults otherwise.

## Connect to Limecrawl

Use the Limecrawl MCP server when it is connected (tools `list_endpoints`, `describe_endpoint`, `call_endpoint`, `get_request`). If it is not, ask the user to add it, or fall back to the HTTP API with their key.

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in when the app asks (OAuth). Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`.
- **HTTP:** the key goes in the `x-api-key` header (environment variable `LIMECRAWL_API_KEY`; never print it). `GET https://api.limecrawl.com<route>?<arguments>`. An answer of `202` carries a `status_url`: poll it, honouring `Retry-After`, until it returns `200`. Free key with 100 credits: https://limecrawl.com.

| Endpoint | HTTP route |
|---|---|
| `facebook.adlibrary.companies.search` | `GET /v1/facebook/adlibrary/search/companies` |
| `facebook.adlibrary.company.ads.list` | `GET /v1/facebook/adlibrary/company/ads` |
| `facebook.adlibrary.ad.get` | `GET /v1/facebook/adlibrary/ad` |

Arguments have the same names in both ways. Every answer has `data`, `usage.credits_charged` and, for lists, `pagination.next_cursor` (pass it as `cursor` for the next page).

## Steps

Run this as if the user had sent it, with their answers in place of the `<names>`:

> Use the Limecrawl tools. Competitor: <competitor_brand>. Country: <country_code>.
> 1. Find the brand's Facebook page with facebook.adlibrary.companies.search, query=<competitor_brand>. If several pages match, pick the one whose name and linked Instagram account fit best and tell me which one you chose.
> 2. Call facebook.adlibrary.company.ads.list with that page's pageId, status=ACTIVE and country=<country_code>. Read up to 5 pages (30 ads on the first page, 10 on each later one).
> 3. For every ad compute days_running = today minus start_date_string. Group ads that share the same body text or the same video as one concept.
> 4. For the 8 longest-running concepts, read one ad each with facebook.adlibrary.ad.get (id = its ad_archive_id) to get the full creative.
> 5. Output:
>    a) A table: concept | days running | number of live variants | format (video/image/carousel) | hook (first line or first 3 seconds of copy) | angle (pain, desire, social proof, comparison, founder story, UGC, etc.) | offer (discount, bundle, free shipping, guarantee) | CTA | landing URL.
>    b) 'Proven winners': concepts running 30+ days with 3+ variants. Explain why each is likely profitable.
>    c) 'Current tests': concepts started in the last 14 days.
>    d) The offer ladder they use (all discounts and guarantees seen).
>    e) 3 counter-concepts I should test, each with a hook line, angle and offer, that do not copy their creative.
> Use only data the tools return; mark anything you infer as an inference.

## Rules

- Public, logged-out data only. Report on brands and creators, not private individuals.
- Tell the user the credits before a large run and stop at their budget.
