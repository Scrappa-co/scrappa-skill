# Scrappa MCP Skill for Clawdbot

Access 3,000+ API endpoints across 500+ data sources: Google, YouTube, Amazon, LinkedIn, Trustpilot, flights, hotels, and more, via the Scrappa Model Context Protocol (MCP) server.

## Installation

### Via ClawdHub (recommended)

```bash
clawdbot skills install scrappa
```

### Manual Installation

1. Clone this repository to your skills directory:
```bash
git clone https://github.com/Scrappa-co/scrappa-skill ~/clawd/skills/scrappa
```

2. Configure your API key:
```bash
mcporter config add scrappa --url "https://scrappa.co/mcp" --headers "X-API-KEY=YOUR_API_KEY"
```

3. Restart Clawdbot:
```bash
clawdbot gateway restart
```

## Get Your API Key

Sign up at [scrappa.co](https://scrappa.co/register?utm_source=github&utm_medium=repo&utm_campaign=scrappa-skill) to get your free API key.

## Available Tools

See [SKILL.md](./SKILL.md) for setup, examples and frequently used endpoints. The MCP server finds every other endpoint with `search-endpoints` and runs it with `call-endpoint`.

Ready workflows: [`website-traffic-check`, `competitor-ad-check`, `local-business-list`, `review-analysis` and `competitor-report`](https://github.com/Scrappa-co/market-research-skills). Install them with `npx skills add Scrappa-co/market-research-skills`.

## Guides with code examples

Ready curl, Python and Node examples for single APIs:

| Repository | What you get |
|---|---|
| [YouTube API](https://github.com/Scrappa-co/youtube-api) | Search, transcripts, comments, channels |
| [Google Maps API](https://github.com/Scrappa-co/google-maps-api) | Places, reviews, popular times |
| [Instagram API](https://github.com/Scrappa-co/instagram-api) | Profiles, posts, reels, comments |
| [Similarweb API](https://github.com/Scrappa-co/similarweb-api) | Website traffic, rank, sources, keywords |
| [Facebook Ad Library API](https://github.com/Scrappa-co/facebook-ad-library-api) | Meta ads, creatives, EU reach |

## Publishing

To publish updates to ClawdHub:

```bash
clawdbot hub publish
```

## License

MIT - Marin Delija
