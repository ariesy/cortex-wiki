---
pageType: entity
id: entity.concept.ai-架构设计工具栈
title: AI 辅助系统架构设计：工具栈与能力边界（2026-08）
entityType: concept
aliases:
  - AI 架构设计工具
  - 架构设计技能调研
  - Eraser DiagramGPT
  - C4 Structurizr
updatedAt: 2026-08-18T23:56:24.871Z
status: active
claims:
  - id: claim.ai-arch.no-single-tool
    text: "截至 2026-08，没有任何单一 AI 工具能覆盖「需求分析 → 架构决策 → 可验证设计 → IaC/代码 → 持续同步」全流程。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-18-2356-2ce677ab
        weight: 0.9
  - id: claim.ai-arch.recommended-stack
    text: "最可靠的组合是分工式流水线：AI Agent 负责思考与生成初稿，C4/Structurizr 负责架构建模，Mermaid/D2 负责文档化，云厂商工具负责云资源与 IaC，ADR/CI 负责治理与持续同步。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-18-2356-2ce677ab
        weight: 0.9
  - id: claim.ai-arch.eraser
    text: "Eraser / DiagramGPT（eraser.io/diagramgpt）可用自然语言生成系统架构图、云架构图、AWS/Azure 图、序列图、ER 图、Terraform 图、Kubernetes 图，是调研中最值得关注的 AI 架构图工具之一。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-18-2356-2ce677ab
        weight: 0.8
sourceIds:
  - sources/bridge-workspace-142ea9a2-memory-2026-08-18-2356-2ce677ab.md
---

# AI 辅助系统架构设计：工具栈与能力边界（2026-08）

「有什么 AI 辅助系统架构设计的工具/技能」调研的交叉分析结论。

## 核心判断

不存在端到端覆盖「需求分析 → 架构决策 → 可验证设计 → IaC/代码 → 持续同步」的单一工具。

## 推荐组合

> AI Agent 思考与出初稿 + C4/Structurizr 建模 + Mermaid/D2 文档化 + 云厂商工具做云资源/IaC + ADR/CI 做治理。

## 代表工具

- **Eraser / DiagramGPT** — https://www.eraser.io/diagramgpt
  自然语言生成系统架构图、云架构图（AWS/Azure）、序列图、ER 图、Terraform 图、Kubernetes 图。
- **C4 / Structurizr** — 架构分层建模
- **Mermaid / D2** — 图即代码的文档化
- **ADR + CI** — 决策记录与持续校验

## Related
<!-- openclaw:wiki:related:start -->
- No related pages yet.
<!-- openclaw:wiki:related:end -->
