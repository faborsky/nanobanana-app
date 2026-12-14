# Nanobanana

[🇬🇧 English](../README.md) · [🇨🇿 Čeština](../README.cs.md) · [🇪🇸 Español](README.es.md) · [🇧🇷 Português](README.pt-BR.md) · **🇩🇪 Deutsch** · [🇫🇷 Français](README.fr.md) · [🇨🇳 简体中文](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇸🇪 Svenska](README.sv.md) · [🇳🇴 Norsk](README.nb.md) · [🇩🇰 Dansk](README.da.md)

CLI zum Generieren von Bildern mit Googles **Nano-Banana**-Modellen: Nano Banana 2.1 (Standard), Nano Banana 3, Nano Banana Pro und Nano Banana 2 Lite. Ein einzelnes Bild oder ein ganzer Stapel, mit Referenzbildern, bearbeitbarem SVG in Ebenen (`-m 3 --svg`) und Bildanalyse. Gebaut, damit es ein Mensch genauso bedienen kann wie ein KI-Agent à la Claude Code.

Zu jedem Bild siehst du, was es tatsächlich gekostet hat, berechnet aus den Tokens, die Google abgerechnet hat. Dazu gibt es einen Skill für Claude Code: Dein Agent kennt damit Preise, Formate, Prompting-Regeln und weiß, was das Modell kann und was nicht.

Autor: [Jindřich Fáborský](https://www.faborsky.com)

## Was es kann

- `generate`: ein Bild aus einem Prompt. Das Modell wählst du mit einem Flag (`-m 2.1` / `3` / `pro` / `lite`), auf 2.1 auch Panoramen in `8:1` und `4:1`.
- `batch`: mehrere Bilder aus einer JSON-Jobdatei, am Ende mit den Gesamtkosten.
- `validate`: prüft die Jobdatei offline und kostenlos, bevor ein großer Stapel startet.
- `describe`: analysiert ein vorhandenes Bild und liefert einen wiederverwendbaren Prompt.
- Maschinenlesbares `--json` auf stdout. Wiederholt werden nur Rate-Limits und Serverfehler, ein fehlerhafter Prompt bricht sofort ab.

## Schnellstart

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
cp .env.example .env        # GEMINI_API_KEY=your-api-key-here

./run.sh validate jobs/example.json
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

Die vollständige Dokumentation (alle Flags, Preise, Prompting-Leitfaden, API-Limits) gibt es auf Englisch: **[README.md](../README.md)**.

## Lizenz

MIT · [LICENSE](../LICENSE)

## Autor

[Jindřich Fáborský](https://www.faborsky.com), Marketer und Dozent aus Brno, Tschechien. Ich bringe Marketern bei, mit KI eigene Tools zu bauen.
