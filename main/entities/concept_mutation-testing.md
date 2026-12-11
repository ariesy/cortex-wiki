---
pageType: entity
id: entity.concept.mutation-testing
title: "变异测试（Mutation Testing）与 OpenCode 可用工具"
entityType: concept
aliases:
  - mutation test
  - mutation testing
  - 变异测试
  - mutation score
updatedAt: "2026-09-04T11:03:09.901Z"
status: active
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-09-04-1103-52c0f78d
claims:
  - id: claim.mutation-testing.core
    text: "Mutation test（变异测试）通过故意往代码注入小故障（如 > 改 >=、&& 改 ||）来检验测试质量：若测试套件足够好，被改坏的代码应触发测试失败；若仍 pass 说明覆盖有漏洞。关键指标 Mutation Score = 被杀死的变异体 / 总变异体数，常见合格线 ≥80%。存在等价变异体（Equivalent Mutant）需人工识别。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-04-1103-52c0f78d
        weight: 0.85
  - id: claim.mutation-testing.tradeoffs
    text: "变异测试适用场景：TDD 重度用户、强类型语言（TypeScript/Haskell/Scala）、核心业务逻辑、CI 流水线；缺点：执行时间长（变异数常为测试数几十倍）、等价变异体识别成本高。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-09-04-1103-52c0f78d
        weight: 0.8
---

# 变异测试（Mutation Testing）与 OpenCode 可用工具

## 核心思想

故意注入"小故障"（mutator：算术/关系/条件/逻辑运算符替换、常量增减、语句删除等），检验测试能否捕获 → 不能捕获即位测试漏洞。

## 关键指标

- **Mutation Score** = 被杀死的变异体 / 生成变异体总数（≥80% 常见合格线）
- **等价变异体**：语义不变的变异，工具无法判断，需人工识别

## 适用 / 缺点

- 适用：TDD、强类型语言、核心业务逻辑、CI
- 缺点：执行慢、等价变异体识别成本高

## OpenCode 适用工具

详见 source（用户询问 OpenCode 可用的 mutation test 工具，正文含具体推荐）。

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-09-04-1103](../sources/bridge-workspace-142ea9a2-memory-2026-09-04-1103-52c0f78d.md)
<!-- openclaw:wiki:related:end -->
