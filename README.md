# Agent Tool Prompts

面向 **Agent-Computer Interface (ACI)** 的实战工程提示词集合，提炼自 Anthropic 与 OpenAI 官方文档（参考文档归档见 [agent-and-tool-use-guides](https://github.com/InDreamer/agent-and-tool-use-guides)），专门用于**直接丢给 Coding Agent 自动审查、优化并防呆重构你的 API Tools**。

所有提示词均为 **开箱即用、可一键 Copy** 的纯文本代码块，并采用 **🟢 绿灯直接改 + 跑测试 / 🟡 黄灯先报短方案等拍板** 的协作机制。

## 提示词索引

| # | 提示词 | 适用场景 | 重点解决 |
| :-: | :--- | :--- | :--- |
| 01 | [Web Service 无头 API → Agent Tool 审计与自动优化](./prompts/01-api-tool-audit-and-optimization.md) | 首次给一组封装 Web Service API 的 Tools 做全面体检与优化 | 7 维审查、Description 业务分流、消灭盲盒报错、精简冗余、防误改契约 |
| 02 | [Tool 代码防呆（Poka-Yoke）专项重构](./prompts/02-tool-code-poka-yoke.md) | 已经改完描述，想用**代码/类型/测试守卫**彻底消掉模型调用错 | 展示视图与续读坐标对齐、输入格式宽容归一化、消除非法参数组合、单测防回退 |

## 推荐使用顺序

1. 先用 **[01 — 全面审计与自动优化](./prompts/01-api-tool-audit-and-optimization.md)** 理清工具边界、重写 `description` 并消灭笼统报错；
2. 再用 **[02 — 代码防呆（Poka-Yoke）专项重构](./prompts/02-tool-code-poka-yoke.md)** 把反复踩坑的格式、坐标和参数冲突沉到代码与单测里，不再靠文字求模型记住。
