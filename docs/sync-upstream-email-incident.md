# Sync upstream (standalone) 邮件报错复盘

> 记录 2026-12-01 11:45 与 11:48 收到的两封 CI 失败邮件，根因、修复与验证。供接手 AI 直接核对，勿重复排查。

## 1. 现象

邮件标题：`[SKLDFHIENM/CloudSSH-208] Sync upstream (standalone) workflow run`，状态 `All jobs have failed`，12 秒失败。

## 2. 根因（两封邮件对应两个不同原因）

### 11:45 — run 46570850895

- 日志：`fatal: refusing to merge unrelated histories`
- 原因：本仓库与上游 `newbietan/CloudSSH.git` 首次合并时历史不相关。
- 修复：提交 `6f6027163ec97da242d42542cee287e09b7fe3a5`，在 `git merge` 加 `--allow-unrelated-histories`。

### 11:48 — run 46571126839

- 日志：`HTTP 404: workflow deploy-account.yml not found on the default branch (repos/newbietan/CloudSSH/...)`
- 原因：同步成功后触发部署时，旧版命令 `gh workflow run deploy-account.yml --ref main` 缺少 `--repo`，gh CLI 把仓库误判为上游 `newbietan/CloudSSH`。合并本身已成功并推送到本仓库 main，只是触发部署这一步失败。
- 修复：提交 `acecd7093b0e44c4e43e44e7382e62c8212ee013`，命令改为 `gh workflow run deploy-account.yml --repo "$GITHUB_REPOSITORY" --ref main`。

## 3. 当前状态

- 当前 main HEAD：`69671230eda6187021a581f3d863dd8850e1f861`
- 当前 workflow 已包含 `--repo "$GITHUB_REPOSITORY"`。
- 主动触发验证：run `46620075454` 于 2026-12-01 09:47 UTC 运行，结果 success。
- 结论：两封邮件均为修复前发出的历史邮件，问题已解决，无需再次改动 workflow。

## 4. 用 WorkBuddy GitHub connector 排查（GitHub 直连不稳定时优先）

1. 先 `mcp__github__get_me` 确认当前账号（本仓库为 `SKLDFHIENM`）。
2. 用 `mcp__github__get_file_contents` 读取 workflow 当前内容，确认是否已含 `--repo`。
3. 用 `mcp__github__list_commits` 核对 `6f60271` 与 `acecd70` 两个修复提交是否已进入 main。
4. connector 无触发 workflow 的工具时，可用一次 dispatch（HTTP 204 即已触发），再读取运行结果。

注意：connector 对部分仓库仅有读权限，写入时会返回 403 Resource not accessible by integration；此时用用户 PAT 通过 API 写入。

## 5. 不要做的事

- 不要删除 `workflow_dispatch` 或定时触发。
- 不要移除 `--allow-unrelated-histories`；移除会让回滚或重建时再次失败。
- 不要把 `gh workflow run` 的 `--repo` 去掉；那正是 11:48 报错的直接原因。

## 6. 证据来源

- GitHub Actions run 日志：`46570850895`、`46571126839`、`46571713235`、`46620075454`。
- 仓库提交历史：`6f60271`、`7174a2d`、`acecd70`、`6967123`。
