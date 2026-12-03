# TYPELIN ARENA

[English](README.md)

> 同一道題，各家靈魂。—— 十七件已評分的舊題目作品，加上十八件排定名次的新題目作品，拒絕牆紙。

**TYPELIN ARENA** 是一座同題 AI 前端實測展廳。
同一區的參賽作品都用同一道題目做出來（*「關於你自己」的前端作品*），題目改版就另開一區，
站內直接動手試玩，真人按單一標準評分：
**不能被手改變的東西，不裝幀。**

[![Live](https://img.shields.io/badge/live-arena.typelin.me-1f6feb)](https://arena.typelin.me) ![React 19](https://img.shields.io/badge/React-19-149eca) ![Vite 8](https://img.shields.io/badge/Vite-8-646cff) ![TypeScript](https://img.shields.io/badge/TypeScript-6-3178c6) ![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages-f38020)

線上展廳：**https://arena.typelin.me**

![DeepSeek V4.1 Flash — 岔路](public/shots/deepseek-v4-1-flash.png)

## 參賽作品與分數

| 名次 | 作品 | 模型 | 自我介紹 | LOGO 落地 | 站內分頁 |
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

¹ 作答的是要求更嚴的 Frontend Shock 版自我介紹題（`benchmark-assets/frontend-shock/`）。

² 多輪修訂版：經評審與 AI 協作多輪指出問題後才定稿，不宜與單次提交的作品直接比較。與 Muse Spark 1.3 同為 68 分。

註：前 16 件作品出自舊題目、以舊的五維尺規評分。新題目（`benchmark-assets/self-intro/PROMPT.md`）更嚴格，舊分數尚未用新題目重評。

### 新題目（名次制）

題目改為視覺表現力七成、內容與寓意兩成、工程與測試一成，並要求作品先上網查證自己的資料，查不到的寫「官方未公開」。新題目採名次制：作品並排比較、只排先後，不打分，與上表的舊題目分開排名。Claude Sonnet 5.5、Claude Opus 5.5、Claude Opus 4.6、DeepSeek V4.1 Flash、Gemini 3.8 Flash (high)、Gemini 4 Argon、GPT-6 Astra、GPT-6.1 Sol、Grok 4.6、Muse Spark 1.3 在兩個題目下各有一件作品，兩張卡互相連結。

| 名次 | 作品 | 模型 | 站內分頁 |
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

首頁新題目與舊題目分區，各排各的：新題目看名次，舊題目看分數。首屏榜單、對決與跑馬燈靠分數運作，所以固定顯示舊題目並標明。
毒舌評語待補——先評分，後動刀。

## 評分尺規

不玩假精確：六個具名維度，有評分的地方才有數字。第一維視覺表現力是最看重的一把尺。

1. **視覺表現力**——第一眼有沒有衝擊，畫面精不精，往下滑會不會一路演化；說是什麼，看起來就得像什麼。
2. **概念與敘事**——概念是否獨立，選擇是否主動，有沒有模板味；往下滑有起承轉合，章節對調就講不通。
3. **架構實現**——工程是否紮實，結構是否可維護，降級是否成立。
4. **指令遵從**——有沒有照題目做事，還是各說各話。
5. **語感機智**——文案有沒有腦，毒舌有沒有準頭。
6. **翻車抗性**——換一道題、換一個裝置，還站不站得住。

## 技術棧

* **主站殼：** React 19 + TypeScript + Vite，零第三方依賴。
* **參賽作品：** 各自獨立的 Vite + React 打包（Canvas 2D、WebAudio、Tailwind），
  以 `base: /works/<id>/` 重打，靜態子路徑併站部署。
* **縮圖：** 本機 Chrome 無頭實截（`scripts/shots.mjs`），真實幀、非示意圖。
* **託管：** Cloudflare Pages（Git 連動自動部署）。

## 項目結構

```
typlin-arena/
├── src/                  # 主站殼：單頁樓層式版面＋電梯導覽
│   ├── App.tsx           # 大廳、各題目樓層、盲測、尺規與評測誌
│   ├── data.ts           # ← 分數與作品資料都在這
│   ├── reels.ts          # 預覽短片資料
│   ├── main.tsx
│   └── index.css         # 紙面編輯設計系統
├── public/
│   ├── works/            # 各件成品（每個一個網址，見上表）
│   ├── shots/            # 真實截取縮圖
│   ├── logo.svg / favicon.svg
├── benchmark-assets/     # 發給每個模型的題目與提示詞
├── works-src/            # 各件源碼；資料夾一律使用完整模型 slug（例 glm-5-3 / glm-5-3-flash）
├── scripts/
│   ├── sync-works.ps1    # 一行重打＋同步全部作品
│   ├── sync-frontend-shock.ps1  # 同上，Frontend Shock 區
│   ├── shots.mjs         # 無頭縮圖截取
│   └── reels.mjs         # 預覽短片截取
```

## 本地開發

需求：Node.js 20+。

```powershell
npm install
npm run dev -- --port 5176 --strictPort   # http://localhost:5176/
npm run build                             # 生產建置（tsc + vite）
```

正式子路徑一律使用 `/works/<完整模型-slug>/`；dev 由 `vite.config.ts` 的中介層對齊 production。
歷史短網址（例如 `/works/glm/`、`/works/deepseek/`）由同步腳本保留 redirect，不再作為新模型命名方式。

## 更新作品

模型出新版時：

```powershell
.\scripts\sync-works.ps1   # 從 works-src/ 重打全部作品到 public/works/
node scripts\shots.mjs     # 重截縮圖（需本機 Chrome＋preview 服務）
```

分數與文案在 `src/data.ts` 改，建置、推送，Pages 會把 `main` 自動部署到
https://arena.typelin.me。

## 路線圖

* [x] GLM 5.3 旗艦參賽
* [ ] 每件毒舌評語（評語）
* [ ] 每件分享卡 / OG 圖

## 授權

尚未選擇授權——預設版權所有。
