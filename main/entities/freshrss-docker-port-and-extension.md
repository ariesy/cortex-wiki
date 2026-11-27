---
pageType: entity
id: entity.freshrss-docker-port-and-extension
title: FreshRSS Docker 部署（端口冲突与扩展持久化）
entityType: project
aliases:
  - freshrss
  - FreshRSS 容器
  - xExtension-AiSummary
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-20-1810-3a7ed58f
updatedAt: 2026-08-20T18:10:44.972Z
claims:
  - id: claim.freshrss-docker.port-8082
    text: "FreshRSS 原用 8081 端口被 daily_stock_analysis 占用，compose 中端口映射由 \"8081:80\" 改为 \"8082:80\" 并重建容器后恢复登录"
    status: supported
    confidence: 0.85
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-20-1810-3a7ed58f
        weight: 0.9
  - id: claim.freshrss-docker.extensions-volume-reset
    text: "容器重启后 extensions 卷被重置为默认状态，克隆到 /app/freshrss/extensions/xExtension-AiSummary/ 的自定义扩展在容器内 /var/www/FreshRSS/extensions/ 中丢失，需修正卷挂载或手动复制进容器"
    status: supported
    confidence: 0.8
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-20-1810-3a7ed58f
        weight: 0.9
---

# FreshRSS Docker 部署（端口冲突与扩展持久化）

> entity_type: project

## 概况

本机 FreshRSS 以 Docker Compose 部署，配置位于 `/app/freshrss/docker-compose.yml`。

## 端口

- 原映射 `8081:80`，与 `daily_stock_analysis` 的服务端口冲突 → 登录异常
- 改为 `8082:80`，重建容器后验证 `0.0.0.0:8082 -> 80/tcp`，登录恢复

## 扩展（xExtension-AiSummary）

- 插件：[deimosfr/xExtension-AiSummary](https://github.com/deimosfr/xExtension-AiSummary)，AI 摘要（Gemini / Claude / ChatGPT / Ollama），version 1.1.0，type user
- 已克隆到 `/app/freshrss/extensions/xExtension-AiSummary/`，metadata.json 与目录结构完整
- 问题：容器重启导致 extensions 卷重置，容器内只剩 FreshRSS 默认扩展文件，自定义扩展未出现在管理界面
- 处理方向：确保持久化卷挂载指向宿主机扩展目录，或将扩展手动复制到 `/var/www/FreshRSS/extensions/`

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-20-1810](../sources/bridge-workspace-142ea9a2-memory-2026-08-20-1810-3a7ed58f.md)
<!-- openclaw:wiki:related:end -->
