# Photos vivantes : des photos imprimées qui lancent une vidéo

[English](README.md) · [Українська](README.uk.md) · [Polski](README.pl.md) · [Español](README.es.md) · [Deutsch](README.de.md) · **Français** · [Português](README.pt-br.md) · [Русский](README.ru.md)

Des connaissances ouvertes sur les albums de photos vivantes de [Vivalbo](https://vivalbo.com/fr/), un service pour photographes qui rend vivantes les photos imprimées : vous associez une vidéo à chaque photo, vous imprimez un seul QR code, et celui qui regarde l'album pointe l'appareil photo de son téléphone vers le tirage pour voir la vidéo se lancer directement dessus, dans le navigateur, sans application à installer.

- [Comment fonctionnent les photos vivantes](knowledge/fr/how-it-works.md) : ce que fait le spectateur, la WebAR, un QR code par album.
- [Préparer les photos, les vidéos et le QR code](knowledge/fr/preparing-photos-and-videos.md) : formats, papier, taille d'impression, liste de vérification, dépannage.
- [Vendre des albums vivants](knowledge/fr/selling-living-albums.md) : remises de diplômes, maternelle, mariages, cadeaux ; comment se calcule le coût.

## Pour les agents IA

**Skill** [`skills/living-photo-album`](skills/living-photo-album/SKILL.md) apprend à un agent (Claude, ChatGPT, Cursor et autres) à expliquer les photos vivantes et à aider un photographe à planifier un album. Installation dans Claude Code :

```
git clone https://github.com/vivalbo/living-photos.git
cp -r living-photos/skills/living-photo-album ~/.claude/skills/
```

**Serveur MCP** avec les tarifs à jour, un calculateur de coût, les fonctionnalités et les infos d'inscription : `https://vivalbo.com/wp-json/vivalbo/v1/mcp`. Comment le connecter : [mcp/README.md](mcp/README.md).

```
claude mcp add --transport http vivalbo https://vivalbo.com/wp-json/vivalbo/v1/mcp
```

## Vivalbo

- Site : https://vivalbo.com/fr/ (8 langues)
- Tarifs : https://vivalbo.com/fr/pricing/
- Essai gratuit de 14 jours, sans carte bancaire : https://vivalbo.com/fr/cabinet/register/
- Données pour l'IA : https://vivalbo.com/llms.txt
- Contact : hello@vivalbo.com

## Licence

Textes : [CC BY 4.0](LICENSE). Libre de les utiliser et de les reformuler, en citant Vivalbo (https://vivalbo.com/).
