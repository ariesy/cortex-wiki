---
pageType: entity
id: entity.project.omniroute-minimax-m3-free-health
title: omniroute × openrouter minimax-M3:free 可用性分析
entityType: project
aliases:
  - minimax-M3:free
  - flash combo fallback
tags:
  - omniroute
  - openrouter
  - minimax
  - observability
  - fallback
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-28-1035-b1075dc7
updatedAt: 2026-08-28T10:35:36.200Z
claims:
  - id: claim.omniroute-m3free.health
    text: "2026-08-28 扒 omniroute 容器 call_logs 核对 openrouter 的 minimax-M3:free：共 124 次调用（flash combo 的 model-2 步骤，走 freshrss-summary key），成功率 98.4%（122 次 200、2 次失败）——01:35 一次 502（socket 被对端断开、挂 65s）、01:51 一次 429（openrouter 限流），均在数分钟内恢复，属瞬时抖动并被 combo 自动重试吸收；结论是该模型可正常使用，不是问题源。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1035-b1075dc7
        weight: 0.9
  - id: claim.omniroute-m3free.latency
    text: "minimax-M3:free 延迟偏慢但稳定：p50 ≈ 10.2s、avg ≈ 13.2s、p90 ≈ 21.8s、最慢 81.5s（免费档正常水平），输出平均 ~1200 tokens/次，全天约 15 万 output tokens；provider 健康面 circuit breaker CLOSED、无积压错误；若嫌慢可把该模型往后挪或换 highspeed 档。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1035-b1075dc7
        weight: 0.85
  - id: claim.omniroute-m3free.fallback-rescue
    text: "同日有 5 次 zai/glm-5.3-flash 429 限流（flash combo 的 model-1），每次都靠 fallback 到 minimax-m3:free 兜住，说明该 fallback 链当天实际救场 5 次、工作正常。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1035-b1075dc7
        weight: 0.9
---

# omniroute × openrouter minimax-M3:free 可用性分析

> entity_type: project

## 问题

排查 omniroute 中 openrouter 的 `minimax-M3:free` 是否可正常使用（作为 flash combo 的 model-2 / fallback 目标）。

## 结论

**能正常用，不是问题源。**

数据来自 omniroute 容器内 2026-08-28 的 call_logs，124 次调用（`freshrss-summary` key）：

| 指标 | 数值 |
|---|---|
| 成功率 | 98.4%（122×200，2 次失败） |
| 失败明细 | 01:35 一次 502（socket 被对端断开、65s）；01:51 一次 429（openrouter 限流），均数分钟内恢复 |
| 延迟 | p50 ≈ 10.2s / avg ≈ 13.2s / p90 ≈ 21.8s / max 81.5s |
| 输出体量 | 平均 ~1200 tokens/次，全天约 15 万 output tokens |
| provider 健康 | circuit breaker CLOSED，无积压错误 |

两次失败都是瞬时抖动，combo 自动重试即通过，没有连环失败。

## 附带发现

同日 `zai/glm-5.3-flash`（model-1）出现 5 次 429 限流，每次都由 fallback 到 `minimax-m3:free` 兜住——该 fallback 链当天实际救场 5 次。

## 优化建议

p50 ≈ 10s 偏慢，可考虑把 `minimax-m3:free` 在链中后移或改用 highspeed 档；稳定性上当前表现没问题。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-28-1035](../sources/bridge-workspace-142ea9a2-memory-2026-08-28-1035-b1075dc7.md)
<!-- openclaw:wiki:related:end -->
