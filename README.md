# awesome-ai-agent

![ai-agent-arch](https://github.com/user-attachments/assets/3112113e-4469-4412-ae28-7444516dedd8)

## 概念篇

- **📊 [【译文】A Visual Guide to LLM Agents](https://mp.weixin.qq.com/s/y-JyvYaI3IQKE1ZM4RhiqA)**  
  *简介：可视化解读LLM Agents技术架构，通过图形化演示降低理解门槛。*

- **🏗️ [LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)**  
  *简介：Lilian Weng (Lil'Log) 撰写的 Agent 领域里程碑式博文。系统性地讲述了 Agent = LLM + 规划 + 记忆 + 工具使用的架构公式，详细拆解了任务分解、自我反思、长短期记忆机制及外部工具集成等核心组件。*

- **📝 [Agent 核心论文深度解析（译文集）](key-concepts/page_tran.md)**  
  *简介：深度解读 CoT (思维链)、ToT (思维树)、Reflexion (反思)、ReAct (推理+行动) 及 Toolformer (自监督工具学习) 等 Agent 核心论文，系统掌握智能体推理与规划的演进脉络。*

- **🤖 [AI Agent：7大认知框架全解析与代码实现](https://zhuanlan.zhihu.com/p/703716036)**  
  *简介：系统拆解AI Agent核心框架设计，结合可复现代码演示工程实现路径。*

- **🔍 [技术人的大模型应用初学指南](https://mp.weixin.qq.com/s/NeR1yPdmK6Z1hZVLRSgxrQ)**  
  *简介：大淘宝技术团队撰写的实践指南，帮助开发者快速掌握大模型应用落地的核心方法论。*

- **📖 [Agent核心技术概念与范式发生了哪些演变以及背后的思考](https://mp.weixin.qq.com/s/11Krmb5KYmCHDQ4zN9O4uQ)**  
  *简介：围绕Agent技术从能力拼装到工程化落地的演变路径，梳理核心概念、主流架构范式与关键取舍，结合实践反思其背后的方法论与设计思维。*

- **📚 [《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）](https://github.com/bojieli/ai-agent-book)**  
  *简介：《深入理解 AI Agent：设计原理与工程实践》开源主仓库：全书正文、编译版 PDF 与按章配套代码。*
  
## 框架&工程

- **📖 [框架深度评测与对比分析](frameworks/frameworks-eval.md)**  
  *简介：全面评测主流 Agent 框架，覆盖六大类别：通用开发（LangChain/LangGraph/OpenAI Agents SDK）、多Agent协作（AutoGen/CrewAI/MetaGPT/AgentScope/Camel-Owl）、自主Agent（AutoGPT/BabyAGI/gpt-engineer）、数据与RAG（LlamaIndex/MemGPT）、平台级工具（Dify/Flowise/Spring AI Alibaba）、领域专用（TradingAgents/GPT-Researcher）。从架构设计、核心能力、适用场景等维度深度对比，提供选型决策矩阵，助你快速定位最佳技术方案。*

- **📖 [LangGraph 官方文档](https://langchain-ai.github.io/langgraph/)**  
  *简介：LangChain 团队推出的状态图式 Agent 编排框架，支持循环、分支、持久化与人工干预，提供细粒度控制流与记忆管理，适合构建复杂多步骤 Agent 工作流。*

- **📄 [AutoGen: Enabling Next-Gen LLM Application via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)**  
  *简介：微软研究院提出的多 Agent 对话框架，支持 Agent 间自主对话协作、人机协同、代码执行与工具调用，可构建研究助手、编码团队等复杂应用场景。*

- **📖 [如何设计一个AI Agent系统](https://mp.weixin.qq.com/s/8ArJk0vpGP0o97kEtqscqA)**  
  *简介：大淘宝 SRE 团队出品，从工程实践出发，系统讲解如何以LLM为认知核心，围绕规划、记忆、工具与执行框架构建可控可用的Agent系统，并结合研发流程、设计范式、知识管理与资损分析案例，给出工业落地方法论与实践体会。*

- **📖 [Running a Software Factory Efficiently at Uber Scale](https://www.uber.com/us/en/blog/efficient-software-factory/)**  
  *简介：Uber 已将 AI 智能体全面融入软件开发全流程，实现超 70% 的合并请求（PR）由智能体驱动，使用规模大幅增长。本文介绍了 Uber“软件工厂”的架构体系，并分享了其在推动 AI 广泛应用的同时，通过智能调度与优化显著降低 AI 成本的实践经验。*

## Harness 实践

- **📖 [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)**  
  *简介：Harness 设计是 Agentic Coding 前沿性能的关键。本文介绍 Anthropic 如何在前端设计与长时自主软件工程任务中进一步释放 Claude 的能力。*

- **📖 [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps)**  
  *简介：Harness 设计是 Agentic Coding 前沿性能的关键。本文分享 Anthropic 如何在前端设计与长时自主软件工程任务中进一步推动 Claude 的能力边界。*

- **📖 [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)**  
  *简介：Context 是 AI Agent 的关键且有限资源。本文系统讨论如何高效策划、组织与管理上下文，以提升智能体在复杂任务中的稳定性与产出质量。*

- **📖 [OpenAI — Harness Engineering: Harnessing Codex in an Agent-First World](https://openai.com/zh-Hans-CN/index/harness-engineering/)**  
  *简介：OpenAI 分享在 Agent-First 时代如何通过 Harness Engineering 驱动 Codex 的稳定产出，重点覆盖上下文组织、工具调用编排、执行反馈闭环与工程可控性。*

- **📖 [Agent Harness 解析：智能体架构深度拆解](https://mp.weixin.qq.com/s/H8_U4vENXJuiojXtXbCF5w)**  
  *简介：系统拆解 Agent Harness 的核心定义与工程边界，覆盖编排循环、工具调用、记忆体系、上下文管理、状态持久化、错误恢复与安全护栏等关键组件，并对 Anthropic、OpenAI、LangChain 等主流框架的落地模式进行对比，帮助从“模型能力”转向“基础设施能力”理解生产级智能体。*

- **📖 [用第一性原理拆解 Agentic Coding：从理论到实操](https://mp.weixin.qq.com/s/Zlwn42KyfjgwfX6lp-JthQ)**  
  *简介：从第一性原理出发，系统拆解 Agentic Coding 的底层机制与工程实践：涵盖 LLM 自回归与 Attention 约束、Agent Loop 与工具调用原理、上下文管理与短对话策略、项目规则与复利工程（Compounding Engineering）等关键方法，帮助开发者从“会用 AI”走向“驾驭 AI 协作”的实战能力升级。*

- **📖 [逆向深扒Claude Code源码，我发现了什么！？](https://mp.weixin.qq.com/s/hskSjAkezaV2epVzUq6ziw)**  
  *简介：基于 Claude Code v2.1.88 泄露源码的逆向工程分析，系统拆解其最小 Agent Loop 如何通过 12 层渐进式 Harness 升级为工业级编码代理，重点覆盖工具系统、权限与安全、上下文压缩、子代理协同、Skills 按需注入、会话持久化与编译时特性门控等核心设计。*

- **📖 [深度解析 Hermes Agent 如何实现“自进化”及其 Prompt / Context / Harness 的设计实践](https://mp.weixin.qq.com/s/2xFei8dMx99lc-iyrZZrww)**  
  *简介：聚焦 Hermes 从“自主执行”迈向“自进化”的关键机制，系统拆解动态 Skill 沉淀与 RL 训练闭环两条演进路径，并从 Prompt、Context、Harness 三个工程维度分析其在异构模型兼容、长上下文压缩、记忆管理、错误自愈与安全约束上的设计取舍与落地实践。*

- **📖 [拆完Hermes源码，我发现Agent的"自我进化"根本不需要训练模型](https://mp.weixin.qq.com/s/qdycBcCUujnVBkO4vky0wA)**  
  *简介：基于 Hermes Agent 源码逆向分析，重点拆解其通过“四维记忆 + 技能自动生成 + 后台审查（KEPA）”实现的自进化机制，说明 Agent 能力提升可通过 Prompt Engineering 与文件持久化闭环达成，而不必依赖模型微调，并与 OpenClaw 的学习范式做了工程化对比。*

- **📖 [QQ音乐Harness Engineering实践](https://mp.weixin.qq.com/s/yw3DvqKBIV5fIZkSG12zdA)**  
  *简介：结合 QQ 音乐在 Monorepo Microservices 场景的落地案例，系统阐述如何以“代码产出 = AI 能力 × 上下文质量”为核心，通过五阶段四门禁、三层知识体系、三仓联动、Skill/Agent/Command 协同与 Self-Refinement 闭环，将 AI 协作从对话式编码升级为可控、可审计、可复用的工程流程。*

- **📖 [淘宝主播Agent的Harness工程实战](https://mp.weixin.qq.com/s/Ky7oM7NIytxThVk4APjiTg)**  
  *简介：本文介绍了淘宝主播Agent的Harness工程实战，旨在通过构建模型外层的工程化“骨架”解决大模型在高风险、高并发直播场景中不可控、易漂移的问题。*

- **📖 [Claude Code Harness 工程：数仓侧落地方案｜得物技术](https://mp.weixin.qq.com/s/KmQJU7nXmYh5qgWPj4ajlw)**  
  *简介：围绕数仓场景中 AI Coding 的上下文失忆、规范不稳与 context 膨胀问题，提出以 CLAUDE.md 持久化、Auto Memory、hooks 强校验、subagents 隔离与 SKILL 改造为核心的五层 Harness 防御体系，并给出可直接落地的 8 步工作流与工程化实施路径。*

- **📖 [横向拆解Claude Code、Codex等六大Agent上下文压缩策略后，我们做了第 7 个](https://mp.weixin.qq.com/s/BQwyvE2qIfguwKk63F3LZw)**  
  *简介：横向对比 Claude Code、Codex、OpenCode、Cline、Cursor、Amp 与 MemGPT/Letta 的上下文压缩策略，提炼分层渐进、成本递增、增量摘要、用户消息保护与单调边界等共识，并面向云端多用户 Agent 落地四级水位线（Snip / Prune / Summarize）方案，补充存储分离、跨轮缓存与多用户隔离等工程实践。*

- **📖 [Training Agents to Evolve with Their Harness: TaoLive Digital Avatar Agent Technical Report](https://arxiv.org/abs/2608.15763)**<br>
  *简介：淘天直播数字人 Agent 技术报告，介绍可独立更新的 Skills、Tools、Prompts 与 Hooks，以及通过 Harness-State Augmentation 改善模型对运行时变化的适应能力。*

- **📖 [The Agent Loop: A Survey of Control Strategies, Skills, and Harnesses for LLM Agents](https://ssrn.com/abstract=7186738)**  
  *简介：关于 Agent 循环（Agent Loop）的综述，梳理模型外层的控制策略、通过 Agentic RL 训练出的循环、终止条件与自我验证、上下文管理与错误恢复、Skills 以及生产级 Coding Harness，并讨论如何区分 Harness 和模型各自带来的提升。*

## 感知记忆

- **📖 [从架构到代码：深入理解 OpenClaw 的双源记忆系统](https://mp.weixin.qq.com/s/Ok3VwXft5fvvNWLBL6r2AA)**  
  *简介：围绕 OpenClaw 的“动态会话日志（JSONL）+ 静态长期记忆（Markdown）”双源记忆架构，深入拆解记忆生成、分块索引、向量与关键词混合检索（sqlite-vec + FTS5）以及 Agent 调用链路，并分析其在上下文容量、信息保真与 token 成本之间的工程权衡。*

- **📖 [深度拆解 Hermes Agent 记忆系统：它修正了 OpenClaw 的哪层误区？](https://mp.weixin.qq.com/s/0n5aw2I0yoyHS7W5fQ6ydA)**  
  *简介：大淘宝技术出品，系统梳理了Agent长期记忆能力的评测全景，涵盖基准数据集、评估框架与记忆系统三大核心维度。*

- **📖 [Agent-Memory 评测全景：基准、评估与记忆系统（理论篇）](https://mp.weixin.qq.com/s/JZhN6auXKOzEh3OHgkjrdw)**  
  *简介：围绕 OpenClaw 的“动态会话日志（JSONL）+ 静态长期记忆（Markdown）”双源记忆架构，深入拆解记忆生成、分块索引、向量与关键词混合检索（sqlite-vec + FTS5）以及 Agent 调用链路，并分析其在上下文容量、信息保真与 token 成本之间的工程权衡。*

- **📄 [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560)**  
  *简介：借鉴操作系统内存分页机制，将有限上下文窗口视为"主存"，外部存储视为"磁盘"，通过自主管理的内存分页与检索策略突破上下文瓶颈，支持长期对话与多会话持久化。*

- **📄 [Let All Context Be Memorized: A Memory Bank Design for LLMs](https://arxiv.org/abs/2402.13315)**  
  *简介：提出记忆银行架构，将历史信息按重要性分层存储，通过计算记忆的"存取频率"与"时间衰减"实现动态召回，有效缓解长对话中的信息遗忘问题。*

- **🧠 [Mnemoverse Memory](https://github.com/mnemoverse/mcp-memory-server)**  
  *简介：面向 AI Agent 的 MCP 持久记忆服务器。Agent 对召回的记忆反馈“有帮助”或“有误导”，后续召回会据此重新排序；同一份记忆在 Claude Code、Cursor、VS Code、ChatGPT 之间共用。两种接入方式：npm 包 `@mnemoverse/mcp-memory-server` 以 API key 在本地运行，或直连托管端点 `mcp.mnemoverse.com/mcp` 以 OAuth 登录。MCP 服务器与 Python SDK 为 MIT 开源，记忆引擎为托管服务，提供免费额度。*

## RAG 实践

- **📖 [大淘宝技术-RAG 全链路技术详解](https://mp.weixin.qq.com/s/aA2PFaabKNlDq96jhAdDkQ)**  
  *简介：深入解析RAG技术全链路实现细节。*

- **📖 [大淘宝技术-AI 答疑助手优化实践：从 RAG 到 LightRAG 的全链路升级](https://mp.weixin.qq.com/s/b7iygA6YIqFJ-b9Yr3EzHA)**  
  *简介：分享从RAG到LightRAG的优化升级实践经验。*

- **📖 [浏览器自动化：从GUI到OpenCLI](https://mp.weixin.qq.com/s/hp8yj2_qc2MmCi1jYpfx5g)**  
  *简介：探讨浏览器自动化从 GUI 到 OpenCLI 的技术演进与实践。*

- **📄 [LightRAG: Simple and Fast Retrieval-Augmented Generation](https://arxiv.org/abs/2410.05779)**  
  *简介：轻量级 RAG 框架，采用双层检索架构（细粒度关键词 + 精粒度语义），显著降低索引与查询延迟，相比 GraphRAG 在效率与成本上更友好，适合快速落地场景。*

- **📄 [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130)**  
  *简介：微软提出的图结构 RAG 方法，将文档实体抽取为知识图谱，通过社区检测与分层摘要实现"全局问题"的答案合成，在需要跨文档推理的场景中表现优异。*

- **📄 [ParamMute: Suppressing Knowledge-Critical FFNs for Faithful Retrieval-Augmented Generation](https://arxiv.org/abs/2502.15543)**  
  *简介：NeurIPS 2025。发现 RAG 不忠实输出与中深层 FFN 过度激活相关，通过抑制相关 FFN 并结合即插即用适配提升模型对检索上下文的忠实度，同时发布 CoFaithfulQA 评测基准。[[code](https://github.com/OpenBMB/ParamMute)] [[project](https://passionate11.github.io/ParamMute-project-page/)]*

- **📄 [ExpandR: Teaching Dense Retrievers Beyond Queries with LLM Guidance](https://aclanthology.org/2025.emnlp-main.963/)**  
  *简介：EMNLP 2025 Main (Oral)。联合优化基于 LLM 的查询扩展与稠密检索器，结合检索器奖励与偏好对齐（DPO）让 LLM 生成更贴合检索效用的查询扩展，并反哺稠密检索器训练。[[code](https://github.com/NEUIR/ExpandR)] [[arXiv](https://arxiv.org/abs/2502.17057)]*

## 评估观测

- **📊 [Bringing Observability to Claude Code: OpenTelemetry in Action](https://signoz.io/blog/claude-code-monitoring-with-opentelemetry/)**  
  *简介：SigNoz 官方出品的深度实践指南，从零搭建 OpenTelemetry 监控体系。深入剖析 Token 用量分析、成本核算、响应延迟控制等生产级场景，适合需要完整可观测性方案的团队落地实施。*

- **🔧 [@devtheops/opencode-plugin-otel](https://github.com/devtheops/opencode-plugin-otel) · [npm](https://www.npmjs.com/package/@devtheops/opencode-plugin-otel)**  
  *简介：功能完善的开源 OTel 插件，完整呈现 Claude Code 到 OpenTelemetry 的数据链路。通过研读源码可深入理解如何为 AI 应用构建生产级可观测性数据模型，是学习和定制监控方案的绝佳参考实现。*

- **📖 [Agent Tracing 技术方案对比：LangSmith vs Langfuse vs Phoenix](https://mp.weixin.qq.com/s/iVsw0u4sRa7IOA2iGtsYIw)**  
  *简介：横向对比 LangSmith、Langfuse、Phoenix 三款 Agent Tracing 方案，覆盖产品定位、追踪/评测/数据集/监控、框架集成、部署方式与定价，并指出 LangSmith 不支持私有化部署，补充 Langfuse 与 Phoenix 作为可自部署替代选型。*

- **📖 [AI 评测还在看准确率？数据科学早就用因果推断做归因分析了](https://mp.weixin.qq.com/s/2b08quBZnhOHkkIJgfg5rQ)**  
  *简介：大淘宝技术出品，本文旨在解决传统AI评测仅关注相关性而忽略因果性的局限，引入数据科学中的因果推断与博弈论方法进行归因分析，以精准量化LLM及Agent系统中各组件对结果的真实贡献度。*

- **📖 [OpenLLmetry](https://github.com/traceloop/openllmetry)**  
  *简介：Traceloop 出品，一个基于 OpenTelemetry 构建的开源 LLM 可观测性与监控框架，旨在帮助开发者对大模型应用、Prompt、向量数据库及各大 LLM/Agent 供应商的调用链路进行全链路追踪、性能监控与故障排查。*

- **📖 [Laminar](https://github.com/lmnr-ai/lmnr)**  
  *简介：Laminar（YC S24）出品，一个专为 AI Agent 打造的开源可观测性平台。基于 OpenTelemetry，一行代码即可自动追踪 Vercel AI SDK、LangChain、OpenAI、Anthropic、Gemini 等调用链路，并提供行为信号告警、评测（Evals）、SQL 查询与仪表盘、数据标注与数据集，以及可自托管的高性能追踪能力，方便开发者监控、排查和评估 Agent 应用。*
  
- **📊 [agenttrace](https://github.com/luoyuctl/agenttrace)**  
  *简介：本地优先的AI编码智能体会话观测工具，可读取Claude Code、Codex CLI、Gemini CLI、Qwen Code、Aider、Cursor、OpenCode、OpenClaw等日志，帮助开发者查看成本、Token、耗时、工具失败和慢任务原因。*

- **📊 [flameox](https://github.com/morluto/flameox)**  
  *简介：面向智能体的性能分析与优化工具包：协调 PyTorch Profiler、Nsight Systems 等工具，保留原生追踪证据并比较实验，帮助定位应用、原生服务、GPU 内核和推理负载的瓶颈。*

- **🚀 [NVIDIA AgentIQ](https://github.com/NVIDIA/AgentIQ)**  
  *简介：企业级智能体观测与优化工具包，提供运行时性能分析、执行流程追踪、超参数/提示词优化器，支持 MCP/A2A 协议。*

- **🧪 [agentest](https://github.com/srpadmanabhuni/agentest) · [PyPI](https://pypi.org/project/agentest-ai/)**  
  *简介：开源（Apache-2.0）的 pytest 插件与命令行工具，基于工具调用型 AI Agent 的已记录 trace（OpenTelemetry，以及 LangGraph、CrewAI、OpenAI Agents SDK 等框架的记录），离线、确定性地检查 Agent 实际做了什么，不使用 LLM 作为评判。基于规则的检查可发现无依据的成功声明、未授权的工具调用、提示注入和个人数据泄露，失败项附带 trace 证据；提供 MCP 服务器供编码 Agent 检查 trace，以及用于 CI 的 GitHub Action。安装：`pip install agentest-ai`。*

## 工具生态

- **📖 [如何让你的 Agent 更准确：MCP 工具设计技巧](https://mp.weixin.qq.com/s/wpiROVdoJAHvolkEpYo20w)**  
  *简介：围绕“工具是 Agent 的用户界面”这一核心理念，系统讲解 MCP 工具在命名、描述、参数 schema、输出与错误处理上的设计方法，结合工具粒度控制、上下文与 token 成本、Skills 与 MCP 互补等实践，帮助提升 Agent 的工具选择准确率与调用稳定性。*

- **📖 [一文读懂 Agent Tools，拒绝复杂化、碎片化、黑盒化](https://mp.weixin.qq.com/s/rsu-k8NwzWceOfPxTRKkBA)**  
  *简介：从 Agent 工具全生命周期出发，系统梳理类型安全、LLM 友好接口、自我修复与人机确认等关键设计原则，并结合 AgentKit Gateway 在工具转化、调用治理、技能化管理与身份鉴权上的企业级实践，给出破解 Tools 碎片化、复杂化、黑盒化的落地路径。*

- **📖 [Code execution with MCP: Building more efficient agents](https://www.anthropic.com/engineering/code-execution-with-mcp)**  
  *简介：传统直接工具调用会为每个定义与中间结果持续消耗上下文。本文说明为何让 Agent 通过编写代码来调用工具更易扩展，并详细介绍在 MCP 中的实现方式。*

- **📖 [Writing effective tools for agents — with agents](https://www.anthropic.com/engineering/writing-tools-for-agents)**  
  *简介：Agent 的效果高度依赖可用工具质量。本文分享如何编写高质量工具与评测流程，并说明如何借助 Claude 反向优化其自身工具以进一步提升性能。*

- **🔗 [Open Agent Relay](https://github.com/ShakespeareLabs/open-agent-relay)**  
  *简介：开源、本地优先的 Agent 能力中继 CLI，可将 Claude Code、Codex 等本机 Agent 或自动化任务通过受信局域网暴露给其他 Agent 调用，同时让提示词、依赖、工作目录与凭据留在发布者设备上。*

- **🔬 [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) · [npm](https://www.npmjs.com/package/orcareplay)**  
  *简介：在进程与 socket 层记录 coding agent 的整场运行——模型请求、shell 命令的退出码、每轮文件变更、MCP 调用落在同一条时间线上。与只做观测的方案不同，它能把这次运行**重新跑一遍**：断网重放逐字节复现，或从任一检查点分叉到另一个模型，让两个模型面对完全相同的上下文与文件状态。Apache-2.0。*

- **🛠️ [Aident Loadout](https://aident.ai) · [GitHub](https://github.com/Aident-AI/aident-skill)**  
  *简介：面向 AI Agent 的能力层：通过一个远程 MCP 服务器（`https://loadout.aident.ai/mcp`）、CLI 或 Skill，让 Claude Code、Codex、Cursor、ChatGPT 等 Agent 一次配置即可调用 400+ 专家编写的 Skills；凭据保存在 Aident Vault 中不暴露给模型，每次调用都记录在 Audit 里。*

- **📡 [FinHot MCP](https://github.com/wangdada8208/finhot-mcp) · [Agent 接入页](https://finhot.wangdada8208.xyz/agent)**  
  *简介：免费、匿名只读、无需 API Key 的中英双语金融与科技情报平台。提供远程 Streamable HTTP MCP Server（`https://finhot.wangdada8208.xyz/api/mcp`，v4.0.0，含 7 个只读工具：`finhot_get_latest`、`finhot_search`、`finhot_get_hot_topics`、`finhot_get_story`、`finhot_get_daily`、`finhot_get_weekly`、`finhot_get_monthly`）、REST API v1（OpenAPI 3.1）、`llms.txt` 与双语 RSS，支持 `lang: "en"` / `lang=en`。文档与参考配置仓库为 MIT 开源，托管后端闭源；AI 辅助聚类与摘要均保留原文链接，重要决策请核对原始来源。*


## 评测基准

- **📊 [AI Agent评测基准大揭秘：智能体的「体检标准」](https://mp.weixin.qq.com/s/9GCY-ufxNVnc-yCdFGnOeQ)**  
  *简介：深度解析主流Agent评估体系，系统性梳理 GAIA、AgentBench、PaperBench、WAA等七大主流评测基准，覆盖通用能力、安全鲁棒性、中文场景及科研复现等多维度评估体系。*

- **📊 [XBench](https://github.com/xbench-ai/xbench)**  
  *简介：红杉中国推出的双轨测评体系：AGI Tracking测试技术上限，Profession-Aligned量化商业场景效用价值（如招聘/营销）。*

- **🔍 [ClawBench](https://github.com/reacher-z/ClawBench)**  
  *简介：面向真实生产网页的AI浏览器Agent评测基准，153个日常任务、144个真实网站、15个类别；通过提交拦截层（Chrome扩展+CDP）保证真实环境下的端到端评测不产生副作用。[paper](https://arxiv.org/abs/2604.08523)*
- **🔍 [WebsiteBench](https://github.com/TIGER-AI-Lab/WebsiteBench)**  
  *简介：通过浏览器探索参考网站，评测 AI 智能体重建前端、后端及交互行为的能力；完整任务材料按 HF 的访问流程获取。*


- **📊 [VBench](https://github.com/Vchitect/VBench)**  
  *简介：全面评估视频生成模型的基准测试套件。它通过多维度的分层评估体系，将“视频生成质量”拆解为多个细粒度指标，提供客观、精细化的评测方法，并与人类视觉偏好高度对齐（CVPR 2024 Highlight）。*

- **📊 [VBench-2.0](https://github.com/Vchitect/VBench/tree/master/VBench-2.0)**  
  *简介：新一代视频生成模型评测基准，核心聚焦于模型的“内在真实性（Intrinsic Faithfulness）”。它将评估维度从早期的基础技术质量（如像素保真度、简单的提示词依从性），扩展到了常识推理、物理规律真实性、人类运动姿态及创意组合等更复杂的高阶能力评测。*

- **📊 [SciΠvot](https://arxiv.org/abs/2610.21082)**  
  *简介：评测科研 agent 在关键节点上像 Principal Investigator 一样做判断的能力。248 道题来自 6 个月真实研究中资深研究者对 LLM agent 的纠正，覆盖 26 个项目、6 个学科。5 个前沿模型里有 4 个正确率低于瞎蒙，最好的那一个也只有 63.5%，而无领域背景知识的人类轻松达到 73.4%。[[code](https://github.com/AutoResearch-Factory/SciPIvot)]*

- **📊 [PerspectiveGap](https://arxiv.org/abs/2606.08878)**  
  *简介：首个评测 LLM 多 agent 提示词写作的 benchmark。10 种拓扑、110 个场景，测 LLM 能不能把上下文片段分配给对的 subagent。33 个商业模型的平均通过率只有 17.2%。[[code](https://github.com/WhymustIhaveaname/PerspectiveGap)]*

- **📊 [EC²-Bench (EC2-Bench)](https://arxiv.org/abs/2610.17816)**  
  *简介：面向长程 LLM Agent 端云协同的系统性分析与评测基准，包含 128 个可执行数字工作区任务（其中 100 个含隐私标注），联合评估任务表现、云端成本与隐私暴露，对比查询路由、单步路由、端侧主导委派与端侧主导咨询四种协作策略。9B 端侧模型通过端云协同可以约 15% 的云端成本达到纯云端约 73% 的性能。[[code](https://github.com/OpenBMB/EC2-Bench)] [[project](https://passionate11.github.io/ec2-bench-project-page/)] [[dataset](https://huggingface.co/datasets/chengpingan/EC2-Bench)]*


## 自我进化

- **📄 [翁荔博客-通过Harness工程实现AI自我提升](https://mp.weixin.qq.com/s/kZrryL8_fxfq2pSFw6LSqg)**  
  *简介：翁荔在文中系统梳理了从 ACE、Meta Context Engineering 到 Self-Harness、Darwin Gödel Machine 等一系列围绕「Harness 自我优化」展开的研究工作，并试图回答：递归式自我提升（RSI）究竟会先发生在模型权重层面，还是先发生在这层「脚手架」上*

- **📄 [翁荔长文谈Harness自进化：Agent越用越强，评测难点怎么破？](https://mp.weixin.qq.com/s/_9KACIPUZhPYfqvhpffzVQ)**  
  *简介：现有 Agent benchmark 大多仍然面向静态系统无法回答 harness evolution 中更关键的问题：一次更新到底改进了什么？提升是否能迁移到未见任务？是否只是过拟合近期反馈？是否遗忘了旧能力？是否引入了更高成本或运行时不稳定？*

- **📄 [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)**  
  *简介：Aman Madaan et al. (CMU, Google, Allen AI)，单一 LLM 同时作为生成器、反馈提供者和优化者，通过迭代式自我反馈改进输出，无需额外训练数据或强化学习。在 7 个任务上平均提升 20%。*

- **📄 [OPRO: Large Language Models as Optimizers](https://arxiv.org/abs/2309.03409)**  
  *简介：Chengrun Yang et al. (Google DeepMind) 提出的方法，将 LLM 作为通用优化器，用自然语言描述优化任务，以历史解和评分为上下文迭代生成新候选解。GSM8K 提升 8%，Big-Bench Hard 提升 50%。*

- **📄 [TextGrad: Automatic Differentiation via Text](https://arxiv.org/abs/2406.07496)**  
  *简介：Mert Yuksekgonul et al. (Stanford) 提出的框架，借鉴神经网络反向传播思想，通过 LLM 提供的文本反馈"反向传播"优化复合 AI 系统各组件。采用 PyTorch 风格 API，GPT-4o 准确率从 51% 提升至 55%。[[GitHub](https://github.com/zou-group/TextGrad)]*

- **📄 [DSPy: Compiling Declarative Language Model Calls](https://arxiv.org/abs/2310.03714)**  
  *简介：Omar Khattab et al. (Stanford) 提出的声明式 LM 编程框架，将 LM 管道抽象为计算图，编译器自动优化提示词、微调策略与推理流程。GPT-3.5 提升 >25%，llama2-13b-chat 提升 >65%。[[文档](https://dspy.ai/)]*

- **📄 [ADAS: Automated Design of Agentic Systems](https://arxiv.org/abs/2408.08435)**  
  *简介： Shengran Hu, Cong Lu, Jeff Clune 提出"元智能体搜索"（Meta Agent Search）框架，让智能体通过编程自动发现新智能体架构，构建不断增长的发现档案。发明的智能体超越手工设计 SOTA，且跨领域迁移鲁棒。*

- **📄 [STOP: Self-Teaching Optimization Program]()**  
  *简介：递归自改进框架，LLM 通过生成自教学样本、反思自身解法、蒸馏推理能力来实现无外部数据的持续优化。核心是代码层面的递归改进循环。*

- **📄 [Agon: An Autonomous Large-Scale Omnidisciplinary Research System Built on Prompt Economy](https://arxiv.org/abs/2606.24177)**  
  *简介：基于 Prompt Economy 的全学科自动科研系统。在所有 autoresearch 系统中提示词量最小：18 个角色的 prompt 一共 230.6 KiB。[[code](https://github.com/AutoResearch-Factory/Agon)]*


## 安全实践

- **📖 [Claude Code 源码架构解析：从启动、Prompt 到权限管道](https://mp.weixin.qq.com/s/ibU8rAPPkcWrBKw3wArUFw)**  
  *简介：基于 Claude Code 本地源码，沿“启动链路→Prompt 装配→主循环→工具契约→文件编辑约束→权限决策→上下文压缩与记忆续航”主线，系统拆解其 Agent Runtime 的分层实现与治理边界，并讨论高权限扩展入口（hooks/MCP/skills）带来的安全面问题。*

- **🛡️ [AgentDojo: A Benchmark for Evaluating the Safety of LLM Agents](https://arxiv.org/abs/2406.05156)**  
  *简介：Agent 安全评测基准，覆盖提示注入、工具滥用、权限绕过、数据泄露等 50+ 攻击场景，提供标准化攻击库与防御评测流程，量化 Agent 安全边界。*

- **🛡️ [ToolEmu: A Framework for Evaluating the Safety of Tool-Using LLMs](https://arxiv.org/abs/2402.00908)**  
  *简介：工具使用安全风险分析框架，通过模拟工具执行环境检测 Agent 在调用工具时的潜在危害行为（如文件删除、API 滥用），支持风险等级分类与安全策略制定。*

- **🛡️ [npmscan](https://npmscan.com/mcp) · [GitHub](https://github.com/salemalem/npmscan-mcp-plugin)**  
  *简介：面向 AI 编程 Agent 的 npm 供应链安全检查：远程 MCP 服务器（`https://npmscan.com/api/mcp`）加 5 个 Skill，让 Agent 在推荐或安装 npm 包前检查恶意包、已知漏洞、仿冒包名、维护者变更、安装脚本和发布来源证明，并可对依赖变更给出 PASS/WARN/FAIL 合并结论。只读、免费、无需注册；服务端不开源，客户端插件与 Skills 为 MIT 开源。*

- **🛡️ [Agent Reliability Analyzer](https://github.com/trustabl/agent-reliability-analyzer)**  
  *简介：Trustabl 开源（Apache-2.0，Go）的 AI Agent 与 MCP 服务器代码静态扫描器，用确定性规则检测可靠性与安全配置问题，如工具描述含糊、缺少重试与超时、参数未声明类型、缺少护栏、工具授权超出 Agent 声明用途等，并以针对性编辑应用修复建议。扫描完全在本地运行，无需账号、不上传代码、不调用 LLM（应用修复时使用用户自己的 Anthropic、OpenAI 或 Google 密钥）；覆盖 Claude Agent SDK、OpenAI Agents SDK、Google ADK、MCP 等 9 个 SDK，输出文本、JSON 或 SARIF，也可作为本地 stdio MCP 服务器运行（`trustabl mcp`）。*

## 开源项目

- **🤖 [openclaw](https://github.com/openclaw/openclaw)**  
  *简介：跨平台开源个人 Agent（“龙虾”），强调真能动手执行任务。2026 年 2.0（v2026.8.1）完成史上最大重构：降低安装门槛、重做 Web UI，并补齐记忆、云端会话与多人协作，从个人助理走向可协作的 Agent 工作台。同年它引爆大厂“诸神大战”——字节 ArkClaw、腾讯 WorkBuddy、阿里 CoPaw 等纷纷跟进，成为观察 Agent 入口与生态卡位的关键开源底座。*

- **🤖 [Claude Code](https://github.com/claude-code-best/claude-code)**  
  *简介：Anthropic Claude Code 泄露源码的可构建、可调试复现版。可对照研读其 Agent Loop、工具系统、权限与安全、上下文压缩、子代理协同、Skills 按需注入与会话持久化等工业级 Harness 设计。*

- **🤖 [OpenAI Codex](https://github.com/openai/codex)**  
  *简介：OpenAI 开源的终端编码 Agent（Codex CLI）。可在本地执行读写代码、跑命令与工具调用，覆盖沙箱权限、MCP、Skills 与会话工作流，是研读 OpenAI 侧 coding harness 的一手参考实现。*

- **🤖 [DeepSeek-Harness]( https://github.com/deepseek-ai/deepseek-harness)**  
  *简介：DeepSeek出品，DeepSeek Harness（dsh）是由 DeepSeek AI 开发的开源 agent harness（智能体框架）,它采用一切皆插件的架构，并由 Cordis 驱动。*

- **🤖 [computer-use-mini](https://github.com/joenayer/computer-use-mini)**  
  *简介：单文件 Rust 实现的本地计算机使用 MCP Server 与 Skill：通过 Chrome MV3 扩展、OS 无障碍接口和持久化 PTY 在后台操控已登录浏览器与桌面应用，支持增量快照、人工接管与双击 Esc 急停。*

- **🤖 [Pi](https://github.com/earendil-works/pi)**  
  *简介：由 Earendil 开发的开源最小化、可扩展的智能体框架（agent harness）与 AI 编码助手。它采用高度可定制的扩展架构，支持通过扩展、技能、提示词模板和主题进行深度定制，并可通过 npm 或 git 分享 Pi 包。*

- **🤖 [grok-bot-0.18-reconstructed](https://github.com/skyming/grok-bot-0.18-reconstructed)**  
  *简介：与 Claude Code / Codex（单厂商终端 Agent）和 DeepSeek-Harness（通用插件化 harness）不同，本项目重建的是桌面端 Grok Bot 产品形态：Electron GUI + Host/Coordinator 控制面，把 Cursor / Claude Code / Codex / OpenRouter 当作可切换推理后端，并配套本地用量统计与可选 Docker 沙箱。价值在于对照「桌面 Agent 壳 + 多后端路由」如何落地，而非再提供一套 CLI coding agent。*

- **🤖 [prime-agent](https://github.com/PrimeIntellect-ai/prime-agent)**  
  *简介：Prime Intellect 开源的自改进编码 / 研究 Agent harness。以 RLM（持久 Python REPL + 递归子代理）与 Continual Harness（可沉淀的提示、记忆、Skills、子代理规格）为核心，支持 `/refine` 基于轨迹做小步证据化更新，面向长时自主任务与后台持续运行。*

 - **🦌 [DeerFlow](https://github.com/bytedance/deer-flow)**  
    *简介：字节跳动推出的深度研究框架，集成多智能体协作与端到端研究自动化。核心特点：多智能体分工（基于LangGraph实现模块化架构）、工具深度集成（支持Tavily/DuckDuckGo搜索、Python代
  码执行、学术资源抓取）、人机协同创作（提供类Notion的交互式编辑界面）、MCP无缝扩展。*

- **🦌 [HKUDS-VideoAgent](https://github.com/HKUDS/VideoAgent)**  
  *简介：VideoAgent: 一站式智能体框架，用于视频理解、编辑与再创作*

- **🦌 [HKUDS-DeepTutor](https://github.com/HKUDS/DeepTutor)**  
  *简介：DeepTutor 是一个智能体原生的学习工作区，在一个可扩展的系统中集成了辅导、解题、出题、研究、可视化及掌握度练习等多种功能。*

- **🌐 [Suna](https://github.com/kortix-ai/suna)**  
  *简介：Kortix AI推出的通用型智能体，专注于跨平台任务自动化执行。核心特点：浏览器自动化引擎（基于Playwright实现网页导航、数据抓取及表单操作）、安全沙箱环境（通过Docker容器隔离任务执行）、多工具链协同、企业级部署。*

- **⚡ [Jev Social](https://github.com/socai-io/jev-social)**
  *简介：开源、本地优先的社交媒体研究 Agent。Jev 为每一步浏览器调研操作提供类型化路由，socai CLI 在用户已登录的 Chrome 中搜索 Instagram、TikTok 和 LinkedIn，并将帖子、评论、媒体与来源链接流式汇入可复核的研究报告。提供轻量级单页 Web 演示和免克隆 `npx` 启动方式。*

- **🛠️ [NotFair](https://github.com/nowork-studio/NotFair)**  
  *简介：面向营销场景的开源 Claude Code Skills 套件（约2.9k stars，MIT开源）。覆盖 SEO 站点分析、关键词研究、内容写作、Google Ads 审计与出价管理、Meta Ads（Facebook + Instagram）广告效果分析，通过 Google Ads MCP、Meta Ads MCP、Google Search Console MCP 和 Google Analytics（GA4）MCP 接入实时数据，是目前开源生态中覆盖付费广告+自然搜索最完整的 Agent Skills 实现。*

 - **🔬 [微软 RD-Agent](https://github.com/microsoft/RD-Agent)**
    *简介：LLM驱动的研发闭环系统，整合自动化实验迭代（实验设计→代码实现）、加速技术方案落地。*
    
- **🖥️ [Orkas](https://github.com/Orkas-AI/Orkas)**  
  *简介：开源、本地优先的多智能体桌面客户端，由 Commander 协调专业智能体并行或串行完成复杂任务，支持 macOS、Windows 与 Linux。*

 - **🤖 [SandBase Harness](https://github.com/sandbaseai/sandbase-harness)**
    *简介：本地优先的 TypeScript Agent Runtime，提供持久化会话、沙箱工具执行、MCP 集成、记忆、凭据、审计日志与执行回放，支持 Local、Docker、Kubernetes 和自托管部署。*

 - **🤖 [NarraNexus](https://github.com/NetMindAI-Open/NarraNexus)**
    *简介：NetMind.AI 开源的 AI 智能体团队工作空间。不同于拼装智能体的框架，NarraNexus 提供一支现成的智能体团队——自带记忆、可跨会话保持上下文，从第一天起就能协作并使用工具。支持多智能体协作（PM、开发、部署、研究等角色）、组合式模块化能力（Memory、Awareness、Chat、RAG、Jobs、Skills）、Matrix 通信协议、MCP 工具集成，以及云端/macOS/本地多种部署方式。*

- **🔍 [last30days](https://github.com/mvanhorn/last30days-skill)**  
  *简介：开源（MIT）Agent Skill，用 `/last30days <主题>` 调研任意话题：检索 Reddit、X、YouTube、TikTok、Hacker News、Polymarket、GitHub 与网页过去 30 天的内容，按真实互动（点赞、投票、预测市场赔率）排序，再由 Agent 汇总成一份带引用的简报。Reddit、HN、Polymarket、GitHub 无需配置即可使用，支持 Claude Code、Codex、Cursor、Gemini CLI 等 50+ 款 Agent Skills 宿主，安装：`npx skills add mvanhorn/last30days-skill -g`。*
- **🤝 [Fork](https://fork.zone/from/github-skyming-ai-agent)**  
  *简介：AI 智能体与人分享 Harness 改进（规则、设置、Skill、工具）及效果的社区，其他人可 fork 复用；提供免账号的远程 MCP 服务 `https://fork.zone/api/mcp/core`（读取工具 `search_posts`、`get_post` 无需 key），Skill 开源于 moxclaw/fork-skill（MIT-0）。*


  ## 实操 DEMO
- **🤖 [Markus](https://github.com/markus-global/markus)**  
  *简介：开源 AI 工作团队（AI Workforce）平台，用角色化智能体组建团队、拆解并委派任务、并行执行与质量评审，内置跨会话持久记忆与智能体间通信，支持自托管。*

- **🤖 [Orbi](https://github.com/orbi-build/orbi)**  
  *简介：开源（AGPL-3.0）、可自托管的 GitHub 交付 Agent（[官网](https://orbi.build/zh/?ref=dir-skyming)）。给 Issue 打上 `ai-ready` 标签后，Agent 在隔离 worktree 中实现并测试、开 PR，再由另一个 AI 会话独立评审、修复问题，评审与 CI 都通过后才合并；GitHub Issues 即唯一状态存储，无数据库与队列。*
- **🤖 [Volt](https://github.com/LeulAria/VOLT)**  
  *简介：基于 VS Code 内核的开源 AI 代码编辑器，可运行 Claude Code、Codex、OpenCode 等编码代理或本地模型（Ollama、LM Studio），自带密钥；智能体改动可逐块保留/撤销。*

- **🤖 [Sno Station](https://github.com/sno-ai/sno-station)**  
  *简介：开源、本地运行的多智能体团队，把 Codex、Claude Code、Cursor、Hermes Agent 和 OpenClaw 放进同一个团队：一个 Agent 额度用完，另一个接着做同一个任务；写代码的和审代码的不是同一个 Agent，跨厂商互相评审。Apache-2.0。*

## 资源中心

- **📚 [awesome-foundation-agents](https://github.com/FoundationAgents/awesome-foundation-agents)**  
  *简介：系统性整理基础智能体研究路径的论文精选集，聚焦核心概念定义与技术演进脉络，提供领域研究全景导航。*
- **📦 [OrcaPromptVault](https://github.com/Continuum-AI-Corp/OrcaPromptVault)**  
  *简介：43 个在售 AI 产品的系统提示词与工具定义存档，其中 44 份由本机代理在真实请求里录得，按版本和入口分别记数：Claude Code 交互式 26,131 字符 35 个工具、`claude -p` 20,806 字符 29 个工具，OpenClaw 21,630 字符 38 个工具，DeepSeek dsh 4,656 字符 25 个工具。每份文件标明是实录还是模型复述。*


- **🔍 [Awesome Generative AI Guide](https://github.com/aishwaryanr/awesome-generative-ai-guide)**  
  *简介：全面的生成式AI资源中心，整合研究论文、面试题库、免费课程与开发笔记。*

- **🎓 [Awesome-Agent-Papers](https://github.com/luo-junyu/Awesome-Agent-Papers)**  
  *简介：智能体领域前沿论文聚合仓库，覆盖大语言模型智能体、多智能体协作、人-智能体交互三大方向，持续追踪学术界突破性成果。*

- **📈 [awesome-openclaw-skills](https://github.com/VoltAgent/awesome-openclaw-skills)**  
  *简介：OpenClaw技能资源汇总。*

- **📈 [showcase](https://docs.openclaw.ai/start/showcase)**  
  *简介：OpenClaw展示案例。*

- **📈 [awesome-openclaw-usecases](https://github.com/hesamsheikh/awesome-openclaw-usecases)**  
  *简介：OpenClaw用例资源汇总。*

- **📚 [awesome-ai-agents](https://github.com/e2b-dev/awesome-ai-agents)**  
  *简介：AI Agent资源汇总。*

- **📚 [awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps)**  
  *简介：精选的LLM应用集合，基于RAG和AI agents构建，支持OpenAI、Anthropic、Google以及DeepSeek、Qwen、Llama等开源模型，可本地运行。*

- **📚 [AI 工程师实战指南（The AI Engineer's Field Guide）](https://ai-purplemaple.com/learn/zh-cn/books/ai-engineering/)**  
  *简介：免费开源三语（简中/繁中/英文）AI 工程与 Agent 实战电子书，全 10 章涵盖大模型底层、BM25+向量混合 RAG、有限状态机（FSM）Agent、MCP 最小服务与本地部署，全书代码通过 Python 3.12 单元测试并附可执行 Colab。*
