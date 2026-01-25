# Scrappa MCP Skill for Clawdbot

Access 80+ tools for Google, YouTube, Amazon, LinkedIn, Trustpilot, flights, hotels, and more via the Scrappa Model Context Protocol (MCP) server.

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

Sign up at [scrappa.co](https://scrappa.co/dashboard/register) to get your free API key.

## Available Tools

See [SKILL.md](./SKILL.md) for complete documentation of all 80+ available tools.

## Publishing

To publish updates to ClawdHub:

```bash
clawdbot hub publish
```

## License

MIT - Marin Delija
