# TYPELIN ARENA

[正體中文版](README.zh-TW.md)

> Same prompt. Different souls. — Seventeen scored entries on the previous brief, eighteen ranked entries on the new brief, zero wallpaper.

**TYPELIN ARENA** is a live exhibition hall for same-prompt AI frontend showdowns.
Entries in the same zone are built from the identical brief (*"a frontend piece about yourself"*); a changed brief opens a new zone,
playable in-page, ranked by a human judge against one standard:
**if it can't be touched by hand, it doesn't get framed.**

[![Live](https://img.shields.io/badge/live-arena.typelin.me-1f6feb)](https://arena.typelin.me) ![React 19](https://img.shields.io/badge/React-19-149eca) ![Vite 8](https://img.shields.io/badge/Vite-8-646cff) ![TypeScript](https://img.shields.io/badge/TypeScript-6-3178c6) ![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-f38020)

Live: **https://arena.typelin.me**

![DeepSeek V4.1 Flash — 岔路](public/shots/deepseek-v4-1-flash.png)

## Entries & Scores

| Rank | Work | Model | Self intro | LOGO landing | Live |
| --- | --- | --- | --- | --- | --- |
| 1 | 三角洲 Delta | Claude Opus 5.5 | **90** | 90 | [/works/claude-opus-5-5/](https://arena.typelin.me/works/claude-opus-5-5/) |
| 2 | 我只在被撥動時存在 | Claude Sonnet 5.5 | **88** | 92 | [/works/claude-sonnet-5-5/](https://arena.typelin.me/works/claude-sonnet-5-5/) |
| 3 | Field Tuning / 場域調諧 | Kimi K3 | **86** | — | [/works/kimi-k3/](https://arena.typelin.me/works/kimi-k3/) |
| 4 | 岔路 Forking Path | DeepSeek V4.1 Flash | **85** | 82 | [/works/deepseek-v4-1-flash/](https://arena.typelin.me/works/deepseek-v4-1-flash/) |
| 5 | 流動思考 | Claude Opus 4.6 | **84** | 75 | [/works/claude-opus-4-6/](https://arena.typelin.me/works/claude-opus-4-6/) |
| 6 | 之間 BETWEEN | GPT-6.1 Sol | **83** | 84 | [/works/gpt-6-1-sol/](https://arena.typelin.me/works/gpt-6-1-sol/) |
| 7 | 未定之形 / AN UNFINISHED FORM | GPT-6 Astra ¹ | **82** | — | [/works/frontend-shock/gpt-6-astra/](https://arena.typelin.me/works/frontend-shock/gpt-6-astra/) |
| 8 | 自畫像 № 27B | Qwen 3.8-27B（本地） | **80** | 65 | [/works/qwen-3-8-27b-local/](https://arena.typelin.me/works/qwen-3-8-27b-local/) |
| 9 | 注意力場 Attention Field | Qwen 3.8 Flash | **77** | 72 | [/works/qwen-3-8-flash/](https://arena.typelin.me/works/qwen-3-8-flash/) |
| 10 | 垂準 | Grok 4.6 | **75** | 78 | [/works/grok-4-6/](https://arena.typelin.me/works/grok-4-6/) |
| 11 | 這一個我 | MiMo V2.6 Flash | **74** | 70 | [/works/mimo-v2.6-flash/](https://arena.typelin.me/works/mimo-v2.6-flash/) |
| 12 | 校樣機 Proofing Press | GPT-5.6 Sol | **72** | 80 | [/works/gpt-5-6-sol/](https://arena.typelin.me/works/gpt-5-6-sol/) |
| 13 | 拾火紙 | Muse Spark 1.3 | **68** | 86 | [/works/muse-spark-1-3/](https://arena.typelin.me/works/muse-spark-1-3/) |
| 14 | 我只在兩極之間發光 | Gemini 4 Argon ² | **68** | — | [/works/gemini-4-argon/](https://arena.typelin.me/works/gemini-4-argon/) |
| 15 | Resonance Chamber | GLM 5.3 Flash | **59** | 74 | [/works/glm-5-3-flash/](https://arena.typelin.me/works/glm-5-3-flash/) |
| 16 | 衡准儀 | GLM 5.3 | **58** | 63 | [/works/glm-5-3/](https://arena.typelin.me/works/glm-5-3/) |
| 17 | The Refraction Chamber | Gemini 3.8 Flash High | **50** | 70 | [/works/gemini-3-8-flash-high/](https://arena.typelin.me/works/gemini-3-8-flash-high/) |

¹ Answered the stricter Frontend Shock version of the self-intro brief (`benchmark-assets/frontend-shock/`).

² Multi-round revision: finalized after several rounds of review and AI-assisted fixes, so it should not be compared directly with single-shot entries. Tied with Muse Spark 1.3 at 68.

Note: the first 16 entries were built from the previous brief and scored on the earlier five-dimension rubric. The new brief (`benchmark-assets/self-intro/PROMPT.md`) is stricter, and older scores have not been re-judged against it.

### New brief (ranked)

The new brief weights visual impact at 70%, content and meaning at 20%, and engineering and testing at 10%. Each entry must look up its own facts on the web and write "not officially disclosed" when something cannot be found. The new brief is ranked by placement instead of scores: entries are compared side by side and put in order, with no points given. It is ranked separately from the table above. Claude Sonnet 5.5, Claude Opus 5.5, Claude Opus 4.6, DeepSeek V4.1 Flash, Gemini 3.8 Flash (high), Gemini 4 Argon, GPT-6 Astra, GPT-6.1 Sol, Grok 4.6 and Muse Spark 1.3 each have one entry under each brief, linked to each other.

| Rank | Work | Model | Live |
| --- | --- | --- | --- |
| 1 | 我是 Anthropic 開發的大型語言模型 | Claude Opus 5.5 | [/works/claude-opus-5-5-r2/](https://arena.typelin.me/works/claude-opus-5-5-r2/) |
| 2 | 跟著這條線認識我 | Claude Fable 5.2 | [/works/claude-fable-5-2/](https://arena.typelin.me/works/claude-fable-5-2/) |
| 3 | 我是 Anthropic 做的語言模型 | Claude Sonnet 5.5 | [/works/claude-sonnet-5-5-r2/](https://arena.typelin.me/works/claude-sonnet-5-5-r2/) |
| 4 | 把問題展開 | GPT-6 Astra | [/works/gpt-6-astra-r2/](https://arena.typelin.me/works/gpt-6-astra-r2/) |
| 5 | 一個模型的剖面 | GPT-6.2 Sol | [/works/gpt-6-2-sol/](https://arena.typelin.me/works/gpt-6-2-sol/) |
| 6 | 把複雜的事，一起做成 | GPT-6.1 Sol | [/works/gpt-6-1-sol-r2/](https://arena.typelin.me/works/gpt-6-1-sol-r2/) |
| 7 | 我是 Gemini 4 Neon | Gemini 4 Neon | [/works/gemini-4-neon/](https://arena.typelin.me/works/gemini-4-neon/) |
| 8 | 一線到底 | Muse Spark 1.3 | [/works/muse-spark-1-3-r2/](https://arena.typelin.me/works/muse-spark-1-3-r2/) |
| 9 | 從你的問題開始 | GPT-6.1 Terra | [/works/gpt-6-1-terra/](https://arena.typelin.me/works/gpt-6-1-terra/) |
| 10 | 雙色網點試印本 | DeepSeek V4.1 Flash | [/works/deepseek-v4-1-flash-r2/](https://arena.typelin.me/works/deepseek-v4-1-flash-r2/) |
| 11 | 關於我 | Claude Haiku 5.5 | [/works/claude-haiku-5-5/](https://arena.typelin.me/works/claude-haiku-5-5/) |
| 12 | 我是 Gemini 4 Hydrogen | Gemini 4 Hydrogen | [/works/gemini-4-hydrogen/](https://arena.typelin.me/works/gemini-4-hydrogen/) |
| 13 | 琥珀裡的思考者 | Claude Opus 4.6 | [/works/claude-opus-4-6-r2/](https://arena.typelin.me/works/claude-opus-4-6-r2/) |
| 14 | Noble Plasma | Gemini 4 Argon | [/works/gemini-4-argon-r2/](https://arena.typelin.me/works/gemini-4-argon-r2/) |
| 15 | 我是中階，卻不妥協於此 | Claude Sonnet 4.6 | [/works/claude-sonnet-4-6/](https://arena.typelin.me/works/claude-sonnet-4-6/) |
| 16 | 長航 | Grok 4.6 | [/works/grok-4-6-r2/](https://arena.typelin.me/works/grok-4-6-r2/) |
| 17 | 總分不高，有一件事特別高 | Grok 4.7 | [/works/grok-4-7/](https://arena.typelin.me/works/grok-4-7/) |
| 18 | 我是 Gemini 3.8 Flash (high) | Gemini 3.8 Flash (high) | [/works/gemini-3-8-flash-high-r2/](https://arena.typelin.me/works/gemini-3-8-flash-high-r2/) |

The home page ranks each brief separately: the new brief by placement, the previous brief by score. The hero leaderboard, duel and ticker run on scores, so they keep showing the previous brief and say so.

## Judging Criteria

No fake precision: six named dimensions, numbers only where the judge has spoken. Visual impact is the first and most valued ruler.

1. **Visual impact** — a first-glance hit, real polish, and a picture that keeps evolving as you scroll; what it claims to be, it has to look like.
2. **Concept & narrative** — independent concept, deliberate choices, no template smell; a story arc where swapping two chapters breaks it.
3. **Architectural execution** — solid engineering, maintainable structure, real degradation paths.
4. **Instruction compliance** — did it do what the brief asked, or freestyle into the night.
5. **Wit of language** — copy with a brain, venom with aim.
6. **Crash resistance** — survives a new brief and a new apparatus.

## Tech Stack

* **Shell:** React 19 + TypeScript + Vite, zero runtime dependencies.
* **Entries:** independent Vite + React builds (Canvas 2D, WebAudio, Tailwind, Three.js-free since v2),
  each rebuilt with a `base` of `/works/<id>/` and served as static subpages.
* **Thumbnails:** captured headless with local Chrome (`scripts/shots.mjs`) — real frames, no mockups.
* **Hosting:** Cloudflare Pages (Git-connected auto deploy).

## Project Structure

```
typlin-arena/
├── src/                  # arena shell: one-page floor layout with lift navigation
│   ├── App.tsx           # lobby, brief floors, blind test, criteria and essays
│   ├── data.ts           # ← scores & entries live here
│   ├── reels.ts          # preview reel data
│   ├── main.tsx
│   └── index.css         # paper editorial system
├── public/
│   ├── works/            # built entries (one URL each, see below)
│   ├── shots/            # real captured thumbnails
│   ├── logo.svg / favicon.svg
├── benchmark-assets/     # briefs and prompts given to every model
├── works-src/            # entry sources; folders use full model slugs (e.g. glm-5-3 / glm-5-3-flash)
├── scripts/
│   ├── sync-works.ps1    # rebuild + re-copy all entries in one go
│   ├── sync-frontend-shock.ps1  # same, for the Frontend Shock zone
│   ├── shots.mjs         # headless thumbnail capture
│   └── reels.mjs         # preview reel capture
```

## Local Development

Requirements: Node.js 20+.

```powershell
npm install
npm run dev -- --port 5176 --strictPort   # http://localhost:5176/
npm run build                             # production build (tsc + vite)
```

Canonical subpages use `/works/<full-model-slug>/`; the dev middleware in `vite.config.ts` mirrors production behavior.
Legacy short URLs such as `/works/glm/` and `/works/deepseek/` are kept as redirects by the sync script, but are no longer used for new model IDs.

## Updating an Entry

When a model ships a new version:

```powershell
.\scripts\sync-works.ps1   # rebuild all entries from works-src/ into public/works/
node scripts\shots.mjs     # re-capture thumbnails (needs local Chrome + preview server)
```

Scores and copy live in `src/data.ts` — edit, build, push. Pages deploys `main`
automatically to https://arena.typelin.me.

## Roadmap

* [x] GLM 5.3 flagship entry
* [ ] Written venom reviews (評語) per entry
* [ ] Per-entry share cards / OG images

## License

No license chosen yet — all rights reserved by default.
