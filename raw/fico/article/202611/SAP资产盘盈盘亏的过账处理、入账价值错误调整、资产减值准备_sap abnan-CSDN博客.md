---
title: "SAP资产盘盈盘亏的过账处理、入账价值错误调整、资产减值准备_sap abnan-CSDN博客"
source: "https://blog.csdn.net/u011314690/article/details/145147837"
author:
  - "[[saplakes]]"
published: 2025-01-14
created: 2026-10-16
description: "文章浏览阅读3.3k次，点赞11次，收藏22次。本文围绕SAP系统展开，介绍了资产盘盈盘亏处理，如ABNAN盘盈往年资产、ABZON盘盈当年资产、ABAVN盘亏；阐述资产价值入账错误的调账方法，包括价值少和多的情况；还说明了资产减值准备的操作，如启用重估、指定规则等。"
tags:
  - "clippings"
---
## 一、SAP资产盘盈盘亏处理

### 1、ABNAN盘盈 （往年资产） ABZON (当年资产）

下图示例为ABNAN盘盈往年资产  

初始起息日： 注意要选择以前年度 (ABNAN 就是对应往年资产的调整）  
按新准则规定，固定资产盘盈应作为前期差错记入“以前年度损益调整”科目。固定资产盘盈不再计入当期损益，而是作为以前期间的会计差错。  
所以关于盘盈的对应科目是：以前年度损益调整  
盘盈：  
借： 固定资产  
贷： 以前年度损益调整

报批后：  
借： 以前年度损益调整  
贷： 应交税金  
盈余公积  
利润分配-未分配利润  
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/145e9be3e78d4eaba89ff5452298fed9.png)  

### 2、ABAVN盘亏

固定资产盘亏是指对固定资产清查时发现的，固定资产的盘点实物数少于账面应有数的情况。对盘亏固定资产，必须查明原因，并填制“固定资产盘亏报告单”。在报告单内填列固定资产编号、名称、型号、数量、原值、已提折旧、短缺毁损原因等，按照规定程序上报。  
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/4f95cb2e44b54d6b8c8f4b1fff87e671.png)  

---

## 二、资产价值入账错了（价值多了或少了），怎么调账

### 1、价值少了

ABNAN (后资本化)  
ABZU ( 对往年资产增值 ， 调减累计折旧的方式增值）

### 2、价值多了

ABGL (当年资产减值）  
ABGF (当年、往年资产减值）

## 三、资产减值准备

价值重估： ABAW  
在使用ABAW重估之前，要后台配置几点：

### 1、启用重估

资产会计–>特殊评估–>固定资产重估–>重估资产负债表–>确定折旧范围

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/27de2d83d6c042a4996492cf0a0dfc8a.png)

### 2、指定间隔和过账规则

IMG >财务会计（新） >资产会计核算>资产会计(简易实施)>组织结构>指定间隔和过帐规则  
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/5fe05d764aed4741b50ab665f0788d38.png)

### 3、自动会计配置 AO90

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8c2c3e8854dc41368851bdf183bb3c5d.png)

### 4、ABAW

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9372625bdd3a43dbbc39f6811a7acdc0.png)  
  
注意： 此时只是资产凭证，并没有产生FI 凭证。 需要AFAB程序时才产生会计凭证

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/94818646bca144a5ac108471394e8ce4.png)

  
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/20050648779646239345ce2f3aad6fe3.png)