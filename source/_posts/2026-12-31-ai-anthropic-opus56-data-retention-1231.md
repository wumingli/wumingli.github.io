---
title: Opus 5.6 的 API 数据默认留存 30 天：Anthropic 说为安全，企业客户说「信任被侵蚀」
date: 2026-12-31 09:00
slug: ai-anthropic-opus56-data-retention-1231
category: ai
tags: [AI热点, anthropic, claude, data-privacy]
description: Opus 5.6 起 API 调用数据默认留存 30 天，打破 Opus 系的零数据保留承诺，OpenAI 借 Private Inference 抢企业客户。
---

## 事件概述

12 月 29 日，The Information 报道 Anthropic 调整了 Claude Opus 5.6 的数据处理规则：通过 API 调用产生的提示与输出，**默认保留 30 天**，不再像此前 Opus 系列那样默认适用「零数据保留」（ZDR，Zero Data Retention）。12 月 30 日财联社、华尔街见闻、律动等中文媒体转述了这条消息。

直接使用 Claude 应用（Free / Pro / Max / Ultra）的用户不受影响——这些消费级产品本来就保留对话。真正被卡住的是两类人：设置了 legacy ZDR 的企业组织，以及在产品里集成 Claude、又向自己的客户承诺「不存数据」的软件厂商。

## 关键事实

- **官方文档怎么写。** Anthropic 帮助中心《Data retention practices for Covered Models》写明：对「Covered Models」（Mythos 级模型，以及被指定为 covered 的其他模型，**包括 Claude Opus 5.6**），提示与输出在提供该模型的每个平台上保留 30 天，用于安全分析，30 天后自动删除（被信任与安全系统标记或法律要求保留的除外）。该政策 **2026 年 6 月 9 日起生效**；Opus 5.6 在 12 月 21 日发布时才被列入 Covered Models 名单。
- **两套说法有出入，如实记一下。** 报道口径是「调整于 12 月下旬生效」；官方文档口径是「Covered Models 政策自 6 月 9 日生效，Opus 5.6 作为新模型被纳入」。差别在于：政策本身 6 月就对 Mythos/Fable 生效过一轮，Opus 5.6 是新增的受限模型，而不是一条新政策。
- **影响面精确到 Workspace。** 官方文档说，这条只适用于：在 Claude Console 里设置了 legacy ZDR 的 Workspace、Claude Enterprise 里以 ZDR 方式使用 Claude Code 的组织，以及通过 AWS Bedrock、Google Cloud Agent Platform、Microsoft Foundry 且开了 ZDR 的组织。企业若未获 EFS（Enterprise Frontier Safeguards，9 月推出、目前公开测试）授权，就需要在 Data retention 页给对应 Workspace 开启 30 天保留，否则请求 Opus 5.6 会直接报错：`In order to access this model, your organization or Workspace must have data retention enabled.`
- **官方给的退路。** 文档原话：想保持零保留，就用 Claude Opus 5.5（"To keep data retention off, use Claude Opus 5.5 instead."）。另有一条合规提醒：如果组织的 BAA 仅因 ZDR 才覆盖受保护健康信息（PHI），不要走开启了 30 天保留的 Workspace 发送 PHI。
- **为什么改。** Anthropic 的理由是跨请求的攻击模式：Best-of-N 越狱会发几百个只差一点的提示变体碰运气，国家级间谍或数据勒索活动也只有把多个请求放在一起才看得出规律，单看一条完全无害。为降低人为接触，官方称默认没有员工能读保留的对话，人工审阅只能走受控通道，且每次访问都记入防篡改日志，企业还可加客户自管密钥与访问透明审计日志。
- **客户方的反应。** CRM 智能体公司 day.ai 的 CEO Christopher O'Donnell 说，公司与数百家企业客户签了零数据保留协议，现在无法普遍提供搭载 Opus 5.6 的产品，客户得逐一向 Anthropic 申请豁免。定制软件商 Twin Sun 的 CEO Dave Lane 说，Anthropic 几乎没提前打招呼就改了 ZDR 政策，这让人担忧，并建议客户不要依赖单一模型供应商。据律动与 Chip Dispatch 报道，Palantir 的软件不暴露任何无 ZDR 保证的 Anthropic 模型，Opus 5.6 也在排除之列。
- **不是第一次。** 6 月对 Mythos / Fable 启用 30 天保留时，英伟达、Palantir、Booz Allen 就要求过新的保证或限制了自己的使用。这次只是同样的规则落到了 Opus 线最贵的模型上。
- **对手在做什么。** OpenAI 预告了 Private Inference：用机密计算，让数据在模型处理过程中保持加密，OpenAI 自己看不到内容，目前由少数客户测试；8 月起，它已允许符合条件的企业把与员工使用相关的安全日志留在自己服务器上。OpenAI 发言人 Shane Bauer 的表态是：「企业不应被迫在最先进的 AI 与保护知识产权之间二选一。」

## 影响与解读

**第一，对写代码的人是配置问题，对签合同的人是条款问题。** 官方文档已经把操作路径写得很细：在 `platform.claude.com/data-controls/retention` 按 Workspace 切换，开启后只对新请求生效，且不可回退（用了客户自管密钥的 Workspace 关闭前需确认）。上线前值得核对三件事：Workspace 的保留开关状态、Bedrock/GCP 两侧的 retention 开关、以及有没有把 PHI 之类敏感数据放在 BAA 只靠 ZDR 兜底的链路里。

**第二，承诺会沿供应链层层放大。** 一家 SaaS 的商业模式是「向一百家客户承诺零保留」，上游模型一改默认值，它就要变出上百份豁免申请。这类公司的采购清单里该加一条：模型供应商对保留策略的变更需提前通知，或至少提供「当前模型可继续按旧条款使用」的过渡承诺（Anthropic 给的过渡方案就是「继续用 Opus 5.5」）。

**第三，安全和隐私在这里没有免费解。** Anthropic 要检测的是跨会话的模式，那就必然要留数据；客户要的是不留，那就必然看不到模式。两边都对，冲突无法靠一句「我们更安全」抹平。值得对比的是 OpenAI 的思路：不是承诺不存，而是用机密计算承诺处理时看不见。前者依赖制度与审计，后者依赖硬件与密码学，可验证性更强，但也还没大规模落地。

**第四，数据治理正在变成和模型能力同级的选型维度。** 同一周里，开发者社区还出现了一波「MITNC」（No Claude）许可的抵制统计，加上受限的 Opus 5.6、被限制的模型训练辅助任务——对采购来说，一份模型评测表里恐怕得新增一列：数据保留政策、可配置粒度、审计与加密选项。这一列打的分，以后可能会比榜单上那几个点更重要。

## 参考来源

- Anthropic 帮助中心：Data retention practices for Covered Models https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models
- Anthropic 帮助中心：Turn on data retention for a Workspace in a zero data retention organization https://support.claude.com/en/articles/16824617
- Anthropic 帮助中心：涵盖的模型（指定日期列表） https://support.claude.com/zh-TW/articles/15425695
- 财联社：Anthropic 新规引发信任危机 OpenAI 趁势抢夺企业客户 https://www.cls.cn/detail/2576965
- 华尔街见闻：Anthropic 收紧数据政策引发客户不满，OpenAI 顺势争取企业用户 https://www.163.com/dy/article/LFDA80P605198NMR.html
- 律动：Anthropic 收紧数据保留政策引发企业客户不满，OpenAI 预告加密推理方案 https://news.qq.com/rain/a/20261230A0AUY200
- Chip Dispatch：Enterprise AI Vendors Hit by Anthropic's 30-Day Opus 5.6 Rule https://chipdispatch.com/articles/enterprise-ai-vendors-hit-by-anthropics-30-day-opus-5-6-rule
