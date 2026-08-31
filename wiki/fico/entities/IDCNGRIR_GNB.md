---
module: fico
kind: entity
updated: 2026-08-20
source_count: 1
tags: []
---

# IDCNGRIR_GNB

## 定义
`IDCNGRIR_GNB` 是 SAP 中国本地化报表事务码，描述为”已交货但未开票的交易的收货”。

## 作用
- 查看已收货未发票校验的明细清单（最好先做完 F.13 后查看）。
- 适用岗位：应付会计。
- 业务含义：Goods Received Not Billed（已收货未开票）。
- 备注：暂估清单。

## 业务场景

```text
GNB：收了货，没来票 → 暂估应付
```

- 仓库已完成收货操作（MIGO/MB01）
- 但供应商尚未开具发票，或发票未完成校验（MIRO）
- 报表用于追踪暂估应付，确保及时完成发票校验

## 与 F.13 / F.19 的关系

- **F.13 自动清账**：清理 GNB 中已匹配的项目（收货+发票都已完成但未清账）
- **F.19 GR/IR 重分类**：GNB 余额 → 调整到**应付暂估**（贷方）

## 与 IDCNGRIR_BNG 的区别

| 报表 | 描述 | 含义 | 重分类方向 |
|------|------|------|-----------|
| `IDCNGRIR_GNB` | 已交货但未开票 | 收了货，没来票 | 应付暂估（贷方） |
| `IDCNGRIR_BNG` | 已开票但未交货 | 来了票，没收货 | 在途物资（借方） |

## 相关对象
- [[wiki/fico/entities/IDCNGRIR_BNG]]
- [[wiki/fico/entities/F.13]]
- [[wiki/fico/entities/F.19]]

## 相关概念
- [[wiki/fico/concepts/GRIR重分类]]
- [[wiki/fico/concepts/GRIR 自动清账]]
- [[wiki/fico/concepts/应付暂估]]

## 参考来源
- [[wiki/fico/sources/事务代码清单]]
