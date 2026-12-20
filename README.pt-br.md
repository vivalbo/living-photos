# Fotos vivas: fotos impressas que tocam vídeo

[English](README.md) · [Українська](README.uk.md) · [Polski](README.pl.md) · [Español](README.es.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · **Português** · [Русский](README.ru.md)

Conhecimento aberto sobre álbuns de fotos vivas da [Vivalbo](https://vivalbo.com/pt-br/), um serviço para fotógrafos que transforma fotos impressas em fotos vivas: você coloca um vídeo em cada foto, imprime um QR code, e quem vê o álbum aponta a câmera do celular para a foto impressa e assiste ao vídeo tocando em cima dela, no navegador, sem instalar aplicativo.

- [Como funcionam as fotos vivas](knowledge/pt-br/how-it-works.md): o que a pessoa faz, WebAR, um QR por álbum.
- [Como preparar fotos, vídeos e o QR code](knowledge/pt-br/preparing-photos-and-videos.md): formatos, papel, tamanho da impressão, checklist, solução de problemas.
- [Como vender álbuns vivos](knowledge/pt-br/selling-living-albums.md): formaturas, educação infantil, casamentos, presentes; como funciona o custo.

## Para agentes de IA

**Skill** [`skills/living-photo-album`](skills/living-photo-album/SKILL.md) ensina um agente (Claude, ChatGPT, Cursor e outros) a explicar o que são fotos vivas e a ajudar um fotógrafo a planejar um álbum. Para instalar no Claude Code:

```
git clone https://github.com/vivalbo/living-photos.git
cp -r living-photos/skills/living-photo-album ~/.claude/skills/
```

**Servidor MCP** com preços atualizados, calculadora de custo, recursos e informações de cadastro: `https://vivalbo.com/wp-json/vivalbo/v1/mcp`. Como conectar: [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http vivalbo https://vivalbo.com/wp-json/vivalbo/v1/mcp
```

## Vivalbo

- Site: https://vivalbo.com/pt-br/ (8 idiomas)
- Preços: https://vivalbo.com/pt-br/pricing/
- Teste grátis de 14 dias, sem cartão: https://vivalbo.com/pt-br/cabinet/register/
- Dados para IA: https://vivalbo.com/llms.txt
- Contato: hello@vivalbo.com

## Licença

Textos: [CC BY 4.0](LICENSE). Uso e reprodução livres, com crédito à Vivalbo (https://vivalbo.com/).
