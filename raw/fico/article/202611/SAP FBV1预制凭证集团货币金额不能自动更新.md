---
title: "SAP FBV1预制凭证集团货币金额不能自动更新"
source: "https://zhuanlan.zhihu.com/p/623206277#0"
author:
  - "[[Jane.liu]]"
published:
created: 2026-08-27
description: "问题描述执行FBV2更改预制凭证时，发现集团货币金额和本币金额不一致【sap未使用多货币评估】，本币金额为零，集团货币金额不为零。 形成原因通过Debug发现，集团货币金额不自动根据本币金额计算，是与BSEG-HWMET …"
tags:
  - "clippings"
---
目录

## 问题描述

执行FBV2更改预制凭证时，发现集团货币金额和本币金额不一致【sap未使用多货币评估】，本币金额为零，集团货币金额不为零。

## 形成原因

通过Debug发现，集团货币金额不自动根据本币金额计算，是与BSEG-HWMET = E 有关，如果为E，需要手工输入集团货币值，而前台集团货币金额不允许手工输入，导致金额不能按照正确的金额更正。

![](https://pica.zhimg.com/v2-ab76abdaa0965143c4556c86aca6c0b2_1440w.jpg)

查找SAP相关NOTE，如果输入凭证时使用\*或手工输入了集团货币金额，该字段将赋值为E，链接如下：

[Possible reasons of the (huge) exchange rate differences during clearing - ERP Financials - Support Wiki (sap.com)](https://link.zhihu.com/?target=https%3A//wiki.scn.sap.com/wiki/display/ERPFI/Possible%2Breasons%2Bof%2Bthe%2B%2528huge%2529%2Bexchange%2Brate%2Bdifferences%2Bduring%2Bclearing)

![](https://pic3.zhimg.com/v2-eea64b774cbee72384cd3b5155af16c4_1440w.jpg)

## 解决方法

将集团货币错误的行项目金额置零，回车之后，集团货币自动变为零，然后输入正确的金额即可。

发布于 2023-04-19 17:27・上海

赞同