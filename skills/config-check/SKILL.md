---
name: config-check
description: 檢查 OpenCode 全域與專案域設定、Skill／Command 位置、JSONC 結構與常見路徑問題，不直接覆蓋使用者設定。
---

# Config Check

## 檢查位置

- 全域設定：`~/.config/opencode/opencode.json(c)`
- 系統設定（唯讀檢查，若存在）：Windows `%ProgramData%\opencode\opencode.json(c)`、Linux `/etc/opencode/opencode.json(c)`、macOS `/Library/Application Support/opencode/opencode.json(c)`
- 全域 Skills（原生）：`~/.config/opencode/skills/`
- 全域 Skills（相容）：`~/.agents/skills/`、`~/.claude/skills/`
- 全域 Commands：`~/.config/opencode/commands/`
- 專案設定：從目前工作目錄往上到檔案系統根，每層的 `opencode.json(c)` 與 `.opencode/opencode.json(c)`（含專案根目錄）
- 專案 Skills（原生）：`<project>/.opencode/skills/`（由 cwd 往上逐層搜尋）
- 專案 Skills（相容）：`<project>/.agents/skills/`、`<project>/.claude/skills/`（由 cwd 往上逐層搜尋）
- 專案 Commands：`<project>/.opencode/commands/`
- 其他合法 Skill 來源：平面 `<source>/<name>.md` 檔、設定檔 `skills` 陣列（相對目前工作目錄、`~/`、絕對路徑、HTTP catalog URL）

OpenCode v2 的 Skill precedence（低 → 高）：內建 → `.claude/skills`（全域→由遠到近）→ `.agents/skills`（全域→由遠到近）→ `~/.config/opencode/skills/` → 專案 `.opencode/skills/`（由遠到近）→ 設定 `skills` 陣列（依 config 優先序與陣列順序）。Skill ID 由**檔案路徑**推導（`<id>/SKILL.md` → `id`、`<id>.md` → `id`；巢狀資料夾取最後一層），同名 ID 以後註冊者為準。檢查同一個 ID 是否同時存在於多處，並標示實際生效者與覆蓋風險。

Windows 的 `~` 對應目前使用者家目錄，不要假設一定在 Documents。

Commands 目錄以複數 `commands/` 為新檔標準；專案 Command 覆蓋全域，較近目錄覆蓋較遠目錄。OpenCode v2.6.x 仍會讀取 legacy 單數 `command/`（已 deprecated），但新檔一律使用 `commands/`。若發現 `command/` 目錄，標示為 legacy deprecated，不要當成「不會被載入」；若與 `commands/` 同時存在，都要檢查並標示實際生效者與覆蓋風險。

## 檢查項目

1. 設定檔（全域、系統、專案根與 `.opencode/` 設定）是否存在、優先序是否正確，以及 JSONC 結構可解析。
2. Skill ID（路徑推導）與 frontmatter：`name` 是可省略的顯示名稱；目錄名稱與 `name` 一致僅列為可攜性建議，OpenCode v2 不強制。`description` 缺少時標示 `WARNING`（不會被廣告給模型）；可標示 `metadata.opencode/autoinvoke: false`／`disable-model-invocation: true` 會隱藏於模型清單。
3. 是否存在重複或互相覆蓋的全域／專案 Skill **ID**（不是 frontmatter `name`）；依 precedence 指出實際生效者。
4. Command 是否為 Markdown、frontmatter 是否有效（`description`／`agent`／`model`／`subagent`；`subtask` 僅為 legacy alias），以及使用的 `agent` 是否為 OpenCode 可用 Agent（`opencode debug agents`）。
5. 是否存在同名的全域與專案 Command；若專案 Command 覆蓋全域或 OpenCode 內建 Command，明確標示實際生效者與風險。
6. `project-init` 是否包含 `references/AGENTS.template.md` 與 `references/handoff.template.md`。
7. 是否把 Token、密碼或私鑰直接寫入設定、Skill 或 Command。
8. Windows 與 WSL 是否誤用彼此的執行檔或虛擬環境。
9. MCP server 是否配置正常且可連線（`opencode mcp list`）。
10. Agent 是否配置正常（`opencode debug agents` 列出可用 agents；必要時以 `opencode debug config` 確認設定來源）。
11. 只提出修改建議；修改前先顯示差異並取得同意。

## 輸出

使用 `OK / MISSING / SHADOWED / WARNING` 表示，並分開列出 Global 與 Project 實際生效的 Skill（ID）／Command。不要因同名覆蓋而直接刪除任一檔案。
