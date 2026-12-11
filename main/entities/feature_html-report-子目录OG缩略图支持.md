---
pageType: entity
id: entity.feature.html-report-subdir-og-thumbnail
title: html-report 子目录支持 + OG 缩略图/标签注入改造
entityType: project
aliases:
  - html-report 子目录支持
  - OG 缩略图子目录
  - add_og_tags.py 缩进修复
  - gen_og_thumbnail.js 子目录
updatedAt: "2026-09-02T00:32:06.900Z"
status: resolved
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-02-0032-6cf3dad6
claims:
  - id: claim.html-report.subdir-scan
    text: "让 html-report 发布流程支持子目录结构：gen_og_thumbnail.js 扫描范围加入子目录 */index.html（排除隐藏目录），缩略图输出到报告同目录并自动 mkdirSync 确保父目录存在。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-02-0032-6cf3dad6
        weight: 0.85
  - id: claim.html-report.og-url-smart
    text: "add_og_tags.py 同样扫描子目录，并做 og:url 智能指向：子目录报告 → https://research.zhu-kun.com/<代码>/，顶层报告 → 文件路径（保持旧行为）。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-02-0032-6cf3dad6
        weight: 0.85
  - id: claim.html-report.skill-doc
    text: "html-report/SKILL.md Step 2.5 新增「子目录结构同样支持」说明块，注明缩略图位置、og:url 规则、主页卡片 href 应指向子目录。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-02-0032-6cf3dad6
        weight: 0.85
  - id: claim.html-report.og-tag-indent-bug
    text: "修复 add_og_tags.py 第 70 行缩进错误：上次编辑把 og:url 行末的 ) 提前闭合，导致后续两行 + 拼接悬空而缩进报错。同步修正 claw-cortex 错误阶段手动注入的 og:image 指向错误域名（claw-cortex.pages.dev）的问题，用改造后脚本重跑修正。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-02-0032-6cf3dad6
        weight: 0.8
---

# html-report 子目录支持 + OG 缩略图/标签注入改造

## 概述

对 html-report 报告发布流程的增补，使其支持子目录结构，并修正 OG 缩略图/标签注入脚本的 bug。三处代码/文档改动：JS 脚本 2 处、Python 脚本 5 处、SKILL.md 1 处，最终验证全部通过并上线。

## 改动清单

| 文件 | 改动 |
|------|------|
| `gen_og_thumbnail.js` | 扫描范围加入子目录 `*/index.html`（排除隐藏目录），缩略图输出到报告同目录，自动 `mkdirSync` 确保父目录存在 |
| `add_og_tags.py` | 同样扫子目录；`og:url` 智能指向：子目录 → `https://research.zhu-kun.com/<代码>/`，顶层 → 文件路径（保持旧行为） |
| `html-report/SKILL.md` Step 2.5 | 新增「📁 子目录结构同样支持」说明块 |

## Bug 修复

- `add_og_tags.py` 第 70 行缩进错误：`og:url` 行末 `)` 提前闭合，导致后续两行 `+` 拼接悬空。
- 修正 claw-cortex 手动注入的 `og:image` 错误指向域名（`claw-cortex.pages.dev`），用改造后脚本重跑修正。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-02-0032](../sources/bridge-workspace-142ea9a2-memory-2026-09-02-0032-6cf3dad6.md)
<!-- openclaw:wiki:related:end -->
