# {{TITLE}}

{{DESCRIPTION}}
{{QUICK_REFERENCE}}
## 先決條件

檢查是否已安裝 Python：

```bash
python3 --version || python --version
```

如果尚未安裝 Python，請根據使用者作業系統安裝：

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

## 如何使用此 {{SKILL_OR_WORKFLOW}}

當使用者請求 UI/UX 工作（設計、建立、創建、實作、檢視、修復、改進）時，請遵循以下流程：

### 第一步：分析使用者需求

從使用者請求中擷取關鍵資訊：
- **產品類型**：SaaS、電子商務、作品集、儀表板、登陸頁等
- **風格關鍵字**：極簡、俏皮、專業、優雅、暗色模式等
- **產業**：醫療保健、金融科技、遊戲、教育等
- **技術棧**：React、Vue、Next.js，若無指定則預設為 `html-tailwind`

### 第二步：產生設計系統（必須）

**永遠從 `--design-system` 開始**，以取得包含推理的完整建議：

```bash
python3 {{SCRIPT_PATH}} "<product_type> <industry> <keywords>" --design-system [-p "專案名稱"]
```

此指令會：
1. 並行搜尋 5 個領域（產品、風格、色彩、登陸頁、字體）
2. 根據 `ui-reasoning.csv` 的推理規則選擇最佳配對
3. 回傳完整設計系統：模式、風格、色彩、字體、特效
4. 包含避免的反範例

**範例：**
```bash
python3 {{SCRIPT_PATH}} "beauty spa wellness service" --design-system -p "Serenity Spa"
```

### 第二步b：持久化設計系統（母版 + 覆寫模式）

欲將設計系統保存以便跨工作階段階層式調用，請加入 `--persist`：

```bash
python3 {{SCRIPT_PATH}} "<查詢>" --design-system --persist -p "專案名稱"
```

此指令會產生：
- `design-system/MASTER.md` — 全域設計真理檔，含所有設計規則
- `design-system/pages/` — 頁面特定覆寫資料夾

**加上頁面覆寫時：**
```bash
python3 {{SCRIPT_PATH}} "<查詢>" --design-system --persist -p "專案名稱" --page "dashboard"
```

此指令亦會產生：
- `design-system/pages/dashboard.md` — 頁面專屬對母版的偏差規則

**階層檢索運作方式：**
1. 建立特定頁面時（如「Checkout」）先檢查 `design-system/pages/checkout.md`
2. 若該頁面檔案存在，則其規則將**覆寫**母版
3. 否則僅使用 `design-system/MASTER.md` 

### 第三步：依需求補充詳細搜尋

取得設計系統後，可使用領域搜尋以獲得額外細節：

```bash
python3 {{SCRIPT_PATH}} "<關鍵字>" --domain <領域> [-n <最大結果數>]
```

**適用何時使用詳細搜尋：**

| 需求          | 領域        | 範例                         |
|---------------|-------------|------------------------------|
| 更多風格選項  | `style`     | `--domain style "glassmorphism dark"`  |
| 圖表建議      | `chart`     | `--domain chart "real-time dashboard"` |
| UX 最佳實踐   | `ux`        | `--domain ux "animation accessibility"` |
| 替代字體      | `typography`| `--domain typography "elegant luxury"` |
| 登陸結構      | `landing`   | `--domain landing "hero social-proof"` |

### 第四步：技術棧指引（預設：html-tailwind）

取得實作相關的最佳實踐。若使用者無指定技術棧，**預設使用 `html-tailwind`**。

```bash
python3 {{SCRIPT_PATH}} "<關鍵字>" --stack html-tailwind
```

可用技術棧選項：`html-tailwind`、`react`、`nextjs`、`vue`、`svelte`、`swiftui`、`react-native`、`flutter`、`shadcn`、`jetpack-compose`

---

## 搜尋參考

### 可用領域

| 領域       | 用途            | 範例關鍵字                             |
|------------|-----------------|-------------------------------------|
| `product`  | 產品類型建議    | SaaS、電子商務、作品集、醫療、保養、服務 |
| `style`    | UI 風格、色彩、特效 | 玻璃擬態、極簡、暗色模式、野獸派         |
| `typography` | 字體配對、Google Fonts | 優雅、俏皮、專業、現代                   |
| `color`    | 依產品類型配色  | saas、ecommerce、healthcare、beauty、fintech、service |
| `landing`  | 頁面結構、行動呼籲策略 | 主要視覺、主視覺導向、推薦、價格、社會認證 |
| `chart`    | 圖表類型、函式庫推薦 | 趨勢、比較、時間軸、漏斗、圓餅             |
| `ux`       | 最佳實務、反範例  | 動畫、無障礙、z-index、載入               |
| `react`    | React/Next.js 性能優化 | 瀑布流、打包、Suspense、memo、重繪、快取    |
| `web`      | 網頁介面指引      | ARIA、焦點、鍵盤操作、語意標記、虛擬化      |
| `prompt`   | AI 提示詞、CSS 關鍵字 | (風格名稱)                            |

### 可用技術棧

| 技術棧             | 專注項目                         |
|--------------------|--------------------------------|
| `html-tailwind`    | Tailwind 工具類別、響應式、無障礙（預設）|
| `react`            | State、hooks、效能、設計模式       |
| `nextjs`           | SSR、路由、圖像、API 路由           |
| `vue`              | Composition API、Pinia、Vue Router |
| `svelte`           | Runes、stores、SvelteKit          |
| `swiftui`          | 視圖、狀態、導航、動畫             |
| `react-native`     | 元件、導航、列表                  |
| `flutter`          | Widget、狀態、版面、主題          |
| `shadcn`           | shadcn/ui 元件、主題、表單、模式    |
| `jetpack-compose`  | Composables、Modifier、State Hoisting、重組 |

---

## 範例工作流程

**使用者請求：**「Làm landing page cho dịch vụ chăm sóc da chuyên nghiệp」（為專業護膚服務製作登陸頁）

### 第一步：分析需求
- 產品類型：美容/SPA 服務
- 風格關鍵字：優雅、專業、柔和
- 產業：美容/健康
- 技術棧：html-tailwind（預設）

### 第二步：產生設計系統（必須）

```bash
python3 {{SCRIPT_PATH}} "beauty spa wellness service elegant" --design-system -p "Serenity Spa"
```

**輸出：**完整設計系統，包含模式、風格、色彩、字體、特效及避免的反範例。

### 第三步：依需求補充詳細搜尋

```bash
# 取得動畫與無障礙的 UX 指引
python3 {{SCRIPT_PATH}} "animation accessibility" --domain ux

# 如有需要，取得替代字體選項
python3 {{SCRIPT_PATH}} "elegant luxury serif" --domain typography
```

### 第四步：技術棧指引

```bash
python3 {{SCRIPT_PATH}} "layout responsive form" --stack html-tailwind
```

**然後：** 綜合設計系統與詳細搜尋結果，實作設計。

---

## 輸出格式

`--design-system` 標誌支援兩種輸出格式：

```bash
# ASCII 方框（預設）- 最適合終端機顯示
python3 {{SCRIPT_PATH}} "fintech crypto" --design-system

# Markdown - 最適合文件撰寫
python3 {{SCRIPT_PATH}} "fintech crypto" --design-system -f markdown
```

---

## 提升結果品質的技巧

1. **關鍵字越具體越好** - 「healthcare SaaS dashboard」優於「app」
2. **多次搜尋** - 不同關鍵字揭露不同見解
3. **組合領域搜尋** - 風格 + 字體 + 色彩 = 完整設計系統
4. **經常檢查 UX** - 搜尋「animation」、「z-index」、「accessibility」等常見問題
5. **使用技術棧標誌** - 取得實作層面的最佳實務
6. **反覆嘗試** - 若初次搜尋未匹配，嘗試不同關鍵字

---

## 專業 UI 常見規則

這些是經常被忽略但會讓 UI 看起來不專業的細節：

### 圖示與視覺元素

| 規則           | 建議做法                                | 避免做法                               |
|----------------|---------------------------------------|-------------------------------------|
| **不使用表情符號圖示** | 使用 SVG 圖示（Heroicons、Lucide、Simple Icons） | 使用 emoji 像是 🎨 🚀 ⚙️ 當 UI 圖示      |
| **穩定的懸停狀態**    | 使用顏色或透明度過渡變化                  | 使用縮放變換導致布局移動                 |
| **正確品牌 Logo**    | 以 Simple Icons 官方 SVG 為準              | 猜測或使用錯誤的 logo 路徑               |
| **一致的圖示大小**    | 使用固定 viewBox (24x24)，並設定 w-6 h-6       | 隨意混用不同大小圖示                     |

### 互動與游標

| 規則           | 建議做法                                | 避免做法                               |
|----------------|---------------------------------------|-------------------------------------|
| **游標顯示指標**    | 給所有可點擊或懸停卡片加上 `cursor-pointer`   | 互動元素游標維持預設                    |
| **懸停回饋**      | 提供明確視覺回應（色彩、陰影、邊框）             | 無任何互動提示                         |
| **平滑過渡**      | 使用 `transition-colors duration-200`           | 狀態變化太過急促或太慢（超過 500ms）          |

### 明暗模式對比

| 規則           | 建議做法                                | 避免做法                               |
|----------------|---------------------------------------|-------------------------------------|
| **玻璃卡片淺色模式** | 使用 `bg-white/80` 或更高不透明度               | 使用 `bg-white/10`（過於透明）             |
| **淺色模式文字對比** | 文字使用 `#0F172A`（slate-900）               | 主要文字使用 `#94A3B8`（slate-400）          |
| **淺色模式弱化文字** | 最低用 `#475569`（slate-600）                  | 使用灰色 400 或更淺色                     |
| **邊框可見性**     | 淺色模式用 `border-gray-200`                   | 使用 `border-white/10`（看不見）              |

### 版面配置與間距

| 規則           | 建議做法                                | 避免做法                               |
|----------------|---------------------------------------|-------------------------------------|
| **浮動導覽列**    | 加入 `top-4 left-4 right-4` 保持間距              | 貼齊 `top-0 left-0 right-0`            |
| **內容內距**      | 適當補償固定導覽列高度                     | 內容被固定元件遮蔽                     |
| **一致最大寬度**   | 統一使用 `max-w-6xl` 或 `max-w-7xl`            | 混搭不同容器寬度                      |

---

## 交付前檢查清單

交付 UI 程式碼前，請確認：

### 視覺品質
- [ ] 不使用 emoji 當圖示（使用 SVG）
- [ ] 所有圖示來自同一套圖示集（Heroicons/Lucide）
- [ ] 品牌 Logo 正確且已查證（Simple Icons）
- [ ] 懸停狀態不會導致布局移動
- [ ] 直接使用主題色（bg-primary），避免使用 var() 包裹

### 互動體驗
- [ ] 所有可點擊元素皆加 `cursor-pointer`
- [ ] 懸停提供明顯視覺回饋
- [ ] 過渡效果平滑（150-300ms）
- [ ] 鍵盤導航焦點狀態清楚顯示

### 明暗模式
- [ ] 淺色模式文字對比足夠（最低 4.5:1）
- [ ] 玻璃或透明元素於淺色模式下可辨識
- [ ] 邊框於明暗模式皆可見
- [ ] 交付前測試明暗模式切換

### 版面配置
- [ ] 浮動元素與邊緣間距適當
- [ ] 無內容被固定導覽列遮蓋
- [ ] 響應式測試（375px、768px、1024px、1440px）
- [ ] 手機不會水平滾動

### 無障礙
- [ ] 所有圖片皆有替代文字（alt）
- [ ] 表單輸入有標籤
- [ ] 顏色不是唯一識別指標
- [ ] 尊重 `prefers-reduced-motion` 設定