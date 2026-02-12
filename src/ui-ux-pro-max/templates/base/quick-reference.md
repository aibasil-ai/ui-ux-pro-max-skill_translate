## 何時應用

參考這些指引於：
- 設計新的使用者介面元件或頁面
- 選擇色彩調色盤與字體排印
- 審查程式碼中的使用者體驗問題
- 建構登入頁面或儀表板
- 實作無障礙需求

## 規則類別依優先順序

| 優先順序 | 類別 | 影響 | 領域 |
|----------|----------|--------|--------|
| 1 | 無障礙 | 重要 | `ux` |
| 2 | 觸控與互動 | 重要 | `ux` |
| 3 | 效能 | 高 | `ux` |
| 4 | 版面與響應式 | 高 | `ux` |
| 5 | 字體排印與色彩 | 中 | `typography`, `color` |
| 6 | 動畫 | 中 | `ux` |
| 7 | 風格選擇 | 中 | `style`, `product` |
| 8 | 圖表與資料 | 低 | `chart` |

## 快速參考

### 1. 無障礙 (重要)

- `color-contrast` - 正文字最低需達4.5:1的對比比率
- `focus-states` - 互動元素應有明顯的焦點圈
- `alt-text` - 有意義圖片需具描述性的替代文字
- `aria-labels` - 僅有圖示的按鈕應使用aria-label
- `keyboard-nav` - 順序標籤與視覺順序一致
- `form-labels` - 使用帶有for屬性的標籤

### 2. 觸控與互動 (重要)

- `touch-target-size` - 觸控目標最小44x44像素
- `hover-vs-tap` - 主要互動優先使用點擊/輕觸
- `loading-buttons` - 非同步作業期間禁用按鈕
- `error-feedback` - 清楚錯誤訊息置於問題附近
- `cursor-pointer` - 可點擊元素加入游標形狀提示

### 3. 效能 (高)

- `image-optimization` - 使用WebP、srcset、懶加載
- `reduced-motion` - 檢查 prefers-reduced-motion 設定
- `content-jumping` - 預留非同步內容空間

### 4. 版面與響應式 (高)

- `viewport-meta` - width=device-width initial-scale=1
- `readable-font-size` - 行動裝置正文文字最小16像素
- `horizontal-scroll` - 確保內容符合視窗寬度
- `z-index-management` - 定義 z-index 標準(10, 20, 30, 50)

### 5. 字體排印與色彩 (中)

- `line-height` - 正文行高使用1.5-1.75
- `line-length` - 每行字數限制65-75字元
- `font-pairing` - 標題與正文字體風格搭配

### 6. 動畫 (中)

- `duration-timing` - 微互動使用150-300毫秒
- `transform-performance` - 優先使用 transform/opacity，不用寬高變形
- `loading-states` - 使用骨架畫面或旋轉指示器

### 7. 風格選擇 (中)

- `style-match` - 風格符合產品特色
- `consistency` - 全站風格保持一致
- `no-emoji-icons` - 使用SVG圖示，避免表情符號

### 8. 圖表與資料 (低)

- `chart-type` - 圖表類型符合資料種類
- `color-guidance` - 使用友善無障礙色彩調色盤
- `data-table` - 提供表格式替代方案以提升無障礙

## 如何使用

使用下方CLI工具搜尋特定領域。

---