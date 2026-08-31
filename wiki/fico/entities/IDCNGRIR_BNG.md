---
module: fico
kind: entity
updated: 2026-08-20
source_count: 1
tags: []
---

# IDCNGRIR_BNG

## 定义
`IDCNGRIR_BNG` 是 SAP 中国本地化报表事务码，描述为"已开票但未交货的交易"。

## 作用
- 查看已做发票校验但仓库尚未收货的明细清单。
- 适用岗位：应付会计。
- 业务含义：Billed Not Goods Received（已开票未收货）。

## 业务场景

```text
BNG：来了票，没收货 → 在途物资
```

- 供应商已开具发票并完成发票校验（MIRO）
- 但仓库尚未执行收货操作（MIGO/MB01）
- 报表用于追踪在途物资，避免重复付款或虚增库存

## 与 F.19 的关系

F.19 GR/IR 重分类时：
- BNG 余额 → 调整到**在途物资**（借方）

## 与 IDCNGRIR_GNB 的区别

| 报表 | 描述 | 含义 | 重分类方向 |
|------|------|------|-----------|
| `IDCNGRIR_GNB` | 已交货但未开票 | 收了货，没来票 | 应付暂估（贷方） |
| `IDCNGRIR_BNG` | 已开票但未交货 | 来了票，没收货 | 在途物资（借方） |

## 相关对象
- [[wiki/fico/entities/IDCNGRIR_GNB]]
- [[wiki/fico/entities/F.19]]
- [[wiki/fico/entities/MIRO]]

## 相关概念
- [[wiki/fico/concepts/GRIR重分类]]
- [[wiki/fico/concepts/应付暂估]]

## 参考来源
- [[wiki/fico/sources/事务代码清单]]
