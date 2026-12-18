---
pageType: entity
id: entity.concept.openclaw-upgrade-2026-9-4
title: "OpenClaw 2026.9.1 → 2026.9.4 升级调研（建议暂缓）"
entityType: concept
aliases:
  - OpenClaw 2026.9.4 升级
  - openclaw 版本升级检查
  - OpenClaw 9.4 有 P0 issue
updatedAt: "2026-09-12T00:06:13.168Z"
status: active
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-12-0006-3e36b02d
claims:
  - id: claim.openclaw-9.4.version-state
    text: "2026-09-12 检查：本机 OpenClaw 2026.9.1 (ad6fe23)，npm latest 为 2026.9.4（2026-09-11 02:44 UTC 发布），落后 3 个版本（9.2/9.3/9.4）；安装方式为全局 npm 包（Node 26.7.0，/home/linuxbrew/.linuxbrew/lib/node_modules/openclaw）。其他 dist-tag：extended-stable=2026.6.35、beta=2026.9.4。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-12-0006-3e36b02d
        weight: 0.85
  - id: claim.openclaw-9.4.verdict
    text: "升级结论：**建议暂缓升级**，或至少等到 9.4 的补丁版——2026.9.4 存在 2 个 P0/P1 级开放 issue，且直接影响升级流程本身。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-12-0006-3e36b02d
        weight: 0.8
  - id: claim.openclaw-9.4.upgrade-procedure
    text: "升级注意事项：升级时 gateway 进程正在运行（PID 1807734，端口 18789）且有 TUI 会话（PID 336754），建议先停 gateway/TUI 再 `npm install -g openclaw@latest`（或保守路线 `@extended-stable`），升完再重启。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-12-0006-3e36b02d
        weight: 0.85
  - id: claim.openclaw-9.4.new-features
    text: "2026.9.2/9.3 新功能：支持 GPT-6 Astra 与 Meta Muse Spark 1.3（文本+图片）；更新报告跨重连存活、中断任务自动续跑；任务工作区（dashboard/浏览器/终端/文件视图居中）；同 Gateway 用户可各自接自己的模型账号；更多设置免重启生效；9.3 起「更安全更新」——核心与插件变更先在隔离候选态排练再激活，不中断健康 Gateway 即可回收遗弃更新记录（#138839 系列），并保留 prompt 预热缓存、降低冷会话与 memory 搜索开销。"
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-12-0006-3e36b02d
        weight: 0.75
---

# OpenClaw 2026.9.1 → 2026.9.4 升级调研（建议暂缓）

## 版本现状（2026-09-12）

| 项目 | 值 |
|---|---|
| 当前安装 | 2026.9.1 (ad6fe23) |
| npm latest | 2026.9.4（2026-09-11 02:44 UTC） |
| 落后 | 3 个版本（9.2 / 9.3 / 9.4） |
| 安装方式 | 全局 npm（Node 26.7.0，Homebrew 路径） |
| dist-tags | extended-stable 2026.6.35 / beta 2026.9.4 |

## 结论

**建议暂缓升级**，或至少等到 9.4 的补丁版：9.4 有 2 个 P0/P1 级开放 issue，且直接影响升级流程本身。

## 升级注意

- gateway（PID 1807734，端口 18789）与 TUI 会话（PID 336754）在跑 → 先停再升
- 命令：`npm install -g openclaw@latest` 或 `npm install -g openclaw@extended-stable`

## 新功能（9.2 / 9.3）

- 模型：GPT-6 Astra、Meta Muse Spark 1.3（文本+图片）
- 更新报告跨重连存活；中断任务自动续跑
- 任务工作区：dashboard/浏览器/终端/文件视图居中
- 同 Gateway 用户各自接自己的模型账号
- 更多设置免重启生效
- 9.3 更安全更新：隔离候选态排练后激活；回收遗弃更新记录（#138839）
- 性能：保留 prompt 预热缓存、减少冷会话与 memory 搜索开销

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-12-0006](../sources/bridge-workspace-142ea9a2-memory-2026-09-12-0006-3e36b02d.md)
<!-- openclaw:wiki:related:end -->
