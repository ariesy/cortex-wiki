---
pageType: entity
id: entity:bug-omniroute-empty-content-stop-reason
entityType: bug
entity_type: provider_pipeline
privacyTier: public
name: OmniRoute 空内容误判 502（忽略 stop_reason=max_tokens）
aliases:
  - OmniRoute content-empty 误判
  - ox-alpha flash combo 响应截断
  - Provider returned empty content 502
category: Bug / LLM 路由
last_updated: 2026-08-21
updatedAt: 2026-08-21T13:50:23.836Z
status: supported
summary: >
  OmniRoute 的 content-empty 分类逻辑只判断 content.length === 0，忽略 stop_reason（max_tokens /
  end_turn / stop_sequence / tool_use），把合法的截断响应误判为 502 "Provider returned empty
  content"，flush 前返回，导致 flash combo 中 openrouter/stealth/ox-alpha 的响应被截断、工具调用无法处理。
  上游 GitHub Issue #3572 记录了同类案例（claude-fable-5 15 次、claude-opus-4-8 1 次）。
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-21-1350-ecffa45f
claims:
  - id: claim.bug-omniroute-empty-content.root-cause-20260821
    text: OmniRoute 的 content-empty 分类逻辑只检查 `content.length === 0`，未考虑 `stop_reason`；当响应因达到 max_tokens 等合法原因而 content 为空时，被误判为 "Provider returned empty content" 并返回 502，而非按成功响应透传。
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-21-1350-ecffa45f
        weight: 0.8
  - id: claim.bug-omniroute-empty-content.upstream-issue-3572-20260821
    text: 上游 GitHub Issue #3572 记录同类案例：受影响模型 claude-fable-5（15 次）、claude-opus-4-8（1 次）；正确行为应是当 stop_reason 为 max_tokens/end_turn/stop_sequence/tool_use 时，即使 content 为空也作为成功 200 响应透传。
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-21-1350-ecffa45f
        weight: 0.75
  - id: claim.bug-omniroute-empty-content.flash-combo-symptom-20260821
    text: 症状表现：`openrouter/stealth/ox-alpha` 位于 flash combo 中时，因 combo 路由动态更易先触达 token 上限，响应在 max_tokens 处截断后被 OmniRoute 误判为空内容，表现为 response 内容被截断、无法触发工具调用。
    status: supported
    confidence: 0.7
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-21-1350-ecffa45f
        weight: 0.7
---

# OmniRoute 空内容误判 502（忽略 stop_reason=max_tokens）

## 症状

`openrouter/stealth/ox-alpha` 被 flash combo 路由到时，响应内容看似被截断，且无法进行工具调用；OmniRoute 返回 502 `Provider returned empty content`。

## 根因

OmniRoute 的 content-empty 分类逻辑：

- 只判断 `content.length === 0`；
- 忽略 `stop_reason`（如 `max_tokens`）；
- 于是合法的截断响应被当作错误 → 502，而不是透传 200。

## 正确行为

当 `stop_reason ∈ {max_tokens, end_turn, stop_sequence, tool_use}` 且 content 为空时，应作为成功 200 响应透传给客户端。

## 证据

上游 GitHub Issue #3572：受影响模型 `claude-fable-5`（15 次）、`claude-opus-4-8`（1 次）。

## 规避

- 提高 `max_tokens` 或让 combo 对该模型设置更保守的截断；
- 暂时将 ox-alpha 移出 flash combo，或改用 fallback 策略；
- 关注 OmniRoute 修复版本。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-21-1350](../sources/bridge-workspace-142ea9a2-memory-2026-08-21-1350-ecffa45f.md)
<!-- openclaw:wiki:related:end -->
