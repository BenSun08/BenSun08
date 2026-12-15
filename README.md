# Hi, I’m Samuel 👋

I write control software for buses. When a dashboard alert stays on, I trace it back to the signal that triggered it. I’m exploring how to do the same with AI agents. **What evidence led the agent to that conclusion?**

你好，我是 Samuel，做客车控制软件开发。仪表提醒一直亮着时，我会顺着信号往回查。最近我也在研究，**怎样从 AI 智能体给出的结论，一路追到它依据的原文和数据？**

## Engineering tools · 工程工具

### [CV Scenario Studio](https://github.com/BenSun08/cv-scenario-studio) · 客车场景演示

Try the [offline 3D demo](https://github.com/BenSun08/cv-scenario-studio#download-v010). In **Order C**, select **Wheelchair → 下车** to request a stop. Opening door 1 leaves the driver alert on. Opening door 2 clears it. Follow the signal changes in the event log.

打开[离线 3D 演示](https://github.com/BenSun08/cv-scenario-studio#download-v010)，选择 **Order C → 轮椅 → 下车**。开 1 号门，司机提醒还在。开 2 号门，提醒才消失。展开事件记录，就能逐步核对信号变化。

`TypeScript` `React` `Three.js`

### [Design Requirement Checker](https://github.com/BenSun08/design-requirement-checker) · 设计要求核查

**30 minutes or 45?** In the [demo](https://github.com/BenSun08/design-requirement-checker#english), the same requirement appears twice with different delays. My offline Word checker flags the conflict and shows both passages, even when one matches the checklist.

**延时 30 分钟，还是 45 分钟？** [示例文档](https://github.com/BenSun08/design-requirement-checker#中文指南)里，同一项要求有两种写法。即使其中一处符合清单，工具仍会标出差异，保留两处原文供工程师核对。整个过程在本地完成。

`Python` `PySide6` `python-docx`

## AI agent experiments · 智能体探索

### [Bus Function Configuration](https://github.com/BenSun08/ai-func-config) · 客车功能配置

I use synthetic bus orders to compare [three ways to find candidate configurations](https://github.com/BenSun08/ai-func-config/blob/main/docs/retrieval-baseline.md). When two requirements conflict, the retrieval code keeps the source cells so I can see exactly where they disagree.

我用模拟的客车订单，对比按功能检索、按行检索和混合检索三种方法。遇到需求冲突时，可以追溯到原始单元格，核对具体是哪两条描述有分歧。

`Python` `Pydantic` `openpyxl`

### [Finance Research Agent](https://github.com/BenSun08/finance-research-agent) · 市场研究助手

How can I verify yesterday’s report after prices change? My [local MCP tools](https://github.com/BenSun08/finance-research-agent/blob/main/docs/quickstart.md) save the evidence behind each report so I can replay a research run without fetching fresh data.

行情更新后，怎么复核昨天的报告？我用本地 MCP 工具保存每次研究所依据的数据，回放时直接读取当时的记录，无需重新拉取行情。

`Python` `MCP` `Pydantic`
