---
pageType: entity
id: entity.concept.workbuddy-ai-workbench
title: "WorkBuddy（腾讯 AI 工作台）与自动签到可行性"
entityType: concept
aliases:
  - WorkBuddy
  - workbuddy.ai
  - WorkBuddy Skills
  - WorkBuddy 自动签到
updatedAt: "2026-09-03T11:19:18.645Z"
status: active
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-03-1119-a5afc907
claims:
  - id: claim.workbuddy.what
    text: "WorkBuddy（workbuddy.ai）是腾讯推出的 AI 工作台，其「Skills」是平台自身的概念（类似子智能体/预设任务流），不是 OpenClaw 可直接安装的 skill。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-03-1119-a5afc907
        weight: 0.8
  - id: claim.workbuddy.no-checkin-skill
    text: "本地工作区与公开网络均无「WorkBuddy 自动签到」现成 skill；要用 WorkBuddy 做自动签到，需在其自身 Skills/Automations 里用「调度 + 浏览器/连接器」能力自建，或回到 OpenClaw 侧用 browser/cron 自行实现。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-03-1119-a5afc907
        weight: 0.8
---

# WorkBuddy（腾讯 AI 工作台）与自动签到可行性

## 结论

- WorkBuddy = 腾讯 AI 工作台，其 Skills 是平台内建的子智能体/任务流概念，不是 OpenClaw skill。
- 无现成「自动签到」skill 可装。

## 两条实现路径

1. WorkBuddy 自身的 Skills / Automations：用「调度 + 浏览器/连接器」自建。
2. 回到 OpenClaw 侧：用 browser / cron 自己跑。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-03-1119](../sources/bridge-workspace-142ea9a2-memory-2026-09-03-1119-a5afc907.md)
<!-- openclaw:wiki:related:end -->
