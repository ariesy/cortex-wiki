---
pageType: entity
id: entity.project.rsshub-vercel-deploy
title: RSSHub 自建部署（Vercel + rsshub.zhu-kun.com）
entityType: project
aliases:
  - rss-hub
  - rsshub.zhu-kun.com
  - ERR_REQUIRE_ESM
tags:
  - rsshub
  - vercel
  - deployment
  - esm
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-28-0749-17b1047b
updatedAt: 2026-08-28T07:49:00.393Z
claims:
  - id: claim.rsshub-vercel.env-var-fix
    text: "Vercel 部署 RSSHub 遇 ERR_REQUIRE_ESM 时，官方解法（TonyRL 关闭 PR 时指出）是按官方文档 src/deploy/index.md 第 412 行，在 Vercel 项目 rss-hub 的三个环境（Production/Preview/Development）设置 NODE_OPTIONS=--experimental-require-module，启用 Node.js 实验性 require ESM 支持，而非在仓库里加 pnpm override。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-0749-17b1047b
        weight: 0.9
  - id: claim.rsshub-vercel.deploy-verified
    text: "放弃 PR 分支方案后切回 master（快进到上游 5151c3233，不含 pnpm override），pnpm install 后 sanitize-html 正确解析到 ESM 版 htmlparser2@12.0.0；纯靠环境变量重新部署 production 成功（部署 ID rss-e9jxho1xk，aliased 到 https://rsshub.zhu-kun.com），主域名与依赖 sanitize-html 的路由 /github/repos/DIYgod/RSSHub 均返回 200。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-0749-17b1047b
        weight: 0.9
  - id: claim.rsshub-vercel.pr-branch-cleanup
    text: "PR 分支 fix/sanitize-html-htmlparser2-esm 只有唯一提交 341c9d040（被关闭的 override 改动），改动已被官方环境变量方案替代，本地分支与远程 origin/fix/sanitize-html-htmlparser2-esm 均已删除，仓库停在干净的 master；同时把 DIYgod/RSSHub PR #23081 从 gh-tracker 监控中移除。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: memory
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-0749-17b1047b
        weight: 0.85
---

# RSSHub 自建部署（Vercel + rsshub.zhu-kun.com）

> entity_type: project

## 背景

自建 RSSHub 实例部署在 Vercel 项目 `rss-hub`，对外域名 `https://rsshub.zhu-kun.com`。曾因 `sanitize-html` 依赖的 `htmlparser2` 升级为纯 ESM（v12）而出现 `ERR_REQUIRE_ESM` 部署失败，提过修复 PR 但被维护者 TonyRL 关闭。

## 正确解法（官方方案）

- 在 Vercel 项目 `rss-hub` 的 **Production / Preview / Development** 三个环境统一设置 `NODE_OPTIONS=--experimental-require-module`
- 依据：官方文档 `src/deploy/index.md` 第 412 行——Vercel 部署遇 `ERR_REQUIRE_ESM` 时用该环境变量开启 Node.js 实验性 require ESM 支持
- 放弃在仓库里加 pnpm override 的做法

## 部署与验证

1. 切回 `master`（快进到上游 `5151c3233`，无 override），重新 `pnpm install`，确认 sanitize-html 正确解析到 ESM 版 `htmlparser2@12.0.0`
2. 重新部署 production：部署 `rss-e9jxho1xk` ✓ Ready，aliased 到主域名
3. 验证：`https://rsshub.zhu-kun.com/` → 200；`/github/repos/DIYgod/RSSHub` → 200

## 收尾

- PR 分支 `fix/sanitize-html-htmlparser2-esm`（唯一提交 `341c9d040`）本地与远程均已删除
- DIYgod/RSSHub PR #23081 已从 gh-tracker 移除

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-28-0749](../sources/bridge-workspace-142ea9a2-memory-2026-08-28-0749-17b1047b.md)
<!-- openclaw:wiki:related:end -->
