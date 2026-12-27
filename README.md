<!-- ============================ BANNER ============================ -->
<p align="center">
  <a href="https://github.com/Syuuuuuuuuu">
    <img
      src="shayne-github-banner.png"
      alt="Shayne · 深圳 · AI 生态架构方向 · RAG 与多智能体系统"
      title="SHAYNE — Full-Stack AI Engineer"
      width="100%"
    />
  </a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=25&duration=3100&pause=1600&color=00B9DB&center=true&vCenter=true&width=820&height=52&lines=Hi%2C+I%27m+Shayne.+Welcome+to+my+GitHub.;I+build+agents+that+learn+from+human+feedback.;One+person.+One+Agent+Loop.+Still+building." width="90%" alt="Hi, I'm Shayne. I build agents that learn from human feedback." />
</p>

<p align="center">
  <strong>AI 生态架构 · 全栈 AI 工程师 · 中国深圳</strong><br/>
  <sub>AI Ecosystem Architecture &nbsp; / &nbsp; Retrieval-Augmented Generation &nbsp; / &nbsp; Multi-Agent Systems</sub>
</p>

<p align="center">
  <a href="#architecture">生态架构</a> &nbsp;·&nbsp;
  <a href="#projects">开源项目</a> &nbsp;·&nbsp;
  <a href="#research">前沿研究</a> &nbsp;·&nbsp;
  <a href="#writing">写作与教学</a> &nbsp;·&nbsp;
  <a href="#stack">技术栈</a> &nbsp;·&nbsp;
  <a href="#english">English</a> &nbsp;·&nbsp;
  <a href="mailto:Syuuuuuuuuu2026@outlook.com">Email</a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Syuuuuuuuuu&label=Profile%20Views&color=136D85&style=flat" alt="Profile Views" />
  <img src="https://img.shields.io/github/followers/Syuuuuuuuuu?style=flat&label=Followers&color=136D85&logo=github&logoColor=white" alt="GitHub Followers" />
  <img src="https://img.shields.io/badge/Agent-Builder-7057CC?style=flat" alt="Agent Builder" />
  <img src="https://img.shields.io/badge/RAG-Engineer-09836F?style=flat" alt="RAG Engineer" />
  <img src="https://img.shields.io/badge/Harness-Engineering-C76536?style=flat" alt="Harness Engineering" />
</p>

---

<details open>
<summary><b>🌏 中文 · Chinese</b></summary>

## ✨ 关于我 · About

你好，我是 **Shayne**。我在深圳做全栈 AI 开发，从检索增强生成（RAG）、Agent Loop 一路做到多智能体编排和企业 AI 平台。我的目标是成为一名 **AI 生态架构师**。

我写过一个课程咨询助手。碰到答不上的问题，它会开一张工单，请老师接手。老师补上一条解释后，下一个学生换个说法再问，助手就有了一条可以检索的经验。这个小功能让我开始思考一个更大的问题。

> **一个人教会了一个 Agent，怎样让一整个团队受益？**
>
> 老师能修正知识，开发者能复用工具，运营能追查一次错误回答。每个人都能用自己熟悉的方式参与系统的改进。这就是我想构建的 AI 生态。

<a name="architecture"></a>

## 🧬 AI 生态架构 · AI Ecosystem Architecture

如果课程咨询、智能客服和调研助手共用一套 AI 平台，我会把**业务规则留在应用里**，把**模型、知识、工具和评测做成共享服务**。每个应用有自己的访问范围，运行时负责把一次请求组织成可检查的执行过程。

![AI 生态参考架构。Agent 运行时连接业务应用、知识与记忆、模型与工具、评测与反馈，底层统一处理租户隔离、权限、配额和审计。](ai-ecosystem.svg)

这张图是我对几个项目的架构归纳。下面用一个具体问题，拆开看各层如何协作。

### 一次请求如何走完整个系统？

> 学生问：“我上周报的周六班刚改了时间，这周还去 302 吗？”

| 环节 | 系统要做的判断 | 对应的工程设计 |
| --- | --- | --- |
| **01 · 理解任务** | 学生报的是哪个班？如果有两个周六班，先追问课程名。 | 会话状态、意图识别、澄清问题 |
| **02 · 找到证据** | 用报名信息确认班级，查最新调课通知，区分生效时间与发布时间。 | 元数据过滤、混合检索、重排 |
| **03 · 调用工具** | 通过授权的课表工具核实教室，只读取当前学生有权访问的记录。 | MCP、工具参数校验、租户隔离 |
| **04 · 验证回答** | 如果通知只写了改期，课表又查不到教室，就明确说地点待确认，交给老师处理。 | 证据核对、人工接管、执行轨迹 |
| **05 · 吸收反馈** | 老师确认后，更新对应班级的记录，把这次冲突加入回归用例。 | 数据版本、记忆更新、回归评测 |

### 我重点打磨的三个部分

**🧠 知识与记忆 · Context Engineering**

课程规则适合放进知识库，实时课表交给业务系统，学生刚才说的“这个周末”留在会话里。三类信息的有效期、可信来源和访问权限各不相同。排查一次错误回答时，我会沿着检索、重排和生成三个环节，找到证据第一次丢失的位置。

**⚙️ 运行时 · Harness Engineering**

我用 [DeepSeek Harness][harness] 做过模型接入与工具调用的解耦。模型适配器处理不同厂商的请求和响应，工具层定义可执行的动作，Agent Loop 管理执行顺序、超时和停止条件。换模型时，可以在同一组任务上对比工具选择、完成率和成本。

**🕸️ 多智能体协作 · Multi-Agent Systems**

课程查询通常只需要一条短流程。技术调研则可以把检索任务按来源拆开，并行收集论文、官方文档和项目代码。交接时保留原文片段、链接和待核实的问题，最后由核验环节逐条检查结论。这样也能追查一处错误最早出现在哪次交接。

<details>
<summary><b>🔍 展开查看我会如何验收这套架构</b></summary>

| 要验证什么 | 我会怎样测试 |
| --- | --- |
| 知识有没有串用 | 让两个租户使用同名课程和不同课表，检查检索结果、工具返回和最终引用。 |
| 换模型会不会退化 | 固定任务、工具和总预算，比较任务完成率、工具参数错误率、P95 延迟和每次成功的成本。 |
| 工具出错能否收尾 | 模拟超时、空结果和相互冲突的记录，检查重试上限、追问与人工接管。 |
| 纠正一次能否举一反三 | 改写原问题，再加入一个相似但不适用的班级，分别检查正确复用与错误套用。 |

</details>

---

<a name="projects"></a>

## 🚀 开源项目 · Selected Projects

### [Agent-Loop][loop]　·　能向老师请教的课程顾问

`Python` `FastAPI` `Agent Loop` `Human-in-the-loop`

从一条没答上的咨询开始，观察助手如何选工具、转人工、接收老师的补充，再检索新知识。默认的模拟模型支持离线演示，适合逐步查看执行轨迹。

[查看项目][loop]　↗　[阅读冒烟测试][smoke]　·　[English guide](https://github.com/Syuuuuuuuuu/Agent-Loop/blob/main/README.en.md)

### [Enterprise AI Platform][platform]　·　企业 AI 应用运行时

`FastAPI` `Next.js` `PostgreSQL` `MCP` `A2A`

把 Agent、模型、提示词、记忆和工具组合成应用，统一管理版本、权限、配额和评测。可以从一个天气助手开始，再看多工具调用和多智能体之间的任务交接。

[架构与部署][platform]　↗　[多智能体协作示例][team]　·　[全部示例](https://github.com/Syuuuuuuuuu/enterprise-ai-platform/tree/main/examples)

### [GraphRAG][graph]　·　用三国故事读懂知识图谱

`GraphRAG` `LightRAG` `Knowledge Graph`

用一段约 300 字的三国故事和同一组问题，对比从零实现、微软 GraphRAG 与 LightRAG。打开交互式图谱，看看人物关系如何变成检索线索。

[从零构图][scratch]　·　[Microsoft GraphRAG](https://github.com/Syuuuuuuuuu/graph_rag/tree/main/demos/demo2_ms_graphrag)　·　[LightRAG](https://github.com/Syuuuuuuuuu/graph_rag/tree/main/demos/demo3_lightrag)

### [MCP Shared Services][mcp]　·　两个应用，共用四项服务

`MCP` `LLM Gateway` `RAG` `Memory`

以智能客服和写作助手为例，把模型接入、知识检索、会话记忆和提示词管理拆成共享服务。通过网关按项目认证、分配额度、记录调用。

[阅读教程][mcp]　↗　[启动双应用演示][start]　·　[查看网关代码](https://github.com/Syuuuuuuuuu/mcp-shared-services/tree/main/mcp-demo/gateway)

### [AI Deep Research Agent][research]　·　从调研问题到带出处的报告

`Qwen Deep Research` `Vue` `FastAPI` `Docker Compose`

先通过反问确定调研边界，再多轮联网搜索并整理引用。项目也提供通用对话模式，可以沿着“决策 → 调用工具 → 观察结果”的循环理解 Agent 如何工作。

[项目仓库][research]　↗　[快速开始与 API 文档][api]

<p align="center"><a href="https://github.com/Syuuuuuuuuu?tab=repositories"><b>浏览全部仓库 ↗</b></a></p>

---

<a name="research"></a>

## 🔬 前沿研究与复现 · Research Lab

**2026 年 12 月**　以下是我想用现有项目验证的四个问题。论文和工程报告提供思路，实验结果待测。

| 研究方向 | 我想怎么验证 | 参考资料 |
| --- | --- | --- |
| **多跳检索** | 把三国故事的题目分成“直接点名”和“需要找出中间人物”两组，比较向量检索与图检索的证据召回率。 | [多跳问答基准审查][ladder] |
| **Agentic RAG** | 将报告拆成单条陈述，核对每条引用能否支撑结论，比较单次检索和多轮搜索的质量与成本。 | [引用核验研究][claims] |
| **长期记忆** | 把上课时间从周六改到周日，再分别追问时间与教室，检查旧时间是否被清除、原地点是否保留。 | [AgentForgetBench][memory] |
| **多智能体协作** | 固定总 token 预算，让单个 Agent 与并行团队完成同一份调研，比较耗时、重复搜索和引用准确性。 | [Anthropic 团队实验][scaling] |

**协议跟踪**　[MCP 2026-07-28 规范][spec]为工具列表提供了缓存提示。我想在共享网关里验证一个边界情况。管理员收回某个工具的使用权限后，客户端何时更新列表？即使客户端还保留旧列表，服务端也应拒绝越权调用。

<a name="writing"></a>

## 📚 写作与教学 · Writing & Teaching

我喜欢把一个工程问题拆成可以运行的小实验。读完一章，最好能改一个参数、换一份数据，亲眼看到结果为什么变了。

| 专题 | 主要内容 | 进度 |
| --- | --- | --- |
| [《GraphRAG 上手教程》][graph] | 从三国故事抽取关系，搭建三种实现，比较检索结果 | 🟢 已公开 |
| [《MCP 多项目共享服务》][mcp] | 20 章正文、4 个附录，配套客服与写作助手演示 | 🟢 已公开 |
| 《RAG 系统生产环境踩坑实录》 | 定位混合检索和重排中的漏召回 | 📝 整理中 |
| 《Agent Loop 从原理到实现》 | 工具选择、停止条件与人工反馈 | 🧪 筹备中 |
| 《Harness 底座设计模式》 | 如何替换模型，保持工具接口与回归用例稳定 | 📐 规划中 |

---

<a name="stack"></a>

## 🛠️ 技术栈 · Tech Stack

#### 智能体与检索 &nbsp; / &nbsp; Agents & Retrieval

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1f7e4a?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-6b4fbb?style=flat-square&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-007acc?style=flat-square&logo=modelcontextprotocol&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-ff6f00?style=flat-square&logo=elasticsearch&logoColor=white)
![Agent Loop](https://img.shields.io/badge/Agent%20Loop-8b5cf6?style=flat-square&logo=circleci&logoColor=white)
![Harness Engineering](https://img.shields.io/badge/Harness%20Engineering-d73a4a?style=flat-square&logo=harness&logoColor=white)

#### 后端与数据 &nbsp; / &nbsp; Backend & Data

![FastAPI](https://img.shields.io/badge/FastAPI-059669?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![pgvector](https://img.shields.io/badge/pgvector-4169e1?style=flat-square&logo=postgresql&logoColor=white)
![Milvus](https://img.shields.io/badge/Milvus-0033a0?style=flat-square&logo=milvus&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-dc382d?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ed?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-f14e32?style=flat-square&logo=git&logoColor=white)

#### 模型训练与推理 &nbsp; / &nbsp; Training & Inference

![PyTorch](https://img.shields.io/badge/PyTorch-ee4c2c?style=flat-square&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-ff6f00?style=flat-square&logo=huggingface&logoColor=white)
![LLaMA-Factory](https://img.shields.io/badge/LLaMA--Factory-1565c0?style=flat-square&logo=huggingface&logoColor=white)
![LoRA](https://img.shields.io/badge/LoRA-c62828?style=flat-square&logo=pytorch&logoColor=white)
![QLoRA](https://img.shields.io/badge/QLoRA-e65100?style=flat-square&logo=pytorch&logoColor=white)
![vLLM](https://img.shields.io/badge/vLLM-4caf50?style=flat-square&logo=python&logoColor=white)

#### 开发与观测 &nbsp; / &nbsp; Development & Tracing

![Claude Code](https://img.shields.io/badge/Claude%20Code-5a29c4?style=flat-square&logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/Codex-007acc?style=flat-square&logo=openai&logoColor=white)
![Cursor](https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white)
![LangSmith](https://img.shields.io/badge/LangSmith-f09b3e?style=flat-square&logo=langchain&logoColor=white)
![structlog](https://img.shields.io/badge/structlog-3d8c40?style=flat-square&logo=python&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-f05032?style=flat-square&logo=githubactions&logoColor=white)

<details>
<summary><b>🧰 更多工具与实践方向</b></summary>

- **编排与工具**　Deep Agents、DeepSeek Harness、Function Calling、MCP Server
- **数据与调优**　NumPy、Pandas、SFT、DPO、ModelScope
- **前端与交付**　Vue、React、Next.js、TypeScript、Docker Compose
- **调试与评测**　结构化日志、调用链追踪、轨迹回放、离线回归测试

</details>

## 💎 我在意的事 · Engineering Principles

- **Agent as a product**　把“学生能不能确认上课地点”写进验收条件，工具调用成功只是其中一步。
- **Code is cheap, context is king**　新增一条记忆时，先想清楚它来自哪里、谁能看到、何时失效。
- **Knowledge flows**　让一次人工纠偏留下可复用的知识，也留下一道能发现同类错误的测试题。

## 🎧 代码之外 · Off the Clock

写代码时听电子乐、后摇和游戏原声。合上电脑后，我喜欢带着相机在深圳街头闲逛，找一杯好咖啡，或者一家值得再去的小店。

## 🤝 一起构建 · Connect

欢迎带着真实的失败案例来聊。如果你遇到过“资料明明检索到了，Agent 还是答错了”，一段脱敏的问题、预期答案和实际输出，就是很好的讨论起点。

**[给我写信][mail]**　·　**[查看 GitHub](https://github.com/Syuuuuuuuuu)**　·　欢迎在对应项目提交 Issue 或 PR

</details>

<a name="english"></a>

<details>
<summary><b>🌐 English · About, architecture, projects & research</b></summary>

## Hi, I’m Shayne 👋

I’m a full-stack AI engineer based in Shenzhen, China. My work spans retrieval, tool use, multi-agent orchestration, and the infrastructure that connects them. My long-term goal is to become an **AI ecosystem architect**.

A course advisor I built can hand a difficult question to a teacher. The teacher’s answer becomes searchable, so another student can benefit from the correction even if they phrase the question differently. That led me to a larger design question.

> **When one person teaches one agent, how can the whole team benefit?**

### 🧬 AI ecosystem architecture

I keep business rules close to each application and share model access, retrieval, tools, and evaluation across applications. An agent runtime coordinates the work. Tenant boundaries, access checks, quotas, and audit logs apply throughout.

Take a student asking whether a rescheduled class still meets in room 302. The assistant needs to identify the class, find the latest notice, and check the schedule. If the notice only confirms a new date and the room is missing from the schedule, it should tell the student what is known and ask a teacher to confirm the rest.

Three engineering decisions matter to me here.

- **Context engineering** — Course policies, live schedules, and conversation history have different sources of truth, permissions, and expiration dates.
- **Harness engineering** — Separating model adapters, tools, and loop controls lets me compare models against the same tasks and trace failed calls.
- **Multi-agent systems** — For research, parallel workers can gather papers, documentation, and code. Each handoff should include the source passage, its URL, and any open questions.

### 🚀 Selected projects

| Project | What to explore |
| --- | --- |
| [Agent-Loop][loop] | Follow a teacher’s correction through a course advisor’s retrieval loop. [Offline smoke test][smoke] |
| [Enterprise AI Platform][platform] | Compose models, tools, memory, and workflows in one runtime. [Multi-agent example][team] |
| [GraphRAG][graph] | Compare three graph retrieval approaches on a short Three Kingdoms story. [Build it from scratch][scratch] |
| [MCP Shared Services][mcp] | Learn how two applications share four services through a gateway. [Demo setup][start] |
| [Deep Research Agent][research] | Refine a question, run searches, and trace claims back to their sources. [API guide][api] |

### 🔬 Research plans · December 2026

- [Multi-hop retrieval][ladder] — Test whether graph retrieval helps when the question leaves an intermediate character unnamed.
- [Claim verification][claims] — Check whether each source actually supports the report’s wording.
- [Memory updates][memory] — Change the day of a class and check whether the room number survives.
- [Agent teams][scaling] — Compare speed and citation quality under the same total token budget.

### 📚 Writing & life outside code

My published tutorials cover [GraphRAG][graph] and [shared MCP infrastructure][mcp]. I’m also collecting lessons from production RAG failures and planning guides to agent loops and harness design.

Away from the keyboard, I listen to post-rock and electronic music, explore Shenzhen with a camera, and look for good coffee. [Email me][mail] if you have a tricky retrieval failure to share.

</details>

---

<p align="center">
  <b>让 Agent 理解世界，让知识流动起来。</b><br/>
  <samp>One person. One Agent Loop. Still building.</samp>
</p>

[loop]: https://github.com/Syuuuuuuuuu/Agent-Loop
[smoke]: https://github.com/Syuuuuuuuuu/Agent-Loop/blob/main/_smoke_test.py
[graph]: https://github.com/Syuuuuuuuuu/graph_rag
[scratch]: https://github.com/Syuuuuuuuuu/graph_rag/tree/main/demos/demo1_scratch
[research]: https://github.com/Syuuuuuuuuu/AI_Agent
[api]: https://github.com/Syuuuuuuuuu/AI_Agent/blob/master/AI%20Agent/README.md
[mcp]: https://github.com/Syuuuuuuuuu/mcp-shared-services
[start]: https://github.com/Syuuuuuuuuu/mcp-shared-services/blob/main/mcp-demo/STARTUP.md
[platform]: https://github.com/Syuuuuuuuuu/enterprise-ai-platform
[team]: https://github.com/Syuuuuuuuuu/enterprise-ai-platform/tree/main/examples/multi_agent_collaboration
[ladder]: https://arxiv.org/abs/2612.35738
[claims]: https://arxiv.org/abs/2612.14537
[memory]: https://arxiv.org/abs/2612.33038
[scaling]: https://www.anthropic.com/institute/scaling-agents
[harness]: https://www.deepseek.com/harness/en/
[spec]: https://blog.modelcontextprotocol.io/posts/2026-07-28/
[mail]: mailto:Syuuuuuuuuu2026@outlook.com
