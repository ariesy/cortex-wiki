---
pageType: entity
id: entity.concept.国家算力互联互通区域节点
title: 国家算力互联互通区域节点（1+M+N 体系）
entityType: concept
category: 算力政策
aliases:
  - 国家算力互联互通区域节点
  - 算力互联互通节点
  - 1+M+N 算力体系
updatedAt: "2026-08-28"
status: active
sourceIds:
  - source.bridge.workspace-142ea9a2.memory-2026-08-28-1359-c7b9f230
claims:
  - id: claim.compute-nodes.list-20260828
    text: "2026-08-28 工信部办公厅公布国家算力互联互通区域节点建设名单，确定北京等 17 个省（自治区、直辖市）入选：北京、河北、山西、内蒙古、辽宁、黑龙江、上海、浙江、福建、湖北、广东、重庆、四川、贵州、陕西、甘肃、宁夏。标志国家算力互联互通体系进入实质性建设阶段。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1359-c7b9f230
        weight: 0.9
  - id: claim.compute-nodes.1mn-structure
    text: "体系结构为「1+M+N」：1 = 国家算力互联网服务节点（已建成）；M = 区域节点（本次公布 17 个）；N = 行业节点（中国电信、中国移动、中国联通等运营商在做）。"
    status: supported
    confidence: 0.9
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1359-c7b9f230
        weight: 0.9
  - id: claim.compute-nodes.screening-vs-feb
    text: "与 2026 年 2 月工信部吹风时「正在推进」的名单（北京、上海、四川、湖北、广东、重庆、河北、江苏、安徽、内蒙古、甘肃、贵州）相比，最终落地少了江苏与安徽，多了山西、辽宁、黑龙江、浙江、福建、陕西、宁夏，说明评审有实质筛选，不是申报即入选。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1359-c7b9f230
        weight: 0.85
  - id: claim.compute-nodes.geography
    text: "区域分布偏「东数西算」既有骨架：西部算力供给端（内蒙古、甘肃、宁夏、贵州、四川、陕西）+ 东部需求端（京津冀、长三角、珠三角、成渝），中间补山西、辽宁、黑龙江等能源/老工业基地；逻辑是算力跟着电力与冷链走。"
    status: supported
    confidence: 0.85
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1359-c7b9f230
        weight: 0.85
  - id: claim.compute-nodes.investment-implication
    text: "投资含义：直接受益方为参与节点建设的 IDC 运营商、算力调度平台、光模块/网络设备商；但「节点入选」不等于订单落地，名单驱动行情多在公布当天冲高，后续需看各地建设方案与投资额，真正兑现业绩的是拿到本地节点建设主体的公司。"
    status: supported
    confidence: 0.8
    evidence:
      - kind: wiki-source
        sourceId: source.bridge.workspace-142ea9a2.memory-2026-08-28-1359-c7b9f230
        weight: 0.8
---

# 国家算力互联互通区域节点（1+M+N 体系）

## 事件

2026-08-28 工信部办公厅公布国家算力互联互通区域节点建设名单，17 个省（自治区、直辖市）入选，标志体系进入实质性建设阶段。

## 17 个区域节点

北京、河北、山西、内蒙古、辽宁、黑龙江、上海、浙江、福建、湖北、广东、重庆、四川、贵州、陕西、甘肃、宁夏

## 1+M+N 体系

| 层级 | 内容 |
|---|---|
| 1 | 国家算力互联网服务节点（已建成） |
| M | 区域节点（本次公布 17 个） |
| N | 行业节点（电信/移动/联通等运营商在做） |

## 值得注意

- **筛选有实质**：对照 2 月吹风名单，江苏、安徽未入选，新增山西、辽宁、黑龙江、浙江、福建、陕西、宁夏。
- **地理逻辑**：西部供给端 + 东部需求端 + 中间能源/老工业基地，跟着电力与冷链走。
- **投资**：受益 IDC 运营商、算力调度平台、光模块/网络设备；但「入选≠订单」，需看各地建设方案与投资额。

## 相关

- [[concept_六张网-国家基础设施顶层设计]] — 算力网是其六张网之一
- [[中国算电协同战略-算电一体]] — 算力与电力的协同

## Related
<!-- openclaw:wiki:related:start -->
### Sources

- [Memory Bridge (main): 2026-08-28-1359](../sources/bridge-workspace-142ea9a2-memory-2026-08-28-1359-c7b9f230.md)

### Related Pages

- [六张网（国家基础设施顶层设计）](concept_六张网-国家基础设施顶层设计.md)
<!-- openclaw:wiki:related:end -->
