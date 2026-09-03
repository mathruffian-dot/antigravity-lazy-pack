# Anti-Gravity 懶人包

這個 repo 只放 Anti-Gravity 使用者可公開套用的懶人包文件，不放個人 NotebookLM 清單、研究產物、生成圖片、測試專案或任何帳號資料。

## 目前檔案

- `09-AntiGravity專屬懶人包.md`：主懶人包，整理 NotebookLM、Firebase、GitHub 與開工 / 收工 / 新專案初始化流程；Obsidian 只保留為專案筆記（AntiGravity 直接讀寫 vault），不再安裝 MCPVault。
- `SKILL.md` + `skills/`：AI 自動安裝入口與六個獨立技能；安裝到專案時放進 AntiGravity 2 的 `.agents/skills/`。
- `.gitignore`：排除本機設定、NotebookLM 匯出、生成圖片、測試 app、API key 與暫存資料。

## 使用方式

### 方式一：直接叫 AI 幫你裝（最簡單）

把這行貼給你的 AI agent：

```
這是 AntiGravity 懶人包 https://github.com/mathruffian-dot/antigravity-lazy-pack
請讀取 repo 內容，列出所有可用的懶人包，問我要裝哪些。
```

AI 會自動讀取 `SKILL.md`（安裝入口），列出 6 個技能，問你要裝哪些，然後自動安裝到專案的 `.agents/skills/`，在 AntiGravity 2 輸入 `/skills` 即可看到。

### 方式二：手動開啟 MD 檔

1. 開啟 `09-AntiGravity專屬懶人包.md`
2. 把文件內容交給 Anti-Gravity 或 AI 編碼助理
3. 依序完成環境檢查、OAuth 登入、NotebookLM / Firebase MCP 設定與工作流程設定

## 安全原則

- NotebookLM 登入走 `nlm login` 開啟的獨立瀏覽器視窗（第三方 CLI，非標準 Google OAuth）；不要複製 cookie、token 或私有匯出檔。
- 不把 `notebooks.json`、NotebookLM 筆記本 ID 清單、研究報告、生成圖片放進公開 repo。
- 不把 API key、GitHub token、Firebase Admin 憑證寫進 Markdown 或 GitHub。
- 收工時先檢查 diff，只提交本次相關檔案，不使用無差別 `git add .`。

## 相關系列

- Codex 懶人包：https://github.com/mathruffian-dot/codex-lazy-packs
- Claude Code 懶人包：https://github.com/mathruffian-dot/claude-code-lazy-packs
- OpenCode 懶人包：https://github.com/mathruffian-dot/opencode-lazy-packs
- AntiGravity 2 完整版懶人包（15 個技能）：https://github.com/mathruffian-dot/codex-lazy-packs-antigravity2
