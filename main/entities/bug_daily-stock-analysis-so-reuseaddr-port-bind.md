---
pageType: entity
id: entity:bug-dsa-so-reuseaddr-port-bind
entityType: bug
entity_type: service_startup
privacyTier: public
name: daily_stock_analysis 启动失败（端口 TIME_WAIT 缺 SO_REUSEADDR）
aliases:
  - daily_stock_analysis 启动失败
  - SO_REUSEADDR 端口绑定 bug
  - 8081 TIME_WAIT bind 失败
category: Bug / 服务运维
last_updated: 2026-08-21
updatedAt: 2026-08-21T13:08:57.301Z
status: verified
summary: >
  /app/daily_stock_analysis/main.py（约 1195-1197 行）在 probe.bind() 前未设置 SO_REUSEADDR，
  服务重启后端口 8081 处于 TIME_WAIT 导致 bind 立即失败 → FastAPI 启动抛异常 → 异常处理降级为 CLI
  单次运行后正常退出；叠加 Restart=on-failure + 服务 disabled，进程长期"死亡"无人拉起。
  修复：bind 前加 setsockopt(SOL_SOCKET, SO_REUSEADDR, 1)。
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-21-1138-5a59ca8b
  - source.bridge.workspace-142ea9a2.memory-2026-08-21-1308-12a6aad0
claims:
  - id: claim.bug-dsa-reuseaddr.root-cause-20260821
    text: daily_stock_analysis 服务启动失败的根因是端口绑定代码缺少 `SO_REUSEADDR`：7/31 重启时旧进程被杀死但 TCP 8081 进入 TIME_WAIT，无该 flag 的 socket bind 立即失败，FastAPI 启动抛异常；异常处理把服务降级为 CLI 单次运行模式，正常执行完即退出。由于 systemd 配的是 `Restart=on-failure`（正常退出不重启）且服务本身处于 disabled，服务一直停在死状态。
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-21-1138-5a59ca8b
        weight: 0.85
  - id: claim.bug-dsa-reuseaddr.fix-verified-20260821
    text: 修复位置 `/app/daily_stock_analysis/main.py` 第 1195-1197 行附近，在 `probe.bind()` 前加入 `probe.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)`。验证：手动 `python3 /app/daily_stock_analysis/main.py --serve-only` 启动后 `curl http://localhost:8081/api/v1/health` 返回 `{"status":"ok"}`，8081 正常提供 FastAPI 服务。
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-21-1138-5a59ca8b
        weight: 0.85
  - id: claim.bug-dsa-reuseaddr.systemd-status-stale-20260821
    text: 修复后 `systemctl status daily_stock_analysis` 仍显示 failed，原因是它仍在追踪 8/19 的旧死实例，不代表当前服务状态；实际服务已通过直接 Python 命令成功运行。后续应 systemctl daemon-reload/restart 或 reset-failed 让 unit 状态与新实例对齐。
    status: supported
    confidence: 0.7
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-21-1308-12a6aad0
        weight: 0.7
---

# daily_stock_analysis 启动失败（端口 TIME_WAIT 缺 SO_REUSEADDR）

## 问题

服务无法启动。`daily_stock_analysis` 在端口 8081 上绑定 socket 时，若端口处于 `TIME_WAIT` 状态则 bind 立即失败。

## 根因链

1. 7/31 重启：旧进程被杀，TCP 8081 进入 `TIME_WAIT`。
2. `probe.bind()` 未设 `SO_REUSEADDR` → bind 失败 → FastAPI 启动异常。
3. 异常处理降级到 CLI 单次运行模式 → 正常退出（exit 0）。
4. `Restart=on-failure` 不重启正常退出 + 服务 `disabled` → 长期死状态，无人拉起。

## 修复

`/app/daily_stock_analysis/main.py`（约 1195-1197 行）：

```python
probe.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
probe.bind(...)
```

## 验证

- `python3 /app/daily_stock_analysis/main.py --serve-only`
- `curl http://localhost:8081/api/v1/health` → `{"status":"ok"}`

## 后续

`systemctl status` 显示 failed 是旧（8/19）实例的陈旧状态；应 `systemctl reset-failed daily_stock_analysis` 并启用服务（`enable --now`），避免再次在崩溃后无人拉起。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-21-1138](../sources/bridge-workspace-142ea9a2-memory-2026-08-21-1138-5a59ca8b.md)
- [Memory Bridge (main): 2026-08-21-1308](../sources/bridge-workspace-142ea9a2-memory-2026-08-21-1308-12a6aad0.md)
<!-- openclaw:wiki:related:end -->
