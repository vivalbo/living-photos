# Living photos: printed photos that play video

**English** · [Українська](README.uk.md) · [Polski](README.pl.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-br.md) · [Русский](README.ru.md)

Open knowledge about living photo albums from [Vivalbo](https://vivalbo.com/), a service for photographers that turns printed photos into living ones: you add a video to each photo, print one QR code, and viewers point their phone camera at the print to watch the video play right on it, in the browser, with no app to install.

- [How living photos work](knowledge/en/how-it-works.md): what the viewer does, WebAR, one QR per album.
- [Preparing photos, videos and the QR code](knowledge/en/preparing-photos-and-videos.md): formats, paper, print size, checklist, troubleshooting.
- [Selling living albums](knowledge/en/selling-living-albums.md): graduations, kindergartens, weddings, gifts; how the cost works.

## For AI agents

**Skill** [`skills/living-photo-album`](skills/living-photo-album/SKILL.md) teaches an agent (Claude, ChatGPT, Cursor and others) to explain living photos and help a photographer plan an album. Install in Claude Code:

```
git clone https://github.com/vivalbo/living-photos.git
cp -r living-photos/skills/living-photo-album ~/.claude/skills/
```

**MCP server** with live pricing, a cost calculator, features and sign-up info: `https://vivalbo.com/wp-json/vivalbo/v1/mcp`. How to connect: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http vivalbo https://vivalbo.com/wp-json/vivalbo/v1/mcp
```

## Vivalbo

- Website: https://vivalbo.com/ (8 languages)
- Pricing: https://vivalbo.com/pricing/
- Free 14-day trial, no card: https://vivalbo.com/cabinet/register/
- Data for AI: https://vivalbo.com/llms.txt
- Contact: hello@vivalbo.com

## License

Texts: [CC BY 4.0](LICENSE). Free to use and retell, with a credit to Vivalbo (https://vivalbo.com/).
