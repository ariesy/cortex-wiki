---
pageType: entity
id: entity.project.ponytail-prompt-tool-audit
title: ponytail — 纯 prompt 的「减产」编程工具（审计已通过）
entityType: project
aliases:
  - ponytail
  - DietrichGebert/ponytail
  - ponytail prompt 工具
updatedAt: 2026-09-04T15:38:30.916Z
status: active
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-04-1538-e256d87c
claims:
  - id: claim.ponytail.audit-clean
    text: "ponytail 安全审计通过：clone 后逐行核查，hooks/adapters 全部代码（约 1,497 行 JS）**零网络请求**（无 fetch/axios/curl/wget）、无 postinstall/preinstall 安装脚本、不访问 .ssh/.aws/.kube/credentials/.npmrc（只 JSON.parse `~/.claude/settings.json` 检查 settings.statusLine 字段存在性，不读内容不外传）、生产代码无 eval/new Function，唯一写入是状态文件 `$CLAUDE_CONFIG_DIR/.ponytail-active`（内容 lite|full|ultra|off）。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-04-1538-e256d87c
        weight: 0.85
  - id: claim.ponytail.is-prompt-not-software
    text: "ponytail 的本质是「纯 prompt 工具，不是软件」：本体是 `skills/*/SKILL.md`（383 行提示词），hooks/*.js（~1000 行）只负责把提示词注入各 AI 平台。GitHub API 实测 2026-09-04：122,836 star / 6,640 fork / 202 open issue / 305 watchers / MIT / 2 位 contributor（DietrichGebert 77 commits + Emeriko 23，共 100 commits）/ 创建 2026-06-12。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-04-1538-e256d87c
        weight: 0.85
  - id: claim.ponytail.correction-previous-wrong
    text: "「刷量可疑项目」是误判，已更正：当初「issue 几乎为空」实为抓取截断（真实为 202 个 open issue）；「24h star 掉 3000 是刷量」实为 firecrawl 多次抓取的渲染差异（API 实测稳定 122,836）。教训：用不完整的外部抓取数据下结论会得出相反判断，须 clone + GitHub API 取真实数据。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-04-1538-e256d87c
        weight: 0.8
  - id: claim.ponytail.lazy-prompt-tradeoff
    text: "ponytail 的核心 prompt 是「递减阶梯」：这东西真的要建吗(YAGNI) → 代码库里已有吗 → 标准库能做吗 → 平台原生特性覆盖吗 → 已装依赖能解决吗 → 能写成一行吗 → 都不行才写最小实现。副作用：配合「No abstractions that weren't explicitly requested」和 lazy 人设，实测 AI 会倾向**少写测试**；建议改写 `AGENTS.md` 的 `Not lazy about:` 段，显式补上单元测试 / 输入校验 / 错误处理 / 边界 case。"
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-04-1538-e256d87c
        weight: 0.75
  - id: claim.ponytail.isolation-usage
    text: "隔离内网环境的用法建议：**不要 npm install**，只把那三类纯文本文件 vendor 进内网即可（AGENTS.md、skills/、.opencode/command/）；opencode 原生适配器在 `.opencode/`，`opencode.json` 只需 `{ \"plugin\": [\"./.opencode/plugins/ponytail.mjs\"] }`，而该 .mjs 也只是读 SKILL.md 再注入 —— 可以连插件都不装，直接把 AGENTS.md 内容贴进 system prompt。作为纯文本 prompt 工具，它在隔离网络里是零执行/零网络/零依赖的 AI 增强方式。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-04-1538-e256d87c
        weight: 0.8
---

# ponytail — 纯 prompt 的「减产」编程工具

**结论：安全上可以用（审计干净），但要按隔离环境的用法 vendor 纯文本，且需改掉「不写测试」的副作用。**

## 真实画像（GitHub API，2026-09-04）

```
创建时间:   2026-06-12（约 3 个月）
Star:       122,836
Fork:       6,640
Open issue: 202
Watchers:   305
License:    MIT
Contributor: 2 人（DietrichGebert 77 commits / Emeriko 23）= 共 100 commits
代码量:     hooks + adapters 共 1,497 行 JS
```

**核心真相：这是个纯 prompt 工具，不是软件。**

```
skills/*/SKILL.md     383 行     ← 全部是「提示词」，这才是本体
hooks/*.js            ~1000 行   ← 只做一件事：把提示词塞进各 AI 平台
```

## 安全审计（干净）

| 检查项 | 结果 |
|--------|------|
| 网络外发 | ✅ 零 —— `fetch(` / axios / http.request / curl / wget / XMLHttpRequest 全无匹配 |
| 安装期脚本 | ✅ 无 postinstall / preinstall |
| 凭证访问 | ✅ 不碰 `.ssh` / `.aws` / `.kube` / `credentials` / `.npmrc`；只 JSON.parse `~/.claude/settings.json` 检查 `statusLine` 字段是否存在，不读内容不外传 |
| eval / 动态执行 | ✅ 生产代码零；仅 benchmarks/robustness-audit.js 有（benchmark harness 正常写法） |
| 写入范围 | ✅ 仅一个状态文件 `$CLAUDE_CONFIG_DIR/.ponytail-active`（lite\|full\|ultra\|off） |

⚠️ 唯一「风险」是设计取向而非恶意：prompt 鼓励 "Deletion over addition. Boring over clever. Fewest files possible."

## 它解决的问题：代码量（不是集成质量）

核心 prompt 是一条「递减阶梯」：

1. 这东西真的要建吗？（YAGNI）
2. 代码库里已经有了吗？→ 复用，别重写
3. 标准库能做吗？→ 用标准库
4. 平台原生特性覆盖吗？→ 用原生
5. 已装的依赖能解决吗？→ 用它
6. 能写成一行吗？→ 写成一行
7. 只有以上都不行：才写最小实现

**它不解决**：跨服务契约、端到端集成测试、全链路回归 —— 「局部正确 + 全局错乱」这类问题它帮不上忙。

## 隔离内网的用法（不要 npm install）

```bash
# 在能上外网的机器上取
git clone https://github.com/DietrichGebert/ponytail

# 只拷这三类纯文本文件进内网
cp ponytail/AGENTS.md            /你的项目/
cp -r ponytail/skills/           /你的项目/
cp -r ponytail/.opencode/command/ /你的项目/.opencode/command/
```

opencode 的 `opencode.json` 只需：

```json
{ "plugin": ["./.opencode/plugins/ponytail.mjs"] }
```

而该 `.mjs` 也只是读 SKILL.md 再注入 —— **可以连插件都不装**，直接把 AGENTS.md 内容贴进 system prompt。

## ⚠️ 必须知道的 tradeoff

prompt 里的 `"No abstractions that weren't explicitly requested"` + lazy 人设，实测副作用是
**AI 会倾向少写测试**（测试算「没被要求的额外代码」）。建议改写后使用，在 `AGENTS.md` 的
`Not lazy about:` 段显式补上：

```
Not lazy about:
- 单元测试（每个新函数必须有测试）
- 输入校验
- 错误处理
- 边界 case
```

## 教训：误判复盘

| 之前的说法 | 实际情况 | 原因 |
|-----------|---------|------|
| 「issue 几乎为空」 | **202 个 open issue** | 抓取被截断，只看到前几行 |
| 「24h star 掉 3000 是刷量」 | **稳定在 122,836**（API 实测） | 几次 firecrawl 抓取的渲染差异，非真实波动 |

**教训：用不完整的外部抓取数据下结论会得出完全相反的判断 —— 必须 clone + GitHub API 取真实数据。**

## 对比：Qodo

同一场对话后续分析了 Qodo（前身 CodiumAI，2024 改名）：2022 年成立、创始人 Itamar Friedman + Dedy Kredo、
总部 Tel Aviv、~100 员工、Series B $70M（2026.3，Qumra Capital 领投）、累计 $120M。
产品矩阵：qodo-cover（5.6k star，AI 自动生成测试 + 覆盖率）、open-aware（503 star，深度代码研究 agent）、
agents（Qodo Commands Playbooks）。产品线三块：Qodo Gen（开发）/ Qodo Merge（review）/ Qodo Cover（测试）。

**对比 ponytail：一个是 2 人业余项目，一个是 100 人企业 + 千万融资 —— 风险等级完全不可比。**

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-04-1538](../sources/bridge-workspace-142ea9a2-memory-2026-09-04-1538-e256d87c.md)
<!-- openclaw:wiki:related:end -->
