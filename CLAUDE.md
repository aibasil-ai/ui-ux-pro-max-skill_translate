# CLAUDE.md

此檔案提供給 Claude Code (claude.ai/code) 在此儲存庫中處理程式碼時的操作指引。

## 專案概述

Antigravity Kit 是一套由 AI 驅動的設計智慧工具包，提供可搜尋的 UI 風格、色彩調色盤、字體搭配、圖表類型與使用者體驗準則資料庫。該工具作為 AI 程式助理（如 Claude Code、Windsurf、Cursor 等）的技能/工作流程。

## 搜尋指令

```bash
python3 src/ui-ux-pro-max/scripts/search.py "<query>" --domain <domain> [-n <max_results>]
```

**領域搜尋：**
- `product` - 產品類型推薦（SaaS、電商、作品集）
- `style` - UI 風格（玻璃質感、極簡主義、野性主義）＋ AI 提示詞與 CSS 關鍵字
- `typography` - 字體搭配與 Google Fonts 引入
- `color` - 各產品類型色彩調色盤
- `landing` - 頁面結構與行動呼籲（CTA）策略
- `chart` - 圖表類型與函式庫推薦
- `ux` - 最佳實務與反模式

**技術棧搜尋：**
```bash
python3 src/ui-ux-pro-max/scripts/search.py "<query>" --stack <stack>
```
可用技術棧：`html-tailwind`（預設）、`react`、`nextjs`、`astro`、`vue`、`nuxtjs`、`nuxt-ui`、`svelte`、`swiftui`、`react-native`、`flutter`、`shadcn`、`jetpack-compose`

## 架構

```
src/ui-ux-pro-max/                # 真實資料來源
├── data/                         # 標準 CSV 資料庫
│   ├── products.csv, styles.csv, colors.csv, typography.csv, ...
│   └── stacks/                   # 技術棧專屬指南
├── scripts/
│   ├── search.py                 # CLI 進入點
│   ├── core.py                   # BM25 + 正則表達式混合搜尋引擎
│   └── design_system.py          # 設計系統生成
└── templates/
    ├── base/                     # 基礎範本 (skill-content.md, quick-reference.md)
    └── platforms/                # 平台設定檔 (claude.json, cursor.json, ...)

cli/                              # CLI 安裝器 (npm 的 uipro-cli)
├── src/
│   ├── commands/init.ts          # 安裝指令與範本生成
│   └── utils/template.ts         # 範本渲染引擎
└── assets/                       # 打包資源 (~564KB)
    ├── data/                     # 複製自 src/ui-ux-pro-max/data/
    ├── scripts/                  # 複製自 src/ui-ux-pro-max/scripts/
    └── templates/                # 複製自 src/ui-ux-pro-max/templates/

.claude/skills/ui-ux-pro-max/     # Claude Code 技能（符號連結至 src/）
.shared/ui-ux-pro-max/            # 符號連結至 src/ui-ux-pro-max/
.claude-plugin/                   # Claude Marketplace 發佈用
```

搜尋引擎採用 BM25 排序配合正則表達式配對。若省略 `--domain`，將自動偵測領域。

## 同步規則

**真實資料來源：** `src/ui-ux-pro-max/`

修改檔案時：

1. **資料與腳本** - 於 `src/ui-ux-pro-max/` 編輯：
   - `data/*.csv` 與 `data/stacks/*.csv`
   - `scripts/*.py`
   - 變更將透過符號連結自動在 `.claude/`、`.shared/` 可用

2. **範本** - 於 `src/ui-ux-pro-max/templates/` 編輯：
   - `base/skill-content.md` - 通用 SKILL.md 內容
   - `base/quick-reference.md` - 快速參考章節（僅 Claude 使用）
   - `platforms/*.json` - 平台專屬設定

3. **CLI 資源** - 發佈前執行同步：
   ```bash
   cp -r src/ui-ux-pro-max/data/* cli/assets/data/
   cp -r src/ui-ux-pro-max/scripts/* cli/assets/scripts/
   cp -r src/ui-ux-pro-max/templates/* cli/assets/templates/
   ```

4. **參考資料夾** - 無需手動同步。CLI 於 `uipro init` 時會透過範本自動生成。

## 先決條件

Python 3.x（無需額外依賴）

## Git 工作流程

請勿直接推送到 `main`。請依下列流程：

1. 建立新分支：`git checkout -b feat/...` 或 `fix/...`
2. 提交修改
3. 推送分支：`git push -u origin <branch>`
4. 建立 PR：`gh pr create`