---
module: fico
kind: source
updated: 2026-12-08
source_count: 1
tags: [CO, FI, 架构]
---

# CO内外两本账

## 来源信息
- 来源类型：article（微信公众号剪藏，"50 天掌握 SAP CO+FI 实战"第 8 篇）
- 原始位置：`raw/fico/article/202612/50天掌握SAP 第8篇 CO开张内外两本账.md`
- 原文链接：https://mp.weixin.qq.com/s/caDq_DdVlJJR8eWcHLtlSA
- 语言：中文
- 适用模块：FICO（CO 总体架构，衔接 FI）

## 一句话结论

FI 对外、按会计科目记账、事后记录、受会计准则约束；CO 对内、按成本对象记账、覆盖计划/控制/分析。两者记的是同一笔钱，只是观察角度不同；S/4HANA 中体现在 ACDOCA 同一行，FI 与 CO 天然一致，不再需要月末对账。

## 关键内容

- 对照关系：FI 服务税务、股东、审计，事务码如 `FB50`、`FB60`、`FBL3N`、`FAGL_FCV`；CO 服务管理层、车间、产品经理，事务码如 `KSB1`、`KOB1`、`CK11N`、`KKS2`、`KE30`。
- 同一笔车间电费 3,000 元只录一次：FI 记"制造费用-电费"进利润表；CO 记成本要素"电费"并归集到生产车间，再滚到产品成本。
- CO 六个子模块的流向：成本要素（钱叫什么）→ 成本中心/内部订单（钱花在哪）→ 产品成本控制（沉到产品）→ 获利能力分析（哪个产品/客户赚钱）→ 利润中心（哪个事业部赚钱）。
- 成本对象类型：成本中心、内部订单、生产订单、物料/产品、销售订单、客户/产品组、利润中心、网络/项目。判断口诀"谁花的、花在什么上、要不要再往下摊"。
- CO 三种数据：实际（已发生）、计划（预算/目标）、承诺（已下单未收货）。原文示例：预算 100,000、实际 62,000、承诺 25,000，可用 13,000；只看实际会误判还剩 38,000。
- 三种数据来源：实际来自 `FB60`/`FB50`/`MIGO`/`CO11N`；计划来自 `KP06`/`KP26`；承诺来自 `ME21N`/`ME51N`，收货后承诺转实际。
- ECC 的 CO 用 `COEP`（行项目）、`COSP`（计划合计）、`COSS`（实际合计）、`COBK`（凭证抬头），月末需跑 CO-FI 对账；S/4HANA 用 `ACDOCA`（实际）、`ACDOCP`（计划），FI 与 CO 同源。
- S/4HANA 中损益类科目与初级成本要素合并维护：`FS00` 建科目时在"控制数据"页签勾"创建成本要素"一次完成；ECC 需 `FS00` 加 `KA01` 两次操作。次级成本要素仍需单独创建。
- 控制范围检查：`OKKP` 查看控制范围，`TKA01` 的 `KOKRS`/`WAERS`/`KTOPL`/`LMONA` 须与公司代码货币一致，否则 CO 过不了账。
- 承诺功能需在控制范围层面用 `OKKP` 激活，否则采购订单不产生承诺数据。

## 与现有知识的差异与边界

- "`KATYP` 1=初级、43=次级"不准确：43 只是次级类别之一（作业分配），次级还有 21/31/41/42/50。
- 文中提到的 `ACOCT`/`ACODT` 不是通行表名，S/4HANA 通用日记账相关表为 `ACDOCA`/`ACDOCP` 等，疑为笔误。
- "CO-FI 对账（`KALC`/`F.5D`/`GD13`）"组合存疑：`KALC` 是对账过账程序、`GD13` 是 FI-CO 对账报表，`F.5D` 通常用于 GR/IR 重分类调整，列为对账工具属混用。
- "CO 能预算、FI 不能"表述绝对化：FI 侧也有预算控制、基金管理等功能，只是定位不同。
- 六个子模块的教学取舍：未展开利润中心与 PS 的边界。

## 相关实体

- [[wiki/fico/entities/FS00]]
- [[wiki/fico/entities/KA01]]
- [[wiki/fico/entities/KP06]]
- [[wiki/fico/entities/KP26]]
- [[wiki/fico/entities/KSB1N]]

> 事务码 `OKKP` 目前无实体页，按代码使用。

## 相关概念

- [[wiki/fico/concepts/CO成本控制]]
- [[wiki/fico/concepts/成本中心]]
- [[wiki/fico/concepts/成本要素类别]]
- [[wiki/fico/concepts/成本要素默认成本中心]]
- [[wiki/fico/concepts/CO 分摊分配]]

## 和现有知识的关系

- 为 [[wiki/fico/concepts/CO成本控制]] 补上"FI 与 CO 为什么是两本账"的定位说明。
- 与 [[wiki/fico/concepts/统驭科目]] 互补：一个讲 FI 内部集成，一个讲 FI 与 CO 的分工。
- 明确 S/4HANA 下 ACDOCA 单一行项目带来的变化，是 [[wiki/fico/concepts/财务月结]] 中"CO-FI 对账"是否需要的前提。

## 后续动作

- 在目标 S/4HANA 系统确认 ACDOCA 与 ACDOCP 的实际使用情况。
- 补充控制范围与公司代码货币不一致时的报错样例。
