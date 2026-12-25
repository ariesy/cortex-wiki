---
pageType: entity
id: entity.concept.acp-agent-communication-protocol
title: ACP（Agent Communication Protocol）— OpenClaw 里把任务派给外部 CLI 编码代理的接口层
entityType: concept
aliases:
  - ACP
  - Agent Communication Protocol
  - ACP 路由
  - acp 是什么
updatedAt: 2026-09-08T08:54:44.468Z
status: active
confidence: 0.8
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-08-0854-1b927486
claims:
  - id: claim.acp.definition
    text: "ACP = Agent Communication Protocol，是 OpenClaw 里用来把任务派给外部 CLI 编码代理（claude code / cursor / gemini / opencode 这类）的标准接口——「让 AI 帮我喊另一个 AI 干活」的协议层。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-08-0854-1b927486
        weight: 0.85
  - id: claim.acp.vs-subagent
    text: "ACP 与普通 subagent 的区别：普通 subagent 是 OpenClaw 自己 fork 出来的子任务，共用一套工具和上下文；ACP 则是喊一个外部独立的编码代理来跑，隔离的上下文、各自的工具链。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-08-0854-1b927486
        weight: 0.8
  - id: claim.acp.usage
    text: "使用方式：直接说「在 claude code 里做 XX」或「丢给 opencode」，就走 ACP 路由到对应外部代理。"
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-08-0854-1b927486
        weight: 0.75
---

# ACP（Agent Communication Protocol）

> entityType: concept

## 一句话

ACP = **Agent Communication Protocol**，OpenClaw 里把任务派给**外部 CLI 编码代理**（claude code / cursor / gemini / opencode）的标准接口层——说白了就是「让 AI 帮我喊另一个 AI 干活」。

## 和普通 subagent 的区别

| | 普通 subagent | ACP |
|---|---|---|
| 谁在跑 | OpenClaw 自己 fork 的子任务 | 外部独立编码代理 |
| 上下文 | 共用一套 | 隔离 |
| 工具链 | 同一套 | 各自独立的工具链 |

## 怎么用

- 直接说「**在 claude code 里做 XX**」→ 走 ACP 路由到 claude code
- 或「**丢给 opencode**」→ 走 ACP 路由到 opencode

## 相关

- [OpenClaw 多 Agent 路由（bindings）配置](openclaw-agent-routing.md)
- [claude-code](claude-code.md)
- [opencode-web-ui](opencode-web-ui.md)

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-08-0854](../sources/bridge-workspace-142ea9a2-memory-2026-09-08-0854-1b927486.md)

### Related Pages

- [300144.SZ_宋城演艺](300144.SZ_宋城演艺.md)
- [research.zhu-kun.com](research-zhu-kun-com.md)
<!-- openclaw:wiki:related:end -->
