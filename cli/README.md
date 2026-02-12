# uipro-cli

CLI 用於安裝 AI 程式助理的 UI/UX Pro Max 技能。

## 安裝

```bash
npm install -g uipro-cli
```

## 使用方式

```bash
# 為特定 AI 助理安裝
uipro init --ai claude      # Claude Code
uipro init --ai cursor      # Cursor
uipro init --ai windsurf    # Windsurf
uipro init --ai antigravity # Antigravity
uipro init --ai copilot     # GitHub Copilot
uipro init --ai kiro        # Kiro
uipro init --ai codex       # Codex (技能)
uipro init --ai roocode     # Roo Code
uipro init --ai qoder       # Qoder
uipro init --ai gemini      # Gemini CLI
uipro init --ai trae        # Trae
uipro init --ai opencode    # OpenCode
uipro init --ai continue    # Continue (技能)
uipro init --ai all         # 所有助理

# 選項
uipro init --offline        # 跳過 GitHub 下載，僅使用內建資源
uipro init --force          # 覆蓋已存在的檔案

# 其他指令
uipro versions              # 列出可用版本
uipro update                # 更新至最新版本
```

## 運作方式

預設情況下，`uipro init` 會嘗試從 GitHub 下載最新版本，以確保您取得最新的版本。如果下載失敗（網路錯誤、速率限制），會自動回退至 CLI 套件內建的資源。

使用 `--offline` 可以跳過 GitHub 下載，直接使用內建資源。

## 開發

```bash
# 安裝相依套件
bun install

# 本地執行
bun run src/index.ts --help

# 建置
bun run build

# 本地測試時建立連結
bun link
```

## 授權

CC-BY-NC-4.0