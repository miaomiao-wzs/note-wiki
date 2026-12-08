---
module: mm
kind: overview
updated: 2026-11-23
source_count: 2
tags: []
---

# MM 模块总览

这个模块用于沉淀 MM 相关知识。

## 结构

- `entities/`
- `concepts/`
- `comparisons/`
- `sources/`
- `synthesis/`

## 常用入口

- [[wiki/mm/sources/raw资料清单]]：MM 原始资料清单
- [[wiki/mm/sources/SAP-MM费用类采购通过物料组确定科目]]：费用类采购科目确定
- [[wiki/mm/sources/SAP MRP物料需求计划]]：MRP 输入、输出、类型与运行方式
- [[wiki/mm/concepts/费用类采购科目确定]]：费用类采购科目确定概念
- [[wiki/mm/concepts/MRP]]：物料需求计划核心概念
- [[wiki/mm/entities/OMSK]]：评估类维护
- [[wiki/mm/entities/OMSF]]：物料组维护
- [[wiki/mm/entities/OMQW]]：物料组默认评估类

## 已整理来源

| 原始资料 | 对应来源页 |
| --- | --- |
| `raw/sd/article/202607/SAP-MM费用类采购通过物料组确定科目_sap费用化采购-CSDN博客.pdf` | [[wiki/mm/sources/SAP-MM费用类采购通过物料组确定科目]] |
| `raw/mm/article/202611/SAP MM 物料需求计划（MRP）与配置图解.md` | [[wiki/mm/sources/SAP MRP物料需求计划]] |

## 当前 raw 状态

`raw/mm/` 当前有 1 个有效原始资料，即 202611 归档的 MRP 剪藏，已建立来源页。

另有 1 份原始 PDF 暂存于 `raw/sd/article/202607/`，但内容归属 MM/FICO，已整理到 MM 来源页。后续新增 MM 原始资料后，继续按 `raw/mm/<type>/<YYYYMM>/` 归档，再整理到 `wiki/mm/sources/`。
