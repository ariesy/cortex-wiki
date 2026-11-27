---
pageType: entity
id: entity.concept.openclaw-system-prompt-精简
title: OpenClaw 系统 Prompt 构成与精简策略
entityType: concept
aliases:
  - system prompt 精简
  - 上下文膨胀
  - TOOLS.md 拆分
  - prompt token 浪费
updatedAt: 2026-08-18T06:35:27.593Z
status: active
claims:
  - id: claim.openclaw-prompt.root-cause
    text: "OpenClaw 每轮上下文膨胀的主因不是某一句 prompt 太长，而是「全部工具 schema + 全部技能目录 + 全部 workspace 规则 + 全量长期记忆」被完整注入每一轮对话，导致 token 浪费、规则冲突、注意力分散和敏感信息暴露。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-18-0635-1fa609cf
        weight: 0.9
  - id: claim.openclaw-prompt.layers
    text: "系统 prompt 由四层组成：内置系统规则、完整工具 schema（占用最大但最难压缩）、技能目录（约 96/107 个技能）、workspace 注入文件（AGENTS/SOUL/USER/IDENTITY/TOOLS/MEMORY/HEARTBEAT/SELF_IMPROVEMENT_REMINDER，约 31KB ≈ 8k~10k token）。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-18-0635-1fa609cf
        weight: 0.85
  - id: claim.openclaw-prompt.tools-md
    text: "TOOLS.md 约 13KB，混装了 Web 搜索 fallback、飞书群发、cron、Wiki entity、开发规范、Git、Todo 去重、技能安装、OmniRoute 管理、调度环境等互不相关的条件规则，绝大多数只在特定任务才用，却是每轮必注入 —— 是最该按场景拆分加载的文件。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-18-0635-1fa609cf
        weight: 0.85
  - id: claim.openclaw-prompt.assembly-code
    text: "系统 prompt 在 OpenClaw 打包代码 system-prompt-config-DmMYFhnb.js 中组装（主 prompt ~426、工具摘要 ~431、规则/技能/时间/workspace 拼装 648-783、技能目录注入 199-211），上下文统计见 docs/concepts/context.md 与 /context detail。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-18-0635-1fa609cf
        weight: 0.8
sourceIds:
  - sources/bridge-workspace-142ea9a2-memory-2026-08-18-0635-1fa609cf.md
---

# OpenClaw 系统 Prompt 构成与精简策略

对 OpenClaw（2026.7.1-2）系统 prompt 与运行时注入内容的精简分析结论。

## 核心结论

问题不在单句长度，而在**「全套工具 + 全技能目录 + 全 workspace 规则 + 全量记忆」每轮全量注入**。

## 四层构成

| 层 | 内容 | 备注 |
|---|---|---|
| 内置系统规则 | 工具调用、安全、ACP/subagent/session、渠道、时间环境、输出格式 | — |
| 工具 schema | 浏览器/Canvas/Cloudflare/飞书/Wiki/图像/视频/音乐/文件传输/消息/子代理 | schema 比说明更耗 token，难压但收益最大 |
| 技能目录 | 约 96 个已列 / 全部约 107 个 | 名称+路径+版本累积可观 |
| workspace 注入 | AGENTS/SOUL/USER/IDENTITY/TOOLS/MEMORY/HEARTBEAT/SELF_IMPROVEMENT_REMINDER | 约 31KB ≈ 8k~10k token |

## 精简优先级

1. **TOOLS.md 按场景拆分**（约 13KB）：Web 搜索 fallback、飞书群发、cron 提醒、Wiki entity、开发规范、Git、Todo 去重、技能安装、OmniRoute 管理、飞书图片、调度环境、目录规范、模块设计文档规范 —— 全部条件规则，应改为按需加载。
2. 技能目录与工具 schema 收敛：只注入当前任务相关的技能/工具集。
3. workspace 长期记忆改为检索式注入，而非全量注入。

## 源码位置

- `system-prompt-config-DmMYFhnb.js:426` 主 prompt 构建
- 同文件 `431+` 工具摘要
- 同文件 `648-783` 规则/技能/时间/workspace 拼装
- 同文件 `199-211` 技能目录注入
- `docs/concepts/context.md` — `/context detail` 统计机制

## Related
<!-- openclaw:wiki:related:start -->
- No related pages yet.
<!-- openclaw:wiki:related:end -->
