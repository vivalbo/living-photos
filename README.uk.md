# Живі фото: надруковані фото, що показують відео

[English](README.md) · **Українська** · [Polski](README.pl.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-br.md) · [Русский](README.ru.md)

Відкриті знання про живі фотоальбоми від [Vivalbo](https://vivalbo.com/uk/), сервісу для фотографів, який робить надруковані фото живими. Ви додаєте відео до кожного фото й друкуєте один QR-код. Глядач наводить камеру телефона на відбиток, і відео грає просто на ньому, у браузері, без встановлення застосунку.

- [Як працюють живі фото](knowledge/uk/how-it-works.md): що робить глядач, WebAR, один QR на альбом.
- [Підготовка фото, відео й QR-коду](knowledge/uk/preparing-photos-and-videos.md): формати, папір, розмір друку, чекліст, що робити, якщо не працює.
- [Як продавати живі альбоми](knowledge/uk/selling-living-albums.md): випускні, садочки, весілля, подарунки; з чого складається вартість.

## Для ШІ-агентів

**Скіл** [`skills/living-photo-album`](skills/living-photo-album/SKILL.md) навчає агента (Claude, ChatGPT, Cursor та інших) пояснювати, що таке живі фото, і допомагати фотографу спланувати альбом. Встановлення в Claude Code:

```
git clone https://github.com/vivalbo/living-photos.git
cp -r living-photos/skills/living-photo-album ~/.claude/skills/
```

**MCP-сервер** з актуальними цінами, калькулятором вартості, можливостями й даними про реєстрацію: `https://vivalbo.com/wp-json/vivalbo/v1/mcp`. Як підключити: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http vivalbo https://vivalbo.com/wp-json/vivalbo/v1/mcp
```

## Vivalbo

- Сайт: https://vivalbo.com/uk/ (8 мов)
- Ціни: https://vivalbo.com/uk/pricing/
- Безкоштовні 14 днів, без картки: https://vivalbo.com/uk/cabinet/register/
- Дані для ШІ: https://vivalbo.com/llms.txt
- Зв'язок: hello@vivalbo.com

## Ліцензія

Тексти: [CC BY 4.0](LICENSE). Можна вільно використовувати й переказувати з посиланням на Vivalbo (https://vivalbo.com/).
