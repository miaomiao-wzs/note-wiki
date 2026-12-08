---
module: shared
kind: source
updated: 2026-11-23
source_count: 91
tags: []
---

# raw 资料总清单

本页记录整个 `raw/` 目录的有效原始资料整理状态，用于判断当前是否还有未整理资料。

## 统计口径

计入有效原始资料：
- Markdown：`.md`
- Word：`.docx`
- PDF：`.pdf`
- Excel：`.xlsx`

不计入有效原始资料：
- `.gitkeep`：目录占位文件
- `.DS_Store`：macOS 系统文件
- `~$` 开头文件：Office 临时锁文件
- `raw/assets/` 下图片：raw Markdown 附件资源，不单独整理成来源页
- `raw/Clippings/`：剪藏暂存目录；本轮已将其中 Markdown 资料全部迁移到对应模块目录，不重复计入合计

## 总体状态

| 模块 / 目录 | 有效原始资料 | 当前整理状态 | 对应清单 |
| --- | ---: | --- | --- |
| `raw/fico/` | 83 | 已完成本轮整理；202611 新增 6 篇剪藏已建立来源页；202612 新增 20 篇 Markdown 与 1 个 Excel 已建立来源页；其中 1 份 FS15/FS16 Markdown 资料近重复，暂保留未重复整理 | [[wiki/fico/sources/raw资料清单]] |
| `raw/accounting/` | 6 | 两份 2022 年教材原始 PDF 均已移除，但来源页保留历史知识内容；其余资料已归档，网络教育/实务参考标记 `unknown`；既有财政部令第33号双 raw 形态仍只计 1 个规范主题 | [[wiki/accounting/sources/raw资料清单]] |
| `raw/abap/` | 1 | 已新增 SAP 系统架构白皮书来源页；性能与版本断言待核验 | [[wiki/abap/sources/raw资料清单]] |
| `raw/sd/` | 19 | 已完成本轮整理；202611 新增换货和跨月配比来源页 | [[wiki/sd/sources/raw资料清单]] |
| `raw/shared/` | 1 | 已建立跨模块项目集成测试来源页；流程图归档至 `raw/assets/` | [[wiki/shared/sources/raw资料清单]] |
| `raw/mm/` | 1 | 202611 新增 MRP 剪藏来源页；另有 1 份跨模块 PDF 来源页 | [[wiki/mm/sources/raw资料清单]] |
| `raw/pp/` | 1 | 202611 新增离散制造与流程制造剪藏来源页 | [[wiki/pp/sources/raw资料清单]] |
| `raw/qm/` | 0 | 暂无有效原始资料 | 暂无 |
| `raw/assets/` | 0 | 附件目录，不作为来源页整理 | 暂无 |
| `raw/Clippings/` | 0 | 暂存目录已清空；2026-12-08 将 20 篇 Markdown 与 1 个 Excel 迁移到 FICO 202612 目录，重复的 1 篇已删除 | 暂无 |
| 合计 | 112 个物理文件 | 当前模块化 raw 有效原始资料已完成本轮整理；两份 2022 年教材原始 PDF 已移除但来源页保留；accounting 的财政部令第33号保留网页摘录与官网复制全文两种 raw 形态但只计 1 个规范主题；FICO 重复资料和网络文章待核验边界均已标注 | 见各模块清单 |

说明：`raw/Clippings/` 当前无有效资料文件；202611 的 11 篇剪藏已分别迁移到 FICO、SD、MM、PP 和 accounting 模块；202612 的 20 篇 Markdown 与 1 个 Excel 已迁移到 FICO 模块。按知识库口径计入模块合计。

## shared

`raw/shared/` 当前有 1 个有效 Markdown 原始资料，已建立跨模块来源页：[[wiki/shared/sources/SAP项目集成测试业务流程与事务码]]。

## FICO

`raw/fico/` 当前物理有效原始资料共 83 个，已整理到 `wiki/fico/`：

- Markdown：55 个物理文件，其中 1 份 FS15/FS16 资料近重复；202611 新增 6 篇、202612 新增 20 篇剪藏均已建立来源页
- Word：19 个
- PDF：7 个
- Excel：2 个

详见：[[wiki/fico/sources/raw资料清单]]

## ABAP

`raw/abap/` 当前 1 个有效 Markdown 原始资料，已建立来源页并完成归档。

## SD

`raw/sd/` 当前有效原始资料共 19 个，已整理到 `wiki/sd/` 或按内容归属整理到对应模块：

- Markdown：16 个
- PDF：3 个

其中 `SAP FICO物料价格控制_sap s+3 v+2.pdf` 内容偏 FICO/MM，来源页为 [[wiki/fico/sources/SAP FICO物料价格控制]]；`SAP-MM费用类采购通过物料组确定科目_sap费用化采购-CSDN博客.pdf` 内容偏 MM/FICO，来源页为 [[wiki/mm/sources/SAP-MM费用类采购通过物料组确定科目]]。

详见：[[wiki/sd/sources/raw资料清单]]

## MM

`raw/mm/` 当前有 1 个有效原始资料，即 202611 归档的 MRP 剪藏，已建立来源页 [[wiki/mm/sources/SAP MRP物料需求计划]]。

另有 1 份从 `raw/sd/article/202607/` 识别出的 MM/FICO 跨模块 PDF，已建立 MM 来源页：[[wiki/mm/sources/SAP-MM费用类采购通过物料组确定科目]]。

## PP

`raw/pp/` 当前有 1 个有效原始资料，即 202611 归档的离散制造与流程制造剪藏，已建立来源页 [[wiki/pp/sources/离散制造与流程制造的对象差异]]。

## QM

`raw/qm/` 当前只有占位目录，暂无有效原始资料。

## 附件目录

`raw/assets/` 当前存放 raw Markdown 实际引用过的图片附件，包含早期 raw Markdown 图片、项目结转截图、剪藏资料图片，以及本轮新增 SD/FICO Markdown 图片。

这些图片是原始资料附件，不单独整理成知识来源页。

## 当前结论

截至 2026-11-23，`raw/` 下按当前物理文件口径的模块化有效原始资料为 91 个；其中 FICO 62、accounting 6、ABAP 1、SD 19、shared 1、MM 1、PP 1。`raw/Clippings/` 当前无有效资料文件，18 张流程图作为 shared 测试文档附件归档于 `raw/assets/`。
