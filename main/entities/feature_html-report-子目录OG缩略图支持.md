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
  - source.bridge.workspace-142ea9a2.memory-2026-09-07-0016-9b4f3eb1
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
  - id: claim.html-report.publish-4step-evidence
    text: "HTML 报告发布 4 步流程（存目录→更新首页卡片→OG 缩略图→OG 标签）曾被验证需全部带证据才算完成：仅 Step 1 落盘时不得宣称「完成」。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-07-0016-9b4f3eb1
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
- [Memory Bridge (main): 2026-09-07-0016](../sources/bridge-workspace-142ea9a2-memory-2026-09-07-0016-9b4f3eb1.md)

### Related Pages

- [300144.SZ_宋城演艺](300144.SZ_宋城演艺.md)
<!-- openclaw:wiki:related:end -->
