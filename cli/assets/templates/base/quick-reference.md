## 何時應用

請在以下情境中參考此指南：
- 設計新的 UI 元件或頁面
- 選擇配色與排版
- 進行 UX 問題的程式碼檢閱
- 建置登陸頁或儀表板
- 實作無障礙要求

## 規則類別優先順序

| 優先順序 | 類別 | 影響力 | 領域 |
|----------|----------|--------|--------|
| 1 | 無障礙 | 關鍵 | `ux` |
| 2 | 觸控與互動 | 關鍵 | `ux` |
| 3 | 效能 | 高 | `ux` |
| 4 | 版面配置與響應式 | 高 | `ux` |
| 5 | 排版與色彩 | 中 | `typography`, `color` |
| 6 | 動畫 | 中 | `ux` |
| 7 | 風格選擇 | 中 | `style`, `product` |
| 8 | 圖表與資料 | 低 | `chart` |

## 快速參考

### 1. 無障礙（關鍵）

- `color-contrast` - 正文字體最低對比度為 4.5:1
- `focus-states` - 可互動元素需有明顯焦點環
- `alt-text` - 有意義圖片需具描述性替代文字
- `aria-labels` - 僅圖示按鈕須有 aria-label
- `keyboard-nav` - Tab 鍵導覽順序與視覺順序匹配
- `form-labels` - 使用帶有 for 屬性的標籤

### 2. 觸控與互動（關鍵）

- `touch-target-size` - 觸控目標最小尺寸 44x44px
- `hover-vs-tap` - 主要互動使用點擊/輕觸
- `loading-buttons` - 非同步操作期間禁用按鈕
- `error-feedback` - 問題鄰近清楚的錯誤訊息
- `cursor-pointer` - 可點擊元素增加游標指標

### 3. 效能（高）

- `image-optimization` - 使用 WebP、srcset 與延遲加載
- `reduced-motion` - 支援 prefers-reduced-motion 設定
- `content-jumping` - 預留空間給非同步內容

### 4. 版面配置與響應式（高）

- `viewport-meta` - width=device-width，initial-scale=1
- `readable-font-size` - 行動裝置正文最小字體 16px
- `horizontal-scroll` - 確保內容寬度適合視窗
- `z-index-management` - 定義 z-index 等級 (10, 20, 30, 50)

### 5. 排版與色彩（中）

- `line-height` - 正文行高使用 1.5-1.75
- `line-length` - 每行限制 65-75 個字元
- `font-pairing` - 標題與正文字型個性匹配

### 6. 動畫（中）

- `duration-timing` - 微互動持續時間用 150-300ms
- `transform-performance` - 使用 transform/opacity，避免寬高動畫
- `loading-states` - 使用骨架畫面或旋轉圖示

### 7. 風格選擇（中）

- `style-match` - 風格配合產品類型
- `consistency` - 各頁面使用統一風格
- `no-emoji-icons` - 使用 SVG 圖示，非表情符號

### 8. 圖表與資料（低）

- `chart-type` - 圖表類型應與資料類型相符
- `color-guidance` - 使用無障礙配色方案
- `data-table` - 提供表格替代方案以提升無障礙

## 如何使用

可使用下列 CLI 工具搜尋特定領域。

---