# Nanobanana

[🇬🇧 English](../README.md) · [🇨🇿 Čeština](../README.cs.md) · [🇪🇸 Español](README.es.md) · [🇧🇷 Português](README.pt-BR.md) · [🇩🇪 Deutsch](README.de.md) · **🇫🇷 Français** · [🇨🇳 简体中文](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇸🇪 Svenska](README.sv.md) · [🇳🇴 Norsk](README.nb.md) · [🇩🇰 Dansk](README.da.md)

CLI pour générer des images avec les modèles **Nano Banana** de Google : Nano Banana 2.1 (par défaut), Nano Banana 3, Nano Banana Pro et Nano Banana 2 Lite. Une image ou un lot entier, avec images de référence, SVG modifiable en calques (`-m 3 --svg`) et analyse d'image. Conçu pour être piloté aussi bien par une personne que par un agent IA comme Claude Code.

Chaque image affiche ce qu'elle a réellement coûté, calculé à partir des tokens facturés par Google. Un skill pour Claude Code est fourni : ton agent connaît les prix, les formats, les règles de prompt et ce que le modèle sait faire ou non.

Auteur: [Jindřich Fáborský](https://www.faborsky.com)

## Ce qu'il fait

- `generate` : une image à partir d'un prompt. Le modèle se choisit avec un seul flag (`-m 2.1` / `3` / `pro` / `lite`), avec des panoramas `8:1` et `4:1` sur 2.1.
- `batch` : plusieurs images à partir d'un fichier JSON de tâches, avec le coût total à la fin.
- `validate` : vérifie le fichier de tâches hors ligne et gratuitement avant un gros lot.
- `describe` : analyse une image existante et renvoie un prompt réutilisable.
- `--json` lisible par machine sur stdout ; seuls les limites de débit et les erreurs serveur sont relancés, un prompt invalide échoue tout de suite.

## Démarrage rapide

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
cp .env.example .env        # GEMINI_API_KEY=your-api-key-here

./run.sh validate jobs/example.json
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

La documentation complète (tous les flags, prix, guide de prompt, limites de l'API) est en anglais : **[README.md](../README.md)**.

## Licence

MIT · [LICENSE](../LICENSE)

## Auteur

[Jindřich Fáborský](https://www.faborsky.com), marketeur et formateur à Brno, en République tchèque. J'apprends aux marketeurs à créer leurs propres outils avec l'IA.
