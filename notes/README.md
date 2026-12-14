# Notes｜AI 产品笔记 📝

这里用于整理 AI 产品、Prompt、Skills、Agents、MCP、Tools、AI 工作流和产品化思考相关内容。

这个文件夹按分类子目录整理具体笔记文章。
所有具体笔记文章会通过本页进行分类索引，方便后续持续扩展和维护。

---

## Prompt Templates｜Prompt 模板

- [Product Manager Prompts for Generative AI｜产品经理生成式 AI Prompt 工作流](./prompts/product-manager-prompts.md)
  - 关键词：Prompt、AI 工作流、产品经理工具箱、任务入口设计
- [Prompt Versioning｜把 Prompt 从一次性文本变成可迭代的产品配置](./prompts/prompt-versioning-product-configuration.md)
  - 关键词：Prompt Management、Prompt Versioning、版本管理、Prompt 评估、发布控制、AI Workflow
- [Prompt Caching｜把重复上下文变成可管理的成本与延迟策略](./prompts/prompt-caching-cost-latency-strategy.md)
  - 关键词：Prompt Caching、上下文复用、成本优化、响应延迟、缓存命中、AI 应用运行
- [Instruction Architecture｜把 AI 产品规则组织成可维护的指令层](./prompts/instruction-architecture-for-ai-products.md)
  - 关键词：Instruction Architecture、Prompt Design、指令分层、行为边界、任务契约、外部内容
- [Few-shot Examples｜用示例定义 AI 产品的行为边界](./prompts/few-shot-examples-product-behavior.md)
  - 关键词：Few-shot Prompting、示例设计、行为边界、边界案例、Prompt 配置、示例评估
- [Prompt Regression Testing｜把 Prompt 改动变成可重复验证的产品迭代](./prompts/prompt-regression-testing-for-ai-products.md)
  - 关键词：Prompt Evaluation、Regression Testing、测试集、版本对比、发布门槛、离线评估
- [Prompt Compression｜在成本、延迟与信息损失之间做取舍](./prompts/prompt-compression-information-loss.md)
  - 关键词：Prompt Compression、上下文压缩、Token 成本、信息损失、长上下文、质量评估

---

## Skills｜能力模块

- [Product Manager Skills｜产品经理 AI Skills 工作流](./skills/product-manager-skills.md)
  - 关键词：Skills、AI Agent、产品经理工作流、能力模块设计
- [Agent Skills｜把专业能力封装成可发现、可组合的 AI 能力单元](./skills/agent-skills-reusable-capabilities.md)
  - 关键词：Agent Skills、能力封装、渐进披露、Skill Discovery、可复用能力
- [Agent Skill Security｜把 Skill 当作可执行软件进行审查](./skills/agent-skill-security-and-governance.md)
  - 关键词：Agent Skills、Security Review、能力治理、权限预览、版本控制、供应链风险
- [Skill Evaluation｜如何验证 Agent Skill 是否真正有效](./skills/skill-evaluation-triggering-and-task-success.md)
  - 关键词：Skill Evaluation、触发准确性、指令遵循、任务成功、能力回归、发布门槛
- [Skill Interface Contract｜为可复用能力定义输入、输出与边界](./skills/skill-interface-contract-for-agent-capabilities.md)
  - 关键词：Agent Skills、Capability Contract、输入设计、输出标准、能力边界、可组合性
- [Skill Packaging & Portability｜为什么 Agent Skill 换个环境就可能失效](./skills/skill-packaging-and-portability.md)
  - 关键词：Agent Skills、Skill Packaging、Runtime Portability、环境依赖、版本兼容、能力分发
- [Huashu Art Motion｜把动画制作方法封装成可执行 Skill](./skills/huashu-art-motion-executable-creative-workflow.md)
  - 关键词：Agent Skill、创作工作流、镜头表、代码动画、成片检查、交付证据
- [Nuwa Skill｜从人物公开资料到可复用的思考框架](./skills/nuwa-skill-evidence-based-thinking-frameworks.md)
  - 关键词：女娲 Skill、思考框架、人物视角、资料溯源、保真度评估、方法复用
- [Huashu Design｜从生成好看的页面到交付可编辑的演示文稿](./skills/huashu-design-editable-presentation-delivery.md)
  - 关键词：Huashu Design、Design Skill、可编辑 PPTX、交付格式、修改成本、文档交接
- [Ponytail｜让 AI 编程追求最小完整改动，而不是越写越多](./skills/ponytail-minimal-complete-coding-changes.md)
  - 关键词：Ponytail、Agent Skill、Vibe Coding、最小完整改动、代码复用、工程复杂度
- [Impeccable｜把“界面不好看”变成可执行的设计反馈](./skills/impeccable-actionable-design-feedback.md)
  - 关键词：Impeccable、Design Skill、界面评审、设计反馈、局部改进、Vibe Coding
- [Hallmark｜让真实素材和用户任务决定第一版界面](./skills/hallmark-material-and-task-led-interface.md)
  - 关键词：Hallmark、Design Skill、真实素材、用户任务、页面结构、Vibe Coding
- [Superpowers｜让多个编程 Skill 凭证据接力](./skills/superpowers-evidence-based-skill-handoffs.md)
  - 关键词：Superpowers、Coding Agent、Skill 编排、任务交接、开发验证
- [Last30Days｜怎样判断一个话题真的在升温](./skills/last30days-skill-cross-source-trend-research.md)
  - 关键词：Last30Days、Agent Skill、趋势研究、内容选题、跨来源核验

---

## Agents｜智能体

- [OpenAI Agents SDK｜从 Prompt 到 Agent 工作流](./agents/openai-agents-sdk.md)
  - 关键词：Agent、Multi-agent Workflow、工具调用、任务编排、Agent 产品设计
- [LangGraph｜Stateful Agent 编排框架的产品观察](./agents/langgraph-stateful-agent-orchestration.md)
  - 关键词：LangGraph、Stateful Agent、Agent Orchestration、Workflow、状态管理、可恢复执行
- [A2A Protocol｜从单个 Agent 到跨系统协作](./agents/a2a-agent-interoperability-protocol.md)
  - 关键词：A2A、Agent Interoperability、Agent Card、任务委派、多智能体协作、Agent 协议
- [Multi-agent Research Systems｜从单 Agent 到并行协作架构](./agents/multi-agent-research-orchestration.md)
  - 关键词：Multi-agent、Research Agent、Orchestrator-Worker、并行探索、任务分解、Agent 成本
- [Agent Loop｜让 Agent 知道何时继续、停止与求助](./agents/agent-loop-stop-and-escalation.md)
  - 关键词：Agent Loop、停止条件、完成证据、循环检测、运行预算、人工求助
- [Agent Handoffs｜让多 Agent 协作不丢失任务上下文](./agents/agent-handoffs-context-continuity.md)
  - 关键词：Agent Handoffs、Task Delegation、上下文传递、角色边界、多 Agent、任务恢复
- [Agent Planning｜让复杂任务先形成可检查的执行计划](./agents/agent-planning-review-and-replanning.md)
  - 关键词：Agent Planning、计划审核、重新规划、执行偏离、授权边界、Agent UX
- [WorkBuddy｜把任务、文件与交付组织进同一个工作空间](./agents/workbuddy-task-workspace-delivery.md)
  - 关键词：WorkBuddy、Desktop Agent、任务工作空间、文件协作、产物验收、持续修订

---

## Workflows｜AI 工作流

- [PromptInfuser｜把 Prompt 和 UI 原型放进同一个工作流](./workflows/promptinfuser-ai-ui-workflow.md)
  - 关键词：AI Workflow、Prompt、UI 原型、AI UX、Vibe Coding、产品验证
- [Human-in-the-loop｜Agent 工作流中的人类介入机制](./workflows/human-in-the-loop-agent-workflow.md)
  - 关键词：Human-in-the-loop、Agent Workflow、人工确认、风险控制、AI UX
- [n8n AI Workflow｜从自动化流程到 Agentic Workflow](./workflows/n8n-ai-agentic-workflow.md)
  - 关键词：n8n、AI Workflow、Agentic Workflow、Workflow Automation、工具连接、业务流程
- [Generative UI｜让 AI 输出从文本回答变成可操作界面](./workflows/generative-ui-ai-native-interface.md)
  - 关键词：Generative UI、AI-native Interface、Tool Calling、动态组件、交互状态、AI Workflow
- [AG-UI Protocol｜让 Agent 状态进入用户界面](./workflows/ag-ui-agent-user-interaction-protocol.md)
  - 关键词：AG-UI、Agent-User Interaction、事件流、共享状态、流式界面、Agent UX
- [Voice Agent Turn-taking｜语音 AI 中的打断、等待与轮次管理](./workflows/voice-agent-turn-taking-and-interruption.md)
  - 关键词：Voice Agent、Turn-taking、Turn Detection、用户打断、误打断恢复、语音交互
- [Evaluator-Optimizer Workflow｜用反馈循环提升 AI 输出质量](./workflows/evaluator-optimizer-quality-loop.md)
  - 关键词：Evaluator-Optimizer、生成评估循环、质量标准、反馈修订、迭代预算、AI Workflow
- [OpenClaw Automations｜让个人 Agent 按约定启动任务](./workflows/openclaw-automations-scheduled-agent-tasks.md)
  - 关键词：Personal Agent、定时任务、Heartbeat、运行状态、结果投递、通知体验
- [Agent Compensation｜任务失败后，如何处理已经完成的操作](./workflows/agent-compensation-partial-failure-recovery.md)
  - 关键词：Agent Compensation、补偿操作、部分失败、执行恢复、不可逆动作、AI Workflow
- [Batch API｜哪些 AI 任务值得等到明天？](./workflows/batch-api-deferred-ai-workflows.md)
  - 关键词：Batch API、异步推理、业务截止时间、部分结果、交付验收

---

## MCP｜模型上下文协议

- [MCP Servers｜让 AI 连接外部工具和数据源](./mcp/model-context-protocol-servers.md)
  - 关键词：MCP、工具连接、外部数据源、Agent 工具调用、上下文协议
- [MCP Authorization｜AI 工具连接中的授权与信任边界](./mcp/mcp-authorization-and-trust-boundaries.md)
  - 关键词：MCP Authorization、OAuth、权限边界、最小权限、授权撤销、Agent 治理
- [MCP Elicitation｜让 AI 在工具调用中向用户补充信息](./mcp/mcp-elicitation-user-input.md)
  - 关键词：MCP Elicitation、结构化输入、Form Mode、URL Mode、用户决策、任务恢复
- [MCP Resources｜让 AI 应用读取可发现的上下文](./mcp/mcp-resources-context-supply.md)
  - 关键词：MCP Resources、上下文供给、资源发现、Application-controlled Context、资源更新
- [MCP Sampling｜让 Server 请求模型完成生成任务](./mcp/mcp-sampling-server-initiated-generation.md)
  - 关键词：MCP Sampling、Server-initiated Generation、模型选择、用户批准、成本控制、上下文边界
- [MCP Prompts｜让外部系统提供可发现的任务入口](./mcp/mcp-prompts-discoverable-task-entry.md)
  - 关键词：MCP Prompts、任务入口、Prompt Template、参数化任务、用户控制、Server 能力
- [MCP Tasks｜让长时间工具调用拥有可查询的任务状态](./mcp/mcp-tasks-long-running-operations.md)
  - 关键词：MCP Tasks、长任务、延迟结果、任务状态、取消执行、异步工具调用
- [MCP Apps｜让工具结果直接变成可交互界面](./mcp/mcp-apps-interactive-ui.md)
  - 关键词：MCP Apps、Interactive UI、Tool Result、UI Resource、跨客户端、渐进增强
- [Context7｜让 AI 编程先查对版本，再写代码](./mcp/context7-version-aware-coding-documentation.md)
  - 关键词：Context7、MCP、开发文档检索、版本匹配、Vibe Coding、开发依据

---

## Tools｜工具调用

- [Playwright MCP｜让 AI 操作浏览器的工具调用案例](./tools/playwright-mcp-browser-tool.md)
  - 关键词：Tools、MCP、浏览器自动化、Playwright、AI 工具调用、任务执行
- [Tool Calling UX｜AI 工具调用体验观察](./tools/tool-calling-ux-for-ai-products.md)
  - 关键词：Tool Calling、MCP、Agent UX、工具调用、权限控制、执行反馈
- [Computer Use｜让 Agent 从浏览器操作走向图形界面任务执行](./tools/computer-use-agent-interface.md)
  - 关键词：Computer Use、GUI Agent、图形界面、任务执行、Agent Safety、人机协作
- [Tool Search｜让 Agent 按需发现和加载工具](./tools/tool-search-dynamic-tool-discovery.md)
  - 关键词：Tool Search、Dynamic Tool Discovery、工具目录、按需加载、Agent Tooling、上下文管理
- [Web Search Grounding｜把实时网页搜索变成可核验的 AI 回答](./tools/web-search-grounding-citable-answers.md)
  - 关键词：Web Search、Grounding、Citation UX、实时信息、来源核验、证据链
- [Tool Result Contract｜让 Agent 正确理解外部工具返回值](./tools/tool-result-contract-for-agents.md)
  - 关键词：Tool Result、Output Schema、结构化返回、错误语义、结果验证、Agent Tooling
- [Tool Retry & Idempotency｜让 Agent 重试时避免重复执行](./tools/tool-retry-and-idempotency.md)
  - 关键词：Tool Retry、Idempotency、幂等、重复执行、状态核实、操作恢复
- [Chrome DevTools MCP｜让 AI 从看到页面走向定位问题](./tools/chrome-devtools-mcp-browser-diagnostics.md)
  - 关键词：Chrome DevTools MCP、浏览器诊断、性能分析、网络请求、修复验证、Vibe Coding

---

## Methods & Notes｜方法与观察

- [AI Product Evaluation｜AI 产品评估方法](./methods/ai-product-evaluation-framework.md)
  - 关键词：AI 产品评估、AI UX、任务完成度、输出质量、信任感、异常兜底
- [Context Engineering｜从 Prompt 到上下文工程](./methods/context-engineering-for-ai-products.md)
  - 关键词：Context Engineering、上下文工程、Agent、RAG、Workflow、AI 产品方法
- [LangChain｜LLM 应用开发基础框架](./methods/langchain-llm-application-framework.md)
  - 关键词：LangChain、LLM Application Framework、RAG、Agent、AI 产品架构
- [Structured Outputs｜把模型回答变成可验证的产品数据](./methods/structured-outputs-product-data-contract.md)
  - 关键词：Structured Outputs、JSON Schema、输出契约、数据校验、AI Workflow、产品稳定性
- [Jev｜当 AI 从生成回答走向直接参与软件决策](./methods/jev-structured-decision-models.md)
  - 关键词：Jev、Decision Models、System One、结构化决策、置信度、工作流路由
- [Prompt Injection｜AI 产品中的指令与数据边界](./methods/prompt-injection-instruction-data-boundary.md)
  - 关键词：Prompt Injection、指令与数据边界、不可信输入、RAG Security、Agent Safety
- [Agent Evaluation｜从最终答案到执行轨迹](./methods/agent-evaluation-outcome-and-trajectory.md)
  - 关键词：Agent Evaluation、Trajectory、Outcome、Grader、任务成功、回归测试
- [OpenTelemetry GenAI｜让模型与 Agent 运行轨迹拥有统一语言](./methods/opentelemetry-genai-observability.md)
  - 关键词：OpenTelemetry、GenAI Observability、Semantic Conventions、Agent Tracing、运行轨迹、可观测性
- [RAG Evaluation｜知识库答错了，先查检索还是生成？](./methods/rag-evaluation-retrieval-and-generation.md)
  - 关键词：RAG Evaluation、Context Precision、Context Recall、Faithfulness、Response Relevancy、知识库评估
- [Ambient Context｜当 AI 开始持续理解用户的数字工作环境](./methods/ambient-context-for-ai-products.md)
  - 关键词：Ambient Context、持续感知、Local-first AI、上下文采集、Privacy UX、数据控制
- [AI Product Latency Design｜把等待时间设计成可管理的产品体验](./methods/ai-product-latency-experience-design.md)
  - 关键词：Latency Optimization、Streaming、AI UX、异步任务、可取消、任务进度
- [Workflow or Agent｜AI 产品何时需要固定流程，何时需要自主执行](./methods/workflow-or-agent-product-decision.md)
  - 关键词：Workflow、Agent、产品决策、任务可预测性、自治边界、混合架构
- [Model Selection｜在质量、延迟与成本之间选择合适模型](./methods/model-selection-quality-cost-latency.md)
  - 关键词：Model Selection、Reasoning Effort、质量门槛、成本与延迟、任务分级、模型评估
- [DeepSeek-V4.1-Flash-1017｜模型升级为何开始强调 Agent 框架适配](./methods/deepseek-v41-flash-1017-agent-harness-adaptation.md)
  - 关键词：DeepSeek、模型更新、Agent Harness、消息编码、框架适配、运行组合

---

## Rule｜整理规则

- 每篇笔记单独保存为一个 Markdown 文件
- 本页只保留分类、链接和关键词
- 按分类子目录存放具体笔记文章
- 后续内容增加时，优先通过本页分类索引维护
