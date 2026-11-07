---
title: 第2部分：关于项目适用范围的注意事项
description: 了解AEM Screens中的内容策略、I/O层、资源类型和受众分段。 了解日常部件、业务运营要求和站点准备注意事项。
contentOwner: jsyal
content-type: reference
topic-tags: digital-signage-networks-basics
products: SG_EXPERIENCEMANAGER/6.5/SCREENS
docset: aem65
feature: Overview
role: User, Developer
level: Beginner
exl-id: 7814ee96-9220-45b6-b56e-b48a9da9a319
TQID: 'https://experienceleague.adobe.com/KlRNE9SBHb1VaJJX2noHY-qzGoEOqFLKD22L3vDJ1K8'
product_v2:
  - id: a27b4747-2f72-4fb7-9936-be5d11dd2c4a
    internal-label: Experience Manager Screens
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ae478996-b206-4712-9b0c-dc78a2644453
    internal-label: Integrations
  - id: f18e6c98-d21a-4444-b84b-f327ce464de4
    internal-label: Integrations
  - id: b844878e-e10f-4719-b9dc-dd9b362335de
    internal-label: Configuration and administration
subfeature_v2:
  - id: d60b52d2-425a-4695-8bae-976f27c4fef5
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: fc314d1d-7cb9-4a38-8dbd-8f9b6478f40d
    internal-label: Content strategy
  - id: ff2b9b37-92e0-45fc-b853-379d44c08c89
    internal-label: Audience segmentation
source-git-commit: 6da8abce615318ac06ac4f2cf1c8c4576a3818dc
workflow-type: tm+mt
source-wordcount: '704'
ht-degree: 0%
---
# 第2部分：关于项目适用范围的注意事项 {#part-considerations-as-projects-are-scoped}

>[!IMPORTANT]
>此内容对AEM on-premise/AMS（AEM 6.5LTS和AEM 6.5）有效。 有关AEM as a Cloud Service Screens的内容，请参阅[AEM as a Cloud Service指南](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/screens-as-cloud-service/overview/introduction)。

本页重点介绍一个由5部分组成的系列中的第2部分，该系列旨在帮助团队成员更好地了解成功开发AEM Screens部署的售前环节。

## 概述 {#overview}

以下教程介绍了在项目发现期间必须识别的元素。 报告还涵盖了利益攸关方为评估项目所作的投入，以及为适当设计所做的必要准备。

成功部署所需的数字标牌计划的主要组件包括：

* 内容策略
* 业务运营要求
* IT和网络环境发现
* 音频 — 视频要求
* 设备规格
* 站点就绪性

>[!NOTE]
>
>定义内容策略，考虑应用程序如何使用软件、硬件和连接资源来成功实现预期价值。

## 数字标牌中的项目注意事项摘要 {#summary-of-project-considerations-in-a-digital-signage}

在开发内容策略时，需要考虑多种因素，包括I/O层、资产类型、受众细分和时段计划要求。

### I/O层 {#i-o-layers}

I/O基于感测受众邻近度驱动有条件地播放内容。 例如，当传感器检测到接近时，内容播放可以从“吸引”或被动内容转变为“参与”或交互式播放。 在需要基于人口统计提供内容的应用程序中，此功能特别有用。

### 内容资产类型 {#content-asset-types}

为了帮助您了解关于内容Assets的最终客户端意图，请考虑以下几点：

* 内容是从平面广告、电视广告还是Web广告活动中重新调整而来？
* 内容是包含静态图像还是包含动态馈送组件的模板？
* 动画是否以视频或HTML程序播放？
* 是否有来自内容订阅服务、社交媒体、RSS聚合服务或API调用的第三方集成？
* 图像分辨率要求是什么？
* 屏幕是标准的16:9宽高比还是自定义的？ 纵向还是横向？
* 是否需要多屏幕视频墙？ 如果是，有哪些配置？
* 内容是否与运营或广告收入挂钩，需要故障转移策略以防止停机？

### 受众分段，时段 {#audience-segmentation-day-parts}

登记时段策略可允许最终客户对其内容进行分段。 它有助于在适当的时间将消息定向到适当的受众。 此功能对于Advertising或零售网络尤其有效，在这些网络中，许多内容参与者构成了整个播放列表。

### 业务运营要求 {#business-operations-requirements}

在内容战略对话中，业务运营也非常重要。 将最终客户的支持需求正规化有助于在部署后管理期望，确保支持工作得到适当衡量。

### 音频 — 视频要求 {#a-v-requirements}

安装方案还需要定义，设备维护中有关设备访问的考虑事项也需要定义。 这不仅影响初始安装人力和设备建议，还决定持续的服务和支持需求。

### 站点就绪性 {#site-readiness}

售前流程的最后一步是确定现场准备情况。 可以通过现场勘测记录站点、项目和进度详细信息，促进准备工作。 现场准备实际上是在安装之前捕获地点的当前状态，在技术人员到达之前，调出客户必须准备或计划解决的任何项目。 通常，此核对表包括电源、数据、家具拆除和除尘等项目。

## 第2部分：关于项目作用域考量的视频教程 {#part-video-tutorial-on-considerations-as-projects-are-scoped}

按照以下教程了解内容策略、I/O层、资产类型和受众分段。 了解日常工作、业务运营要求和现场准备注意事项。

### 关于项目适用范围的注意事项

>[!VIDEO](https://video.tv.adobe.com/v/3507225?captions=chi_hans)

*了解内容策略、I/O层、资产类型和受众分段。 阅读日部件、业务运营要求和站点准备情况注意事项。*

## 下一步 {#the-next-step}

了解在项目发现过程中确定的元素以及利益相关者为评估项目并准备适当设计而提供的意见。 了解总体项目计划中涉及的关键术语。 这些术语包括项目周期、围绕硬件测试的操作、概念验证、试点和推广。

导航到&#x200B;**[测试、POC、试点和转出](testing-pocs-pilots-rollouts.md)**&#x200B;以了解更多详细信息。

