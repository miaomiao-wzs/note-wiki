---
title: "SAP离散制造与流程制造的对象世界究竟哪里不同"
source: "https://mp.weixin.qq.com/s/oLJoSC1PPLXgaIsL4F23gg"
author:
  - "[[白中堂]]"
published:
created: 2026-09-01
description: "离散制造先天站在“独立单位”的世界里，流程制造先天站在“批次过程”的世界里。"
tags:
  - "clippings"
---
白中堂 白中堂 *2026年9月1日 07:03*

很多顾问第一次同时接触 SAP 的离散制造和流程制造，最容易产生一个误解：  
无非都是生产，只是一个叫 **Production Order** ，一个叫 **Process Order** ，本质上差不多。

[\[谈个对象\]聊聊SAP生产订单](https://mp.weixin.qq.com/s?__biz=MzI1NjQ2NTc3MA==&mid=2247485923&idx=1&sn=44e3dbec78999443969f6cd0ce25323a&scene=21#wechat_redirect)

[\[谈个对象\]聊聊 SAP Process Order 流程订单](https://mp.weixin.qq.com/s?__biz=MzI1NjQ2NTc3MA==&mid=2247494669&idx=3&sn=6edf69817f771a42f8fcb7a99945582f&scene=21#wechat_redirect)

这个判断表面上很省事，实际上会把最关键的差异全部抹平。因为 SAP 把这两类制造分开，并不是为了给行业贴标签，而是因为它们管理的“现实对象”根本不同。

离散制造处理的是 **作为独立单位存在的产品** ；而流程制造PP-PI 则被定义为面向 **批次型流程制造** 的集成计划工具，主要服务于化工、制药、食品饮料等行业。也就是说，离散制造先天面对的是“件”的世界，流程制造面对的是“批次运行”的世界。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/GrBkQ72HDZibicYg3XjSAC0uOVeFNMUwspJbV0SWLWWpoPZ98agS1YUOfRGOxibqDHbnHXxl23bZ5QNTmXxunTRH7SBLHOEAibsAtIgGD4WulEg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)

真正值得追问的，不是两个订单类型有哪些字段差异，而是：  
**为什么同样叫制造，SAP 却必须用两套不同语言去描述它。**

离散制造和流程制造并不是“同一件事的两种界面”，而是两种不同的对象观。前者更像把独立单元组织起来，后者更像把一段受控变化组织起来。

**Production Order** 是在预定义时间内生产某个特定数量的物料，并包含执行生产所需的信息；而 **Process Order** 则被定义为在特定日期生产特定数量的物料或服务，支持资源计划、过程订单管理控制。两者都叫订单，但背后承载的世界已经不一样了。

## 一、离散制造管理的是“独立单位”，流程制造管理的是“受控过程”

离散制造最自然的对象，是一个可以被拆解、装配、搬运、计数的独立单位。无论它是一台设备、一辆车、一个模块，还是一件成品，它首先都以“单独单位”的方式存在。

SAP 对离散制造的表述正是“producing distinct products as separate units”。它点出了离散制造对象世界的根：产品先天就是一个可被分件、分层、分工序管理的实体。

![图片](https://mmbiz.qpic.cn/mmbiz_png/GrBkQ72HDZicoGY759ezJKT4icsSnolhyEbATZVzMGTDUXFos6Taj403nalM6aDJJx2O2UpubsgozgcG3jHrrM3KJRDicxU0d6GtvLtroy4aIU/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=1)

流程制造则完全不同。  
在流程工业里，企业真正管理的并不是一个个独立零件，而是一段原料在设备中发生的连续变化：混合、升温、保温、反应、过滤、转移、灌装，最终形成某个批次结果。

**Master Recipe** 描述的是企业特定的过程，不对应某一张具体订单；它既用于产品制造，也可以用于描述 clean-out 或 changeover，并且是 **Process Order** 和产品成本计算的基础。

换句话说，流程制造在 SAP 里首先不是“产品被制造出来”，而是“一个过程被定义、被计划、被执行”。

![图片](https://mmbiz.qpic.cn/mmbiz_png/GrBkQ72HDZicXV42fnOq3BIGC3PrcZOkicm2IZwMpRysFjESgFRDZoYgB27ZpgibGLic5iaibhOq256Pg8W5GSiaK0kqEfmPYiaSBXQTSHeOcphtbC4/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=2)

这就是两者最深的差别。  
离散制造里，过程服务于产品；  
流程制造里，产品更像过程的结果。

因此，离散制造的系统重点天然会落在物料结构、工序和装配逻辑上；流程制造的系统重点则会自然落到配方、批次、阶段、资源和过程参数上。这不是系统偏好，而是对象世界决定的方法选择。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/GrBkQ72HDZickemPxU22FrfVnQEicZOBBiahUtW4cEJkMgd3wqJFHJ5kwhPnC0mes42HW5RksX2n2GOwGMU47ebWJ6icSpWAHiboQKQkcom9fWyU/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=3)

## 二、为什么离散制造更容易以 BOM 和 Routing 为中心

在离散制造里，产品作为独立单位存在，就意味着系统最容易围绕“它由什么组成、它怎么被装起来”来建模。

Production Order 的定义也很符合这种思路：它定义了要生产什么物料、在哪里生产、需要哪些操作，以及在什么日期生产；它包含执行生产所需的信息。这里最核心的几个词是 material、operations、location、time它们共同构成了一个典型的装配与工序世界。

![图片](https://mmbiz.qpic.cn/mmbiz_png/GrBkQ72HDZibFhobo3cwt9mSXRjIHbLhUOibYpGk3g23M5gBiaCQurSgmJTzL7hbrHjCcZiagZf4rTiao8BSJG0CUu0iahQ9fEak1mc5ic15ppDH5Q/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=4)

因此，在离散制造里，BOM 与 Routing 天然处在中心位置。  
BOM 负责回答“这个独立单位由哪些部件组成”；  
Routing 负责回答“这些部件通过哪些工序被组织成最终单位”。

它天然适合一个“先有部件，再有装配路径”的世界。

![图片](https://mmbiz.qpic.cn/mmbiz_png/GrBkQ72HDZibthAPZ5EvtibsgLE0iaR35lobtibytUvSaKibUch9rCQibWHBCvtpwicunxp0vibXEn4wTo4WTmxbqZHboUZuzHMMbsGW7lLTSJLoEoU/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=5)

离散制造更容易让人产生一种直觉：订单就是执行单，工艺就是工序说明，系统的工作就是把装配活动组织起来。这个直觉在离散世界里通常成立，因为对象本身足够稳定、足够离散，系统只要围绕“单位”展开即可。

## 三、为什么流程制造必须以 Recipe、Batch 和 Process Order 为中心

流程制造的问题在于，它很难用“由哪些零件组成、经过哪些工序组装”来描述。  
因为在很多流程行业里，真正被管理的对象不是“件”，而是“这批东西在某个过程中变成了什么”。它提供一个面向 **批次型流程制造** 的集成计划工具。

而 **Process Order** 则描述了在一次生产运行中对某批材料的生产，并包含过程计划中指定的全部信息。流程制造的核心不是装配结构，而是一次批次运行。

![图片](https://mmbiz.qpic.cn/mmbiz_png/GrBkQ72HDZicYFSN5D3g1jZibaoGib0sUypRXqhnbGuC9WtPemnkIX026WBZBvwAvLROMG8EkAJuAicac75RGGz90UVQJeJ3aktFRaPRrfemRk0/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=6)

因此，流程制造天然需要三类中心对象。  
第一类是 **Master Recipe** ，因为企业必须先定义“这个过程应该怎样被执行”；  
第二类是 **Batch** ，因为流程工业必须区分“哪一批东西是谁”；  
第三类是 **Process Order** ，因为系统必须把某一次具体运行变成一个正式对象。

SAP还提供了 **WIP Batch** ，用来记录材料在制造过程中的属性，并把输入批次和收货批次连接起来。这意味着流程制造不仅在结果端管理批次身份，还在过程进行中管理批次身份。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/GrBkQ72HDZ9xGxKnk7QWastEpF4eQYR1WicPbCt7GibKnkeydLFViabOXJgQ0aaWwjyh6vQUurxt7NibnbueiaChZO3lCnXnGibmDq4oo7bL5FGbs/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)

在流程制造里，订单不是简单复制主数据，而是把一个标准过程实例化成一场具体运行。Process Order 的定义里把 resource planning、order management control都写进去，正是因为它面对的不再是“把一个独立单位做出来”，而是“让一段真实过程在时间、资源、质量和成本上都被系统托住”。

## 四、“件”的世界与“批”的世界，决定了系统必须说两种语言

如果把离散制造和流程制造真正拉开，你会发现它们的差异不是模块功能数量，而是“系统到底在替企业识别什么”。

在离散制造里，系统首先识别的是 **独立单位** 。  
一个产品是一个单位，一个部件是一个单位，一道工序服务于这个单位的形成。  
所以系统语言会自然偏向结构、装配、工序、位置和数量。Discrete Manufacturing 和 Production Order 的定义都清楚落在这条线上。

![图片](https://mmbiz.qpic.cn/mmbiz_png/GrBkQ72HDZickVh7m2t6sa0U42QAs6XeQYicB8VFdUWgZVTqTibucADnV71A6JMibNV7n4PicXnvKjC6DtCpqI4wgplTGvOdGCB7Y6h2LBTQbJVE/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=10)

在流程制造里，系统首先识别的是 **批次运行** 。

一批原料在某个工艺中经历变化，阶段之间有顺序，资源之间有占用，过程节点会产出样品、结果和状态，最后形成某批收货。  
所以系统语言自然会偏向配方、批次、阶段、资源、过程事件和成本归集。SAP 对 PP-PI、Master Recipe、Process Order、WIP Batch 的定义共同说明了这一点。

![图片](https://mmbiz.qpic.cn/mmbiz_png/GrBkQ72HDZicS1TlqsJnUciawKIbQYibMROzaoM5XCfUTyk3E5JnlgJTQCgNofz6fcYg2eHLt9cGfmtmN6ibj3ibf23YqgBrCemTHEBDL3nOcJQA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)

企业面对的是两种完全不同的现实世界：  
一个世界里，产品先天是“独立单位”；  
另一个世界里，产品更像“过程结果”。

如果系统还坚持用同一种对象框架去描述它们，企业看到的就只会是一堆勉强能用、但永远解释不清的订单和主数据。

## 五、真正的分水岭，不是订单名称，而是“工艺在系统里扮演什么角色”

很多人习惯从订单名字去区分两类制造：  
一个叫 Production Order，一个叫 Process Order。  
但真正的分水岭，其实不在订单，而在 **工艺** 。

在离散制造里，工艺更多像“把部件组织起来的方法”；  
在流程制造里，工艺本身就是系统的中心对象。

Master Recipe描述的是企业特定过程，不针对某一张订单，而且还是成本基础。在流程制造里，工艺不是执行说明，而是经营能力本身。反过来看，Production Order 的定义更像“执行容器”：它把要生产的物料、地点、时间、操作和成本规则组织起来，但并没有把“工艺作为独立主对象”的意味强调到 Master Recipe 那样的程度。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/GrBkQ72HDZicEkhGvPM4MA0VUlpP6LJTVn00cYBib5Utibvcb2eibuzSCEEI24ia9J2aic3FichNVmibvMGRpmJlb2381hJhFaC0uNDgNbJpicXzEDo8/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=10)

这会带来非常现实的影响。  
离散制造项目往往更容易从订单与执行切入，因为产品和工艺的结构边界比较稳定；  
流程制造项目则更必须先把 Recipe、Batch、Version、资源这些“工艺现实”立住，否则后面的订单只会变成一张会计和物流单。

![图片](https://mmbiz.qpic.cn/mmbiz_png/GrBkQ72HDZibg2IMQ0kAggpsSDGVp4rc99ugGIOV3TICFUSD9Awl5KFKxhIErZ0bKbesmRiarRgWecoQ3XOMYqzKOdh3PGhoJv6wzWHEkOFV4/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=11)

SAP 之所以在流程制造侧把 Master Recipe、Process Order、PP-PI 这些对象定义得如此鲜明，本质上就是在把工艺从“说明书”提升为“主对象”。

## 六、从这套对象差异出发，后面的执行、质量和成本必然都会不同

只要对象世界不同，后面的执行方式、质量嵌入方式和成本逻辑就不可能相同。  
这也是为什么 SAP 不只是在制造模块里放了两个订单对象，而是在后续整条链上都延续了这套差异。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/GrBkQ72HDZiblQlIgcVaafvU1YnqjHKT3JsRjiaiaiao1zsXntFBcfoI9waCzcZCDztibj2KRWadSqGkBbtA8BZ7kQ3ZNicAcickSY9iaWGCwoGHsyM/640?wx_fmt=png&from=appmsg&watermark=1#imgIndex=12)

系统面对的是独立单位，它更容易围绕工序和完工来组织执行；  
系统面对的是批次运行，它就必须围绕阶段、过程反馈、批次身份和质量事件来组织执行。

系统面对的是独立单位，它的成本解释更容易回到“这一件或这一单做了什么”；  
系统面对的是批次运行，它的成本解释往往必须同时考虑收率、过程损失、联产品、副产品、偏差和批次波动。

**SAP 之所以必须用两套制造语言，不是因为行业叫法不同，而是因为它面对的是两种不同的对象世界。**

离散制造先天站在“独立单位”的世界里，流程制造先天站在“批次过程”的世界里。  
后面所有关于执行控制、质量追溯、成本结算和项目打法的差异，都是从这里往外长出来的。

生产管理 · 目录