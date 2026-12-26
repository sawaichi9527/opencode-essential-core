---
name: git-basic
description: 以小型團隊可理解的方式執行本地 Git 基本操作；安全讀取可直接執行，寫入、同步與破壞性操作需確認。
---

# Git Basic

## 可直接執行

- `git status`
- `git diff`
- `git log`
- `git branch`（不帶參數）、`git branch --list`、`git branch --show-current`（唯讀查詢）
- `git remote -v`（輸出前移除可能的 credential）
- `git fetch`

## 先顯示內容再詢問

- `git add`
- `git commit`
- `git pull`
- `git push`
- `git branch` 的寫入操作：切換、建立、改名、刪除（如 `git branch <name>`、`git branch -d/-D/-m/-M`、`git checkout -b`、`git switch -c`）

## 預設禁止

- `git reset --hard`
- `git clean -fd`
- 強制 push
- 未確認的大量刪除

## 與 v2 permissions 分工

- 在 OpenCode v2，上述「可直接執行／先詢問／預設禁止」會對應並由 runtime 的 permission 系統強制（action 一律用 `shell`，跨 Windows／Linux／macOS 通用；規則依序套用、最後符合者生效，寬規則放前面、例外放後面）：唯讀 git（`status`／`diff`／`log`／`branch` 無參數或 `--list`／`--show-current`／`remote -v`／`fetch`）對應 `shell` + `allow`；寫入 git（`add`／`commit`／`pull`／`push`／branch 切換、建立、改名、刪除）對應 `shell` + `ask`；禁止項目設為 `deny`。範例：

```jsonc
{ "action": "shell", "resource": "git status *", "effect": "allow" },
{ "action": "shell", "resource": "git branch --list*", "effect": "allow" },
{ "action": "shell", "resource": "git push *", "effect": "deny" }
```

- 本 Skill 補足未開細粒度權限時團隊所需的語意；若已用 v2 permissions 強制，可視情況簡化重複檢查。

GitHub 與 Forgejo 的帳號、PR/MR、MCP 與 API 整合應由 Extension Pack 處理。
