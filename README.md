# [UI UX Pro Max](https://uupm.cc)
 
<p align="center">
  <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/releases"><img src="https://img.shields.io/github/v/release/nextlevelbuilder/ui-ux-pro-max-skill?style=for-the-badge&color=blue" alt="GitHub Release"></a>
  <img src="https://img.shields.io/badge/reasoning_rules-100-green?style=for-the-badge" alt="100 Reasoning Rules">
  <img src="https://img.shields.io/badge/UI_styles-67-purple?style=for-the-badge" alt="67 UI Styles">
  <img src="https://img.shields.io/badge/python-3.x-yellow?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.x">
  <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/main/LICENSE"><img src="https://img.shields.io/github/license/nextlevelbuilder/ui-ux-pro-max-skill?style=for-the-badge&color=green" alt="License"></a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/uipro-cli"><img src="https://img.shields.io/npm/v/uipro-cli?style=flat-square&logo=npm&label=CLI" alt="npm"></a>
  <a href="https://www.npmjs.com/package/uipro-cli"><img src="https://img.shields.io/npm/dm/uipro-cli?style=flat-square&label=downloads" alt="npm downloads"></a>
  <a href="https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/stargazers"><img src="https://img.shields.io/github/stars/nextlevelbuilder/ui-ux-pro-max-skill?style=flat-square&logo=github" alt="GitHub stars"></a>
  <a href="https://paypal.me/uiuxpromax"><img src="https://img.shields.io/badge/PayPal-Support%20Development-00457C?style=flat-square&logo=paypal&logoColor=white" alt="PayPal"></a>
</p>

一款為多平台及框架打造專業 UI/UX 設計智慧的 AI 技能。

<p align="center">
  <a href="https://uupm.cc">
    <img src="screenshots/website.png" alt="UI UX Pro Max" width="800">
  </a>
</p>

<p align="center">
  <b>如果您覺得本專案有用，請考慮支持開發：</b><br><br>
  <a href="https://paypal.me/uiuxpromax"><img src="https://img.shields.io/badge/PayPal-Donate-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="PayPal Donate"></a>
</p>

<p align="center">
  <i>由</i><br>
  <a href="https://nextlevelbuilder.com">Next Level Builder</a> | <a href="https://claudekit.cc">ClaudeKit</a>
</p>

## v2.0 新功能介紹

### 智慧設計系統生成

v2.0 的旗艦功能是 **設計系統生成器** — 一個 AI 驅動的推理引擎，能夠分析您的專案需求並在幾秒內輸出完整且客製化的設計系統。

```
+----------------------------------------------------------------------------------------+
|  TARGET: Serenity Spa - RECOMMENDED DESIGN SYSTEM                                      |
+----------------------------------------------------------------------------------------+
|                                                                                        |
|  PATTERN: Hero-Centric + Social Proof                                                  |
|     Conversion: Emotion-driven with trust elements                                     |
|     CTA: Above fold, repeated after testimonials                                       |
|     Sections:                                                                          |
|       1. Hero                                                                          |
|       2. Services                                                                      |
|       3. Testimonials                                                                  |
|       4. Booking                                                                       |
|       5. Contact                                                                       |
|                                                                                        |
|  STYLE: Soft UI Evolution                                                              |
|     Keywords: Soft shadows, subtle depth, calming, premium feel, organic shapes        |
|     Best For: Wellness, beauty, lifestyle brands, premium services                     |
|     Performance: Excellent | Accessibility: WCAG AA                                    |
|                                                                                        |
|  COLORS:                                                                               |
|     Primary:    #E8B4B8 (Soft Pink)                                                    |
|     Secondary:  #A8D5BA (Sage Green)                                                   |
|     CTA:        #D4AF37 (Gold)                                                         |
|     Background: #FFF5F5 (Warm White)                                                   |
|     Text:       #2D3436 (Charcoal)                                                     |
|     Notes: Calming palette with gold accents for luxury feel                           |
|                                                                                        |
|  TYPOGRAPHY: Cormorant Garamond / Montserrat                                           |
|     Mood: Elegant, calming, sophisticated                                              |
|     Best For: Luxury brands, wellness, beauty, editorial                               |
|     Google Fonts: https://fonts.google.com/share?selection.family=...                  |
|                                                                                        |
|  KEY EFFECTS:                                                                          |
|     Soft shadows + Smooth transitions (200-300ms) + Gentle hover states                |
|                                                                                        |
|  AVOID (Anti-patterns):                                                                |
|     Bright neon colors + Harsh animations + Dark mode + AI purple/pink gradients       |
|                                                                                        |
|  PRE-DELIVERY CHECKLIST:                                                               |
|     [ ] No emojis as icons (use SVG: Heroicons/Lucide)                                 |
|     [ ] cursor-pointer on all clickable elements                                       |
|     [ ] Hover states with smooth transitions (150-300ms)                               |
|     [ ] Light mode: text contrast 4.5:1 minimum                                        |
|     [ ] Focus states visible for keyboard nav                                          |
|     [ ] prefers-reduced-motion respected                                               |
|     [ ] Responsive: 375px, 768px, 1024px, 1440px                                       |
|                                                                                        |
+----------------------------------------------------------------------------------------+
```

### 設計系統生成流程說明

```
┌─────────────────────────────────────────────────────────────────┐
│  1. USER REQUEST                                                │
│     "Build a landing page for my beauty spa"                    │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  2. MULTI-DOMAIN SEARCH (5 parallel searches)                   │
│     • Product type matching (100 categories)                    │
│     • Style recommendations (67 styles)                         │
│     • Color palette selection (96 palettes)                     │
│     • Landing page patterns (24 patterns)                       │
│     • Typography pairing (57 font combinations)                 │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  3. REASONING ENGINE                                            │
│     • Match product → UI category rules                         │
│     • Apply style priorities (BM25 ranking)                     │
│     • Filter anti-patterns for industry                         │
│     • Process decision rules (JSON conditions)                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│  4. COMPLETE DESIGN SYSTEM OUTPUT                               │
│     Pattern + Style + Colors + Typography + Effects             │
│     + Anti-patterns to avoid + Pre-delivery checklist           │
└─────────────────────────────────────────────────────────────────┘
```

### 100 條產業專屬推理規則

推理引擎包含以下專門規則：

| 分類 | 範例 |
|----------|----------|
| **科技與 SaaS** | SaaS、Micro SaaS、B2B 企業、開發者工具、AI/聊天機器人平台 |
| **金融** | 金融科技、銀行、加密貨幣、保險、交易儀表板 |
| **醫療保健** | 醫療診所、藥局、牙醫、獸醫、心理健康 |
| **電子商務** | 一般、奢侈品、市集、訂閱盒子 |
| **服務業** | 美容/SPA、餐廳、飯店、法律、顧問 |
| **創意產業** | 作品集、代理商、攝影、遊戲、音樂串流 |
| **新興科技** | Web3/NFT、空間電腦、量子運算、自動系統 |

每條規則包含：
- **推薦版型** — 登陸頁面結構
- **風格優先順序** — 最適合的 UI 風格
- **色彩氛圍** — 符合產業的配色
- **字體氛圍** — 字型風格匹配
- **主要特效** — 動畫與互動效果
- **反版型** — 不建議的設計（例如：銀行業避免使用「AI 紫粉色漸層」）

## 功能

- **67 種 UI 風格** — 包含玻璃質感、黏土質感、極簡、粗獷主義、新神經元學、便當格局、暗黑模式、AI 原生 UI 等
- **96 組配色方案** — 專業為 SaaS、電子商務、醫療、金融科技、美容等產業設計
- **57 種字體搭配** — 精選搭配並涵蓋 Google Fonts 引入
- **25 種圖表類型** — 儀表板及分析推薦
- **13 種技術棧** — React、Next.js、Astro、Vue、Nuxt.js、Nuxt UI、Svelte、SwiftUI、React Native、Flutter、HTML+Tailwind、shadcn/ui、Jetpack Compose
- **99 條 UX 指南** — 最佳實踐、反模式及無障礙規範
- **100 條推理規則** — 產業專屬設計系統生成（v2.0 新增）

### 可用風格 (67)

<details>
<summary><b>通用風格 (49)</b></summary>

| # | 風格 | 適用場景 |
|---|-------|----------|
| 1 | 極簡主義與瑞士風格 | 企業應用、儀表板、文件 |
| 2 | 新神經元學 | 健康/養生 App、冥想平台 |
| 3 | 玻璃質感 | 現代 SaaS、金融儀表板 |
| 4 | 粗獷主義 | 設計作品集、藝術專案 |
| 5 | 3D & 超寫實 | 遊戲、產品展示、沉浸式體驗 |
| 6 | 鮮豔且區塊化 | 新創、創意代理、遊戲 |
| 7 | 暗黑模式 (OLED) | 夜間模式 App、程式平台 |
| 8 | 易用且倫理設計 | 政府、醫療、教育 |
| 9 | 黏土質感 | 教育 App、兒童 App、SaaS |
| 10 | 極光 UI | 現代 SaaS、創意代理 |
| 11 | 復古未來主義 | 遊戲、娛樂、音樂平台 |
| 12 | 扁平化設計 | 網頁 App、行動 App、新創 MVP |
| 13 | 拟物化 | 傳統 App、遊戲、高端產品 |
| 14 | 液態玻璃 | 頂級 SaaS、高端電商 |
| 15 | 動態驅動 | 作品集、故事敘述平台 |
| 16 | 微互動 | 行動 App、觸控介面 |
| 17 | 包容性設計 | 公共服務、教育、醫療 |
| 18 | 零介面 | 語音助理、AI 平台 |
| 19 | Soft UI 演進 | 現代企業 App、SaaS |
| 20 | 新粗獷主義 | Z 世代品牌、新創、Figma 風 |
| 21 | 便當盒格局 | 儀表板、產品頁、作品集 |
| 22 | Y2K 美學 | 時尚品牌、音樂、Z 世代 |
| 23 | Cyberpunk UI | 遊戲、科技產品、加密 App |
| 24 | 有機親自然風 | 養生 App、永續品牌 |
| 25 | AI 原生 UI | AI 產品、聊天機器人、協同助手 |
| 26 | Memphis 設計 | 創意代理、音樂、青年品牌 |
| 27 | Vaporwave | 音樂平台、遊戲、作品集 |
| 28 | 次元分層 | 儀表板、卡片佈局、彈窗 |
| 29 | 誇張性極簡 | 時尚、建築、作品集 |
| 30 | 動態字型 | Hero 版塊、行銷網站 |
| 31 | 視差敘事 | 品牌故事、產品發布 |
| 32 | 瑞士現代主義 2.0 | 企業網站、建築、編輯類 |
| 33 | HUD / 科幻 FUI | 科幻遊戲、太空科技、資安 |
| 34 | 像素藝術 | 獨立遊戲、復古工具、創意 |
| 35 | 便當格線 | 產品功能、儀表板、個人頁 |
| 36 | 空間 UI (VisionOS) | 空間運算 App、VR/AR |
| 37 | 電子紙 / 紙本風 | 閱讀 App、數位報紙 |
| 38 | Z 世代混沌 / 極繁 | Z 世代生活、音樂人 |
| 39 | 仿生 / 有機 2.0 | 永續科技、生技、健康 |
| 40 | 反光滑 / 原始美學 | 創意作品集、藝術家網站 |
| 41 | 觸覺數位 / 可變形 UI | 現代行動 App、趣味品牌 |
| 42 | 自然蒸餾 | 養生品牌、永續產品 |
| 43 | 互動游標設計 | 創意作品集、互動體驗 |
| 44 | 以語音為先的多模態 | 語音助理、無障礙 App |
| 45 | 3D 產品預覽 | 電商、家具、時尚 |
| 46 | 漸層網格 / 極光進階 | Hero 區塊、背景、創意 |
| 47 | 編輯格線 / 雜誌風 | 新聞網站、部落格、雜誌 |
| 48 | 色差裂解 / RGB 分裂 | 音樂平台、遊戲、科技 |
| 49 | 復古類比 / 復古膠片 | 攝影、音樂/黑膠品牌 |

</details>

<details>
<summary><b>登陸頁面風格 (8)</b></summary>

| # | 風格 | 適用場景 |
|---|-------|----------|
| 1 | 以 Hero 版塊為核心設計 | 強烈視覺識別的產品 |
| 2 | 轉換率優化 | 潛在客戶產生、銷售頁 |
| 3 | 多功能展示 | SaaS、複雜產品 |
| 4 | 極簡且直接 | 簡單產品、App |
| 5 | 社會認同重點 | 服務業、B2C 產品 |
| 6 | 互動產品演示 | 軟體、工具 |
| 7 | 信任與權威 | B2B、企業、顧問 |
| 8 | 故事驅動 | 品牌、代理、非營利 |

</details>

<details>
<summary><b>BI / 分析儀表板風格 (10)</b></summary>

| # | 風格 | 適用場景 |
|---|-------|----------|
| 1 | 資料密集儀表板 | 複雜數據分析 |
| 2 | 熱力圖風格 | 地理/行為數據 |
| 3 | 執行長儀表板 | C 級主管摘要 |
| 4 | 即時監控 | 營運、DevOps |
| 5 | 鑽取分析 | 詳細探勘 |
| 6 | 比較分析儀表板 | 並排比較 |
| 7 | 預測分析 | 預測、機器學習洞察 |
| 8 | 用戶行為分析 | UX 研究、產品分析 |
| 9 | 財務儀表板 | 財務、會計 |
| 10 | 銷售情報儀表板 | 銷售團隊、CRM |

</details>

## 安裝

### 使用 Claude Marketplace (Claude Code)

在 Claude Code 內直接用兩個指令安裝：

```
/plugin marketplace add nextlevelbuilder/ui-ux-pro-max-skill
/plugin install ui-ux-pro-max@ui-ux-pro-max-skill
```

### 使用 CLI (推薦)

```bash
# 全局安裝 CLI
npm install -g uipro-cli

# 移動到你的專案資料夾
cd /path/to/your/project

# 為 AI 助手安裝技能
uipro init --ai claude      # Claude Code
uipro init --ai cursor      # Cursor
uipro init --ai windsurf    # Windsurf
uipro init --ai antigravity # Antigravity
uipro init --ai copilot     # GitHub Copilot
uipro init --ai kiro        # Kiro
uipro init --ai codex       # Codex CLI
uipro init --ai qoder       # Qoder
uipro init --ai roocode     # Roo Code
uipro init --ai gemini      # Gemini CLI
uipro init --ai trae        # Trae
uipro init --ai opencode    # OpenCode
uipro init --ai continue    # Continue
uipro init --ai codebuddy   # CodeBuddy
uipro init --ai all         # 所有助手
```

### 其他 CLI 指令

```bash
uipro versions              # 列出可用版本
uipro update                # 更新至最新版本
uipro init --offline        # 跳過 GitHub 下載，使用套件內建資源
```

## 先決條件

Python 3.x 是搜尋腳本之必需。

```bash
# 檢查 Python 是否安裝
python3 --version

# macOS
brew install python3

# Ubuntu/Debian
sudo apt update && sudo apt install python3

# Windows
winget install Python.Python.3.12
```

## 使用說明

### 技能模式（自動啟動）

**支援平台：** Claude Code、Cursor、Windsurf、Antigravity、Codex CLI、Continue、Gemini CLI、OpenCode、Qoder、CodeBuddy

當您提出任何 UI/UX 工作請求時，技能會自動啟動。只需自然對話：

```
Build a landing page for my SaaS product
```

> **Trae 用戶提醒**：請先切換到 **SOLO** 模式。技能將會自動啟動 UI/UX 請求。

### 工作流程模式（斜線指令）

**支援平台：** Kiro、GitHub Copilot、Roo Code

使用斜線命令喚起技能：

```
/ui-ux-pro-max Build a landing page for my SaaS product
```

### 範例提示語

```
Build a landing page for my SaaS product

Create a dashboard for healthcare analytics

Design a portfolio website with dark mode

Make a mobile app UI for e-commerce

Build a fintech banking app with dark theme
```

### 運作原理

1. **您發問** — 提出任一 UI/UX 任務（建構、設計、創建、實作、審視、修正、改進）
2. **生成設計系統** — AI 利用推理引擎自動生成完整設計系統
3. **智慧推薦** — 根據產品類型與需求推薦最佳風格、色彩與字型
4. **程式碼生成** — 實作正確色彩、字型、間距與最佳實務的 UI
5. **交付前檢查** — 驗證避免常見 UI/UX 反版型

### 支援技術棧

技能提供針對特定堆疊的指引：

| 分類 | 技術堆疊 |
|----------|--------|
| **網頁（HTML）** | HTML + Tailwind（預設） |
| **React 生態系** | React、Next.js、shadcn/ui |
| **Vue 生態系** | Vue、Nuxt.js、Nuxt UI |
| **其他網頁** | Svelte、Astro |
| **iOS** | SwiftUI |
| **Android** | Jetpack Compose |
| **跨平台** | React Native、Flutter |

請在提示語中告知您偏好的棧，或將預設使用 HTML + Tailwind。

## 設計系統指令（進階）

直接存取設計系統生成器：

> 注意：如果您使用 Continue 安裝，請將下列指令中的 `.claude/skills/` 改為 `.continue/skills/`。

```bash
# 以 ASCII 輸出生成設計系統
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness" --design-system -p "Serenity Spa"

# 以 Markdown 輸出生成
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "fintech banking" --design-system -f markdown

# 領域特定搜尋
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "glassmorphism" --domain style
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "elegant serif" --domain typography
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "dashboard" --domain chart

# 技術堆疊指引
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "form validation" --stack react
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "responsive layout" --stack html-tailwind
```

### 持久化設計系統（主檔 + 覆寫頁面模式）

將設計系統存檔，以實現**跨會話層次查詢**：

```bash
# 生成並保存到 design-system/MASTER.md
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "SaaS dashboard" --design-system --persist -p "MyApp"

# 另外建立頁面專屬覆寫檔
python3 .claude/skills/ui-ux-pro-max/scripts/search.py "SaaS dashboard" --design-system --persist -p "MyApp" --page "dashboard"
```

此操作會產生 `design-system/` 資料夾結構：

```
design-system/
├── MASTER.md           # 全局真理來源（色彩、字型、間距、元件）
└── pages/
    └── dashboard.md    # 頁面專屬覆寫（只包含與主檔不同規則）
```

**層次查詢運作方式：**
1. 建置特定頁面（例如「Checkout」）時，先查詢 `design-system/pages/checkout.md`
2. 若頁面檔案存在，則該檔案規則會**覆寫**主檔規則
3. 若不存在，則單用 `design-system/MASTER.md`

**上下文查詢提示模板：**
```
我正在建置 [頁面名稱] 頁面，請閱讀 design-system/MASTER.md。
同時檢查 design-system/pages/[頁面名稱].md 是否存在。
如果頁面檔案存在，優先使用其規則。
如果沒有，獨用 Master 規則。
請開始生成程式碼...
```

## 架構與貢獻指南

### 使用者指南

程式碼庫已重構為**模板驅動生成系統**，所有平台專用文件（`.cursor/`, `.windsurf/`, `.kiro/` 等）皆由 CLI 動態生成。

**請務必使用 CLI 安裝：**

```bash
npm install -g uipro-cli
uipro init --ai <platform>
```

確保您獲得最新模板與正確檔案結構。

### 開發者指南

若您想為本專案貢獻：

```bash
# 1. 克隆專案
git clone https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
cd ui-ux-pro-max-skill

# 2. 了解結構
src/ui-ux-pro-max/           # 真理來源（資料、腳本、模板）
cli/                         # CLI 安裝器（從模板生成檔案）
.claude/                     # Claude Code 技能本地開發/測試

# 3. 於 src/ui-ux-pro-max/ 編輯
# - data/*.csv              → 資料庫檔案
# - scripts/*.py            → 搜尋引擎與設計系統
# - templates/              → 平台專用模板

# 4. 同步至 CLI 並本地測試
cp -r src/ui-ux-pro-max/data/* cli/assets/data/
cp -r src/ui-ux-pro-max/scripts/* cli/assets/scripts/
cp -r src/ui-ux-pro-max/templates/* cli/assets/templates/

# 5. 編譯並測試 CLI
cd cli && bun run build
node dist/index.js init --ai claude --offline  # 在臨時資料夾測試

# 6. 提交 PR（切勿直接推送 main）
git checkout -b feat/your-feature
git commit -m "feat: description"
git push -u origin feat/your-feature
gh pr create
```

詳見 [CLAUDE.md](CLAUDE.md) 以獲得詳細開發指引。

## Star 歷史

[![Star History Chart](https://api.star-history.com/svg?repos=nextlevelbuilder/ui-ux-pro-max-skill&type=Date)](https://star-history.com/#nextlevelbuilder/ui-ux-pro-max-skill&Date)

## 授權

本專案採用 [MIT 授權](LICENSE)。