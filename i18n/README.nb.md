# Nanobanana

[🇬🇧 English](../README.md) · [🇨🇿 Čeština](../README.cs.md) · [🇪🇸 Español](README.es.md) · [🇧🇷 Português](README.pt-BR.md) · [🇩🇪 Deutsch](README.de.md) · [🇫🇷 Français](README.fr.md) · [🇨🇳 简体中文](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇸🇪 Svenska](README.sv.md) · **🇳🇴 Norsk** · [🇩🇰 Dansk](README.da.md)

CLI for å generere bilder med Googles **Nano Banana**-modeller: Nano Banana 2.1 (standard), Nano Banana 3, Nano Banana Pro og Nano Banana 2 Lite. Ett enkelt bilde eller en hel batch, med referansebilder, redigerbar lagdelt SVG (`-m 3 --svg`) og bildeanalyse. Laget slik at både et menneske og en AI-agent som Claude Code kan styre det.

Hvert bilde viser hva det faktisk kostet, regnet ut fra tokenene Google fakturerte. Med følger en skill for Claude Code, så agenten din kjenner prisene, formatene, reglene for prompting og vet hva modellen får til og ikke.

Forfatter: [Jindřich Fáborský](https://www.faborsky.com)

## Hva det gjør

- `generate`: ett bilde fra en prompt. Modellen velger du med ett flagg (`-m 2.1` / `3` / `pro` / `lite`), med panoramaer i `8:1` og `4:1` på 2.1.
- `batch`: flere bilder fra en JSON-jobbfil, med totalkostnaden til slutt.
- `validate`: sjekker jobbfilen offline og gratis før en stor batch.
- `describe`: analyserer et eksisterende bilde og gir tilbake en gjenbrukbar prompt.
- Maskinlesbar `--json` på stdout. Bare rate limits og serverfeil prøves på nytt, en ugyldig prompt feiler med en gang.

## Hurtigstart

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
cp .env.example .env        # GEMINI_API_KEY=your-api-key-here

./run.sh validate jobs/example.json
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

Den fullstendige dokumentasjonen (alle flagg, priser, promptguide, API-grenser) er på engelsk: **[README.md](../README.md)**.

## Lisens

MIT · [LICENSE](../LICENSE)

## Forfatter

[Jindřich Fáborský](https://www.faborsky.com), markedsfører og underviser fra Brno i Tsjekkia. Jeg lærer markedsførere å bygge egne verktøy med AI.
