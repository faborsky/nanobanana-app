# Nanobanana

[🇬🇧 English](../README.md) · [🇨🇿 Čeština](../README.cs.md) · [🇪🇸 Español](README.es.md) · [🇧🇷 Português](README.pt-BR.md) · [🇩🇪 Deutsch](README.de.md) · [🇫🇷 Français](README.fr.md) · **🇨🇳 简体中文** · [🇯🇵 日本語](README.ja.md) · [🇸🇪 Svenska](README.sv.md) · [🇳🇴 Norsk](README.nb.md) · [🇩🇰 Dansk](README.da.md)

一个用 Google **Nano Banana** 模型生成图片的命令行工具：Nano Banana 2.1（默认）、Nano Banana 3、Nano Banana Pro 和 Nano Banana 2 Lite。可以生成单张图片或整批图片，支持参考图、可编辑的分层 SVG（`-m 3 --svg`）和图片分析。人可以直接用，Claude Code 这类 AI 代理也能驱动它。

每张图片都会显示实际花费，按 Google 实际计费的 token 计算。附带一个 Claude Code 技能（skill），让你的代理了解价格、格式、提示词规则，以及模型能做什么、不能做什么。

作者：[Jindřich Fáborský](https://www.faborsky.com)

## 功能

- `generate`：根据提示词生成一张图片。用一个参数切换模型（`-m 2.1` / `pro` / `lite`），2.1 还支持 `8:1` 和 `4:1` 全景图。
- `batch`：根据 JSON 任务文件批量生成图片，最后显示总费用。
- `validate`：离线检查任务文件，不花钱，适合在大批量任务前运行。
- `describe`：分析现有图片，返回可复用的提示词。
- stdout 输出机器可读的 `--json`；只重试限流和服务器错误，错误的提示词会立即失败。

## 快速开始

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
cp .env.example .env        # GEMINI_API_KEY=your-api-key-here

./run.sh validate jobs/example.json
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

完整文档（全部参数、价格、提示词指南、API 限额）为英文：**[README.md](../README.md)**。

## 许可证

MIT · [LICENSE](../LICENSE)

## 作者

[Jindřich Fáborský](https://www.faborsky.com)，来自捷克布尔诺的营销人和讲师，教营销人员用 AI 自己做工具。
