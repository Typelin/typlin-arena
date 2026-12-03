<div align="center">

# Typlin Arena

**A same-prompt benchmark for AI-built frontends, exhibited live and judged by hand.**

[![Live](https://img.shields.io/badge/live-arena.typelin.me-1f6feb)](https://arena.typelin.me)
[![License: MIT (code)](https://img.shields.io/badge/license-MIT%20(code)-green)](LICENSE)
![React 19](https://img.shields.io/badge/React-19-149eca)
![Vite 8](https://img.shields.io/badge/Vite-8-646cff)
![TypeScript 6](https://img.shields.io/badge/TypeScript-6-3178c6)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-f38020)

[Live site](https://arena.typelin.me) · [正體中文](README.zh-TW.md) · [Judging criteria](#judging-criteria) · [Getting started](#getting-started)

</div>

![Entry preview: DeepSeek V4.1 Flash, "Forking Path"](public/shots/deepseek-v4-1-flash.png)

## Overview

Typlin Arena gives every model the same brief and exhibits what comes back. Each entry is built once from the identical prompt, rebuilt as a static subpage and served at its own URL, so visitors can open and interact with the real result rather than a screenshot.

- **One brief per zone.** All entries in a zone answer the same prompt. When the brief changes, a new zone opens and is ranked separately.
- **Real, interactive entries.** Every entry is a standalone Vite + React build served under `/works/<model-slug>/`.
- **Human judging.** Entries are reviewed by a person against published criteria. Scores are given only where a judgment has been made.
- **Reproducible.** Every brief is checked in under [`benchmark-assets/`](benchmark-assets/), and every entry's source under [`works-src/`](works-src/).

## Contents

- [Leaderboard](#leaderboard)
- [Judging criteria](#judging-criteria)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Project structure](#project-structure)
- [Adding or updating an entry](#adding-or-updating-an-entry)
- [Roadmap](#roadmap)
- [License](#license)

## Leaderboard

### Current brief (ranked by placement)

The current brief ([`benchmark-assets/self-intro/PROMPT.md`](benchmark-assets/self-intro/PROMPT.md)) weights visual impact at 70%, content and meaning at 20%, and engineering and testing at 10%. Each model must research its own facts on the web and write "not officially disclosed" where nothing can be found. Entries are compared side by side and placed in order; no points are given.

| Rank | Entry | Model | Link |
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

### Previous brief (scored)

Scored on the earlier rubric. The *Self-intro* column ranks the table; *Logo landing* is the score for a separate brief ([`benchmark-assets/logo-landing/`](benchmark-assets/logo-landing/)).

| Rank | Entry | Model | Self-intro | Logo landing | Link |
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

¹ Answered the stricter Frontend Shock version of the self-intro brief ([`benchmark-assets/frontend-shock/`](benchmark-assets/frontend-shock/)).

² Finalized after several rounds of review and AI-assisted fixes; not directly comparable with single-shot entries. Tied with Muse Spark 1.3 at 68.

> [!NOTE]
> Previous-brief scores have not been re-judged against the stricter current brief. Ten models have an entry under both briefs, and their cards on the site link to each other. The hero leaderboard, duel and ticker on the home page are score-driven, so they show the previous brief and are labelled as such.

## Judging criteria

Six named dimensions, listed in order of weight. Numbers appear only where the judge has scored.

| # | Dimension | What is assessed |
| --- | --- | --- |
| 1 | **Visual impact** | First-glance impact, polish, and a picture that keeps evolving on scroll. It has to look like what it claims to be. |
| 2 | **Concept and narrative** | An independent concept, deliberate choices, no template feel; a story arc where reordering chapters would break it. |
| 3 | **Architectural execution** | Sound engineering, maintainable structure, working fallbacks. |
| 4 | **Instruction compliance** | Whether the entry does what the brief asks. |
| 5 | **Copywriting** | Copy that is sharp, specific and purposeful. |
| 6 | **Robustness** | Whether it holds up under a new brief and on different devices. |

## Tech stack

| Layer | Implementation |
| --- | --- |
| Arena shell | React 19, TypeScript, Vite; no runtime dependencies beyond React |
| Entries | Independent Vite + React builds (Canvas 2D, WebAudio, Tailwind), each rebuilt with `base: /works/<slug>/` |
| Thumbnails and reels | Captured from the live builds with headless Chrome via `puppeteer-core` |
| Hosting | Cloudflare Pages, deployed automatically from `main` |

## Getting started

**Prerequisites:** Node.js 20.19+ or 22.12+ (required by Vite 8). Thumbnail capture also needs a local Chrome install.

```bash
git clone https://github.com/Typelin/typlin-arena.git
cd typlin-arena
npm install
npm run dev -- --port 5176 --strictPort   # http://localhost:5176/
```

| Script | Description |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check (`tsc -b`) and build for production into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | Lint `src/` and `scripts/` with oxlint |

Entries are served from `/works/<full-model-slug>/`. The dev middleware in `vite.config.ts` mirrors production routing. Legacy short URLs such as `/works/glm/` are kept as redirects by the sync script and are not used for new entries.

## Project structure

```text
typlin-arena/
├── src/                      # Arena shell: one-page floor layout with lift navigation
│   ├── App.tsx               # Lobby, brief floors, blind test, criteria, essays
│   ├── data.ts               # Entries, scores and placements (single source of truth)
│   ├── reels.ts              # Preview reel metadata
│   ├── main.tsx
│   └── index.css             # Editorial design system
├── public/
│   ├── works/                # Built entries, one URL each
│   ├── logo/                 # Built logo-landing entries
│   ├── shots/ · shots-full/  # Captured thumbnails and full-page shots
│   └── reels/                # Preview reels
├── works-src/                # Entry sources, one folder per full model slug
├── benchmark-assets/         # Briefs given to every model
│   ├── self-intro/           # Current brief
│   ├── logo-landing/
│   └── frontend-shock/
└── scripts/
    ├── sync-works.ps1        # Rebuild entries and copy them into public/works/
    ├── sync-frontend-shock.ps1
    ├── shots.mjs             # Thumbnail capture
    └── reels.mjs             # Preview reel capture
```

## Adding or updating an entry

1. Put the entry's source in `works-src/<full-model-slug>/`.
2. Register it in `scripts/sync-works.ps1`, then rebuild:
   ```powershell
   .\scripts\sync-works.ps1                     # all entries
   .\scripts\sync-works.ps1 -Only <slug>         # selected entries
   ```
3. Capture thumbnails (requires local Chrome and a running preview server):
   ```powershell
   node scripts\shots.mjs
   ```
4. Add the entry, score or placement to `src/data.ts`.
5. Run `npm run build` and push to `main`. Cloudflare Pages deploys to https://arena.typelin.me.

## Roadmap

- [x] GLM 5.3 flagship entry
- [ ] Written reviews for each entry
- [ ] Per-entry share cards and Open Graph images

## License

This repository is **partially** open source.

| Scope | Terms |
| --- | --- |
| Arena code and tooling: `src/`, `scripts/`, build and config files | [MIT](LICENSE) |
| Exhibited entries: `works-src/`, `public/works/`, `public/logo/` | Not licensed. AI-generated pages shown for exhibition and evaluation only |
| Captures: `public/shots/`, `public/shots-full/`, `public/reels/` | Not licensed; same terms as the entries they depict |
| Benchmark briefs: `benchmark-assets/` | All rights reserved |
| Name and brand: "Typlin Arena", logo, favicon, OG image | All rights reserved |

See [`NOTICE`](NOTICE) for the full scope. Model and product names are trademarks of their respective owners and are used here for identification only; no affiliation or endorsement is implied.
