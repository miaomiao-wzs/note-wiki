---
title: "SAP FICO零基础学习_0046_CO月结详讲5-在制品计算"
source: "https://zhuanlan.zhihu.com/p/299074941"
author:
  - "[[林恩94]]"
published:
created: 2026-12-01
description: "前辈的第46堂课：谢谢大家的喜欢和关注哦~ 该专栏的分享目前只涉及比较简单的FICO知识噢，适合和我一样零基础学习FICO的小伙伴哈，平时公司前辈在给我讲课的过程中，也只会涉及相对基础的内容哦。 今天我们分享CO…"
tags:
  - "clippings"
---
[收录于 · SAP FICO零基础学习](https://www.zhihu.com/column/c_1251089083025313792)

78 人赞同了该文章

前辈的第46堂课：谢谢大家的喜欢和关注哦~

该专栏的分享目前只涉及比较简单的 [FICO](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=FICO&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiJGSUNPIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MTU0NTkwNDgzLCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.ZRBVqDXLlSmkdD8QO63bJbwskKDeijXDqyKtCJ6tBqI&zhida_source=entity) 知识噢，适合和我一样零基础学习FICO的小伙伴哈，平时公司前辈在给我讲课的过程中，也只会涉及相对基础的内容哦。

---

今天我们分享CO月结中的 [在制品计算](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=%E5%9C%A8%E5%88%B6%E5%93%81%E8%AE%A1%E7%AE%97&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiLlnKjliLblk4HorqHnrpciLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNTQ1OTA0ODMsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.XLXt-Buh8hS5JzF20D270DJyWQ08qSLBOPxCpsPST8E&zhida_source=entity) 。财务进行月结时，当月开立的工单有的可能全部做完，有的可能只做了部分，我们需要分别对完工工单和在产品工单进行计算，在月结时做对应的操作处理。

对生产未完成的工单，一般来说工单状态为REL（release）或者PDLV（ [partially](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=partially&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiJwYXJ0aWFsbHkiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNTQ1OTA0ODMsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.vhBaQqSY827IKJqQaYBtxjpM7wOvnmW6aWO25Qz8hnc&zhida_source=entity) delivery）执行在制品计算。这个步骤只计算在制品金额，还不进行过账。后续会在CO88过账。

需要说明的是，我们所说的在制品其实是一个 [差异数](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=%E5%B7%AE%E5%BC%82%E6%95%B0&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiLlt67lvILmlbAiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNTQ1OTA0ODMsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.QdhpfgIePAYFyI_j3g85_ht7XkRiOZ6e0c68Ay5CFnw&zhida_source=entity) ， **在制品=工单投入-工单产出**

**工单投入：工单发料（组件使用实际数量\*标准价）和工时成本（作业类型实际报工数量\*作业类型实际单价）**

**工单产出：工单收货（产出物料实际收货数量\*标准价）**

每月计算在制品后，过账产生的分录将会在工单完结时冲回。

下面我们来看看月结时前台的操作吧，以及举例跟大家详细说明一下其中的逻辑哈~

1. **切换在制品期间 使用事务代码 [KKA0](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=KKA0&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiJLS0EwIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MTU0NTkwNDgzLCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.wysYDpeErEdPIwuScFJ9ZOxY7qrFfHSbUBNKSlop4zA&zhida_source=entity)**
![](https://pic4.zhimg.com/v2-bdc8638b587e3c1b1c0d571910ce87bb_r.jpg)

![](https://pic3.zhimg.com/v2-9c2f131e775760eca398fa7c6f6906bc_r.jpg)

做在制品期间切换这个动作，在生产工单跨期的情况下很有意义。举个例子：

- 例如有一张工单是8月创建的，8月底是在制状态。根据计算当月的在产品=工单投入-工单产出=1000CNY，那么当月我们的在产品转出就1000CNY。

Dr：在产品 1000CNY

Cr：生产成本转出-在产品 1000CNY

- 在9月底，这张工单仍然未完工，那么在计算9月在产品金额时，我们只计算增量的差异，不需要再算8月份的差异啦。那么就需要使用KKA0切换在制品期间，把8月的时间切断，只从9月份起算在产品。同样加入根据计算9月的在产品=9月的工单投入-9月的工单产出=300CNY

Dr：在产品 300CNY

Cr：生产成本转出-在产品 300CNY

当然啦，在产品的金额也可能为负数哦，当生产投入小于生产产出时~

- 在10月份，我们这张工单终于完工啦，那么系统就会把历史的两笔在产品转出的分录自动冲回

Dr：生产成本转出-在产品 1000CNY

Cr：在产品 1000CNY

Dr：生产成本转出-在产品 300CNY

Cr：在产品 300CNY

**2\. 在制品金额计算 使用事务代码 [KKAO](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=KKAO&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiJLS0FPIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MTU0NTkwNDgzLCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.QaJZm5mqAp7NCTeH57aZ-nwmXH1SrwieXPPnNqOdtSM&zhida_source=entity)**

这个步骤只计算不过账噢~

![](https://pic1.zhimg.com/v2-8b30fc4c41504401982b0ad8e6789dfc_r.jpg)

![](https://pica.zhimg.com/v2-eefb72ccce83896431d8badfb3039c6a_r.jpg)

WIP（期间更改）即当月的在制品金额=当期生产订单投入-当期生产订单产出

CO88过账时就是以当期在制品金额进行过账

以上就是系统的操作哈，很简单噢~我们现在在生产机找一个10月的在制工单，计算检查一下当期的在制品金额数据是否正确哈~

1. **使用事务代码FAGLL03找一个10月在制状态的工单，通过“在产品”科目查找一个订单**
![](https://pic3.zhimg.com/v2-7c3bda9e6d7e6f60bcefca4f42095d32_r.jpg)

![](https://pic3.zhimg.com/v2-3747c93f1dec616d1be1e91614b0f5a8_r.jpg)

**2\. FB03输入该工单在制品转出的凭证编号 查看凭证明细**

当然啦 在FAGLL03也可以看到在制品金额哈

![](https://picx.zhimg.com/v2-46e9cead8dc5f23647ba160915a4d081_r.jpg)

根据凭证可以看到，工单108453在10月份的在制金额为10398.17CNY

**在制品金额=工单投入-工单产出=10398.17CNY**

**3\. 查看计算10月份该工单的投入和产出**

工单投入分为两部分，一部分是料，一部分是工时等

**1）料的投入计算 使用 [MB51](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=MB51&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiJNQjUxIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MTU0NTkwNDgzLCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.eWX6SjlklSLrqkE982iNYOiRQRXnn3hhbX79skHFgFw&zhida_source=entity) 查看该工单物料投入**

物料投入=当月物料实际使用数量\*物料标准价格

![](https://picx.zhimg.com/v2-a142c34bb3b983d29e90afc486332879_r.jpg)

![](https://pic4.zhimg.com/v2-9d88bcb261eb574544add91ff16c524d_r.jpg)

**MB51得到工单108453的10月物料投入金额=8422.49CNY**

**2）工时的投入计算 使用 [COOIS](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=COOIS&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiJDT09JUyIsInpoaWRhX3NvdXJjZSI6ImVudGl0eSIsImNvbnRlbnRfaWQiOjE1NDU5MDQ4MywiY29udGVudF90eXBlIjoiQXJ0aWNsZSIsIm1hdGNoX29yZGVyIjoxLCJ6ZF90b2tlbiI6bnVsbH0.qJ8Rp-ikunoILu36nEnauv8FyrjoQ7n-lXsZskSTnsk&zhida_source=entity) 得到实际报工数量 使用KSBT得到实际作业类型单价**

**工时的投入=当月实际报工数量\*当月实际作业类型单价**

![](https://pic2.zhimg.com/v2-b5aa2a6d9e05e27a03fc509ba23ede47_r.jpg)

![](https://pic2.zhimg.com/v2-0bba7acc6e41932c84f7d208ee3bb003_r.jpg)

COOIS得到工单108453的实际报工为：机器时间257MIN，变动制费257MIN，固定制费257MIN

![](https://pic3.zhimg.com/v2-c36e1a0cd6d4805534945ce9a44292ca_r.jpg)

![](https://pic2.zhimg.com/v2-6d83093bf6974ea6d4f6a209945440fb_r.jpg)

KSBT得到10月 [PTH](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=PTH&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiJQVEgiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNTQ1OTA0ODMsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.SjdRlJllOEfIt7KmgTQWSxNLQ7P2FiSxiuPi9ok3TYs&zhida_source=entity) 成本中心的作业类型单价为：机器时间=571.92CNY/1000MIN，变动制费=6145.60CNY/1000MIN，固定制费=969.95CNY/1000MIN

**那么根据COOIS和KSBT的数据，我们计算出工单108453工时的投入为：**

**257\*571.92/1000+257\*6145.60/1000+257\*969.95/1000=1975.67979CNY**

把第一步和第二步加起来我们可以得到该工单10月份的投入：

物料投入=8422.49CNY

工时投入=1975.67979CNY

**工单投入=物料投入+工时投入=8422.49+1975.67979=10398.16979CNY**

**3）工单的产出计算 使用MB51查看该工单的产出**

![](https://pic2.zhimg.com/v2-cf86e74ac6e6e50a9e041bf048ecc3f1_r.jpg)

![](https://pic3.zhimg.com/v2-62250ff31ce97c5447ad44fb09cf0e66_r.jpg)

工单产出=0CNY

**4）计算出在产品金额**

**当月在产品金额=当月工单投入-当月工单产出=10398.16979-0=10398.16979CNY**

这个金额和FAGLL03或者FB03中在产品金额一致喔~

![](https://pic4.zhimg.com/v2-0b35245d7fec4fd48eb6bfed83d89a15_r.jpg)

所以我们的逻辑推算出的在产品金额和系统计算出的在产品金额一致，没有问题噢~

大家也可以下来在你们的 [SAP系统](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=1&q=SAP%E7%B3%BB%E7%BB%9F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiJTQVDns7vnu58iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNTQ1OTA0ODMsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.0Ed2Zp1Riednn1g8kg358niy3nZZBnA1KHHRiSnFKig&zhida_source=entity) 找一张10月份的在制工单，按照当月在产品金额=当月工单投入-当月 [工单](https://zhida.zhihu.com/search?content_id=154590483&content_type=Article&match_order=42&q=%E5%B7%A5%E5%8D%95&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTYzMDIwOTAsInEiOiLlt6XljZUiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoxNTQ1OTA0ODMsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6NDIsInpkX3Rva2VuIjpudWxsfQ.OaZU3_gh8Q37C9QthXcYgPiyCI6Q_owhUVDdJpoCrMI&zhida_source=entity) 产出这个逻辑去计算一下，看看计算出来的结果和系统的结果是否一致哈~

今天的分享就到这里啦，若有问题还请指正~

**愿你每日开心，每日生长~**

发布于 2020-11-18 17:01

赞同 78