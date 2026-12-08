---
module: fico
kind: source
updated: 2026-11-23
source_count: 1
tags: []
---

# SAP FICO 财务业务常见问题

## 来源信息
- 来源类型：article（微信公众号剪藏）
- 原始位置：`raw/fico/article/202611/SAP FICO财务业务常见问题.md`
- 原文链接：https://mp.weixin.qq.com/s/5TWI1Ul4YZ7pDnIlXoCdbg
- 语言：中文
- 适用模块：FICO，涉及 MM、SD、AA、CO、ML

## 一句话结论

这篇资料用问答形式覆盖 FI/CO 分工、统驭科目、三向匹配、预付款、收款清账、票据、资产、成本中心、分摊分配、产品成本核算、物料账、月结年结和模块集成等常见问题，适合作为 FICO 面试和业务入门的提纲，但部分表述经过简化，不能直接当作系统配置结论。

## 关键内容

- FI 面向外部财务会计，CO 面向内部管理会计。
- 统驭科目挂在客户/供应商主数据，明细账与总账通过业务单据自动过账保持一致。
- 科目表分为运营科目表、集团科目表和国家科目表。
- 三向匹配指采购订单、收货物料凭证和供应商发票在数量、单价、金额上比对，在 `MIRO` 完成校验。
- 预付款流程：`F-48` 录入预付账款，`MIRO` 录入发票，`F-54` 清账，尾款通过 `F110` 支付。
- 客户收款：全额用 `F-28` 参照发票清账；部分收款先挂未清项，收到尾款再清。
- 应收票据：`F-36` 录入，`F-20` 到期托收，`F-40` 背书转让。
- 资产：`MIRO` 带资产号入账，`AIAB` 结算在建工程，`AIBU` 转固，`AFAB` 计提折旧，`ABAON` 报废。
- 成本中心用于长期部门费用，内部订单用于专项临时费用。
- 分配只结转金额并保留原费用科目；分摊转入次级成本要素，接收方看到打包后的总费用。
- 产品成本核算链路：`KP26` 维护作业价格，生产领料和报工归集成本，`KSII` 分摊制造费用，`KKS2` 计算在制品，`KO88` 结算。
- 初级成本要素对应 FI 总账科目；次级成本要素只在 CO 内部流转。
- 物料账用标准价计价时，月末把采购差异、运费、关税分摊到消耗和期末库存，计算实际成本。
- 月结顺序：MM 关账和发票校验、AA 折旧、CO 分摊与结算、AR/AP 清账、ML 结账、FI 关账出表。
- 年结用 `FAGLGVTR` 结转资产负债科目余额，损益科目结转到本年利润。
- MM 收货 `101` 通过 `OBYC` 自动记账，`BSX` 库存科目借方，`WRX` 采购暂估贷方。
- 采购发票金额大于订单且物料已消耗时，差额计入当期成本费用；未消耗则增加库存价值。
- 货到票未到时，月末 `MR11` 计提暂估，次月初自动冲回，收到发票后 `MIRO` 入账。

## 相关实体

- [[wiki/fico/entities/MIRO]]
- [[wiki/fico/entities/MR11]]
- [[wiki/fico/entities/AFAB]]
- [[wiki/fico/entities/AIAB]]
- [[wiki/fico/entities/AIBU]]
- [[wiki/fico/entities/KP26]]
- [[wiki/fico/entities/KSII]]
- [[wiki/fico/entities/KKS2]]
- [[wiki/fico/entities/KO88]]
- [[wiki/fico/entities/FAGLGVTR]]

## 相关概念

- [[wiki/fico/concepts/统驭科目]]
- [[wiki/fico/concepts/会计科目主数据]]
- [[wiki/fico/concepts/客户收款]]
- [[wiki/fico/concepts/供应商付款]]
- [[wiki/fico/concepts/发票校验]]
- [[wiki/fico/concepts/资产减值准备]]
- [[wiki/fico/concepts/成本中心]]
- [[wiki/fico/concepts/CO 分摊分配]]
- [[wiki/fico/concepts/作业价格]]
- [[wiki/fico/concepts/物料实际成本]]
- [[wiki/fico/concepts/财务月结]]
- [[wiki/fico/concepts/财务年结]]
- [[wiki/fico/concepts/应付暂估]]

## 和现有知识的关系

- 本文是概览型问答，多数结论与现有 wiki 一致，可作为 FICO 入门索引。
- 两处需要标记差异：
  - 文中写 SD 发货过账“借主营业务成本、贷库存商品”。现有 SD 资料和 [[wiki/fico/concepts/POD]] 记录的是发货时借发出商品、贷库存商品，POD 后再结转主营业务成本。差异取决于科目确定配置和是否启用 POD，不能直接覆盖既有结论。
  - 文中写 `KKS2` 计算在制品。生产订单差异资料和现有月结资料把 `KKAO` 用于在制品、`KKS2`/`KKS1` 用于差异计算。此处按 `KKAO` 算在制品、`KKS2` 算差异理解，实际顺序需按系统方案确认。
- 文中“统驭科目不能直接在 `F-02` 手工做账”是简化表述。特殊总账、直接往来记账等场景需按科目类型和字段状态判断。

## 后续动作

- 将本文作为 FICO 常见问题入口，后续按主题拆分到对应概念页，不把整篇问答复制进单个综合页。
- 对 SD 发货科目和 WIP/差异事务码两处差异，需在目标系统按配置和凭证样例核实。
