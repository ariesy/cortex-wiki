---
pageType: entity
id: entity.concept.markdown-diagram-skills
title: 纯 Markdown 图表 Skill 生态（Mermaid 系为主，2026-09）
entityType: concept
aliases:
  - 纯 markdown 图表 skill
  - mermaid skill
  - ASCII diagram skill
updatedAt: 2026-09-08T13:42:00.000Z
status: active
confidence: 0.85
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-08-1342-35097cdb
claims:
  - id: claim.markdown-diagram.mermaid-dominant
    text: "「纯 markdown 图表 skill」生态几乎被 Mermaid 一家占满；没有成型的纯 ASCII/纯文本绘图 skill 可分发给付（只找到 Reddit 上的实践讨论）。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-08-1342-35097cdb
        weight: 0.85
  - id: claim.markdown-diagram.design-doc-mermaid
    text: "最推荐 SpillwaveSolutions/design-doc-mermaid（⭐169）：SKILL.md 主调度 + references/ 分类型指南 + Python 工具，决策树选图类型、支持从代码反向生成图；明确「PlantUML is only for leftover types」，但带 Python 工具不算零依赖纯文本。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-08-1342-35097cdb
        weight: 0.85
  - id: claim.markdown-diagram.others
    text: "其他候选：wanshuiyin/... skills/mermaid-diagram（18+ 图类型，含数学公式，写 .mmd 后校验，需 bash 权限）；WH-2099/mermaid-skill（⭐274，raw SKILL.md 404 未验证）、Agents365-ai/mermaid-skill（404）；MCP Market 收录条目 star 数为 0，可信度低。"
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-08-1342-35097cdb
        weight: 0.75
  - id: claim.markdown-diagram.official-none
    text: "anthropics/skills 官方仓库只有 docx/pdf/pptx/xlsx，没有图表类 skill。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-08-1342-35097cdb
        weight: 0.9
---

# 纯 Markdown 图表 Skill 生态（2026-09）

## 结论

- **Mermaid 系占满生态**；纯 ASCII 绘图 skill 不存在成型分发物（只有社区讨论）。
- **官方** `anthropics/skills` 无图表类 skill（只有 docx/pdf/pptx/xlsx）。

## 可安装候选（已核实 SKILL.md）

| 仓库 | 备注 |
|---|---|
| `SpillwaveSolutions/design-doc-mermaid` ⭐169 | 最推荐；decision tree 选图类型、代码反向生成图；带 Python 工具 |
| `wanshuiyin/Auto-claude-code-research-in-sleep` → `skills/mermaid-diagram/` | 18+ 图类型、数学公式、`.mmd` 校验重试；需 bash 权限 |

## 未证实

- `WH-2099/mermaid-skill` ⭐274（raw SKILL.md 404）
- `Agents365-ai/mermaid-skill`（404）
- MCP Market 两条收录（star 0，可信度低）

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-08-1342](../sources/bridge-workspace-142ea9a2-memory-2026-09-08-1342-35097cdb.md)
<!-- openclaw:wiki:related:end -->
