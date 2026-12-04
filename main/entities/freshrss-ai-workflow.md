---
pageType: entity
id: entity.project.freshrss-ai-workflow
title: FreshRSS AI 工作流（RSS 提取/摘要/综述）
entityType: project
aliases:
  - FreshRSS AI 工作流
  - RSS AI digest
  - FeedCraft
  - RSSbrew
  - RSS-GPT
tags:
  - rss
  - ai
  - freshrss
  - workflow
  - digest
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-25-1145-07391983
updatedAt: 2026-08-25T11:45:57.949Z
claims:
  - id: claim.freshrss-ai.routes
    text: "可与 FreshRSS 对接的 AI 工作流分三条路线：①原生扩展——ArticleSummary（LiangWei88/xExtension-ArticleSummary，官方扩展仓库收录，走任意 OpenAI 兼容 API，支持 Ollama）与 AiSummary（deimosfr/xExtension-AiSummary，支持 OpenAI/Gemini/Claude/Ollama），局限是只在阅读界面内对单篇生效，做不了跨文章综述；②上游中间件——FeedCraft（Colin-XKL，夹在 RSS 源与 FreshRSS 之间，正文全文提取 + AI 摘要 + 翻译 + 自然语言筛选，零侵入）、RSSbrew（yinan-c，自托管聚合多源 + 过滤 + AI 摘要 + 每日/每周自动 digest）、RSS-GPT（GitHub Actions 定时跑 Python 调 OpenAI 加摘要，产物挂 GitHub Pages，免服务器）；③自动化平台——n8n 有现成 Daily news digest 模板，Dify 适合加 RAG/多步 agent。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-25-1145-07391983
        weight: 0.9
  - id: claim.freshrss-ai.recommendation
    text: "针对『提取 + 总结 + 综述』三需求，单一方案都不完美（扩展只管单篇，综述需外部流程）；推荐组合是 FeedCraft（正文提取 + 单篇摘要）+ n8n 或脚本定时任务（每天汇总未读生成综述推到飞书）。替代方案是直接利用 FreshRSS 的 GReader API 与标准 feed 输出，由助手定时拉新文章、调模型做综述并直接发到群里，省掉 n8n 一套基础设施。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-25-1145-07391983
        weight: 0.85
relationships:
  - targetId: entity.freshrss-docker-port-and-extension
    targetTitle: FreshRSS Docker 部署（端口冲突与扩展持久化）
    kind: related
    weight: 0.7
  - targetId: entity.tool.feedfuse
    targetTitle: FeedFuse
    kind: related
    weight: 0.7
---

# FreshRSS AI 工作流（RSS 提取/摘要/综述）

> entity_type: project

## 需求

把 FreshRSS 接入 AI 流程，实现 RSS 文章的正文提取、单篇总结，以及跨文章的"综述"（每日/每周 digest）。

## 三条路线

### ① FreshRSS 原生扩展（单篇摘要，最轻量）

- **ArticleSummary**（LiangWei88/xExtension-ArticleSummary）：官方扩展仓库收录，走任意 OpenAI 兼容 API，也支持 Ollama 本地模型
- **AiSummary**（deimosfr/xExtension-AiSummary）：一键总结，支持 OpenAI / Gemini / Claude / Ollama
- 局限：只在阅读界面内对单篇生效，做不了跨文章综述，也不会自动推送

### ② 上游中间件（feed 进阅读器之前先加工）

- **FeedCraft**（Colin-XKL）：国产开源，部署后夹在 RSS 源与 FreshRSS 中间，能提取正文全文、AI 摘要、翻译，还能用自然语言筛文章；FreshRSS 订阅其输出的加工后 feed 即可，零侵入
- **RSSbrew**（yinan-c）：自托管，聚合多源 + 过滤 + AI 摘要 + **每日/每周自动 digest**，直接命中"综述"需求
- **RSS-GPT**：GitHub Actions 定时跑 Python 脚本调 OpenAI 给 feed 加摘要，产物挂 GitHub Pages，完全免服务器，配置最省事

### ③ 自动化平台（综述能力最强，灵活度最高）

- **n8n**：现成模板 "Daily news digest: summarize RSS feeds with OpenAI and deliver to WhatsApp"、Llama 3.2 + Telegram 版本；FreshRSS 每个分类都能输出聚合 RSS，n8n 直接消费
- **Dify**：适合需要 RAG、多步 agent 的场景，对纯 digest 属杀鸡用牛刀

## 判断

单一方案都不完美——扩展只管单篇，综述得靠外部流程。最优组合：**FeedCraft（正文提取 + 单篇摘要）+ n8n 或脚本定时任务（每天汇总未读生成一篇综述推到飞书）**。

另有一条更轻的路径：FreshRSS 有 GReader API 和标准 feed 输出，把实例地址与凭证交给助手即可定时拉新文章、调模型做综述、直接发到群，比维护一套 n8n 更省基础设施。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-25-1145](../sources/bridge-workspace-142ea9a2-memory-2026-08-25-1145-07391983.md)
<!-- openclaw:wiki:related:end -->
