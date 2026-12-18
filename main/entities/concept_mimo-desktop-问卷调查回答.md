---
pageType: entity
id: entity.concept.mimo-desktop-问卷调查回答
title: "Xiaomi MiMo 桌面端用户问卷回答（项目描述拟定）"
entityType: concept
aliases:
  - MiMo 桌面端问卷
  - MiMo Desktop survey
  - 问卷 Q4 项目描述
updatedAt: "2026-09-09T00:34:42.305Z"
status: active
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-09-0034-70799728
claims:
  - id: claim.mimo-survey.q4-q5-structure
    text: "小米 MiMo 桌面端（Xiaomi MiMo Desktop）用户问卷含 Q4（描述已/拟完成的 AI 项目或任务，建议 100+ 字，需点名所用工具与支撑文件）与 Q5（最多选 3 项期望能力：代码/编程、Office 文档编辑、数据分析、设计等），另有文件上传按钮。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-09-0034-70799728
        weight: 0.8
  - id: claim.mimo-survey.answer-strategy
    text: "答卷策略：Q4 要写「工具链 + 产出物 + 支撑文件」的具体描述以对上评分点；Q5 按实际用法排序（代码/编程最高频 → 数据分析 → 联网搜索/信息检索），无搜索项则用 Office 文档编辑替换；上传文件建议放 SKILL.md 或排障清单，与 Q4 点名工具呼应。"
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-09-0034-70799728
        weight: 0.75
  - id: claim.mimo-survey.complex-project-template
    text: "复杂项目描述模板：「多源采集 → LLM 处理 → 结构化入库 → 自动发布」四段链路——RSSHub 自部署采集（GitHub Releases/arXiv/Hacker News/独立博客）+ Python 清洗与 SimHash 去重；模型摘要/分类/中文重写，JSON Schema 约束输出，失败降级备用模型；写入 Obsidian 每日笔记与 Notion 数据库；GitHub Actions 定时构建静态站推 Vercel，失败自动回滚；另配 MCP 网关统一模型供应商并记录路由/延迟/成本。"
    status: supported
    confidence: 0.7
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-09-0034-70799728
        weight: 0.7
---

# Xiaomi MiMo 桌面端用户问卷回答（项目描述拟定）

## 问卷结构

- **Q4**：描述一个已做/将做的 AI 项目，要求 100+ 字，点名工具与支撑文件
- **Q5**：最多选 3 项期望能力（代码/编程、Office 文档编辑、数据分析、设计…）
- 带「Upload File」按钮

## 作答策略

1. Q4 写「工具链 + 产出物 + 支撑文件」，对齐评分点
2. Q5 按实际频次排序：代码/编程 → 数据分析 → 联网搜索/信息检索（无搜索项换 Office 文档编辑）
3. 上传 `SKILL.md` 或排障清单，与 Q4 点名的工具呼应

## 复杂项目模板

「多源采集 → LLM 处理 → 结构化入库 → 自动发布」：

- 采集：RSSHub 自部署抓 GitHub Releases / arXiv / Hacker News / 独立博客，Python 清洗 + SimHash 去重
- 理解：模型摘要、打标、中文重写，JSON Schema 约束，失败重试 + 备用降级
- 存储：Obsidian 每日笔记 + Notion 数据库，标签双向下沉
- 发布：GitHub Actions 定时构建静态站推 Vercel，失败自动回滚
- 配套：MCP 网关统一模型供应商，记录路由/延迟/成本，周报 + 预算护栏

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-09-0034](../sources/bridge-workspace-142ea9a2-memory-2026-09-09-0034-70799728.md)
<!-- openclaw:wiki:related:end -->
