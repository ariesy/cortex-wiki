---
pageType: entity
id: entity.project.openmaic
title: OpenMAIC（THU-MAIC）— 清华开源多智能体交互课堂
entityType: project
aliases:
  - OpenMAIC
  - THU-MAIC/OpenMAIC
  - 开放多智能体交互课堂
  - Open Multi-Agent Interactive Classroom
updatedAt: 2026-09-06T09:08:33.769Z
status: watching
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-06-0908-d47dcd7a
claims:
  - id: claim.openmaic.overview
    text: "THU-MAIC/OpenMAIC 是清华大学开源的「Open Multi-Agent Interactive Classroom（开放多智能体交互课堂）」，把多 Agent 框架塞进教学场景，主打「一键开课」的沉浸式学习体验；热度 31,497 stars、周增 10,000+，在 AI 教育类项目中属头部增速。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-06-0908-d47dcd7a
        weight: 0.8
  - id: claim.openmaic.scenarios
    text: "OpenMAIC 的「AI 教育」覆盖三类场景：①课堂讨论/圆桌辩论——AI 老师 + 多个不同人设的智能体同学围话题互动，用户可随时加入或被点名；②自由问答——私人 tutor，用幻灯片/图表/白板讲解；③项目制学习（PBL）。"
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-06-0908-d47dcd7a
        weight: 0.75
  - id: claim.openmaic.k12-fit
    text: "用于幼儿园/小学英语或科学主题教学「理论上可以，但不能直接拿来用」：智能体默认输出偏成人/青少年难度，需自行改写 prompt 与场景设定；且 OpenMAIC 的强项在讨论/板书/白板，与幼儿「听 + 重复 + 互动游戏」的学习核心不匹配。"
    status: supported
    confidence: 0.7
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-06-0908-d47dcd7a
        weight: 0.7
---

# OpenMAIC（THU-MAIC）— 清华开源多智能体交互课堂

**Open Multi-Agent Interactive Classroom**，清华大学开源，把多 Agent 框架用于教学场景。

- GitHub: `THU-MAIC/OpenMAIC`
- 热度：**31,497 stars**，周增 **10,000+**（AI 教育类项目头部增速）
- 定位：一键开课、沉浸式多智能体学习体验

## 覆盖的教学场景

| 场景 | 说明 |
|------|------|
| 课堂讨论 / 圆桌辩论 | AI 老师 + 多个不同人设的智能体同学围绕话题互动，用户可随时加入或被点名 |
| 自由问答 | 私人 tutor：用幻灯片、图表、白板把问题讲清楚 |
| 项目制学习（PBL） | 以项目驱动的学习流程 |

## K12 / 幼儿教学适配性

结论：**理论上可以，但需要适配和取舍，不能直接拿来用。**

- 智能体的语言输出与文案难度默认偏成人 / 青少年 → 做 K12 启蒙要自己改 prompt 和场景设定。
- 幼儿英语学习的核心是「听 + 重复 + 互动游戏」，而 OpenMAIC 的强项是讨论 / 板书 / 白板类文本交互，二者不匹配。

## 相关

- 同期同群提到的另一项目：`K-Dense-AI/scientific-agent-skills`（165+ skills / 100+ 科学数据库，把通用 agent 变成 AI 科学家；兼容 Cursor / Claude Code / Codex）—— 与 OpenMAIC 方向不同：一个是「把 AI 用在教育」，一个是「让 AI 做科研」。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-06-0908](../sources/bridge-workspace-142ea9a2-memory-2026-09-06-0908-d47dcd7a.md)
<!-- openclaw:wiki:related:end -->
