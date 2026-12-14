# Nanobanana

[🇬🇧 English](../README.md) · [🇨🇿 Čeština](../README.cs.md) · [🇪🇸 Español](README.es.md) · [🇧🇷 Português](README.pt-BR.md) · [🇩🇪 Deutsch](README.de.md) · [🇫🇷 Français](README.fr.md) · [🇨🇳 简体中文](README.zh-CN.md) · **🇯🇵 日本語** · [🇸🇪 Svenska](README.sv.md) · [🇳🇴 Norsk](README.nb.md) · [🇩🇰 Dansk](README.da.md)

Google の **Nano Banana** モデル（Nano Banana 2.1〔デフォルト〕、Nano Banana 3、Nano Banana Pro、Nano Banana 2 Lite）で画像を生成する CLI です。1 枚でもまとめてでも生成でき、参照画像、編集可能なレイヤー付き SVG（`-m 3 --svg`）、画像解析にも対応しています。人が直接使うことも、Claude Code のような AI エージェントに操作させることもできます。

画像ごとに、Google が実際に請求したトークンから計算した実費が表示されます。Claude Code 用のスキルも同梱しているので、エージェントが価格、フォーマット、プロンプトのルール、そしてモデルにできること・できないことを把握したうえで動きます。

作者：[Jindřich Fáborský](https://www.faborsky.com)

## できること

- `generate`：プロンプトから画像を 1 枚生成。モデルはフラグ 1 つで切り替え（`-m 2.1` / `pro` / `lite`）、2.1 では `8:1`・`4:1` のパノラマも可能。
- `batch`：JSON のジョブファイルから複数の画像を生成し、最後に合計費用を表示。
- `validate`：大きなバッチの前に、ジョブファイルをオフライン・無料でチェック。
- `describe`：既存の画像を解析し、再利用できるプロンプトを返す。
- 機械可読な `--json` を stdout に出力。リトライするのはレート制限とサーバーエラーだけで、不正なプロンプトはすぐに失敗します。

## クイックスタート

```bash
git clone https://github.com/faborsky/nanobanana-app.git
cd nanobanana-app
./setup.sh
cp .env.example .env        # GEMINI_API_KEY=your-api-key-here

./run.sh validate jobs/example.json
./run.sh generate "A weathered fisherman mending nets on a wooden dock at golden hour, warm rim light catching the salt spray, documentary photography" -a 16:9 -r 2K
```

完全なドキュメント（全フラグ、料金、プロンプトガイド、API の上限）は英語です：**[README.md](../README.md)**

## ライセンス

MIT · [LICENSE](../LICENSE)

## 作者

[Jindřich Fáborský](https://www.faborsky.com)、チェコ・ブルノ在住のマーケター・講師。マーケターが AI で自分のツールを作れるよう教えています。
