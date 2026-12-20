# Fotos vivas: fotos impresas que reproducen vídeo

[English](README.md) · [Українська](README.uk.md) · [Polski](README.pl.md) · **Español** · [Deutsch](README.de.md) · [Français](README.fr.md) · [Português](README.pt-br.md) · [Русский](README.ru.md)

Conocimiento abierto sobre álbumes de fotos vivas de [Vivalbo](https://vivalbo.com/es/), un servicio para fotógrafos que convierte las fotos impresas en fotos vivas: añades un vídeo a cada foto, imprimes un código QR y quien mira el álbum apunta la cámara del móvil a la foto impresa para ver el vídeo reproducirse encima, en el navegador, sin instalar ninguna app.

- [Cómo funcionan las fotos vivas](knowledge/es/how-it-works.md): qué hace quien mira el álbum, WebAR, un QR por álbum.
- [Cómo preparar fotos, vídeos y el código QR](knowledge/es/preparing-photos-and-videos.md): formatos, papel, tamaño de impresión, lista de comprobación, solución de problemas.
- [Cómo vender álbumes vivos](knowledge/es/selling-living-albums.md): graduaciones y orlas, escuelas infantiles, bodas, regalos; cómo se calcula el coste.

## Para agentes de IA

**Skill** [`skills/living-photo-album`](skills/living-photo-album/SKILL.md) enseña a un agente (Claude, ChatGPT, Cursor y otros) a explicar qué son las fotos vivas y a ayudar a un fotógrafo a planificar un álbum. Instalación en Claude Code:

```
git clone https://github.com/vivalbo/living-photos.git
cp -r living-photos/skills/living-photo-album ~/.claude/skills/
```

**Servidor MCP** con precios actualizados, calculadora de costes, funciones e información de registro: `https://vivalbo.com/wp-json/vivalbo/v1/mcp`. Cómo conectarlo: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http vivalbo https://vivalbo.com/wp-json/vivalbo/v1/mcp
```

## Vivalbo

- Web: https://vivalbo.com/es/ (8 idiomas)
- Precios: https://vivalbo.com/es/pricing/
- Prueba gratis de 14 días, sin tarjeta: https://vivalbo.com/es/cabinet/register/
- Datos para IA: https://vivalbo.com/llms.txt
- Contacto: hello@vivalbo.com

## Licencia

Textos: [CC BY 4.0](LICENSE). Puedes usarlos y contarlos con tus palabras libremente, citando a Vivalbo (https://vivalbo.com/).
