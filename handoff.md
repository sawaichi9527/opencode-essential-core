# handoff.md — OpenCode Essential Core

> 供接手 Session 閱讀的現況摘要。更新時間：2026-12-26

## 目前狀態

| 項目 | 值 |
|---|---|
| 版本 | `2.6.7`（`VERSION` / `manifest/skills.json`；對齊 OpenCode v2.6.7 驗證。上一版 `2.0.14`） |
| 分支 | `main`（2.6.7：對齊 OpenCode 2.6.7 的 Skill／Command／權限範本修正；後續 same-version docs follow-up 再收斂 config-check 的 Skill ID／precedence、git branch 唯讀規則與 `.claude` 相容目錄說明；HEAD 以 `git log -1` 為準） |
| 相容性 | **僅支援 OpenCode v2.x.x**，v1 相容已於 2.0.12 移除 |

## 本次 Session Close 驗證證據（2026-12-26 11:45 +08:00）

環境：Windows 10 LTSC 2021 x64、OpenCode CLI `2.6.7`、PowerShell `7.6.11`、Python `3.15.3`、Node.js `24.18.0`。完整輸出：`C:\Users\Sawaichi\AppData\Local\Temp\opencode\session_close_validation_20261226.log`。

| 檢查 | 命令／方式 | Exit | Duration | 結果 |
|---|---|---|---|---|
| Core 安裝檢查 | `pwsh -NoProfile -ExecutionPolicy Bypass -File .\scripts\check.ps1` | 0 | 0.86s | 8 Skills、6 Commands、2 References 全部 `[OK]`；`Essential Core validation passed.` |
| 本機 skills 一致性 | 8 個 `~/.config/opencode/skills` Core 檔案逐檔 SHA-256 比對 repo | 0 | 0.06s | `diffs=0` |
| 遠端同步 | `git ls-remote origin/forgejo refs/heads/main` 與 HEAD 比對 | 0 | （併入 2.31s host check） | HEAD=`b11a35f`、origin=`b11a35f`、forgejo=`b11a35f`、synced=True |
| 版本 | OpenCode CLI `--version`；pwsh／套件版本查詢 | 0 | （併入 2.31s host check） | OpenCode `v2.6.7`、pwsh `7.6.11`、archify `3.4.0`、ppt-master `8.2.0`、codebase-memory-mcp `0.13.0`、token-monitor `0.114.0`、playwright-config `@0.0.88` |

未驗證範圍：本次為文件／Skills／manifest 結構與安裝一致性驗證，無 DUT／硬體或 Runtime 行為變更；未重新執行各 Skill 的完整互動流程；OpenCode 執行中的 session 若尚未重啟，可能仍載入舊版 skill／command 文字。

## 2.6.7 變更（2026-12-26）

- 版號 `2.0.14` → **`2.6.7`**：對齊 OpenCode **v2.6.7**（主機 `opencode-cli.exe --version` → `opencode v2.6.7`；GitHub latest release `v2.6.7`，2026-12-22 發布）。同步更新 `VERSION`、`manifest/skills.json`、`README.md`、本文件與 `teamwork-update-check` 的 baseline 範例。
- **`templates/opencode.example.jsonc`**：從 v1 `permission` map／`bash` 改寫為 v2 有序 `permissions` 規則清單（`action: skill`／`shell`、`resource`、`effect`），涵蓋八個 Core Skills 與唯讀 Git allow／寫入 ask／破壞性 deny，加入 `$schema`。
- **`environment-check`**：`opencode auth ls` → `opencode auth list`。
- **`config-check`**：`opencode mcp ls` → `opencode mcp list`；`opencode agent list`（2.6.7 無此 CLI 子命令）→ `opencode debug agents`（必要時 `opencode debug config`）；修正 legacy `command/` 說明（v2.6.x 仍會探索但 deprecated，新檔用 `commands/`）。`.agents/skills`／`.claude/skills` 相容路徑與現行 v2 docs 一致，保留。
- **`workspace-layout`**：補 `CLAUDE.md` fallback（同目錄 `AGENTS.md` 優先；全域 fallback `~/.claude/CLAUDE.md`）與停用環境變數；修正 `external_directory` 預設為 allow（要 prompt 才自行加 `ask` 規則）。
- **`session-start` / `session-close`**：移除不存在的 `--fork`；改列 `--continue`／`--session <id>`／`session list`／`session export`／`session import`；`opencode export` → `opencode session export`；移除不在 2.6.7 工具清單的 `toread`／`todowrite` 依賴。
- **`teamwork-update-check`**：移除 manifest 已無的 `category` 欄位與已移除的 `token-usage` 範例；baseline 範例更新為 Core/Extension Packs `2.6.7` 與現行 pins（`ppt-master v8.2.0`、`archify v3.4.0`、`@playwright/mcp@0.0.88`、`codebase-memory-mcp@0.13.0`、`pwsh7 v7.6.11`、`token-monitor v0.114.0`）；新增 `installMode` 判讀（`manual`：`token-monitor` 僅回報，不代為安裝；`semi-manual`：`pwsh7` 待使用者手動安裝 PowerShell 後才接手 wrapper／路徑串接）；`installMode` 變更納入 `CHANGED` 比較。
- **README／`docs/STRUCTURE.md`**：修正「一個 Core Command」為**六個 Core Commands**；Windows 安裝／檢查改用 `pwsh -NoProfile -ExecutionPolicy Bypass -File ...`；更新版本狀態、legacy `command/` 措辭、`CLAUDE.md` fallback 與 `installMode` 說明；結構圖補 `commands/`。
- 驗證：以 `pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/install.ps1 -Force` 更新主機 Core；`pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/check.ps1` 通過（8 Skills、6 Commands、2 Project Init References）；OpenCode CLI 2.6.7 確認 `debug agents`、`mcp list`、`session --help`、`auth --help` 與 `--version`；`templates/opencode.example.jsonc` 去除註解後可解析為 JSON；GitHub 與 Forgejo 已發布 `v2.6.7` release（tag `v2.6.7` → `aa6cb34`）。
- Follow-up docs review（same `2.6.7`，main follow-up commit）：`config-check` 改依官方 Skills 指南以路徑推導 Skill ID、`name` 僅為可省略顯示名稱（目錄同名僅為建議）、補 `description` 缺少警告與重複 ID 判定、完整 precedence（內建 → `.claude` → `.agents` → `~/.config/opencode/skills` → 專案 `.opencode/skills` → 設定 `skills` 陣列）與平面 `.md`／`skills` 陣列來源；補專案 `opencode.json(c)`／`.opencode/opencode.json(c)`（cwd 往上）與系統設定路徑。`templates/opencode.example.jsonc` 收窄 `git branch` allow 為唯讀（`git branch`／`--list*`／`--show-current`），寫入 branch 維持 ask，並註明 v2 base policy 預設 allow；`git-basic` 同步。`session-close` 補 experimental todo 預設關閉（`experimental.todo: true` 才提供 `todowrite`）。README／`docs/STRUCTURE.md` 補 `.claude/skills`、cwd→root 搜尋、平面 `.md`、`skills` 陣列與 precedence。`teamwork-update-check` 新增 `sourceRepo` 為 `CHANGED`、文件欄位變更列 `COMPATIBILITY`。重新安裝與 `scripts/check.ps1` 通過（8/6/2）。

## 專案定位

OpenCode 的跨平台必要核心（Required Essential Core），與 `opencode-extension-packs`（選擇性）分離。
目標是讓小型開發團隊在 Windows、WSL、Ubuntu 與 macOS 上，對環境檢查、專案初始化、
工作階段交接、Git 基本操作與團隊基準更新採用一致做法。
Core 只保留多數使用者的共通能力，不綁定特定公司、部門或測試框架；特定審查／測試工具流程放 Extension Packs。

## 目錄結構

- `commands/` — 六個手動 command：`project-init.md`、`environment-check.md`、`config-check.md`、`session-start.md`、`session-close.md`、`teamwork-update-check.md`（安裝至 `~/.config/opencode/commands/`；前五個是載入同名 Skill 的薄包裝，唯讀者用 `agent: plan`）
- `skills/` — 八個 OpenCode 原生 Skill：
  `environment-check`、`config-check`、`project-init`、`session-start`、`session-close`、`git-basic`、`workspace-layout`、`teamwork-update-check`
  （`project-init/references/` 內含 `AGENTS.md`、`handoff.md` 範本；`project-init` 專為全新專案建立骨架，既有專案改用 v2 內建 `/init`）
- `manifest/skills.json` — 機器可讀元件清單，schemaVersion 1，version 2.6.7
- `scripts/` — `install.ps1` / `install.sh`、`check.ps1` / `check.sh`（無版本偵測，一律 v2 行為）
- `examples/`、`templates/`、`docs/` — 範例、範本與文件
- `UPSTREAM.md` — 上游來源（`mathruffian-dot/opencode-lazy-packs` 概念）與轉化說明
- `AGENTS.md` 與 `handoff.md` 範本在 `project-init/references/`，安裝單一 Skill 後仍可使用

## 最近變更（0.2.8 → 2.0.14）

1. **2.0.14（9/23）**：新增 5 個 user-invocable command（`/project-init`、`/environment-check`、`/config-check`、`/session-start`、`/session-close`），薄包裝載入同名 Skill，讓原本只有 Skill 形式的流程可由使用者直接叫用（`/project-init` 與內建 `/init` 明確區分）；唯讀者用 `agent: plan`。同步更新 `scripts/check.*`（期待 6 個 command）、manifest 元件、README Commands 段與目錄樹、CHANGELOG。另延續 2.0.13-dev：文件標明 OpenCode v2 完整 Skill discovery 目錄（原生 `~/.config/opencode/skills/`、`.opencode/skills/` 與相容 `~/.agents/skills/`、`.agents/skills/`），並移除 README 已失效的 `hybrid-workflow` 描述。版號改為 `2.0.14`。既有安裝可透過 `/teamwork-update-check` 取得這 5 個新 command（manifest 新元件 → `ADDED`；`teamwork-update-check` SKILL 的 baseline 範例與 README 已同步）。
2. **2.0.12 後續修正（9/22）**：升版至 2.0.12 與版本編號方案澄清（版號 = 該次檢討時基於驗證的 OpenCode 版本）；`workspace-layout` 規則載入段與 `git-basic` 權限對照依 v2 官方文件修正（規則為 cwd→home 方向全合併、權限 action 用 `shell`、補 `external_directory` 說明）；README 開頭重寫為純 v2 定位；本機已建立 `forgejo` remote 完成三方同步。
3. **2.0.12（9/22）**：移除 v1 相容、改為僅支援 v2——刪除 `/instructions` command 與 `opencode-version.*` 偵測腳本、移除 manifest `optionalOnV2`；保留 `workspace-layout`（多 repo 邊界指引），其規則載入段改寫為 v2 原生做法（workspace 級規則放全域 `AGENTS.md`）。
4. **0.2.8**：`project-init` 收斂為新建專案；既有專案改用 v2 內建 `/init`。
5. **0.2.7**：command 源目錄改複數 `commands/`，安裝路徑依偵測版本決定。
6. **0.2.6**：`workspace-layout`／`instructions` 標記 `optionalOnV2`（v1-only，2.0.12 已移除該機制）。

## 目前 Command / Skill 對應

- Eight Core Skills、six Core Commands 安裝至 `~/.config/opencode/skills/` 與 `~/.config/opencode/commands/`（一律 v2 路徑）。
- `/teamwork-update-check` 讀取本 repo `main` 的 `manifest/skills.json` 與 Extension Packs 的 `manifest/packs.json` 作為更新比對來源；不由 `session-start` 自動觸發。

## 發布與驗證

- `v2.6.7` 已於 2026-12-26 發布：GitHub 與 Forgejo 皆有 `v2.6.7` release（notes 取自 CHANGELOG 2.6.7），annotated tag `v2.6.7` → `aa6cb34`（版本對齊 commit）；same-version docs/alignment follow-up commit 接續在 `main` 上，三方 main 一致。
- 驗證證據（2026-12-26，Windows 10 LTSC 主機、OpenCode CLI `2.6.7`）：`pwsh -NoProfile -ExecutionPolicy Bypass -File scripts/install.ps1 -Force` 安裝更新後 Core 到 `~/.config/opencode/skills` 與 `~/.config/opencode/commands`；`scripts/check.ps1` exit 0（8 skills、6 commands、2 Project Init references）；`opencode-cli.exe debug agents`／`mcp list` 為現行有效指令；`templates/opencode.example.jsonc` 註解移除後 `ConvertFrom-Json` 成功。
- `v2.0.14` 已於 2026-09-23 發布：GitHub 與 Forgejo 皆有 `v2.0.14` release（notes 取自 CHANGELOG 2.0.14），annotated tag `v2.0.14` → `7079a11`，三方 tag 一致。
- `v2.0.12` 已於 2026-09-22 發布：GitHub 與 Forgejo 皆有 `v2.0.12` release（notes 取自 CHANGELOG 2.0.12），annotated tag `v2.0.12` → `516d103`，三方 tag 一致；此為本 repo 首次發 release。
- 變更流程慣例：改動時同步更新 `VERSION`、`manifest/skills.json`、`CHANGELOG.md`、README 與相關 Skill / Command 文件，再執行 `scripts/check.ps1`（Windows）或 `check.sh`（Bash）驗證八個 Skills、六個 Commands 與 Project Init References。
- 三方同步慣例：本地 `main` = GitHub `origin/main` = Forgejo `forgejo/main`，任一方前進後同步其餘兩方。本機已設定 `origin` 與 `forgejo` 兩個 remote；憑證存於本機 credential store（`~/.git-credentials`），不入 repo、不寫入任何追蹤檔案。

## 待辦 / 注意事項

- 無已知未完成項目；推送到開源 GitHub 前先跑 secret scan。
- 若新增或有外部整合參考，同時更新 manifest 與對應文件（Core 本身不 vendored 第三方 plugin）。