---
title: 谷歌发布 Gemini Helium：评分追平 Claude Opus 5.5，单任务成本约为三分之一
date: 2026-12-21 09:00
slug: ai-gemini-helium-efficiency-1221
category: ai
tags: [AI热点, Google-DeepMind, Gemini]
description: 谷歌新模型 Gemini Helium 综合智能 55 分追平 Claude Opus 5.5，靠少输出 40% Token 把单任务成本压到约三成。
---

## 事件概述

当地时间 12 月 18 日，Google DeepMind 发布新一代模型 Gemini Helium，接替 11 月 12 日才推出的 Gemini 4 Hydrogen，两代间隔仅 36 天。和主打极限推理的 Carbon、Neon 不同，Helium 的定位写得很直白：为速度与效率而生，面向高频工具调用、日常软件工程和并行子智能体。发布的同时，官方把沿用已久的数字版本号「4」从名字里去掉了。

## 关键事实

- **评分**：在第三方评测机构 Artificial Analysis 的 Intelligence Index v5.1 中，Helium 在最高思考档位（xhigh）得 55 分，比 Hydrogen 的 50 分提高 5 分，与 Claude Opus 5.5 持平，略高于 GPT-6.2 Sol 的 54 分。
- **成本**：完成同一项评测任务，Helium 平均花费 3.80 美元，Claude Opus 5.5 为 11.99 美元，前者约为后者的 32%。
- **成本是怎么降的**：API 定价没有下调，仍是每百万输入 token 1.5 美元、每百万输出 token 7.5 美元（缓存输入享 95% 折扣，即 0.075 美元），上下文窗口 100 万 token。谷歌称默认（high）档位即可达到 Hydrogen 最高档的智能水平，输出 token 减少超过 40%；Artificial Analysis 实测默认档 50 分、单任务成本 2.28 美元，比 Hydrogen 最高档的 3.61 美元低约 37%。
- **编程与执行纪律**：谷歌内部测试中，medium 档位下编程预估成本降低 20%~30%，xhigh 档部分任务单轮速度最高提升到上一代的两倍。更贴近实际开发的是「少帮倒忙」：执行用户未要求操作的情况减少一半以上，重复读取文件减少 54%，开发者取消或回退代码修改的频率下降 40%。Terminal-Bench 4.1 得 62%（Hydrogen 55%，Claude Opus 5.5 59%）；GraphWalks 在 25.6 万至 100 万 token 区间从 58.5% 提升到 86.8%。
- **代价**：幻觉率明显回升。AA-Omniscience 上，xhigh 档幻觉率从 Hydrogen 的 8% 升到 18%，low 档为 30%，最低的 minimal 档达到 59%；换来的是知识问答准确率从 50% 提高到 56%。18% 仍低于 Claude Opus 5.5 的 50% 和 GPT-6.2 Sol 的 55%，但已高于此前的 Gemini 4 系列。
- **可用性**：已上线 Gemini API、Google AI Studio、Antigravity，并进入 Gemini 应用和面向 Pro/Ultra 订阅者的搜索 AI 模式；思考档位共五档（minimal、low、medium、high、xhigh），其中 minimal 是这次重新引入的。

> 关于发布日：多数媒体记为 12 月 18 日，Artificial Analysis 的评测文章更新于 12 月 21 日，个别报道写作 19 日，属于时区与更新节奏差异，核心数据一致。

## 影响与解读

**第一，竞争焦点从「榜上最高分」转向「每个任务多少钱」。** Helium 评分不是第一，但用约三分之一的成本站在了第一梯队；对每天要跑几十上百次模型调用的团队来说，这比多 1 分更有意义。谷歌没有降价，而是让模型「少想一点、少做无用功」，说明推理成本还有结构性的优化空间。

**第二，默认档位的表现才是计费现实。** 很多评测只报最高档，但开发者日常用的是默认档。Helium 默认 high 档就追平上一代 xhigh，意味着同样的任务可以少付约 37%，这类「默认即最优」的升级比单纯拉高上限更实用。

**第三，Agent 工程开始把「执行纪律」量化。** 擅自改无关代码、反复读同一文件、把未验证的假设当结论，都是 coding agent 落地时最烧钱也最耗 review 时间的毛病。谷歌把它们纳入内部评测，并在 Antigravity 里把 Helium 当作高频执行模型、由更大的 Neon 负责规划，这是典型的「规划者 + 执行者」成本分工。

**第四，幻觉率是选型时的反向指标。** 低档位虽然便宜，但幻觉率一路上升到 30% 甚至 59%，涉及事实核验、文档交付的链路不能只看单价，需要按任务类型挑档位，或者保留一次独立校验。

## 参考来源

- Google 官方博客：<https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/>
- Artificial Analysis 评测：<https://artificialanalysis.ai/articles/gemini-helium>
- Gemini Helium 模型卡：<https://deepmind.google/models/model-cards/gemini-helium/>
- 华尔街见闻：<https://wallstreetcn.com/articles/3788483>
- 36氪（机器之心）：<https://www.36kr.com/p/4118320609660928>
