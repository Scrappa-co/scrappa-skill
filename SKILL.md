---
name: Scrappa MCP
description: Access Scrappa's MCP server for Google, YouTube, Amazon, LinkedIn, Trustpilot, flights, hotels, and more
---

# Scrappa MCP Skill

Access 80+ tools for searching Google, YouTube, Amazon, LinkedIn, Trustpilot, business reviews, flights, hotels, real estate, and more via the Scrappa Model Context Protocol (MCP) server.

## Setup

### 1. Get Your Scrappa API Key

Sign up for a free account at [scrappa.co](https://scrappa.co/dashboard/register) and get your API key from the dashboard.

### 2. Configure in Clawdbot

Add Scrappa to your mcporter configuration:

```bash
mcporter config add scrappa --url "https://scrappa.co/mcp" --headers "X-API-KEY=YOUR_API_KEY"
```

Or manually edit `~/clawd/config/mcporter.json`:

```json
{
  "mcpServers": {
    "scrappa": {
      "baseUrl": "https://scrappa.co/mcp",
      "headers": {
        "X-API-KEY": "your_api_key_here"
      }
    }
  }
}
```

### 3. Restart Clawdbot

```bash
clawdbot gateway restart
```

## Available Tools

### Google Search & Translation
- `search` — Scrape Google search results with advanced filters
- `google-search-light` — Lightweight web search
- `google-translate-api` — Translate text between languages
- `google-images` — Search Google Images
- `google-news` — Search Google News
- `google-videos` — Search Google Videos
- `google-jobs` — Search jobs indexed on Google

### YouTube
- `youtube-external-search` — Search videos
- `youtube-external-video` — Get full video details
- `youtube-external-channel` — Channel profile and stats
- `youtube-external-comments` — Fetch video comments
- `youtube-external-related` — Get related videos
- `youtube-external-trending` — Trending videos
- `youtube-external-chapters` — Extract video chapters
- `youtube-external-playlist` — Get playlist videos

### Amazon
- `amazon-search` — Search products across 22 marketplaces
- `amazon-product` — Get detailed product by ASIN

### LinkedIn
- `linkedin-profile` — Get LinkedIn profile data
- `linkedin-company` — Get company page data
- `linkedin-post` — Get post details
- `linkedin-search` — Search LinkedIn profiles

### Business Reviews
- `trustpilot-company-search` — Search for a company
- `trustpilot-company-reviews` — Fetch company reviews
- `kununu-search` — Search companies on Kununu
- `kununu-reviews` — Fetch company reviews

### Google Maps & Places
- `simple-search` — Quick place search
- `advanced-search` — Search with filters
- `google-reviews` — Fetch Google place reviews
- `google-maps-directions` — Get directions

### Travel
- `google-flights-one-way` — Search one-way flights
- `google-flights-round-trip` — Search round-trip flights
- `google-flights-date-range` — Find cheapest dates
- `google-hotels-search` — Search hotels by location

### Real Estate
- `immobilienscout24-search` — Search property listings (Germany)
- `immobilienscout24-property` — Get property details

### Marketplace
- `vinted-search` — Search Vinted marketplace
- `vinted-item-details` — Get item information

## Example Usage

```
# Search Google
Search for "Clawdbot AI assistant"

# Translate text
Translate "Hello world" from English to German

# YouTube
Get details for video: dQw4w9WgXcQ
Search for "latest AI news"

# Amazon
Search for "wireless headphones" on Amazon US

# LinkedIn
Get profile: https://www.linkedin.com/in/someone

# Trustpilot
Search for company "bestbuy"
```

## Notes

- API key required from [scrappa.co](https://scrappa.co)
- Rate limits apply based on your Scrappa plan
- Some tools may require specific marketplace/country parameters
- Google search results are cached; freshness may vary

## Links

- [Scrappa Dashboard](https://scrappa.co/dashboard)
- [Scrappa Documentation](https://scrappa.co/docs)
- [MCP Integration Guide](https://scrappa.co/docs/mcp-integration)
