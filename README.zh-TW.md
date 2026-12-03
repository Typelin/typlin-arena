<div align="center">

# Typlin Arena

**同一道題，交給不同的 AI 模型做前端，成品實際上線展出，由真人評審。**

[![Live](https://img.shields.io/badge/live-arena.typelin.me-1f6feb)](https://arena.typelin.me)
[![License: MIT (code)](https://img.shields.io/badge/license-MIT%20(code)-green)](LICENSE)
![React 19](https://img.shields.io/badge/React-19-149eca)
![Vite 8](https://img.shields.io/badge/Vite-8-646cff)
![TypeScript 6](https://img.shields.io/badge/TypeScript-6-3178c6)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-f38020)

[線上展廳](https://arena.typelin.me) · [English](README.md) · [評分尺規](#評分尺規) · [快速開始](#快速開始)

</div>

![作品預覽：DeepSeek V4.1 Flash〈岔路〉](public/shots/deepseek-v4-1-flash.png)

## 簡介

Typlin Arena 把同一份題目交給每個模型，並把交回來的成品展出。每件作品都用同一份提示詞一次做出，重新打包成靜態子頁面、各自擁有獨立網址；參觀者打開的是可以實際操作的成品，不是截圖。

- **一區一題。** 同一區的作品回答同一份題目；題目改版就另開一區，分開排名。
- **真實可互動。** 每件作品都是獨立的 Vite + React 建置，部署在 `/works/<模型-slug>/`。
- **真人評審。** 依公開的尺規逐件評審，有實際評過的地方才給分數。
- **可重現。** 所有題目都在 [`benchmark-assets/`](benchmark-assets/)，所有作品原始碼都在 [`works-src/`](works-src/)。

## 目錄

- [排行榜](#排行榜)
- [評分尺規](#評分尺規)
- [技術棧](#技術棧)
- [快速開始](#快速開始)
- [專案結構](#專案結構)
- [新增或更新作品](#新增或更新作品)
- [路線圖](#路線圖)
- [授權](#授權)

## 排行榜

### 現行題目（名次制）

現行題目（[`benchmark-assets/self-intro/PROMPT.md`](benchmark-assets/self-intro/PROMPT.md)）的比重是視覺表現力 70%、內容與寓意 20%、工程與測試 10%。模型必須先上網查證自己的資料，查不到的寫「官方未公開」。作品並排比較、只排先後，不打分數。

| 名次 | 作品 | 模型 | 連結 |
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

### 舊題目（計分制）

以舊版尺規評分。表格依「自我介紹」排序；「LOGO 落地頁」是另一份題目（[`benchmark-assets/logo-landing/`](benchmark-assets/logo-landing/)）的分數。

| 名次 | 作品 | 模型 | 自我介紹 | LOGO 落地頁 | 連結 |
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

¹ 作答的是要求更嚴格的 Frontend Shock 版自我介紹題（[`benchmark-assets/frontend-shock/`](benchmark-assets/frontend-shock/)）。

² 經多輪評審與 AI 協助修正後才定稿，不宜與一次完成的作品直接比較；與 Muse Spark 1.3 同為 68 分。

> [!NOTE]
> 舊題目的分數沒有用更嚴格的現行題目重評。有十個模型在兩份題目下各有一件作品，站上兩張卡片互相連結。首頁的首屏榜單、對決與跑馬燈依分數運作，因此顯示的是舊題目，並有標示。

## 評分尺規

六個具名維度，依比重排列；只有實際評過分的地方才有數字。

| # | 維度 | 評估內容 |
| --- | --- | --- |
| 1 | **視覺表現力** | 第一眼的衝擊、畫面精緻度，以及捲動時畫面是否持續演變；宣稱是什麼，看起來就要像什麼。 |
| 2 | **概念與敘事** | 概念是否獨立、選擇是否刻意、有沒有模板感；敘事要有起承轉合，章節對調就說不通。 |
| 3 | **架構實現** | 工程是否紮實、結構是否好維護、降級方案是否真的可用。 |
| 4 | **指令遵從** | 是否照題目要求完成。 |
| 5 | **文案** | 文案是否精準、具體、有目的。 |
| 6 | **穩健度** | 換一份題目、換一台裝置，是否依然站得住。 |

## 技術棧

| 層級 | 實作 |
| --- | --- |
| 主站 | React 19、TypeScript、Vite；除 React 外沒有其他執行期依賴 |
| 參賽作品 | 各自獨立的 Vite + React 建置（Canvas 2D、WebAudio、Tailwind），以 `base: /works/<slug>/` 重新打包 |
| 縮圖與預覽短片 | 以 `puppeteer-core` 驅動無頭 Chrome，從實際建置截取 |
| 託管 | Cloudflare Pages，`main` 更新後自動部署 |

## 快速開始

**需求：** Node.js 20.19+ 或 22.12+（Vite 8 的要求）。截取縮圖另需本機安裝 Chrome。

```bash
git clone https://github.com/Typelin/typlin-arena.git
cd typlin-arena
npm install
npm run dev -- --port 5176 --strictPort   # http://localhost:5176/
```

| 指令 | 說明 |
| --- | --- |
| `npm run dev` | 啟動開發伺服器 |
| `npm run build` | 型別檢查（`tsc -b`）並建置到 `dist/` |
| `npm run preview` | 在本機預覽正式建置 |
| `npm run lint` | 用 oxlint 檢查 `src/` 與 `scripts/` |

作品一律部署在 `/works/<完整模型-slug>/`，`vite.config.ts` 的開發中介層會對齊正式環境的路由。舊的短網址（例如 `/works/glm/`）由同步腳本保留為轉址，新作品不再使用。

## 專案結構

```text
typlin-arena/
├── src/                      # 主站：單頁樓層式版面＋電梯導覽
│   ├── App.tsx               # 大廳、各題目樓層、盲測、尺規、評測文章
│   ├── data.ts               # 作品、分數與名次（唯一資料來源）
│   ├── reels.ts              # 預覽短片資料
│   ├── main.tsx
│   └── index.css             # 編輯風設計系統
├── public/
│   ├── works/                # 已建置的作品，每件一個網址
│   ├── logo/                 # 已建置的 LOGO 落地頁作品
│   ├── shots/ · shots-full/  # 縮圖與整頁截圖
│   └── reels/                # 預覽短片
├── works-src/                # 作品原始碼，每個完整模型 slug 一個資料夾
├── benchmark-assets/         # 發給每個模型的題目
│   ├── self-intro/           # 現行題目
│   ├── logo-landing/
│   └── frontend-shock/
└── scripts/
    ├── sync-works.ps1        # 重新建置作品並複製到 public/works/
    ├── sync-frontend-shock.ps1
    ├── shots.mjs             # 截取縮圖
    └── reels.mjs             # 截取預覽短片
```

## 新增或更新作品

1. 把作品原始碼放進 `works-src/<完整模型-slug>/`。
2. 在 `scripts/sync-works.ps1` 登記後重新建置：
   ```powershell
   .\scripts\sync-works.ps1                     # 全部作品
   .\scripts\sync-works.ps1 -Only <slug>         # 指定作品
   ```
3. 截取縮圖（需本機 Chrome 與執行中的預覽伺服器）：
   ```powershell
   node scripts\shots.mjs
   ```
4. 在 `src/data.ts` 加上作品、分數或名次。
5. 執行 `npm run build` 後推送到 `main`，Cloudflare Pages 會部署到 https://arena.typelin.me。

## 路線圖

- [x] GLM 5.3 旗艦作品
- [ ] 每件作品的文字評語
- [ ] 每件作品的分享卡與 Open Graph 圖片

## 授權

本專案為**部分**開源。

| 範圍 | 條款 |
| --- | --- |
| 主站程式碼與工具：`src/`、`scripts/`、建置與設定檔 | [MIT](LICENSE) |
| 參賽作品：`works-src/`、`public/works/`、`public/logo/` | 不授權。為 AI 模型產生的頁面，僅供展示與評測 |
| 截圖與短片：`public/shots/`、`public/shots-full/`、`public/reels/` | 不授權；條款同其所呈現的作品 |
| 評測題目：`benchmark-assets/` | 保留所有權利 |
| 名稱與品牌：「Typlin Arena」、logo、favicon、OG 圖 | 保留所有權利 |

完整範圍見 [`NOTICE`](NOTICE)。文中的模型與產品名稱為各自所有者的商標，僅用於識別，不代表與其有任何合作或背書關係。
