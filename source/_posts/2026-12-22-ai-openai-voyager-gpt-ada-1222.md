---
title: OpenAI 推出 Voyager 计划与 GPT-Ada：前沿模型不再公开发布，改按机构定向开放
date: 2026-12-22 09:00
slug: ai-openai-voyager-gpt-ada-1222
category: ai
tags: [AI热点, OpenAI, GPT-Ada]
description: OpenAI 推 Voyager 计划，向 AMD、Epic Games 等定向开放未发布模型 GPT-Ada；它声称可从零设计 64 位 RISC-V CPU 核，不进 ChatGPT。
---

## 事件概述

当地时间 12 月 21 日，OpenAI 宣布推出 Voyager 计划：向经过筛选的企业和研究机构定向开放尚未公开发布的模型，首个开放的是 GPT-Ada（以 19 世纪数学家、计算机科学先驱 Ada Lovelace 命名）。这和过去「发布会—全量上线」的节奏完全不同——GPT-Ada 不进 ChatGPT，没有公开定价，也没有公众上线时间表。合作伙伴通过 Codex、OpenAI API 或合作方平台调用；另一部分项目由 OpenAI 研究员在内部用仍在研发的模型替伙伴做实验。

## 关键事实

- **访问方式与早期伙伴**：官方列出的早期合作方在多家媒体转述中并不完全一致。澎湃新闻、腾讯新闻提到 AMD、Shopify、Epic Games、Higgsfield、Diode Computers、马自达、Datadog（不同报道各列一部分），高频可确认的名字是 AMD、Shopify、Epic Games。OpenAI 称会把合作中积累的经验用于「尽可能快速且安全地推进向所有人开放的模型」。
- **芯片设计**：按书面规格从零设计 64 位乱序执行 RISC-V CPU 核（RV64GC），用 EDA 工具与官方参考模拟器 Spike 验证，并在仿真环境启动 Linux、通过内存测试。最高推理强度下 90% 的设计通过全部三项测试；合格设计的平均估算指令吞吐量是参考核心的 5 倍（GPT-6.3 Astra 为 2.1 倍，GPT-6.2 Astra 为 1.6 倍）。OpenAI 明确这是仿真与性能估算，不是流片实测。
- **GPU 内核优化**：OpenAI 称 GPT-Ada 改写了底层代码，提升 Kimi K3.1-Pro 在英伟达和 AMD GPU 上的推理效率；同等推理规模下，硬件投入可从 1 亿美元降到最低 2800 万美元（最高降 72%），该结果由 SemiAnalysis 验证。「最低 2800 万」是取决于生成速度要求的上限口径。
- **理论物理**：已参与两篇预印本工作，一篇构建更简洁的 M 理论加速宇宙膨胀模型，一篇提出模拟基本粒子随时间演化、同时避免无关粒子干扰的方法。
- **软件与游戏**：Epic Games 首席运营官称过去几周已用 GPT-Ada 生成数万份可直接用于游戏制作的素材；OpenAI 称其在软件工程案例中产出超过 37.5 万行非空代码与测试、符合性通过率超过 98%。
- **安全定级**：按 OpenAI 的 Preparedness Framework，GPT-Ada 的网络安全能力达到「Critical（严重）」阈值，生物化学与 AI 自我改进能力达到「High（高）」阈值。OpenAI 称已部署迄今最严格的安全措施，并称其与 GPT-6.3 Astra 同级。
- **收费**：OpenAI 总裁布罗克曼表示 Voyager 会收费，条款因用途而异，可能包含收入分成或阶段性目标达成后的奖励。Axios 称 OpenAI 与 Anthropic 都在向选定伙伴出售公众买不到的模型，部分谈判金额达九位数——该说法来自 Axios 转述，未见 OpenAI 确认。
- **同一周的对照片**：Anthropic 发布 Claude Opus 5.6 / Sonnet 5.6，并对涉及大模型预训练研究的请求回退到旧模型。两家不约而同把最强能力收窄成受控供应。

## 影响与解读

**第一，「发布」这件事在变形。** 过去新模型的生命周期是基准公开、API 上线、全网刷屏；Voyager 给出了另一条路径：先以领域白名单进入少数机构的真实工作流，经任务检验后再决定要不要扩大开放。对开发者最直接的影响是：你在 API 上能买到的永远比最前沿晚一代，「等新模型」救不了产品，「可替换的模型层 + 自有评测集」才是资产。

**第二，硬工程数字要按「仿真口径」读。** 5 倍吞吐来自估算，72% 降本是「最低可达、取决于生成速度要求」的上限，90% 通过率限定在最高推理强度。这些数字证明了能力上限，但企业落地还要扣掉人工复核、返工和安全审查成本。真正的证据链是独立团队能否在自家 workload 上复现，而不是官方 demo。

**第三，安全分级越高，外部可审计性越差。** 网络安全拿 Critical、生化拿 High，意味着这类模型不会开放给公众做压力测试。能力越强越不能公开测，供应商说「已通过安全测试」就成了一种外部难以核实的说法。对做模型采购的团队，这应该进入尽调清单：要求提供第三方评估细节，而不只是平台自评。

**第四，创业者的窗口在应用层与行业数据。** 前沿能力越是以定向合作卖给大客户（AMD、Epic、马自达），中小企业越只能拿到「上一代能力 + 自家数据」。把行业 know-how 固化成评测集和工作流，比追着新模型跑更有复利。

## 参考来源

- 澎湃新闻《OpenAI向部分机构开放前沿模型GPT-Ada》：<https://www.thepaper.cn/newsDetail_forward_34759882>
- 澎湃新闻《刚刚！OpenAI发布GPT-Ada：从零造芯片，1亿算力省7200万》：<https://www.thepaper.cn/newsDetail_forward_34758672>
- 腾讯新闻（太平洋科技/财联社）《OpenAI Voyager计划推出，GPT-Ada可以从零设计出一颗CPU了》：<https://news.qq.com/rain/a/20261222A0A6PH00>
- 腾讯新闻《OpenAI 推出 Voyager 计划与 GPT-Ada》：<https://news.qq.com/rain/a/20261222A073N600>
- 每日经济新闻《黄仁勋年终信……OpenAI推出Voyager计划》：<https://www.mrjjxw.com/articles/2026-12-22/4683967.html>
- 钛媒体《Edge AI Daily 早报（12月22日）》：<https://www.tmtpost.com/8248688.html>
