# Hey, I'm Samuel 👋

Automotive engineer, Codex-powered human, and a metalhead with a guitar. 🎸

I build tools that make engineering work a little less painful. I spend a lot of time experimenting with AI agents, especially how to make their decisions easier to trace and verify. A green CI check is great. Understanding why it's green is even better.

你好，我是 Samuel，汽车行业工程师，也是 Codex 重度用户。喜欢折腾 AI 智能体、做一些能解决实际问题的工程工具，闲下来听金属、弹吉他。这里会记录我的项目、经验和踩过的坑。

> 不是不要狠蹬蹬，而是要科學地蹬，有序地蹬

## Things I've built · 工程工具

### [CV Scenario Studio](https://github.com/BenSun08/cv-scenario-studio) · 客车场景演示

Ever wondered what happens after a passenger presses the STOP button? Try the [offline 3D demo](https://github.com/BenSun08/cv-scenario-studio/releases/tag/v0.1.0). In **Order C**, select **Wheelchair → 下车**. Door 1 leaves the driver alert on; door 2 clears it. The event log shows why.

想看看乘客按下停车按钮后，客车是怎么响应的吗？试试离线 3D 演示，通过事件记录追踪提醒和车门之间的逻辑。

`TypeScript` `React` `Three.js`

### [Design Requirement Checker](https://github.com/BenSun08/design-requirement-checker) · 设计要求核查

**30 minutes or 45?** When a Word document gives two different answers to the same requirement, this [offline checker](https://github.com/BenSun08/design-requirement-checker#english) flags the conflict and shows both passages. A matching sentence shouldn't hide the other one.

同一份 Word 文档里，延时到底是 30 分钟还是 45 分钟？这个离线工具帮我找出冲突，并保留原文供工程师核对。

`Python` `PySide6` `python-docx`

## Experiments with AI · AI 探索

### [Xavier Pilot](https://github.com/BenSun08/xavier-pilot)

My attempt to get better at working with coding agents without losing track of what they're doing. Try a [saved CI failure](https://github.com/BenSun08/xavier-pilot#try-a-saved-ci-failure) and see why a successful analysis doesn't mean the build passed.

我的 AI 辅助开发实验。希望让智能体多做一些事，同时自己仍然理解代码、证据和最终结果。

`Python` `CLI` `AI-assisted development`

### [Bus Function Configuration](https://github.com/BenSun08/ai-func-config) · 客车功能配置

I use synthetic bus orders to compare [three ways of finding candidate configurations](https://github.com/BenSun08/ai-func-config/blob/main/docs/reference/retrieval-baseline.md#discovery-and-order-evidence). When requirements disagree, I want to see the actual source cells rather than guess which one is right.

用模拟订单探索 AI 怎么找到合适的功能配置，以及如何保留证据、发现冲突。

`Python` `Pydantic` `openpyxl`

### [Finance Research Agent](https://github.com/BenSun08/finance-research-agent) · 市场研究助手

Today's prices have changed. Can I still check yesterday's research? This [local research and paper-trading project](https://github.com/BenSun08/finance-research-agent/blob/main/docs/guides/quickstart.md#diagnostic-cli) keeps the evidence for replay without live trading.

探索如何保存研究时使用的数据、回放历史决策，以及模拟投资组合，不进行真实交易。

`Python` `MCP` `Pydantic`

### [Career Interview Coach](https://github.com/BenSun08/career-interview-coach) · 职业探索与面试

An early experiment in making career exploration and interview practice less overwhelming. Still a prototype and development scaffold, not a finished app.

还在起步阶段的职业探索与面试练习项目，目前主要是设计原型和开发脚手架。

## Elsewhere

I share what works, what breaks, and what I learn along the way on [X](https://x.com/SanWang69142416).
