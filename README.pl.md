# Żywe zdjęcia: wydrukowane zdjęcia, które odtwarzają wideo

[English](README.md) · [Українська](README.uk.md) · **Polski** · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-br.md) · [Русский](README.ru.md)

Otwarta wiedza o żywych albumach od [Vivalbo](https://vivalbo.com/pl/), serwisu dla fotografów, który ożywia wydrukowane zdjęcia: do każdego zdjęcia dodajesz wideo, drukujesz jeden kod QR, a widz kieruje aparat telefonu na wydruk i ogląda film odtwarzany wprost na nim, w przeglądarce, bez instalowania aplikacji.

- [Jak działają żywe zdjęcia](knowledge/pl/how-it-works.md): co robi widz, WebAR, jeden kod QR na album.
- [Przygotowanie zdjęć, wideo i kodu QR](knowledge/pl/preparing-photos-and-videos.md): formaty, papier, rozmiar wydruku, lista kontrolna, rozwiązywanie problemów.
- [Sprzedaż żywych albumów](knowledge/pl/selling-living-albums.md): tablo i zakończenie roku, przedszkola, śluby, prezenty; jak liczy się koszt.

## Dla agentów AI

**Skill** [`skills/living-photo-album`](skills/living-photo-album/SKILL.md) uczy agenta (Claude, ChatGPT, Cursor i inne) wyjaśniać, czym są żywe zdjęcia, i pomagać fotografowi zaplanować album. Instalacja w Claude Code:

```
git clone https://github.com/vivalbo/living-photos.git
cp -r living-photos/skills/living-photo-album ~/.claude/skills/
```

**Serwer MCP** z aktualnym cennikiem, kalkulatorem kosztów, funkcjami i informacjami o rejestracji: `https://vivalbo.com/wp-json/vivalbo/v1/mcp`. Jak podłączyć: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http vivalbo https://vivalbo.com/wp-json/vivalbo/v1/mcp
```

## Vivalbo

- Strona: https://vivalbo.com/pl/ (8 języków)
- Cennik: https://vivalbo.com/pl/pricing/
- 14 dni za darmo, bez karty: https://vivalbo.com/pl/cabinet/register/
- Dane dla AI: https://vivalbo.com/llms.txt
- Kontakt: hello@vivalbo.com

## Licencja

Teksty: [CC BY 4.0](LICENSE). Można je swobodnie wykorzystywać i przekazywać dalej, z podaniem źródła: Vivalbo (https://vivalbo.com/).
