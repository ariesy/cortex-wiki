---
pageType: entity
id: entity.bug.pytest-scripts-命名空间包被遮蔽
title: pytest 报 scripts.* 导入失败：site-packages 同名常规包遮蔽项目命名空间包
entityType: bug
aliases:
  - scripts 导入失败
  - 命名空间包被遮蔽
  - import scripts.check_env 失败
updatedAt: 2026-08-19T04:15:03.305Z
status: active
claims:
  - id: claim.pytest-scripts.symptom
    text: "本地跑 pytest 时 4 个测试文件收集失败，报 scripts.* 导入错误；文件确实存在、git ls-files 也能列出，设置 PYTHONPATH 指向项目根后仍然失败。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-19-0415-3f01c4df
        weight: 0.9
  - id: claim.pytest-scripts.root-cause
    text: "根因是本地 site-packages 中存在一个无关的同名 scripts 常规包（/home/ariesy/.local/lib/python3.12/site-packages/scripts/__init__.py，含 log2design.py），它抢占了 scripts 模块名；项目 scripts/ 没有 __init__.py 属隐式命名空间包，常规包优先级更高，即使 sys.path.insert(0, 项目根) 仍被遮蔽。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-19-0415-3f01c4df
        weight: 0.9
  - id: claim.pytest-scripts.not-regression
    text: "该失败是本地环境问题，不是合并 main 引入的回归；CI 通过 pip install -e . 安装项目所以不复现。排查结论不要误报为代码回归。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-19-0415-3f01c4df
        weight: 0.85
  - id: claim.pytest-scripts.workaround
    text: "规避方向：--import-mode=importlib 只解决测试收集、不解决运行时 from scripts.xxx import；真正可行的是临时给项目 scripts/ 加 __init__.py 使其成为常规包、或临时移除/重命名 site-packages 中的冲突 scripts 包。"
    status: supported
    confidence: 0.75
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-19-0415-3f01c4df
        weight: 0.75
sourceIds:
  - sources/bridge-workspace-142ea9a2-memory-2026-08-19-0415-3f01c4df.md
---

# pytest 报 scripts.* 导入失败：site-packages 同名常规包遮蔽项目命名空间包

## 症状

- `python -m pytest` 收集阶段 4 个文件失败，`from scripts.check_env import ...` 报错
- 文件存在、`git ls-files` 可见、内容正常
- 设置 `PYTHONPATH=<项目根>` 后仍然失败

## 根因

本地 `site-packages` 里有一个**无关的 `scripts` 常规包**：

```
/home/ariesy/.local/lib/python3.12/site-packages/scripts/__init__.py   # 含 log2design.py，与本项目无关
```

- 项目 `scripts/` 没有 `__init__.py` → 隐式**命名空间包**
- site-packages 的 `scripts` 是**常规包**，优先级高于命名空间包
- 因此 `sys.path.insert(0, 项目根)` 也会被遮蔽

## 定性

**本地环境问题，不是合并 main 的回归**。CI 用 `pip install -e .` 安装项目，不复现。

## 规避手段

| 手段 | 作用范围 |
|---|---|
| `--import-mode=importlib` | 只修收集，不修运行时的 `from scripts.xxx import` |
| 给项目 `scripts/` 临时加 `__init__.py` | 变常规包，可竞争优先级 |
| 临时移除/重命名 site-packages 的冲突 `scripts` 包 | 最干净，但改动环境 |

## Related
<!-- openclaw:wiki:related:start -->
- No related pages yet.
<!-- openclaw:wiki:related:end -->
