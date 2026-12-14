# Nanobanana

**🇬🇧 English** · [🇨🇿 Čeština](README.cs.md) · [🇪🇸 Español](i18n/README.es.md) · [🇧🇷 Português](i18n/README.pt-BR.md) · [🇩🇪 Deutsch](i18n/README.de.md) · [🇫🇷 Français](i18n/README.fr.md) · [🇨🇳 简体中文](i18n/README.zh-CN.md) · [🇯🇵 日本語](i18n/README.ja.md) · [🇸🇪 Svenska](i18n/README.sv.md) · [🇳🇴 Norsk](i18n/README.nb.md) · [🇩🇰 Dansk](i18n/README.da.md)

A CLI for generating images with Google's **Nano Banana** models: **Nano Banana 2.1** (default), **Nano Banana 3**, **Nano Banana Pro** and **Nano Banana 2 Lite**. Single images or whole batches, visual references, editable layered SVG, image analysis. Built so that both a person and an AI agent like Claude Code can drive it.

It ships with a **[Claude Code skill](skill/INSTALL.md)**, so your agent knows the prices, formats, prompting rules and what the model can and can't do.

Author: [Jindřich Fáborský](https://www.faborsky.com)

```bash
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

- **Pick the model with one flag** (`-m 2.1` / `3` / `pro` / `lite`), including `8:1` and `4:1` panoramas on 2.1 and 3.
- **Layered, editable SVG** from Nano Banana 3 (`--svg`): move objects, rewrite text afterwards.
- **The real cost of every image**, calculated from the tokens Google billed.
- **Machine-readable `--json`** on stdout, human output on stderr.
- **Retries only what's worth retrying:** rate limits and server errors, with exponential backoff and jitter. A bad prompt fails immediately instead of burning quota three times.
- **Batch jobs from a JSON file**, plus an offline `validate` as a free dry run.

> [!TIP]
> **The app is free and it's yours.** Clone it, use it, rebuild it your way.
>
> Want to build tools like this for your own marketing? That's what I teach: **[faborsky.com](https://www.faborsky.com)**.

---

## Contents

- [Installation](#installation)
- [Commands](#commands)
- [Parameters](#parameters)
- [Pricing](#pricing)
- [Batch file format](#batch-file-format)
- [JSON output](#json-output)
- [Reference images](#reference-images)
- [Layered SVG (Nano Banana 3)](#layered-svg-nano-banana-3)
- [Prompting guide](#prompting-guide)
- [Rate limits and reliability](#rate-limits-and-reliability)
- [Claude Code skill](#claude-code-skill)
- [Development](#development)
- [Troubleshooting](#troubleshooting)
- [Author](#author)

---

## Installation

**What you need:** Python 3.11+ and a Gemini API key.

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
```

`setup.sh` finds a suitable Python (3.11+), creates `.venv` and installs the package.

Then add your API key:

```bash
cp .env.example .env
# open .env and paste in your key
```

```
GEMINI_API_KEY=your-api-key-here
```

Get a key at **[aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey)**. Image generation is a **paid feature**, so the Google Cloud project the key belongs to must have billing enabled.

> `.env` is gitignored. Never commit the key and never paste it into code.

Check the installation without spending anything:

```bash
./run.sh --version
./run.sh validate jobs/example.json
```

---

## Commands

`run.sh` activates the virtualenv and passes everything to the CLI, so it works from any folder.

| Command | What it does | Costs money |
|---|---|---|
| `generate` | Generates one image from a prompt | yes |
| `batch` | Generates several images from a JSON job file | yes |
| `validate` | Checks a job file, offline | no |
| `describe` | Analyses an existing image and returns a prompt | yes (cheap) |

### generate

```bash
./run.sh generate "PROMPT" [options]
```

| Flag | Default | Description |
|---|---|---|
| `-m`, `--model` | `2.1` | `2.1` (Nano Banana 2.1), `3` (Nano Banana 3), `pro` (Nano Banana Pro), `lite` (Nano Banana 2 Lite) |
| `-t`, `--thinking` | `medium` on 2.1 and 3 | `minimal`, `medium`, `high` (2.1, 3); `minimal`, `high` (Lite); not configurable on Pro |
| `-a`, `--aspect` | `1:1` | Aspect ratio |
| `-r`, `--resolution` | `2K` | `1K`, `2K`, `4K`; `8K` on 3 only (Lite `1K` only) |
| `-f`, `--format` | `webp` | `webp`, `png`, `jpeg` |
| `-o`, `--output` | `./output` | Output folder (created if it doesn't exist) |
| `-n`, `--name` | derived from the prompt | Custom file name, without extension |
| `-ref`, `--reference` | none | Reference image for style or content |
| `--svg` | off | Layered, editable SVG + PNG preview (`-m 3`, `1K`/`2K`), see [Layered SVG](#layered-svg-nano-banana-3) |
| `--json` | off | Machine-readable result on stdout |

```bash
# Wide hero image in 2K as PNG
./run.sh generate "A minimal glossy magazine cover, the title \"NANO BANANA\" in large bold sans-serif at the top, clean editorial layout, soft studio lighting" -a 16:9 -r 2K -f png

# Named output into a specific folder
./run.sh generate "Serene Japanese garden at dawn, cherry blossoms falling, koi pond reflection" -n japanese_garden -o ./images

# Panoramic banner for a website header (2.1 only)
./run.sh generate "A seamless panoramic photograph of a mountain ridge at dawn, one continuous perspective" -a 8:1

# The same prompt on Nano Banana Pro
./run.sh generate "Vast cosmic nebula with swirling purple and blue gases" -a 21:9 -m pro
```

Files are named `<base>_<ratio>_<resolution>_<timestamp>.<ext>`, for example `japanese_garden_16x9_2K_20260725_104636.webp`. The timestamp means repeated runs never overwrite each other's results.

### batch

```bash
./run.sh batch jobs/example.json [-o ./images] [-d 1.0] [--json]
```

| Flag | Default | Description |
|---|---|---|
| `-o`, `--output` | `./output` | Output folder for all images |
| `-d`, `--delay` | `1.0` | Seconds between requests |
| `--json` | off | Machine-readable summary on stdout |

Jobs run one after another with a progress indicator. Errors in individual jobs are reported as they happen, and the **total cost** is printed at the end. `Ctrl+C` finishes the image in progress and exits cleanly instead of crashing mid-write.

The job file is checked before the first API call, so a typo costs you nothing.

### validate

```bash
./run.sh validate jobs/example.json
```

Checks the structure, the allowed values and that every `reference_path` exists. **No API calls, no cost.** Run it before every larger batch.

### describe

```bash
./run.sh describe image.jpg              # short description, up to 100 words
./run.sh describe image.jpg --detailed   # detailed description you can use as a prompt
```

Analyses an existing image with `gemini-3.8-flash` and returns text you can feed back into `generate`. `--detailed` covers subject, composition, style, palette, lighting, mood and background. Useful when you want to reproduce a look you like.

---

## Parameters

**Models:**

| `-m` | Model | When to use it |
|---|---|---|
| `2.1` | Nano Banana 2.1 (`gemini-nano-banana-2.1`) | Almost always. Cheap, fast, rendered Czech text without errors in our test, the only one that does panoramas |
| `3` | Nano Banana 3 (`gemini-nano-banana-3`) | Same price as 2.1. When you need 8K or an editable layered SVG (`--svg`). Not benchmarked against 2.1 yet |
| `pro` | Nano Banana Pro (`gemini-3-pro-image`) | Complex briefs: lots of world knowledge, several style references, strict brand consistency |
| `lite` | Nano Banana 2 Lite (`gemini-3.1-flash-lite-image`) | Lots of quick drafts where 1K is enough |

Comparison on the same prompts: [docs/benchmark-2026-10.md](docs/benchmark-2026-10.md).

**Aspect ratios:** `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`, plus `1:4`, `4:1`, `1:8`, `8:1` on 2.1 and 3 only

**Resolutions:** `1K`, `2K`, `4K`, plus `8K` on 3 (Lite `1K` only; `--svg` `1K`/`2K`)

**Output formats:** `webp` (default, quality 90), `png` (lossless), `jpeg` (quality 95)

**Reference image formats:** `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`

For web and UI use `webp` + `2K`; where you need sharp lossless edges, use `png`. Set the aspect ratio with `-a`, never in the prompt text.

---

## Pricing

All models are billed **per token**. An image has a fixed token count for each resolution, which gives the list price per image. Source: [ai.google.dev/gemini-api/docs/pricing](https://ai.google.dev/gemini-api/docs/pricing) (verified 2026-10-11).

| Model | 1K | 2K | 4K | 8K |
|---|---|---|---|---|
| **Nano Banana 2.1** | $0.034 | **$0.050** | $0.113 | n/a |
| Nano Banana 3 | $0.034 | $0.050 | $0.113 | $0.340 |
| Nano Banana Pro | $0.134 | $0.134 | $0.24 | n/a |
| Nano Banana 2 Lite | $0.034 | n/a | n/a | n/a |

Nano Banana 3 prices: [model page](https://aistudio.google.com/docs/models/gemini-nano-banana-3), verified 2026-12-14. Layered SVG has no separate price, see [Layered SVG](#layered-svg-nano-banana-3).

**The real cost is a bit higher than the list price**, because you also pay for thinking and text tokens. Measured at 2K: 2.1 came to $0.060–0.068 (20–36&nbsp;% above list), Pro around $0.14. That's why the CLI calculates `cost_usd` from the tokens the API returns, so the receipt matches exactly.

Every successful `generate` prints its cost, `batch` prints the total. Failed generations aren't billed and aren't counted. A batch of 20 images at 2K costs roughly **$1.30** on 2.1 and **$2.80** on Pro.

`describe` runs on `gemini-3.8-flash` ($0.75 per 1M input, $3.75 per 1M output until the end of 2026), so it costs fractions of a cent per image.

> Google's asynchronous **Batch API** is about 50&nbsp;% cheaper, but it's a different endpoint with a queue and delayed delivery. The `batch` command here is a sequential loop over the standard endpoint, so regular prices apply.

---

## Batch file format

```json
{
  "defaults": {
    "aspect_ratio": "16:9",
    "resolution": "2K",
    "format": "webp"
  },
  "jobs": [
    {
      "prompt": "Majestic snow-capped mountain range at golden hour, alpine meadow with wildflowers in the foreground, dramatic clouds, wide cinematic photorealistic composition",
      "output_name": "mountain_golden_hour"
    },
    {
      "prompt": "Tropical beach with crystal clear turquoise water, palm trees swaying, aerial drone perspective, vibrant travel photography",
      "output_name": "tropical_beach",
      "aspect_ratio": "21:9",
      "resolution": "4K"
    },
    {
      "prompt": "Transform this into a watercolour painting, soft washes, visible paper texture",
      "reference_path": "references/photo.jpg"
    }
  ]
}
```

`defaults` is optional and applies to every job. Each job **must** have a `prompt`. The keys `output_name`, `aspect_ratio`, `resolution`, `format` and `reference_path` are optional and override the defaults.

A working example is in [`jobs/example.json`](jobs/example.json).

---

## JSON output

`--json` sends a machine-readable result to **stdout** and moves all human output to **stderr**, so you can safely pipe it.

```bash
./run.sh generate "a lake at dawn" --json | jq -r '.output_path'
```

```json
{
  "success": true,
  "output_path": "/path/to/output/a_lake_at_dawn_1x1_2K_20261011_104636.webp",
  "aspect_ratio": "1:1",
  "resolution": "2K",
  "format": "webp",
  "cost_usd": 0.0612,
  "attempts": 1,
  "seconds": 21.4,
  "model": "gemini-nano-banana-2.1",
  "thinking": null,
  "text_response": null
}
```

Batch returns totals plus an array of individual images:

```json
{
  "success": true,
  "total": 3,
  "successful": 3,
  "failed": 0,
  "interrupted": false,
  "cost_usd": 0.508,
  "images": [{ "prompt": "...", "output_path": "...", "success": true, "error": null }]
}
```

When something fails, you get `{"success": false, "error": "..."}` and a non-zero exit code.

---

## Reference images

Attach an image to the prompt to steer the model's style or content:

```bash
./run.sh generate "Reimagine this scene at night, neon reflections on wet asphalt" -ref photo.jpg -a 16:9
```

In batch jobs, use `"reference_path": "references/photo.jpg"`.

When you edit from a reference, say **what should change and what should stay the same**. That's the biggest difference between generating and editing:

> Replace the background with a seamless deep navy studio backdrop. Keep the product, its label, and the lighting exactly the same.

This CLI sends **one** reference per job. The models themselves handle more (2.1 up to 10 objects and 4 characters, Pro 6 objects, 5 characters and 3 style references), so for compositing from several references, call the API directly.

---

## Layered SVG (Nano Banana 3)

`--svg` asks Nano Banana 3 for an **editable, layered SVG** instead of a flat image. You can move an object or rewrite the headline afterwards in a browser, Figma or a text editor, without regenerating.

```bash
./run.sh generate "A LinkedIn event banner: warm off-white background, a hand-drawn laptop on the right, headline 'Vibe coding v praxi' in bold dark sans-serif top left, smaller line 'Brno · 12. 3. 2027' below it" -m 3 --svg -a 16:9 -r 2K
# image → layered SVG: decompose an existing design
./run.sh generate "Recreate this poster as a clean layered design" -m 3 --svg -ref poster.png -r 1K
```

You get two files: `<name>.svg` and `<name>.preview.png` (the flattened render). What's inside the SVG, from our tests on 2026-12-14:

- **Named `<g>` layers** (`layer-background`, `layer-laptop`, `layer-typography`, …).
- **Text as real `<text>` elements**, Czech diacritics intact, fonts pulled from Google Fonts via `@import` (rendering needs internet; outline or embed the font before print).
- **Objects are raster layers**, PNG with alpha embedded as base64 — not vector paths. Moving them is easy, recolouring them isn't. That's also why files are 3–11 MB.

Limits: `-m 3` only, `1K` or `2K` (raster layers cap at 2K), reference must be PNG/JPEG/WebP, `-f` is ignored. One image takes 35–60 s.

Cost: each embedded raster layer bills as an output image, the SVG markup and thinking as text, the preview is free. Measured: **$0.10–0.13** at 1K–2K (two raster layers), roughly double a flat 2K image.

> Under the hood this uses Google's **Interactions API** (`image_config.task = "svg_layering"`). The regular `generateContent` endpoint on the Gemini Developer API rejects that field with 400.

---

## Prompting guide

Based on Google's [Nano Banana prompting guide](https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana) and the [image generation documentation](https://ai.google.dev/gemini-api/docs/image-generation).

**The model reasons over the prompt, so describe a scene instead of listing keywords.** A coherent paragraph almost always beats a pile of comma-separated tags.

### The formula

```
[Subject] + [Action] + [Location/context] + [Composition] + [Style]
```

> A striking fashion model wearing a tailored brown dress **[subject]**, posing with a confident, statuesque stance **[action]**, against a seamless deep cherry red studio backdrop **[context]**, medium-full shot, centre-framed **[composition]**, fashion editorial style shot on medium-format analog film with pronounced grain **[style]**.

### Do and don't

| Do | Don't |
|---|---|
| Write full sentences that describe the scene | Dump keyword lists (`cat, 8K, cinematic, detailed`) |
| **Phrase things positively:** "an empty street" | Rely on negatives: "no cars, no people" |
| Direct the camera: "low-angle shot", "macro", "f/1.8" | Leave composition and lighting to chance |
| Name materials: "navy tweed", "ornate engraved silver" | Say just "jacket", "armour" |
| Put exact text in quotes and name the font | Hope the text comes out on its own |
| Iterate with short edits, one change at a time | Cram every idea into one giant prompt |
| Use one style sentence across the whole series | Change the wording and wonder why the series doesn't hold together |
| State the purpose: "hero banner for a fintech landing page" | Assume the model will infer the purpose |

**Describe what you *want*, not what you don't.** "A plain seamless background" works, while "no clutter, no text, no logos" often gives you exactly what you excluded.

### Text in images

These models can render legible, stylised text: logos, posters, infographics, menus.

1. Put the exact words in **quotes**.
2. Describe the typography: *"in a heavy blocky Impact font"*, *"in a thin minimalist sans-serif"*.
3. Say where it goes: *"across the top third"*.

> A high-end glossy commercial beauty shot of a minimalist nude-coloured moisturiser jar on a warm studio background. Render the word "GLOW" in a flowing elegant brush script above the product, and "10% OFF" in a heavy blocky font beneath it.

### Consistency across a series

Use the same style sentence, the same lighting vocabulary and the same aspect ratio in every prompt of a series. If you also need to keep the subject consistent, send the same reference with every job.

### Known weaknesses

- Dense or very small text can still come out imperfect, so keep the layout simple and iterate.
- The models don't know the latest people, products and events (2.1 supports grounding with Google Search, but this CLI doesn't enable it).
- Thinking tokens are billed even though you never see them. The CLI includes them in `cost_usd`.
- Czech isn't on the list of languages Google names as best supported. It came out without errors in our test, but check every string. The models like to turn headlines into ALL CAPS.

---

## Rate limits and reliability

Limits depend on your billing tier and you can see them in the [rate limit dashboard in AI Studio](https://aistudio.google.com/rate-limit). Image models are also measured in **IPM** (images per minute), not just in requests and tokens.

How this CLI behaves:

- **429 (rate limit) and 5xx** → retries up to three times with exponential backoff **and jitter**, capped at 60&nbsp;s. Jitter matters when several batches run at once. Without it they would all retry at the same moment and hit the same wall.
- **400 / 401 / 403 / 404** → fails immediately. An invalid prompt or a wrong key fails the same way every time; retrying only burns quota.
- **Prompts caught by the safety filter** → reported as `Content filtered` and not retried.
- **Batch** waits `--delay` seconds between images (1&nbsp;s by default). Raise it if you keep hitting IPM limits.

---

## Claude Code skill

The [`skill/`](skill/) folder contains a Claude Code skill that teaches your agent this tool: commands, pricing, prompting rules and what the model can and can't do. Installation guide (in Czech): **[skill/INSTALL.md](skill/INSTALL.md)**.

```bash
mkdir -p ~/.claude/skills
cp -R skill/nanobanana ~/.claude/skills/nanobanana
# then replace <NANOBANANA_APP_DIR> in the skill with the path to this repo
```

Then ask Claude Code for an image and the agent runs this CLI for you.

---

## Development

```bash
source .venv/bin/activate
python -m pytest tests/ -q     # offline tests, no API calls
ruff check nanobanana/         # lint
```

Code layout:

| File | Responsible for |
|---|---|
| `nanobanana/config.py` | Models, defaults, enums, validators, pricing, retry decisions |
| `nanobanana/generator.py` | Gemini API calls, retries and backoff, saving in the chosen format |
| `nanobanana/batch.py` | Parsing and validating the job file, sequential batch run |
| `nanobanana/cli.py` | Typer commands, human output and `--json` |
| `nanobanana/utils.py` | Cleaning and building file names |

Architecture notes an AI agent needs are in **[CLAUDE.md](CLAUDE.md)**, and how the Gemini image API behaves in practice is in **[docs/api-notes.md](docs/api-notes.md)**.

---

## Troubleshooting

**`Missing API key`**: `.env` doesn't exist or has no `GEMINI_API_KEY`. Copy `.env.example` to `.env` and paste in your key.

**`404` / model not found**: the project the key belongs to may not have access to image generation, or the model ID has been retired. Compare the current ID in `nanobanana/config.py` with the [model list](https://ai.google.dev/gemini-api/docs/models).

**`429 RESOURCE_EXHAUSTED`**: you hit a rate limit or a spending cap. The CLI retries with backoff. If it keeps happening, raise `--delay` or check your tier in AI Studio.

**`Content filtered`**: the prompt triggered the safety filter. Rephrase it; repeating the same words won't help.

**`Virtual environment not found`**: run `./setup.sh`.

**Old Python**: it needs 3.11+. `setup.sh` prints which interpreters it found.

---

## License

MIT, see [LICENSE](LICENSE).

## Author

[Jindřich Fáborský](https://www.faborsky.com), marketer and educator from Brno, Czech Republic. I teach marketers to build their own tools with AI.
