---
pageType: entity
id: entity.bug.auto-commit-workspace-wiki-false-completion
title: auto-commit-workspace-wiki 定时任务「假完成」（只理解配置未执行 git commit/push）
entityType: bug
aliases:
  - auto-commit-workspace-wiki 未真正提交
  - 双仓库智能提交 cron 假完成
  - cron 把理解任务配置误当成执行任务
updatedAt: "2026-08-18T01:00:59.300Z"
status: open
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-17-1349-542798cd
  - source.bridge.workspace-142ea9a2.memory-2026-08-18-0100-e08eb777
claims:
  - id: claim.auto-commit-cron.no-git-action-20260817
    text: "2026-08-17 检查 auto-commit-workspace-wiki 每日定时任务（02:00 Asia/Shanghai = 前一天 18:00 UTC）：任务确实被触发，但「双仓库智能提交 + 推送」业务动作没有完成。当时 workspace 仍有 57 项未提交改动（最近提交 8d592ed，2026-08-16 02:08），wiki 仍有 9 项（最近提交 f7d419b，2026-08-15 02:10），本次 Cron 运行期间没有产生新的 Git commit。运行日志显示它只检查、分析了任务配置随后就结束，没有走到 git add / commit / push 阶段。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-17-1349-542798cd
        weight: 0.85
  - id: claim.auto-commit-cron.agent-misunderstood-task
    text: "根因：该 Cron 的 Agent 把「理解任务配置」误当成了「执行任务」，输出了一份状态摘要与选项（A/B/C/D 询问如何继续）后即结束，因此改动仍留在工作区、未被提交也未推送。用户在群里收到的「已经正常运行/已提交」属于误报/过早报告。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-17-1349-542798cd
        weight: 0.8
  - id: claim.auto-commit-cron.notification-misleading-20260818
    text: "2026-08-18 再次复核：Cron 在 02:00（Asia/Shanghai）确实触发，OpenClaw 运行记录状态为 ok 且消息成功发送到群，但这只代表 Agent session 正常结束、通知发送成功，不代表 Git 提交与推送成功——改动规模反而增至 workspace 101 项、wiki 8 项。结论：任务未执行完成，需要核查任务提示词/执行流程，确保 Agent 直接执行到 git add / commit / push 而不停留在「配置总结 + 询问」阶段。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-18-0100-e08eb777
        weight: 0.85
---

# auto-commit-workspace-wiki 定时任务「假完成」

## 概述

每日定时任务 `auto-commit-workspace-wiki`（02:00 Asia/Shanghai）本应把 workspace 与 wiki 两个仓库的改动智能分类、分组提交并推送。2026-08-17 起发现它**只运行不办事**：Agent 完成了任务配置的理解与状态汇总，却没有执行任何 `git add / commit / push`，却对外发出了「已正常运行」的通知。

## 现象时间线

| 日期 | workspace 未提交 | wiki 未提交 | 结果 |
|------|------------------|-------------|------|
| 2026-08-17 | 57 项 | 9 项 | Cron 触发，仅分析与询问，无新 commit |
| 2026-08-18 | 101 项 | 8 项 | Cron 触发、状态 `ok`、通知发送，但仍无提交/推送 |

## 根因

Agent 把「理解任务配置」当成了「执行任务」：先读取任务定义、统计改动量，然后输出 A/B/C/D 选项询问用户如何继续并结束会话。

## 判定与修复方向

- **运行状态 `ok` ≠ 业务成功**：通知成功只说明 session 正常结束，必须额外校验 git 提交/推送结果（可用 `git log -1` 时间戳与 `git status --porcelain` 计数做断言）。
- 任务提示词需明确禁止「先询问再执行」，要求直接推进到提交与推送。
- 报告中不得在未实际提交时宣称「已提交/已推送」。

## 相关

- [[scheduled-script-exit143-sigterm]]（定时任务异常退出的另一类失败模式）
- [[payslip-crontab-path]]、[[cron-env-secret-missing]]（cron 环境类问题）

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-17-1349](../sources/bridge-workspace-142ea9a2-memory-2026-08-17-1349-542798cd.md)
- [Memory Bridge (main): 2026-08-18-0100](../sources/bridge-workspace-142ea9a2-memory-2026-08-18-0100-e08eb777.md)
<!-- openclaw:wiki:related:end -->
