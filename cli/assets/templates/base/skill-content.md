# {{TITLE}}

{{DESCRIPTION}}  
{{QUICK_REFERENCE}}  

## 先決條件

確認是否已安裝 Python：

```bash
python3 --version || python --version
```

若未安裝 Python，依照使用者作業系統安裝：

**macOS：**
```bash
brew install python3
```

**Ubuntu/Debian：**
```bash
sudo apt update && sudo apt install python3
```

**Windows：**
```powershell
winget install Python.Python.3.12
```

---

## 如何使用此 {{SKILL_OR_WORKFLOW}}

當使用者請求 UI/UX 相關工作（設計、建構、創建、實作、審查、修正、優化）時，依照以下工作流程操作：

### 步驟 1：分析使用者需求

從使用者請求中擷取關鍵資訊：
- **產品類型**：SaaS、電子商務、作品集、儀表板、登陸頁等
- **風格關鍵字**：極簡、活潑、專業、優雅、暗黑模式等
- **產業**：醫療保健、金融科技、遊戲、教育等
- **技術棧**：React、Vue、Next.js，預設為 `html-tailwind`

### 步驟 2：產生設計系統（必須）

**始終以 `--design-system` 起頭** 以獲得完整推薦及合理說明：

```bash
python3 {{SCRIPT_PATH}} "<product_type> <industry> <keywords>" --design-system [-p "專案名稱"]
```

此指令會：
1. 並行搜尋五個領域（產品、風格、色彩、登陸頁、排版）
2. 運用 `ui-reasoning.csv` 中的推理規則，挑選最佳匹配
3. 回傳完整設計系統：模式、風格、色彩、排版、特效
4. 包含避免使用的反模式

**範例：**
```bash
python3 {{SCRIPT_PATH}} "beauty spa wellness service" --design-system -p "Serenity Spa"
```

### 步驟 2b：保存設計系統（主檔 + 覆寫模式）

若要儲存設計系統以供多次階層式存取，加入 `--persist`：

```bash
python3 {{SCRIPT_PATH}} "<查詢>" --design-system --persist -p "專案名稱"
```

會建立：
- `design-system/MASTER.md` — 全域真理來源，包含所有設計規則
- `design-system/pages/` — 用於頁面專屬覆寫的資料夾

**加入頁面專屬覆寫：**
```bash
python3 {{SCRIPT_PATH}} "<查詢>" --design-system --persist -p "專案名稱" --page "dashboard"
```

同時會建立：
- `design-system/pages/dashboard.md` — 頁面針對 Master 的偏離設定

**階層式檢索運作方式：**
1. 當建置特定頁面（如「Checkout」）時，先檢查 `design-system/pages/checkout.md`
2. 如果該頁面存在，則其規則會**覆寫** Master 檔
3. 否則，僅使用 `design-system/MASTER.md`

### 步驟 3：必要時補充詳細搜尋

取得設計系統後，可利用領域搜尋取得更多細節：

```bash
python3 {{SCRIPT_PATH}} "<關鍵字>" --domain <領域> [-n <最大結果數>]
```

**何時使用詳細搜尋：**

| 需求 | 領域 | 範例 |
|------|------|------|
| 更多風格選項 | `style` | `--domain style "glassmorphism dark"` |
| 圖表建議 | `chart` | `--domain chart "real-time dashboard"` |
| UX 最佳實踐 | `ux` | `--domain ux "animation accessibility"` |
| 替代字體 | `typography` | `--domain typography "elegant luxury"` |
| 登陸頁結構 | `landing` | `--domain landing "hero social-proof"` |

### 步驟 4：技術棧指導（預設：html-tailwind）

取得實作相關最佳實務。若未指定棧，**預設為 `html-tailwind`**。

```bash
python3 {{SCRIPT_PATH}} "<關鍵字>" --stack html-tailwind
```

可用技術棧：`html-tailwind`、`react`、`nextjs`、`vue`、`svelte`、`swiftui`、`react-native`、`flutter`、`shadcn`、`jetpack-compose`

---

## 搜尋參考

### 可用領域

| 領域 | 用途 | 範例關鍵字 |
|------|-------|------------|
| `product` | 產品類型建議 | SaaS、電子商務、作品集、醫療保健、美容、服務 |
| `style` | 介面風格、色彩、特效 | 玻璃質感、極簡主義、暗黑模式、粗獷主義 |
| `typography` | 字體配對，Google 字體 | 優雅、活潑、專業、現代 |
| `color` | 依產品類型分類調色盤 | saas、電子商務、醫療保健、美容、金融科技、服務類 |
| `landing` | 頁面結構、呼籲行動策略 | 英雄區、英雄導向、推薦證言、價格方案、社會認證 |
| `chart` | 圖表類型、庫推薦 | 趨勢、比較、時間軸、漏斗、圓餅 |
| `ux` | 最佳實務、反模式 | 動畫、無障礙、z-index、載入 |
| `react` | React/Next.js 效能 | 瀑布流程、打包、suspense、memo、重渲染、快取 |
| `web` | 網頁介面指南 | aria、焦點、鍵盤、語意、虛擬化 |
| `prompt` | AI 提示、CSS 關鍵字 | （風格名稱） |

### 可用技術棧

| 技術棧 | 專注點 |
|--------|---------|
| `html-tailwind` | Tailwind 工具、響應式、a11y（預設） |
| `react` | 狀態管理、hooks、效能、設計模式 |
| `nextjs` | 伺服器端渲染、路由、圖片、API 路由 |
| `vue` | 組合 API、Pinia、Vue Router |
| `svelte` | 模板、stores、SvelteKit |
| `swiftui` | 視圖、狀態、導航、動畫 |
| `react-native` | 元件、導航、列表 |
| `flutter` | 元件、狀態、布局、主題 |
| `shadcn` | shadcn/ui 元件、主題、表單、設計模式 |
| `jetpack-compose` | 可組合函數、修飾器、狀態提升、重組合 |

---

## 範例工作流程

**使用者請求：**「Làm landing page cho dịch vụ chăm sóc da chuyên nghiệp」（製作專業皮膚護理服務的登陸頁）

### 步驟 1：分析需求
- 產品類型：美容／水療服務
- 風格關鍵字：優雅、專業、柔和
- 產業：美容／健康
- 技術棧：html-tailwind（預設）

### 步驟 2：產生設計系統（必須）

```bash
python3 {{SCRIPT_PATH}} "beauty spa wellness service elegant" --design-system -p "Serenity Spa"
```

**輸出：** 完整設計系統，含模式、風格、色彩、排版、特效、反模式。

### 步驟 3：視需要補充詳細搜尋

```bash
# 取得動畫及無障礙 UX 指南
python3 {{SCRIPT_PATH}} "animation accessibility" --domain ux

# 需要時取得替代字體選項
python3 {{SCRIPT_PATH}} "elegant luxury serif" --domain typography
```

### 步驟 4：技術棧指導

```bash
python3 {{SCRIPT_PATH}} "layout responsive form" --stack html-tailwind
```

**然後：** 整合設計系統與詳細搜尋內容並實作設計。

---

## 輸出格式

`--design-system` 參數支援兩種輸出格式：

```bash
# ASCII 框（預設） - 適合終端機顯示
python3 {{SCRIPT_PATH}} "fintech crypto" --design-system

# Markdown - 適合文件編輯
python3 {{SCRIPT_PATH}} "fintech crypto" --design-system -f markdown
```

---

## 提升結果的建議

1. **關鍵字要精確** — 「healthcare SaaS dashboard」勝過「app」
2. **多次搜尋** — 不同關鍵字會帶來不同啟發
3. **整合多個領域** — 風格 + 排版 + 色彩 = 完整設計系統
4. **經常檢查 UX** — 搜尋「動畫」、「z-index」、「可及性」以避免常見問題
5. **使用技術棧標記** — 獲取實作相關最佳實務
6. **反覆調整** — 若第一次搜尋結果不符，可嘗試其他關鍵字

---

## 專業 UI 的常見規範

以下是經常被忽視但會讓 UI 看起來不專業的問題：

### 圖標與視覺元素

| 規則 | 要做 | 不要做 |
|------|------|--------|
| **禁止使用 Emoji 作為圖標** | 使用 SVG 圖標（Heroicons、Lucide、Simple Icons） | 用 🎨 🚀 ⚙️ 等 Emoji 當 UI 圖標 |
| **穩定的懸停狀態** | 使用顏色/透明度過渡效果 | 使用會改變布局的縮放變形 |
| **正確的品牌標誌** | 參考 Simple Icons 的官方 SVG | 猜測或使用錯誤的 Logo 路徑 |
| **圖標大小一致** | 固定 viewBox（24x24）並使用同樣 w-6 h-6 | 隨意混用不同尺寸圖標 |

### 互動與游標

| 規則 | 要做 | 不要做 |
|------|------|--------|
| **游標指標** | 在所有可點擊/懸停卡片加 `cursor-pointer` | 互動元素維持預設游標 |
| **懸停反饋** | 提供明顯的視覺回饋（顏色、陰影、邊框） | 沒有任何互動提示 |
| **平滑過渡** | 使用 `transition-colors duration-200` | 狀態改變瞬間生硬或過慢（>500ms） |

### 明暗模式對比

| 規則 | 要做 | 不要做 |
|------|------|--------|
| **玻璃卡片明模式** | 使用 `bg-white/80` 或更高不透明度 | 使用 `bg-white/10`（過度透明） |
| **明模式文字對比** | 主文字用 `#0F172A`（slate-900） | 主要文字用 `#94A3B8`（slate-400） |
| **暗化文字明模式** | 至少用 `#475569`（slate-600） | 使用灰-400 或更淡 |
| **邊框可見性** | 明模式使用 `border-gray-200` | 使用 `border-white/10`（看不見） |

### 版面與間距

| 規則 | 要做 | 不要做 |
|------|------|--------|
| **浮動導覽列** | 加上間距：`top-4 left-4 right-4` | 固定黏著 `top-0 left-0 right-0` |
| **內容內邊距** | 留意固定導覽列高度避免遮蓋 | 讓內容被固定元素覆蓋 |
| **統一最大寬度** | 全站使用相同 `max-w-6xl` 或 `max-w-7xl` | 不同容器混用不同寬度 |

---

## 交付前檢查清單

交付 UI 程式碼前，請確保：

### 視覺品質
- [ ] 不用 Emoji 當圖示（改用 SVG）
- [ ] 全部圖標出自一致圖標套件（Heroicons/Lucide）
- [ ] 品牌 Logo 正確（已確認 Simple Icons）
- [ ] 懸停狀態不會導致版面跑版
- [ ] 直接使用主題色（bg-primary），非 var() 包裝

### 互動
- [ ] 所有可點擊元素都加 `cursor-pointer`
- [ ] 懸停狀態有良好視覺反饋
- [ ] 過渡效果流暢（150-300ms）
- [ ] 鍵盤導航焦點狀態清晰可見

### 明暗模式
- [ ] 明模式文字對比充足（至少 4.5:1）
- [ ] 玻璃／透明元素明模式可見
- [ ] 兩種模式皆有明顯邊框
- [ ] 交付前測試雙模式

### 版面配置
- [ ] 浮動元件與邊緣適當間距
- [ ] 無內容被固定導覽遮蓋
- [ ] 響應式良好，於 375px、768px、1024px、1440px 測試
- [ ] 手機上無水平滾動條

### 無障礙
- [ ] 所有圖片有替代文字
- [ ] 表單輸入欄位有標籤
- [ ] 色彩不是唯一辨識指標
- [ ] 尊重 `prefers-reduced-motion` 設定