# Nanobanana

[🇬🇧 English](../README.md) · [🇨🇿 Čeština](../README.cs.md) · **🇪🇸 Español** · [🇧🇷 Português](README.pt-BR.md) · [🇩🇪 Deutsch](README.de.md) · [🇫🇷 Français](README.fr.md) · [🇨🇳 简体中文](README.zh-CN.md) · [🇯🇵 日本語](README.ja.md) · [🇸🇪 Svenska](README.sv.md) · [🇳🇴 Norsk](README.nb.md) · [🇩🇰 Dansk](README.da.md)

CLI para generar imágenes con los modelos **Nano Banana** de Google: Nano Banana 2.1 (por defecto), Nano Banana 3, Nano Banana Pro y Nano Banana 2 Lite. Una imagen o un lote entero, con referencias visuales, SVG editable por capas (`-m 3 --svg`) y análisis de imágenes. Pensado para que lo maneje tanto una persona como un agente de IA tipo Claude Code.

Cada imagen muestra lo que realmente ha costado, calculado a partir de los tokens que Google ha facturado. Incluye un skill para Claude Code, así que tu agente conoce los precios, los formatos, las reglas de prompting y lo que el modelo puede y no puede hacer.

Autor: [Jindřich Fáborský](https://www.faborsky.com)

## Qué hace

- `generate`: una imagen a partir de un prompt. El modelo se elige con un solo flag (`-m 2.1` / `3` / `pro` / `lite`), con panorámicas `8:1` y `4:1` en 2.1.
- `batch`: varias imágenes desde un archivo JSON de tareas, con el coste total al final.
- `validate`: revisa el archivo de tareas sin conexión y sin coste antes de lanzar un lote grande.
- `describe`: analiza una imagen existente y devuelve un prompt reutilizable.
- `--json` legible por máquina en stdout; reintenta solo límites de tasa y errores del servidor, un prompt erróneo falla al instante.

## Inicio rápido

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
cp .env.example .env        # GEMINI_API_KEY=your-api-key-here

./run.sh validate jobs/example.json
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

La documentación completa (todos los flags, precios, guía de prompting, límites de la API) está en inglés: **[README.md](../README.md)**.

## Licencia

MIT · [LICENSE](../LICENSE)

## Autor

[Jindřich Fáborský](https://www.faborsky.com), marketer y formador de Brno, República Checa. Enseño a los marketers a crear sus propias herramientas con IA.
