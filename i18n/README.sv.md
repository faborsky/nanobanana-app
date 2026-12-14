# Nanobanana

[🇬🇧 English](../README.md) · [🇨🇿 Čeština](../README.cs.md) · [🇪🇸 Español](README.es.md) · [🇧🇷 Português](README.pt-BR.md) · [🇩🇪 Deutsch](README.de.md) · [🇫🇷 Français](README.fr.md) · [🇨🇳 简体中文](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · **🇸🇪 Svenska** · [🇳🇴 Norsk](README.nb.md) · [🇩🇰 Dansk](README.da.md)

CLI för att generera bilder med Googles **Nano Banana**-modeller: Nano Banana 2.1 (standard), Nano Banana 3, Nano Banana Pro och Nano Banana 2 Lite. En enstaka bild eller en hel batch, med referensbilder, redigerbar SVG i lager (`-m 3 --svg`) och bildanalys. Byggt så att både en människa och en AI-agent som Claude Code kan styra det.

Varje bild visar vad den faktiskt kostade, räknat på de tokens som Google fakturerade. Med följer en skill för Claude Code, så att din agent kan priserna, formaten, reglerna för promptning och vet vad modellen klarar och inte klarar.

Författare: [Jindřich Fáborský](https://www.faborsky.com)

## Vad det gör

- `generate`: en bild från en prompt. Modellen väljer du med en flagga (`-m 2.1` / `3` / `pro` / `lite`), med panoramor i `8:1` och `4:1` på 2.1.
- `batch`: flera bilder från en JSON-jobbfil, med totalkostnaden på slutet.
- `validate`: kontrollerar jobbfilen offline och gratis innan en stor batch.
- `describe`: analyserar en befintlig bild och ger tillbaka en återanvändbar prompt.
- Maskinläsbar `--json` på stdout. Bara rate limits och serverfel försöks igen, en felaktig prompt misslyckas direkt.

## Snabbstart

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
cp .env.example .env        # GEMINI_API_KEY=your-api-key-here

./run.sh validate jobs/example.json
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

Den fullständiga dokumentationen (alla flaggor, priser, promptguide, API-gränser) finns på engelska: **[README.md](../README.md)**.

## Licens

MIT · [LICENSE](../LICENSE)

## Författare

[Jindřich Fáborský](https://www.faborsky.com), marknadsförare och utbildare från Brno i Tjeckien. Jag lär marknadsförare att bygga egna verktyg med AI.
