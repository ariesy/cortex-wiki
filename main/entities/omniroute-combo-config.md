---
pageType: entity
id: entity:omniroute-combo
entityType: concept
entity_type: tool_config
privacyTier: public
name: OmniRoute Combo（多模型路由配置）
aliases:
  - omniroute combo
  - OmniRoute handoffThreshold
  - OmniRoute context-relay
category: AI 基础设施 / LLM 路由
last_updated: 2026-08-22
updatedAt: 2026-12-04T13:08:37.073Z
status: verified
summary: >
  本机 OmniRoute（v3.8.49）的 combo 是「一组模型 + 策略 + 升级/兜底参数」的路由单元；增强智能的可用手段包括
  handoff（context-relay）、fusion 多模型投票、auto/smart 模式、context-relay 交接摘要，以及
  comboAutoPromoteEnabled 等全局开关。实测结论：handoffThreshold/handoffModel
  按「上游配额消耗百分比」触发，不是回答质量评分。combo 中配置不存在的模型 ID（如
  `nvidia/nemotron-3-ultra-550b-a55b:free-high`）会导致请求 404 并表现为「终止」。
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-11-0021-e73dd80b
  - source.bridge.workspace-142ea9a2.memory-2026-08-16-1145-07d14764
  - source.bridge.workspace-142ea9a2.memory-2026-08-17-2333-f4c603e2
  - source.bridge.workspace-142ea9a2.memory-2026-08-21-1236-9f99259a
  - source.bridge.workspace-142ea9a2.memory-2026-08-22-0019-fc66ddb8
claims:
  - id: claim.entity.omniroute-combo.enhance-intelligence-20260811
    text: OmniRoute v3.8.49 中与"增强模型智能"相关的 combo
      配置：①handoffThreshold/handoffModel（弱模型兜底、强模型升级，本机
      freetier/freetierv/freetier-pro 的 handoffModel 均为空，未启用）；②fusion 策略（多模型并行 +
      judge 模型综合），以及 pipeline，这两者在 v3.8.49 的 OpenAPI 枚举里尚不存在（仅有 14
      种策略），需升级版本；③auto/smart 模式（质量优先 + 10% 探索，另有 auto/LKGP 最近成功路径、auto/coding
      代码质量优先）；④context-relay 策略（长对话跨模型接力时生成结构化交接摘要）；⑤全局开关
      comboAutoPromoteEnabled（默认 false，开启后按 /api/combos/metrics 自动提升最佳模型为主模型）与
      reasoningTokenBufferEnabled（默认 true）。
    status: supported
    confidence: 0.8
    evidence:
      - kind: source-code
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-11-0021-e73dd80b
        weight: 0.85
  - id: claim.entity.omniroute-combo.free-high-404-20260822
    text: combo 中配置 OpenRouter 不存在的模型 ID 会导致请求 404 并表现为「终止」：freetier combo 首位配的是
      nvidia/nemotron-3-ultra-550b-a55b:free-high（OpenRouter 只有
      :free/:batch/无后缀，没有 :free-high），flash combo 经 flash-ref-4-freetier 引用后路由到
      freetier → 404。修复：改为 :free 或移除该条目，让 combo 顺位尝试下一个可用模型。
    status: supported
    confidence: 0.85
    evidence:
      - kind: conversation
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-22-0019-fc66ddb8
        weight: 0.9
---

# OmniRoute Combo（多模型路由配置）

## 背景

OmniRoute（本机 v3.8.49）的 combo = 模型组 + 策略 + 升级/兜底参数。目标：在不换模型的情况下"增强智能"。

## 五种手段

| 手段 | 机制 | 本机状态 |
|------|------|----------|
| handoffThreshold / handoffModel | 触发条件满足时切换到 `handoffModel` | freetier / freetierv / freetier-pro 的 `handoffModel` 均为空 → 未启用 |
| fusion 策略 | 一组模型并行请求 + judge 模型综合出最佳答案 | v3.8.49 枚举里没有（需升级） |
| auto / smart 模式 | 质量优先 + 10% 探索；另有 `auto`（LKGP）、`auto/coding` | 可用 |
| context-relay 策略 | 跨模型接力时生成结构化交接摘要，保持会话连续性 | 可用 |
| 全局开关 | `comboAutoPromoteEnabled`（默认 false，配合 `/api/combos/metrics` 自动提升最佳模型）、`reasoningTokenBufferEnabled`（默认 true） | 前者未开 |

## ⚠️ 坑与排障

- **版本后缀不可路由**：`deepseek-v4-flash:0731` 在 combo 中不可达，需用不带后缀的 ID（2026-08-17）。
- **不存在的模型 ID → 404 → 表现为「终止」**：freetier combo 首位配了
  `nvidia/nemotron-3-ultra-550b-a55b:free-high`（OpenRouter 无此 ID），flash combo 经
  `flash-ref-4-freetier` 引用后请求失败。改为 `:free` 或移除条目即可（2026-08-22）。
- 排查手法：直接 `curl` OpenRouter 的 `/api/v1/models` 或对目标 ID 发请求，用 404 判定 ID 是否真实存在。

## Notes

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-11-0021](../sources/bridge-workspace-142ea9a2-memory-2026-08-11-0021-e73dd80b.md)
- [Memory Bridge (main): 2026-08-16-1145](../sources/bridge-workspace-142ea9a2-memory-2026-08-16-1145-07d14764.md)
- [Memory Bridge (main): 2026-08-17-2333](../sources/bridge-workspace-142ea9a2-memory-2026-08-17-2333-f4c603e2.md)
- [Memory Bridge (main): 2026-08-21-1236](../sources/bridge-workspace-142ea9a2-memory-2026-08-21-1236-9f99259a.md)
- [Memory Bridge (main): 2026-08-22-0019](../sources/bridge-workspace-142ea9a2-memory-2026-08-22-0019-fc66ddb8.md)

### Related Pages

- [OpenRouter 免费模型周扫（openrouter-free-model-scan）](openrouter-free-model-scan.md)
<!-- openclaw:wiki:related:end -->
