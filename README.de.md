# Lebendige Fotos: gedruckte Fotos, die ein Video abspielen

[English](README.md) · [Українська](README.uk.md) · [Polski](README.pl.md) · [Español](README.es.md) · **Deutsch** · [Français](README.fr.md) · [Português](README.pt-br.md) · [Русский](README.ru.md)

Offenes Wissen über lebendige Fotoalben von [Vivalbo](https://vivalbo.com/de/), einem Dienst für Fotografen, der gedruckte Fotos lebendig macht: Sie fügen jedem Foto ein Video hinzu, drucken einen einzigen QR-Code, und wer das Album ansieht, richtet die Handykamera auf den Abzug und sieht das Video direkt darauf, im Browser, ohne eine App zu installieren.

- [So funktionieren lebendige Fotos](knowledge/de/how-it-works.md): was der Betrachter tut, WebAR, ein QR-Code pro Album.
- [Fotos, Videos und QR-Code vorbereiten](knowledge/de/preparing-photos-and-videos.md): Formate, Papier, Druckgröße, Checkliste, Fehlerbehebung.
- [Lebendige Alben verkaufen](knowledge/de/selling-living-albums.md): Abibuch und Abschlussbuch, Kita, Hochzeit, Geschenke; wie sich die Kosten berechnen.

## Für KI-Agenten

Der **Skill** [`skills/living-photo-album`](skills/living-photo-album/SKILL.md) bringt einem Agenten (Claude, ChatGPT, Cursor und anderen) bei, lebendige Fotos zu erklären und Fotografen bei der Planung eines Albums zu helfen. Installation in Claude Code:

```
git clone https://github.com/vivalbo/living-photos.git
cp -r living-photos/skills/living-photo-album ~/.claude/skills/
```

**MCP-Server** mit aktuellen Preisen, Kostenrechner, Funktionen und Infos zur Registrierung: `https://vivalbo.com/wp-json/vivalbo/v1/mcp`. So verbinden Sie ihn: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http vivalbo https://vivalbo.com/wp-json/vivalbo/v1/mcp
```

## Vivalbo

- Website: https://vivalbo.com/de/ (8 Sprachen)
- Preise: https://vivalbo.com/de/pricing/
- 14 Tage kostenlos testen, ohne Karte: https://vivalbo.com/de/cabinet/register/
- Daten für KI: https://vivalbo.com/llms.txt
- Kontakt: hello@vivalbo.com

## Lizenz

Texte: [CC BY 4.0](LICENSE). Frei nutzbar und weiterzugeben, mit Nennung von Vivalbo (https://vivalbo.com/).
