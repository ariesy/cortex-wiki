---
pageType: entity
id: entity.bug.cleanup-old-kernels-script
title: cleanup-old-kernels.sh 数据源误判 Bug（/boot vmlinuz vs dpkg 状态）
entityType: bug
aliases:
  - cleanup-old-kernels.sh
  - 清理老内核脚本
  - dpkg rc 残留内核
updatedAt: 2026-09-06T09:41:29.490Z
status: resolved
confidence: 0.85
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-06-0941-2c0b2660
claims:
  - id: claim.cleanup-old-kernels.data-source-bug
    text: "脚本第一版用 `ls /boot/vmlinuz-*` 当内核清单，/boot 里只剩当前(-124)与最新(-139)两个 vmlinuz，导致把**正在运行的内核 6.8.0-124 误判为可删老内核**（dry-run 阶段发现，未真删）。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-06-0941-2c0b2660
        weight: 0.9
  - id: claim.cleanup-old-kernels.dpkg-truth
    text: "以 `dpkg -l` 为真实清单后确认：`ii` 状态只有 2 个内核（-124 当前运行、-139 最新），其余约 23 个是 `rc`（已卸载仅配置残留，占 KB 级），可用 `apt purge` 清掉；此前「25 个已装内核、可清理 3-5 GB」的预估是错的。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-06-0941-2c0b2660
        weight: 0.85
  - id: claim.cleanup-old-kernels.awk-pattern
    text: "附带 awk 匹配 bug：`dpkg -l` 输出包名前的空格数不固定，awk 写死 4 空格导致匹配失败，需要同时查 ii/rc/未安装多种状态。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-06-0941-2c0b2660
        weight: 0.8
---

# cleanup-old-kernels.sh 数据源误判 Bug

> entityType: bug

**位置**：`/home/ariesy/.openclaw/workspace/scripts/cleanup-old-kernels.sh`

## 症状

第一版脚本以 `ls /boot/vmlinuz-*` 作为内核清单：

| | 第一版（错） | 第二版 |
|---|---|---|
| 数据源 | `ls /boot/vmlinuz-*` | `dpkg -l \| grep linux-image` |
| 看到的内核数 | 2（仅 -124、-139） | 全部 ii/rc 状态 |
| 误判 | 把**当前运行内核**当老内核 | 正确识别 |

## 根因

- `/boot` 下 vmlinuz/initrd 已被系统自动清理，与 dpkg 元数据不一致
- `dpkg -l` 输出列宽不固定，awk 模式写死 4 空格匹配失败

## 修复

1. 数据源改为 `dpkg -l`，同时查 ii / rc / 未安装 状态
2. 保留当前运行内核 + 最新一个内核，其余才允许删
3. `ii` 之外多为 `rc` 残留（KB 级），用 `apt purge` 清理

## 教训

- 删除类脚本必须先 dry-run，并先确认真实数据源（dpkg vs 文件系统）

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-06-0941](../sources/bridge-workspace-142ea9a2-memory-2026-09-06-0941-2c0b2660.md)
<!-- openclaw:wiki:related:end -->
