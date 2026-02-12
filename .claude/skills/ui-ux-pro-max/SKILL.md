---
name: ui-ux-pro-max
description: "UI/UX 設計智慧。50 種風格、21 套配色、50 組字體搭配、20 種圖表、9 種技術棧（React、Next.js、Vue、Svelte、SwiftUI、React Native、Flutter、Tailwind、shadcn/ui）。操作：規劃、建置、創作、設計、實作、審查、修正、改善、優化、增強、重構、檢查 UI/UX 程式碼。專案：網站、著陸頁、儀表板、管理面板、電商、SaaS、作品集、部落格、行動應用、.html、.tsx、.vue、.svelte。元件：按鈕、彈窗、導覽列、側邊欄、卡片、表格、表單、圖表。風格：玻璃擬態、黏土擬態、極簡主義、殘酷主義、新擬態、便當格線、暗黑模式、響應式、擬物化、扁平設計。主題：色彩搭配、可及性、動畫、版面配置、排版、字體搭配、間距、懸停、陰影、漸層。整合：shadcn/ui MCP 用於元件搜尋與範例。"
---

# UI/UX Pro Max - 設計智慧

網站與行動應用全方位設計指南。包含 50+ 種風格、97 號色彩配置、57 組字體搭配、99 條 UX 指引及 25 種圖表類型，涵蓋 9 種技術棧。具備可搜尋資料庫與優先等級推薦。

## 何時使用

當進行以下工作時參考本指引：
- 設計新的 UI 元件或頁面
- 選擇色彩配置與字體排版
- 審查程式碼中的 UX 問題
- 建置著陸頁或儀表板
- 實作無障礙需求

## 規則分類依優先順序

| 優先級 | 分類 | 影響程度 | 領域 |
|--------|------|----------|------|
| 1 | 無障礙性 | 致命（CRITICAL） | `ux` |
| 2 | 觸控與互動 | 致命（CRITICAL） | `ux` |
| 3 | 效能表現 | 高（HIGH） | `ux` |
| 4 | 版面配置與響應式 | 高（HIGH） | `ux` |
| 5 | 排版與色彩 | 中（MEDIUM） | `typography`, `color` |
| 6 | 動畫 | 中（MEDIUM） | `ux` |
| 7 | 風格選擇 | 中（MEDIUM） | `style`, `product` |
| 8 | 圖表與資料 | 低（LOW） | `chart` |

## 快速參考

### 1. 無障礙性（致命）

- `color-contrast` - 文字最低對比度 4.5:1
- `focus-states` - 互動元件應有明顯焦點環
- `alt-text` - 重要圖片需有描述性替代文字
- `aria-labels` - 僅圖示按鈕應使用 aria-label
- `keyboard-nav` - Tab 鍵導覽順序與視覺順序一致
- `form-labels` - 表單標籤使用 label 及 for 屬性

### 2. 觸控與互動（致命）

- `touch-target-size` - 最少 44 x 44px 觸控目標
- `hover-vs-tap` - 以點擊／點觸為主要互動
- `loading-buttons` - 非同步時禁用按鈕
- `error-feedback` - 錯誤訊息清晰且靠近問題處
- `cursor-pointer` - 可點擊元素需有游標指標

### 3. 效能（高）

- `image-optimization` - 使用 WebP、srcset，延遲載入
- `reduced-motion` - 支援 prefers-reduced-motion
- `content-jumping` - 留白預留非同步內容空間

### 4. 版面與響應式（高）

- `viewport-meta` - 設定 width=device-width, initial-scale=1
- `readable-font-size` - 行動裝置文字至少 16px
- `horizontal-scroll` - 確保內容寬度不超出視窗
- `z-index-management` - 規劃明確的 z-index 層級 (10、20、30、50)

### 5. 排版與色彩（中）

- `line-height` - 內文行高 1.5-1.75
- `line-length` - 單行字數限制在 65-75 字元
- `font-pairing` - 標題與內文字體性格要搭配

### 6. 動畫（中）

- `duration-timing` - 微互動動畫時長 150-300ms
- `transform-performance` - 動畫使用 transform/opacity，避免寬高調整
- `loading-states` - 使用骨架屏或載入旋轉元件

### 7. 風格選擇（中）

- `style-match` - 風格符合產品類型
- `consistency` - 各頁風格一致
- `no-emoji-icons` - 使用 SVG 圖示，非 Emoji

### 8. 圖表與資料（低）

- `chart-type` - 圖表類型符合資料屬性
- `color-guidance` - 使用可及性色彩配置
- `data-table` - 提供表格型資料供無障礙替代

## 使用說明

可用下方 CLI 工具針對特定領域搜尋。

---

## 先決條件

檢查是否已安裝 Python：

```bash
python3 --version || python --version
```

若未安裝，依作業系統安裝：

**macOS:**

```bash
brew install python3
```

**Ubuntu/Debian:**

```bash
sudo apt update && sudo apt install python3
```

**Windows:**

```powershell
winget install Python.Python.3.12
```

---

## 使用此技能流程

當使用者要求 UI/UX 工作（設計、建置、創作、實作、審查、修正、改善）時，遵循以下流程：

### 步驟 1：分析用戶需求

從請求中萃取關鍵資訊：
- **產品類型**: SaaS、電商、作品集、儀表板、著陸頁等
- **風格關鍵字**: 極簡、活潑、專業、優雅、暗黑模式等
- **產業**: 健康照護、金融科技、遊戲、教育等
- **技術棧**: React、Vue、Next.js，預設為 `html-tailwind`

### 步驟 2：產生設計系統（必要）

**永遠先執行 `--design-system`** 以取得含解釋的完整建議：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<product_type> <industry> <keywords>" --design-system [-p "專案名稱"]
```

該指令將：
1. 並行搜尋 5 個領域（product、style、color、landing、typography）
2. 根據 `ui-reasoning.csv` 規則選出最佳匹配
3. 回傳完整設計系統：樣式、風格、配色、排版、效果
4. 並附帶反模式建議避免事項

**範例：**

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness service" --design-system -p "Serenity Spa"
```

### 步驟 2b：儲存設計系統（主控檔 + 頁面覆寫）

若需跨工作階段分層管理，加入 `--persist`：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<查詢>" --design-system --persist -p "專案名稱"
```

將建立：
- `design-system/MASTER.md` — 全域設計規則源
- `design-system/pages/` — 頁面專屬覆寫資料夾

**頁面覆寫範例：**

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<查詢>" --design-system --persist -p "專案名稱" --page "dashboard"
```

同時建立：
- `design-system/pages/dashboard.md` — 該頁面相較於 Master 的差異

**分層調用機制：**
1. 建置特定頁面（如「結帳」）時，優先讀取 `design-system/pages/checkout.md`
2. 若頁面檔案存在，則其規則覆蓋 Master
3. 否則單用 Master 檔案

**分層提示語：**

```
我正在開發 [頁面名稱] 頁面，請先閱讀 design-system/MASTER.md。
同時確認是否存在 design-system/pages/[頁面名稱].md。
若存在，優先其規則；否則僅使用 Master 的規則。
接下來產生程式碼...
```

### 步驟 3：補充詳細搜尋（視需求）

獲得設計系統後，可在各領域執行更細緻的搜尋：

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<關鍵字>" --domain <領域> [-n <最大筆數>]
```

**使用時機：**

| 需求       | 領域           | 範例指令                             |
|------------|----------------|------------------------------------|
| 更多風格選項 | `style`        | `--domain style "glassmorphism dark"` |
| 圖表推薦   | `chart`        | `--domain chart "real-time dashboard"` |
| UX 最佳實踐 | `ux`           | `--domain ux "animation accessibility"` |
| 字體替代選項 | `typography`   | `--domain typography "elegant luxury"` |
| 著陸頁結構 | `landing`      | `--domain landing "hero social-proof"` |

### 步驟 4：技術棧指引（預設為 html-tailwind）

取得實作細節最佳實踐。若使用者未指定技術棧，**預設使用 `html-tailwind`**。

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "<關鍵字>" --stack html-tailwind
```

支援技術棧列表：`html-tailwind`、`react`、`nextjs`、`vue`、`svelte`、`swiftui`、`react-native`、`flutter`、`shadcn`、`jetpack-compose`

---

## 搜尋參考

### 支援領域

| 領域       | 用途             | 範例關鍵字                         |
|------------|------------------|----------------------------------|
| `product`  | 產品類型推薦     | SaaS、電商、作品集、健康照護、美妝、服務 |
| `style`    | UI 風格、色彩、效果 | glassmorphism、minimalism、dark mode、brutalism |
| `typography` | 字體搭配、Google Fonts | elegant、playful、professional、modern |
| `color`    | 產品對應配色表   | saas、ecommerce、healthcare、beauty、fintech、service |
| `landing`  | 頁面結構、CTA 策略 | hero、hero-centric、testimonial、pricing、social-proof |
| `chart`    | 圖表類型與套件推薦 | trend、comparison、timeline、funnel、pie |
| `ux`       | 最佳實踐、反模式 | animation、accessibility、z-index、loading |
| `react`   | React/Next.js 效能 | waterfall、bundle、suspense、memo、rerender、cache |
| `web`      | 網頁介面指引     | aria、focus、keyboard、semantic、virtualize |
| `prompt`   | AI 提示語、CSS 關鍵字 | (風格名稱)                       |

### 支援技術棧

| 技術棧          | 專注領域                       |
|-----------------|-------------------------------|
| `html-tailwind` | Tailwind 工具、響應式、無障礙（預設） |
| `react`         | 狀態管理、Hooks、效能、設計模式    |
| `nextjs`        | SSR、路由、影像、API 路由         |
| `vue`           | Composition API、Pinia、Vue Router |
| `svelte`        | Runes、store、SvelteKit         |
| `swiftui`       | 視圖、狀態、導覽、動畫           |
| `react-native`  | 元件、導覽、列表                |
| `flutter`       | Widget、狀態、版面、主題        |
| `shadcn`        | shadcn/ui 元件、主題、表單、模式   |
| `jetpack-compose`| Composables、修飾子、狀態提升、重組 |

---

## 範例工作流程

**使用者請求：**「製作專業護膚服務的著陸頁」

### 步驟 1：分析需求
- 產品類型：美容/SPA 服務
- 風格關鍵字：優雅、專業、柔和
- 產業：美妝/健康
- 技術棧：html-tailwind（預設）

### 步驟 2：產生設計系統（必要）

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "beauty spa wellness service elegant" --design-system -p "Serenity Spa"
```

**輸出：** 完整設計系統，含樣式、風格、配色、排版、效果及反模式。

### 步驟 3：補充詳細搜尋（視需求）

```bash
# 取得動畫與無障礙的 UX 指引
python3 skills/ui-ux-pro-max/scripts/search.py "animation accessibility" --domain ux

# 如需替代字體選項
python3 skills/ui-ux-pro-max/scripts/search.py "elegant luxury serif" --domain typography
```

### 步驟 4：技術棧指引

```bash
python3 skills/ui-ux-pro-max/scripts/search.py "layout responsive form" --stack html-tailwind
```

**接著：** 整合設計系統與詳細搜尋結果，進行設計實作。

---

## 輸出格式

`--design-system` 支援兩種輸出格式：

```bash
# ASCII 框格式（預設）- 終端機顯示最佳
python3 skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system

# Markdown - 適合文檔
python3 skills/ui-ux-pro-max/scripts/search.py "fintech crypto" --design-system -f markdown
```

---

## 提升結果品質技巧

1. **關鍵字具體** - 「healthcare SaaS dashboard」優於「app」
2. **多次搜尋** - 不同關鍵字揭露不同洞見
3. **結合領域搜尋** - 風格 + 排版 + 色彩 = 完整系統
4. **常查 UX** - 搜尋「animation」、「z-index」、「accessibility」以找出通病
5. **使用技術棧標誌** - 獲取對應實作最佳指引
6. **多次迭代** - 若首度搜尋效果不好，嘗試不同關鍵字

---

## 專業 UI 常見規則

以下為經常被忽略、致使 UI 顯得非專業的問題：

### 圖示與視覺元素

| 規則              | 應為                              | 避免                              |
|-------------------|---------------------------------|----------------------------------|
| **禁止使用 Emoji 作為圖示** | 使用 SVG 圖示（Heroicons、Lucide、Simple Icons） | 用 🎨 🚀 ⚙️ 等 Emoji 作為 UI 圖示 |
| **穩定的懸停狀態**   | 懸停時使用顏色/透明度漸變             | 使用縮放變形導致版面位移           |
| **正確品牌標誌**    | 從 Simple Icons 搜集官方 SVG          | 擅自猜測或使用錯誤 Logo 路徑      |
| **圖示尺寸一致**    | 使用固定 viewBox (24x24)，尺寸 w-6 h-6 | 混用不同尺寸的圖示                |

### 互動與游標

| 規則                | 應為                               | 避免                              |
|---------------------|----------------------------------|----------------------------------|
| **游標指標**         | 所有可點擊或懸停卡片加入 `cursor-pointer` | 互動元件維持預設游標             |
| **懸停回饋**         | 提供顏色、陰影、邊框等視覺反饋           | 無任何互動提示                   |
| **平滑過渡效果**     | 使用 `transition-colors duration-200`   | 立即變更狀態或過渡過慢 (>500ms)  |

### 明暗模式對比

| 規則                | 應為                               | 避免                              |
|---------------------|----------------------------------|----------------------------------|
| **玻璃卡片（亮模式）**| 使用 `bg-white/80` 或更高透明度           | 使用 `bg-white/10` 太透明          |
| **亮模式文字對比**    | 文字採用 `#0F172A`（slate-900）           | 文字使用 `#94A3B8`（slate-400）作為內文文字 |
| **亮模式弱化文字**    | 最少採用 `#475569`（slate-600）           | 淡灰色（gray-400）或更淺顏色       |
| **邊框可見性**       | 亮模式使用 `border-gray-200`              | 使用 `border-white/10` 幾乎看不見   |

### 版面與間距

| 規則                | 應為                               | 避免                              |
|---------------------|----------------------------------|----------------------------------|
| **浮動導覽列**       | 加入 `top-4 left-4 right-4` 等間距          | 導覽列貼齊 `top-0 left-0 right-0` |
| **內容內距**         | 預留固定導覽列高度                         | 內容被固定元素蓋住                 |
| **寬度一致性**       | 全站統一使用 `max-w-6xl` 或 `max-w-7xl`      | 混用不同 container 寬度            |

---

## 交付前明細檢查清單

交付 UI 程式碼前請確認：

### 視覺品質
- [ ] 未使用 Emoji 作為圖示（改用 SVG）
- [ ] 全部圖示來源統一（Heroicons/Lucide）
- [ ] 品牌 Logo 正確（已核對 Simple Icons）
- [ ] 懸停狀態不會導致版面跳動
- [ ] 直接使用主題色（如 bg-primary），不包裝 var()

### 互動
- [ ] 所有可點擊層都有 `cursor-pointer`
- [ ] 懸停狀態明確提供視覺回饋
- [ ] 過渡效果平滑（150-300ms）
- [ ] 鍵盤焦點狀態明顯

### 明暗模式
- [ ] 明模式文字對比足夠（最少 4.5:1）
- [ ] 玻璃感／透明元素在明暗模式皆清晰
- [ ] 邊框明顯可見於明暗模式
- [ ] 提交前測試明暗兩種模式

### 版面配置
- [ ] 浮動元件有恰當邊緣間距
- [ ] 沒有內容被固定導覽列遮蔽
- [ ] 響應式測試通過（375px、768px、1024px、1440px）
- [ ] 行動裝置無水平滾動條

### 無障礙性
- [ ] 所有圖片都有 alt 文字
- [ ] 表單欄位有標籤
- [ ] 顏色非唯一訊息呈現方式
- [ ] 尊重 `prefers-reduced-motion` 設定
