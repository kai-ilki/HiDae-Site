# CLAUDE.md — hidae-site

這份是交接說明。回覆 Kai 時請用繁體中文書面語（不要用粵語口語）。

## 這個 repo 是什麼
- HiDae（內部代號 InnerLight）的官網 landing page。HiDae 是一個心理投射卡 app：抽圖卡 → 翻字卡 → 用引導問題自我反思。強調「不是占卜」。
- 單一檔案 `index.html`（純 HTML/CSS，沒有 build step），英文，目標用戶是歐美。
- 以 GitHub Pages 從 `main` 分支根目錄發佈：https://kai-ilki.github.io/HiDae-Site/（大小寫有分，小寫版本會 404）
- App 本體在另一個 repo，網站刻意獨立放在這裡。
- **繁中版（2026-11-28 上線）**：`zh/index.html`，網址 https://kai-ilki.github.io/HiDae-Site/zh/ ，台灣＋香港的繁中社群帳號都連到這裡。
  - 兩頁各自獨立（CSS 也各自內嵌），改版面時**兩頁都要改**。中文頁的 asset 路徑是 `../assets/`。
  - 英文頁 `<head>` 有自動跳轉：瀏覽器語言是 zh* 且 localStorage `hidae-lang` 沒有值時，跳到 `zh/`。右上角的「中文／EN」切換會寫入 `hidae-lang`。
  - 中文用語：用「卡」不用「牌」（手機畫面例外，照 App 原樣顯示）；不寫價格（App 商店依地區顯示新台幣／港幣）。
  - **任何地方都不寫「Aria」**（Kai，2026-11-29）：Aria 不屬於這個 App 的概念。英文頁一律寫「Daemon」（你自己內在的聲音／潛意識），中文頁寫「潛意識」；散文、meta、alt、JSON-LD、手機畫面都一樣（畫面上的名字改用中性寫法，例如「Your Daemon」「你的潛意識」）。
  - SEO：兩頁的 `<head>` 各有 JSON-LD（MobileApplication、Organization、FAQPage）；FAQPage 的文字必須和頁面上 FAQ 區塊**一字不差**，改 FAQ 時兩邊一起改。`sitemap.xml` 改版時更新 lastmod。分享圖是 `assets/og.png`（英）和 `assets/og-zh.png`（中），1200×630。
  - **對中文讀者用「潛意識」，不用「Daemon」或「守護靈」**（Kai，2026-11-29）。中文讀者看不懂 Daemon；手機畫面照 App 原樣顯示時例外。
    - 理由（ASO）：台灣 App Store 的 App 名稱是「HiDae：潛意識圖卡日記」，搜「潛意識」排第 2、「心理投射」第 3、「內在小孩」第 4；搜「守護靈／守護神」只會出現手遊，而且偏靈異，和「不是算命」的定位衝突。
    - 注意：「潛意識」旁邊多是顯化、吸引力法則類 App，文案要寫「看見自己」，不要寫「心想事成」。
  - **2026-12-10 起（Kai）：App 裡陪你對話的角色，中文一律寫「內在的聲音」／「你內在的聲音」**（含手機畫面、alt、讀屏說明）。不要把「潛意識」寫成會說話、會陪你、會提問的人；「潛意識」只用來指被看見的東西（「讓潛意識被看見」），並保留在 title、meta、JSON-LD、FAQ 這些 SEO 位置。上面 11-29 的「潛意識」規則以這條為準。2026-12-12 全站中文經 Gemini 逐句檢查後改版。
  - 中文文案先用 `zh-tw-humanizer` skill 去 AI 味，再交 Gemini 潤飾，最後對照 App 用語。
  - `#journey`（過往紀錄，2026-12-15）：兩頁在 #daemon 和隱私之間，手機模型照 App `features/history/HistoryView.tsx` 畫；App 改這頁時要同步改。免費保存篇數（5 篇）只寫在 FAQ「要付費嗎」，不寫進這一區（Kai 決定）。
  - 刪節號用「⋯⋯」，不用「……」，因為 Playfair 的「…」會貼在底線上。

## 安裝來源追蹤（2026-11-30）
- 社群貼文和個人頁的連結帶 `?utm_source=<管道>`（例 `threads_zh`；完整連結表在 `~/Codes/innerlight/All_docx/docs/marketing/MARKETING_STRATEGY.md`）。可以和 `?q=` 並用。
- 兩頁最底的 script 會把商店按鈕改成帶來源的連結：Google Play 加 `referrer=utm_source=<管道>&utm_medium=site&utm_campaign=site_en|site_zh`；App Store 加 `pt=<provider token>&ct=<管道>&mt=8`。沒有 `utm_source` 時來源記為 `site_en`／`site_zh`。
- App Store 的 provider token 是 `127674833`（script 裡的 `APPLE_PT`，2026-11-30 從 App Store Connect 的「Generate a Campaign Link」核對）。連結會變成 `https://apps.apple.com/app/apple-store/id6763971990?pt=127674833&ct=<管道>&mt=8`，和 App Store Connect 產生的格式一樣。行銷活動名稱上限 30 字；要有至少 5 個不同 Apple 帳號安裝，報表才會顯示該行銷活動。
- 只把管道名稱放在 sessionStorage（`hidae-src`，切換語言時保留），網站本身不向任何地方傳資料，也沒有分析工具。要加分析工具先問 Kai。
- JSON-LD 裡的商店連結維持原樣，不要加參數。

## 網站卡帶進 App（2026-12-06，方案 A＋B）
- 「想再看深一點」區塊的「在 App 接著看」按鈕和兩個商店按鈕：先把卡片複製到剪貼簿（`innerlight://draw?c=<卡片碼>&q=<問題>&n=<寫的話>`），再開商店。Google Play 的 referrer 另外加 `hd=<卡片碼>&hdq=<問題>`（不帶寫的話）。電腦上只複製、顯示提示。網站本身仍然不傳任何資料。
- 2026-12-10 改版（Kai）：手機上 App 區塊（`.r-more`）移到卡片正下方（電腦版仍在引導問題之後，用 grid order），字數精簡成標題＋一句＋兩顆一樣寬的按鈕：「下載 App，接著看這張卡」（實心）和「已經有 App？直接打開這張卡」（框線）＋卡片碼。手機上隱藏商店圖示，電腦上隱藏「已經有 App」按鈕。中文字句 12-12 已隨全站一起經 Gemini 檢查。
- 方案 B：「已經有 HiDae？直接在 App 打開這張卡」（原為小字連結），點下去開同一個 `innerlight://draw?...`，已安裝的人直接在 App 用這張卡開始解讀。沒裝 App 時瀏覽器會顯示打不開，所以不要把它做成主按鈕。
- 卡片碼 3 碼＝卡片序號＋詞序號＋檢查碼（`codeFor`），規則和 App 的 `Mobile_app/features/webDraw/webDraw.ts` 相同。**`CARDS`、`WORDS` 只能往後加，不能改順序或刪除**，否則舊卡片碼會對到別張卡；要加卡時兩頁和 App 的 `SITE_CARDS`／`SITE_WORDS` 一起加，而且那張圖要在 App 的卡組裡。
- App 端要等含 `features/webDraw` 的新 build 上架才有這個功能；App 上架前不要推送這個網站改動，否則提示文字指向 App 裡還不存在的入口。

## Commit 規則
- 作者一律用：`kai-ilki <53655584+kai-ilki@users.noreply.github.com>`
- 不要用 `kai@users.noreply.github.com`，那是別人的帳號（曾經因此掛錯 contributor）。

## 網站待辦
- [x] 填入 App Store / Google Play 下載連結
- [x] 填入各社群帳號連結（footer：Instagram、TikTok、Threads）
- [ ] 聯絡 email（目前未知，footer 已拿掉 mailto；有了再補）
- [x] Privacy Policy / Support 連結已填（Kai 現有的 Notion 頁面）
- [ ] 之後可考慮換成真的 app 截圖（目前是依 app 程式碼用 HTML/CSS 畫的手機畫面）
- [ ] 自訂網域（選用，約 US$10–20/年）

## 下一個任務：社群帳號設定 + 自動發文
Kai 已經有 IG、Threads、TikTok、X 帳號，想要：
1. 幫她把各平台的 profile（名稱、bio、連結、大頭貼）設定好
2. 建立「AI 產生草稿 → Kai 審核 → 排程發佈」的自動發文流程

### 已擬好的 bio（可直接用）
- IG：`Stop waiting for fate. Reclaim your life. 🃏 / Draw a card, see what's hidden inside you. / ⬇️ Try HiDae free`
- TikTok：`Cards that mirror you, not your future. 🃏 Try HiDae free ⬇️`
- X：`The cards don't tell the future. They mirror what's hidden inside you. HiDae — a reflection card app for reconnecting with yourself.`
- Threads 與 IG 共用帳號。所有平台的連結都指向官網。

### Profile 設定的做法
- 平台不開放用 API 改 bio，需要用瀏覽器操作：在 Kai 的電腦開 Chrome + Claude in Chrome 擴充功能，由 Claude 代填，Kai 處理登入和驗證碼。

### 自動發文的建議架構（已討論過，Kai 傾向這個方向）
- 工具：**Postiz**（開源，AGPL-3.0，github.com/gitroomhq/postiz-app），可 self-host，支援 MCP / API / n8n，能讓 AI agent 排程發文。
- 不想付 server 費：用 Docker 跑在 Kai 自己的電腦上（細節問 Kai）。
- 各平台發文權限（需要逐一確認目前規定）：
  - IG / Threads：要轉成 Business 或 Creator 帳號，並建立 Meta developer app 取得發文權限 —— 通常是最花時間的一步
  - TikTok：Content Posting API 需要申請 / 審核
  - X：確認目前 API 方案是否允許免費發文
- 一定要保留人工審核：HiDae 是心理反思類內容，AI 草稿不能聽起來像心理診斷或占卜預言。
- 內容方向還沒定案：先做 profile 和基礎設定，內容主軸等用戶回饋後再定。
