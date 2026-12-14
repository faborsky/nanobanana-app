# Nanobanana

[🇬🇧 English](../README.md) · [🇨🇿 Čeština](../README.cs.md) · [🇪🇸 Español](README.es.md) · [🇧🇷 Português](README.pt-BR.md) · [🇩🇪 Deutsch](README.de.md) · [🇫🇷 Français](README.fr.md) · [🇨🇳 简体中文](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇸🇪 Svenska](README.sv.md) · [🇳🇴 Norsk](README.nb.md) · **🇩🇰 Dansk**

CLI til at generere billeder med Googles **Nano Banana**-modeller: Nano Banana 2.1 (standard), Nano Banana 3, Nano Banana Pro og Nano Banana 2 Lite. Et enkelt billede eller en hel batch, med referencebilleder, redigerbar lagdelt SVG (`-m 3 --svg`) og billedanalyse. Bygget, så både et menneske og en AI-agent som Claude Code kan styre det.

Hvert billede viser, hvad det faktisk kostede, beregnet ud fra de tokens, Google har faktureret. Der følger en skill til Claude Code med, så din agent kender priserne, formaterne, reglerne for prompting og ved, hvad modellen kan og ikke kan.

Forfatter: [Jindřich Fáborský](https://www.faborsky.com)

## Hvad det gør

- `generate`: ét billede ud fra en prompt. Modellen vælger du med ét flag (`-m 2.1` / `3` / `pro` / `lite`), med panoramaer i `8:1` og `4:1` på 2.1.
- `batch`: flere billeder ud fra en JSON-jobfil, med den samlede pris til sidst.
- `validate`: tjekker jobfilen offline og gratis før en stor batch.
- `describe`: analyserer et eksisterende billede og giver en prompt tilbage, du kan genbruge.
- Maskinlæsbar `--json` på stdout. Kun rate limits og serverfejl prøves igen, en ugyldig prompt fejler med det samme.

## Hurtig start

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
cp .env.example .env        # GEMINI_API_KEY=your-api-key-here

./run.sh validate jobs/example.json
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

Den fulde dokumentation (alle flag, priser, promptguide, API-grænser) er på engelsk: **[README.md](../README.md)**.

## Licens

MIT · [LICENSE](../LICENSE)

## Forfatter

[Jindřich Fáborský](https://www.faborsky.com), marketingmand og underviser fra Brno i Tjekkiet. Jeg lærer marketingfolk at bygge deres egne værktøjer med AI.
