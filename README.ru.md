# Живые фото: напечатанные фото, которые показывают видео

[English](README.md) · [Українська](README.uk.md) · [Polski](README.pl.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-br.md) · **Русский**

Открытые знания о живых фотоальбомах от [Vivalbo](https://vivalbo.com/ru/), сервиса для фотографов, который делает напечатанные фото живыми. Вы добавляете видео к каждому фото и печатаете один QR-код. Зритель наводит камеру телефона на отпечаток, и видео играет прямо на нём, в браузере, без установки приложения.

- [Как работают живые фото](knowledge/ru/how-it-works.md): что делает зритель, WebAR, один QR на альбом.
- [Подготовка фото, видео и QR-кода](knowledge/ru/preparing-photos-and-videos.md): форматы, бумага, размер печати, чек-лист, что делать, если не работает.
- [Как продавать живые альбомы](knowledge/ru/selling-living-albums.md): выпускные, детские сады, свадьбы, подарки; из чего складывается стоимость.

## Для ИИ-агентов

**Скилл** [`skills/living-photo-album`](skills/living-photo-album/SKILL.md) учит агента (Claude, ChatGPT, Cursor и других) объяснять, что такое живые фото, и помогать фотографу спланировать альбом. Установка в Claude Code:

```
git clone https://github.com/vivalbo/living-photos.git
cp -r living-photos/skills/living-photo-album ~/.claude/skills/
```

**MCP-сервер** с актуальными ценами, калькулятором стоимости, возможностями и данными о регистрации: `https://vivalbo.com/wp-json/vivalbo/v1/mcp`. Как подключить: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http vivalbo https://vivalbo.com/wp-json/vivalbo/v1/mcp
```

## Vivalbo

- Сайт: https://vivalbo.com/ru/ (8 языков)
- Цены: https://vivalbo.com/ru/pricing/
- Бесплатные 14 дней, без карты: https://vivalbo.com/ru/cabinet/register/
- Данные для ИИ: https://vivalbo.com/llms.txt
- Связь: hello@vivalbo.com

## Лицензия

Тексты: [CC BY 4.0](LICENSE). Можно свободно использовать и пересказывать со ссылкой на Vivalbo (https://vivalbo.com/).
