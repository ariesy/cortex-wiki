---
pageType: entity
id: entity.concept.openclaw-tts-per-chat-scope
title: OpenClaw TTS 作用域：账号级 + 全局，无 per-chat（群聊）粒度
entityType: concept
aliases:
  - TTS 绑定群聊
  - TTS 作用域
  - per-chat TTS
  - channels.feishu.accounts.tts
updatedAt: 2026-09-05T05:29:36.397Z
status: active
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-05-0529-fb5b2ad5
claims:
  - id: claim.tts-scope.no-per-chat
    text: "OpenClaw 的 TTS 作用域只有两级：全局 `tts` 配置（所有回复默认走 TTS）和 `channels.feishu.accounts.<id>.tts`（某飞书账号级 override，可覆盖 voice/model/persona/auto mode）。docs/providers/elevenlabs.md、feishu.md、channel-routing.md、groups.md 均确认**没有按 chat_id / 群 ID 粒度的 per-chat TTS 路由**。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-05-0529-fb5b2ad5
        weight: 0.85
  - id: claim.tts-scope.feishu-voice-prereq
    text: "飞书群聊要能听到语音消息有两个前提：飞书 bot 必须具备 `im:message` 发送语音消息的权限（多数 bot 默认没开，需在飞书开放平台勾选「消息与群组 → 语音」能力并重新发布），且 bot 需在该群内。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-05-0529-fb5b2ad5
        weight: 0.8
  - id: claim.tts-scope.per-group-workarounds
    text: "想要「某群默认语音、其他群文字」的三种现实做法：①最简单——在该群每次显式带 `[[tts:text]]…[[/tts:text]]`（或 `asVoice: true`）；②半自动——写一条「群聊触发词 → 强制 TTS」的 hook 规则，匹配到就自动套 asVoice；③最彻底——改源码给 `channels.feishu` 加 `chatId → tts override` 白名单映射（feishu.md 第 657 行的配置表目前无此字段）。"
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-05-0529-fb5b2ad5
        weight: 0.75
  - id: claim.tts-scope.hard-constraints
    text: "TTS 硬约束：`tts.text` 块会被当作语音内容单独读出、**正文不会再读一遍**（不要把整条回复塞进 `[[tts:text]]`，否则文字版消失）；单条语音 ≤1500 字符（`tts.text` 块同样按此限，超出会被自动总结）。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-05-0529-fb5b2ad5
        weight: 0.85
---

# OpenClaw TTS 作用域：账号级 + 全局，无 per-chat 粒度

问题来源：「OpenClaw 的 TTS 可以绑定群聊吗？在某个群聊里的回复默认使用语音」。

**结论：可以做到，但不是「绑群聊」这么简单** —— TTS 的作用域是「全局 + 飞书账号级」，
**没有** `chat_id / 群 ID` 粒度的自动默认。

## 作用域

| 层级 | 配置项 | 覆盖范围 |
|------|--------|----------|
| 全局 | `tts` | 所有回复默认走 TTS |
| 账号级 | `channels.feishu.accounts.<id>.tts` | 该飞书账号下**所有对话**（可覆盖 voice / model / persona / auto mode） |
| per-chat | ❌ 不存在 | — |

已在 `docs/providers/elevenlabs.md`、`feishu.md`、`channel-routing.md`、`groups.md` 中确认无 per-chat TTS 路由；
`feishu.md` 第 657 行的 channels.feishu 配置表中也没有 `chatId → tts` 字段。

## 飞书群聊听语音的两个前提

1. bot 具备 `im:message` 发送语音消息权限 —— 多数 bot 默认未开，需在飞书开放平台勾「消息与群组 → 语音」并重新发布。
2. bot 必须在该群内（语音下发的会话能力）。

## 三种现实做法

1. **最简单**：在该群里每次显式带 `[[tts:text]]…[[/tts:text]]`（或 `asVoice: true`），等价于手动绑定。
2. **半自动**：写一条「群聊触发词 → 强制 TTS」的 hook/规则，命中就自动套 `asVoice` / `[[tts:…]]`，其他群不动。
3. **最彻底**：改源码，给 `channels.feishu` 加 `chatId → tts override` 白名单映射。

## 硬约束（别踩坑）

- `tts.text` 块会被当作语音内容**单独读出**，正文不会再说一遍 —— 别把整个回复塞进 `[[tts:text]]`。
- 单条语音 ≤ **1500 字符**（`tts.text` 块同样受限），超出会被自动总结。

## 相关

- [[openclaw-ffmpeg-trusted-path]] — TTS 转码为飞书原生语音消息的 ffmpeg 路径问题

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-05-0529](../sources/bridge-workspace-142ea9a2-memory-2026-09-05-0529-fb5b2ad5.md)
<!-- openclaw:wiki:related:end -->
