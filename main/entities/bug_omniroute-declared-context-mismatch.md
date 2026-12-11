---
pageType: entity
id: entity.bug.omniroute-declared-context-mismatch
title: "OmniRoute 声明 context 窗口与实际后端不符（压缩按 128k 报错）"
entityType: bug
aliases:
  - omniroute context window mismatch
  - 压缩失败 167k/128k
  - omniroute 声明 1M 实际 128k
updatedAt: "2026-09-02T14:20:41.888Z"
status: active
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-02-1420-7ccaf552
claims:
  - id: claim.bug.omniroute.context.declared-vs-backend
    text: "OmniRoute 对 OpenClaw 宣称 `omniroute/flash` 与 `omniroute/freetier` 的 contextWindow 均为 1,048,576（1M），但实际压缩失败报 167k/128k——128k 不是声明窗口而是 OmniRoute 内部路由到的真实后端模型限制，一旦落到 128k 后端，167k 上下文直接溢出。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-02-1420-7ccaf552
        weight: 0.85
  - id: claim.bug.omniroute.context.128k-candidates
    text: "配置中声明 contextWindow: 128000 的模型共 7 个，是最可能的后端候选：nvidia/z-ai/glm5、nvidia/moonshotai/kimi-k2.5（别名 nv-glm5、nv-kimik25，maxTokens 仅 8192）、ollama/qwen3:8b、qwen3-coder:480b-cloud、volcengine-plan/deepseek-v3.2、qwen-portal/coder-model、vision-model。glm5 与 kimi-k2.5 嫌疑最大（maxTokens 仅 8192，写长摘要易失败）。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-02-1420-7ccaf552
        weight: 0.8
  - id: claim.bug.omniroute.context.session-log-evidence
    text: "会话日志（01ddfbef）显示压缩前实际用 flash（omniroute/flash）195 次事件，另有 13 次 freetier、3 次 mimo-v2.5-free；但日志未记录 omniroute 最终落到哪个后端，故当时具体后端无法 100% 锁定。"
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-02-1420-7ccaf552
        weight: 0.75
---

# OmniRoute 声明 context 窗口与实际后端不符（压缩按 128k 报错）

## 结论

`omniroute/flash` / `omniroute/freetier` 声明 contextWindow 1M，但实际后端可能只有 128k；压缩失败提示 167k/128k 属于"声明窗口 ≠ 真实后端窗口"陷阱。

## 排查要点

- 不要相信路由代理的声明窗口，OmniRoute 是透明转发，真实窗口由内部选中的后端模型决定。
- 查 `models.json` 中 `contextWindow: 128000` 的模型（共 7 个）作为候选项：
  - `nvidia / z-ai/glm5`、`nvidia / moonshotai/kimi-k2.5`（别名 `nv-glm5`、`nv-kimik25`，maxTokens 8192，嫌疑最大）
  - `ollama / qwen3:8b`、`qwen3-coder:480b-cloud`
  - `volcengine-plan / deepseek-v3.2`
  - `qwen-portal / coder-model`、`vision-model`
- 会话日志只能证明当时用的是 `flash`，无法从日志锁定最终后端。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-02-1420](../sources/bridge-workspace-142ea9a2-memory-2026-09-02-1420-7ccaf552.md)

### Related Pages

- [OmniRoute Combo（多模型路由配置）](omniroute-combo-config.md)
<!-- openclaw:wiki:related:end -->
