---
pageType: entity
id: entity.bug.dreaming-dailycount-pollution
title: Dreaming 阶段 daily 条目污染记忆库（lookbackDays 过长）
entityType: bug
aliases:
  - dreaming dailyCount 污染
  - light/rem lookbackDays 配置
  - openclaw.json 截断事故
updatedAt: "2026-08-28"
status: resolved
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-28-1552-257f37a9
claims:
  - id: claim.dreaming-pollution.root-cause
    text: "记忆库被「纯 daily 撑起来」的合成条目污染：每晚 `runDreamingSweepPhases` 连跑 light（窗口 2 天）与 REM（窗口 7 天）两个阶段，两者都调同一对 re-ingest 注入器并都会刷 dailyCount；REM 的 7 天窗让旧文件（如 08-23 的文件活到 08-27 晚）持续被重复摄入，dailyCount 累积到 ≥3 后触发 promotion 进入 MEMORY.md，而这类条目 recallCount=0（从未被真实检索命中）。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1552-257f37a9
        weight: 0.9
  - id: claim.dreaming-pollution.fix
    text: "修复：在 `openclaw.json` 增加 `phases` 块，将 light 与 rem 的 `lookbackDays` 都收到 1（只改 light 2→1 堵不住，因 REM 7 天窗在续命）；`minRecallCount=3` 阈值不动。预期效果：单个 daily 文件最多落在摄入窗口 2 晚，re-ingest 最多 +1 dailyCount（上限约 2），纯 daily 条目再也凑不够 3、进不了 MEMORY.md；真实检索命中的记忆走 recallCount 通道不受影响。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1552-257f37a9
        weight: 0.9
  - id: claim.dreaming-pollution.config-truncation-incident
    text: "修复过程中曾发生事故：脚本笔误（`jsondump` → 应为 `json.dump`），而 `with open(p,\"w\")` 先执行导致 `openclaw.json` 被清空为 0 字节后才报 NameError。因改前有备份（`/tmp/mem-cleanup-backup/openclaw.json.bak.1787930809`）得以恢复，随后改用「临时文件写入 → 校验 → 原子替换」的安全方式重做，并通过 JSON 校验。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1552-257f37a9
        weight: 0.9
  - id: claim.dreaming-pollution.historical-cleanup
    text: "修正配置只影响后续：已在库中、dailyCount=5 且已标 promotedAt 的老条目不会自动消失，需对 short-term-recall 表做定向清理（只删 recallCount=0 且 dailyCount≥3 的纯 daily 合成条目，保留真实检索命中的记忆条目），清理前先整表备份。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1552-257f37a9
        weight: 0.85
  - id: claim.dreaming-pollution.verification
    text: "验证方式：下一次 sweep（每晚 19:00 UTC，东八区凌晨 3 点）后检查 `memory/.dreams/events.jsonl` 是否还有 `__dreaming_daily__` 批量摄入。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1552-257f37a9
        weight: 0.85
---

# Dreaming 阶段 daily 条目污染记忆库（lookbackDays 过长）

## 现象

MEMORY.md 里混入大量「纯 daily 撑起来」的合成条目：dailyCount≥3 触发 promotion，但 recallCount=0，从未被真实检索命中。

## 根因

- `runDreamingSweepPhases` 每晚连跑 **light**（窗口 2 天）与 **REM**（窗口 7 天），两阶段都调同一对 re-ingest 注入器并都会刷 dailyCount。
- REM 的 7 天窗让旧 daily 文件被反复摄入，dailyCount 持续累积到阈值 3。

## 修复

`openclaw.json` 增加：

```jsonc
"phases": {
  "light": { "lookbackDays": 1 },
  "rem":   { "lookbackDays": 1 }
}
```

`minRecallCount` 保持 3 不动。

- lookbackDays=1 → 单个 daily 文件最多落在摄入窗口 2 晚，dailyCount 上限约 2 → 纯 daily 条目进不了 MEMORY.md。
- 真实检索（memory_search 命中）走 recallCount 通道，不受影响。

## 事故记录

修复脚本笔误 `jsondump`，且 `open(p,"w")` 先执行 → `openclaw.json` 被截断为 0 字节。靠备份恢复，改用「临时文件写入 → JSON 校验 → 原子替换」。

## 遗留

老条目（dailyCount=5、已 promotedAt）不会自动消失，需对 short-term-recall 表定向清理（删 recallCount=0 且 dailyCount≥3）。

## 验证

看 `memory/.dreams/events.jsonl` 是否还有 `__dreaming_daily__` 批量摄入。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-28-1552](../sources/bridge-workspace-142ea9a2-memory-2026-08-28-1552-257f37a9.md)
<!-- openclaw:wiki:related:end -->
