<p align="center">
  <a href="https://limecrawl.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/limecrawl-logo-on-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/limecrawl-logo.svg">
      <img alt="Limecrawl" src="assets/limecrawl-logo.svg" width="320">
    </picture>
  </a>
</p>

<p align="center"><strong>Public data, minus the scraping.</strong><br>
No card needed · Failed calls cost nothing · <a href="https://limecrawl.com">limecrawl.com</a></p>

# Social data skills for AI agents

Agent skills that research TikTok, Instagram, YouTube, Reddit, X, Threads, Bluesky and the Meta Ad Library with
public data, for Claude Code, Codex, Cursor and any agent that reads `SKILL.md`. Each skill is a tested workflow:
it asks what it needs, calls the [Limecrawl](https://limecrawl.com) API, and ends with a table and what the run cost.

## Install

```sh
npx skills add limecrawl/social-data-skills
```

In Claude Code, as a plugin (the skills and the MCP server together):

```text
/plugin install limecrawl-social-data --marketplace limecrawl/social-data-skills
```

Or copy a folder from `skills/` into your agent's skills directory.

## Connect

- **MCP (recommended):** add `https://api.limecrawl.com/mcp` as a remote MCP server and sign in (OAuth).
  Claude Code: `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`
- **API key:** send it in the `x-api-key` header. New accounts get 100 free credits, no card: https://limecrawl.com

Most calls cost one credit. Failed calls cost nothing.

## Skills

| Skill | Data | Cost |
|---|---|---|
| [Find viral outliers in any niche (10x the creator's own median)](skills/viral-outlier-finder/SKILL.md) | TikTok, Instagram and YouTube | 30 credits a run |
| [Build a hook swipe file from the last 30 days' top videos in your niche](skills/niche-hook-swipe-file/SKILL.md) | TikTok | 17 credits a run |
| [Vet a TikTok creator before you pay them](skills/tiktok-creator-vetting-scorecard/SKILL.md) | TikTok | 11 credits a run |
| [Turn your competitors' comment sections into a 2-week content calendar](skills/comment-goldmine-content-calendar/SKILL.md) | YouTube and TikTok | 14 credits a run |
| [This week's trend radar for your niche (TikTok, Reels, YouTube, Reddit)](skills/cross-platform-trend-radar/SKILL.md) | TikTok, Instagram, YouTube and Reddit | 5 credits a run |
| [Repurpose one YouTube video into a week of shorts and posts](skills/repurpose-one-video-everywhere/SKILL.md) | YouTube and TikTok | 5 credits a run |
| [Competitor Meta ad teardown: angles, hooks, offers and the ads that keep running](skills/competitor-meta-ad-teardown/SKILL.md) | Meta Ad Library | 14 credits a run |
| [TikTok top-ads creative board for your product](skills/tiktok-top-ads-creative-board/SKILL.md) | TikTok | 4 credits a run |
| [TikTok Shop winning-product finder for a niche](skills/tiktok-shop-winning-product-finder/SKILL.md) | TikTok | 20 credits a run |
| [Voice-of-customer language bank from reviews, comments and Reddit](skills/voice-of-customer-language-bank/SKILL.md) | Reddit, TikTok and YouTube | 17 credits a run |
| [Daily brand-mention and crisis radar](skills/brand-mention-crisis-radar/SKILL.md) | Reddit, Threads, Bluesky, TikTok, YouTube and web search | 15 credits a day |
| [Build an influencer shortlist in 11 minutes: median views per follower](skills/influencer-sourcing/SKILL.md) | TikTok and Instagram | 45 credits a run |
| [Validate a product idea from Reddit pain points](skills/reddit-pain-point-validator/SKILL.md) | Reddit | 35 credits a run |
| [Turn a YouTube channel into a searchable markdown knowledge base (reusable script)](skills/youtube-channel-knowledge-base/SKILL.md) | YouTube | 50 credits, then about 3 a day |
| [Daily niche digest from Reddit, YouTube and Bluesky (scheduled job)](skills/daily-niche-digest-job/SKILL.md) | Reddit, YouTube and Bluesky | 13 credits a day |
| [Collect and triage feedback from your launch posts across Reddit, X and Bluesky](skills/launch-feedback-tracker/SKILL.md) | Reddit, X and Bluesky | 20 credits a run |
| [Your agent can now read TikTok, Instagram, YouTube, Reddit and X with one key](skills/one-key-brand-snapshot/SKILL.md) | TikTok, Instagram, YouTube, X and Reddit | 7 credits a run |
| [Competitor content brief in one prompt](skills/competitor-brief/SKILL.md) | X, TikTok, Instagram, YouTube, link-in-bio pages and Meta Ad Library | 8 credits per competitor |
| [Research a prospect's public posts before you write to them](skills/prospect-research-opener/SKILL.md) | X, YouTube, TikTok, Instagram and link-in-bio pages | 4 credits per prospect |

## Data

Public, logged-out data only: no accounts, no logins. Each skill reports on brands and public creators, not private
individuals.

## License

MIT

---

<p align="center"><a href="https://limecrawl.com"><strong>Limecrawl</strong></a> · Public data, minus the scraping.</p>
