<p align="center">
  <img src="shayne-github-banner.png" alt="Shayne · 深圳 · RAG 与多智能体系统开发" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/Syuuuuuuuuu?tab=repositories">全部项目</a> ·
  <a href="#前沿笔记">前沿笔记</a> ·
  <a href="#english">English</a> ·
  <a href="mailto:Syuuuuuuuuu2026@outlook.com">Email</a>
</p>

# 你好，我是 Shayne 👋

我在深圳做全栈 AI 开发，专注于**检索增强生成（RAG）与多智能体系统**。

> 老师纠正了 AI 的一次回答。下一个学生换个说法来问，AI 还能答对吗？

这是我做 [Agent-Loop][loop] 的出发点。遇到没把握的问题，助手会转给老师。老师补充的答案会进入知识库，下一次咨询时就能检索到。打开执行轨迹，还能看到助手查了哪些资料、调用了哪些工具，以及在哪一步决定转人工。

## 项目与教程

| 项目 | 可以动手试什么 | 从这里开始 |
| --- | --- | --- |
| [Agent-Loop][loop] | 用离线模拟模型跑一遍课程咨询，观察老师补充答案前后的变化。 | [冒烟测试][smoke] |
| [GraphRAG][graph] | 用同一段约 300 字的三国故事，对比手写实现、微软 GraphRAG 和 LightRAG 的答案与图谱。 | [从零构图][scratch] |
| [Deep Research Agent][research] | 给出一个调研题目，回答助手的追问，再沿着报告里的引用核对原文。 | [启动与 API][api] |
| [MCP 共享服务][mcp] | 让客服和写作助手共用模型网关、检索、记忆和提示词服务，按项目查看调用记录。 | [启动指南][start] |
| [Enterprise AI Platform][platform] | 在同一套运行时里编排模型、工具和工作流，查看多个 Agent 如何分工。 | [协作示例][team] |

## 前沿笔记

**2026 年 12 月** · 我从三篇预印本和一份工程报告里挑了四个问题。以下是实验计划，还没有实测结果。

### 01　检索变好了，为什么问答分数没变？

研究者在[五个多跳问答基准][ladder]上用同一模型作答，只改变它能看到的证据。有些题目已经点出了所有关键人物，模型很容易跳过中间的检索步骤。

我想给三国故事设计两组题。一组直接点名人物，另一组只给关系线索，必须先找出中间人才能作答。分别测试**不给资料、向量检索、图检索、直接给出正确原文**四种条件，同时记录答案正确率和关键证据召回率。

### 02　报告里的链接能打开，原文就支持结论吗？

一项[引用核验研究][claims]比较了普通 RAG 和能反复搜索的 Agent。多轮检索带来的收益随模型和任务而变。

我想把调研报告拆成可以逐条核对的陈述。比如原文只说“在一个数据集上更快”，报告却写成“在所有任务上更快”，这条引用就应判为**证据不足**。比较两种检索方式时，我会同时看有原文支持的陈述占比和每份报告的检索成本。

### 03　只改上课时间，AI 会把教室也忘了吗？

[AgentForgetBench][memory] 分别检查两件事。过期信息清掉了吗？仍然有效的信息有没有被误删？

我想用课程咨询做个小测试。先告诉助手“周六在 302 教室上课”，再补一句“改到周日”。隔几轮分别问时间和地点。答案要同时保留**周日和 302 教室**。用这道题就能比较整段改写和逐条更新的差别。

### 04　多几个 Agent，能让调研更快吗？

[Anthropic 的多智能体实验][scaling]考察了团队规模、耗时和计算成本之间的关系。我想在同一批调研题上，给两种方案相同的总 token 预算。

- **单 Agent** 依次搜索、写作、核对引用。
- **多 Agent** 并行搜集不同来源，再由一个 Agent 汇总并核对引用。

我会先比较两组报告的引用支持率，再看完成时间和重复检索次数，判断哪些题目值得并行处理。

## 工程实践

- **Agent Harness**　我用 [DeepSeek Harness][harness] 做过模型接入与工具调用的解耦。换模型时，我关心同一组任务能否继续完成，以及失败发生在哪次工具调用。
- **MCP 网关**　[2026-07-28 版规范][spec]为工具列表提供了缓存提示。下一步想验证不同租户看到的工具是否正确，以及权限变化后旧列表何时失效。
- **常用技术**　Python、FastAPI、LangGraph、PostgreSQL / pgvector、Milvus、Redis、Docker。前端用 Vue 和 Next.js。

写代码之外，我喜欢听后摇、喝咖啡，带着相机在深圳街头找好吃的。欢迎[给我写信][mail]，尤其想听听你遇到过哪些“检索到了，模型却答错了”的例子。

---

## English

I’m **Shayne**, a full-stack AI engineer in Shenzhen, China. I build retrieval systems and agents that use tools, work together, and learn from human feedback.

I started [Agent-Loop][loop] with a question. When a teacher corrects the assistant, can it answer the next student who asks the same thing in different words? The assistant hands uncertain cases to a teacher, stores the correction for retrieval, and shows each tool call in the execution trace. You can [try the workflow offline][smoke] with a mock model.

### Projects and tutorials

- **[GraphRAG][graph]** — Compare a [from-scratch implementation][scratch], Microsoft GraphRAG, and LightRAG on the same short story from the Three Kingdoms era.
- **[Deep Research Agent][research]** — Refine a research question through follow-up questions, search the web, and trace the report’s claims back to their sources. [Setup and API][api]
- **[MCP Shared Services][mcp]** — Run a support assistant and a writing assistant against shared model, retrieval, memory, and prompt services. [Demo setup][start]
- **[Enterprise AI Platform][platform]** — Combine models, tools, and workflows in one runtime. [Multi-agent example][team]

### Research questions · December 2026

These are experiments I’d like to run.

| Question | How I’d test it |
| --- | --- |
| [When does graph retrieval help?][ladder] | Compare questions that name every character with ones that require finding an unnamed intermediary. Measure both answer accuracy and evidence recall. |
| [Do citations support the claims?][claims] | Compare single-pass and iterative retrieval on the share of supported claims and the cost per report. |
| [What survives a memory update?][memory] | Move a class from Saturday to Sunday. Check that the assistant remembers both the new day and the unchanged room number. |
| [When does parallel research pay off?][scaling] | Give one agent and a team the same total token budget. Compare citation support, elapsed time, and duplicate searches. |

I’ve also worked on separating model providers from tools in [DeepSeek Harness][harness]. For shared MCP gateways, I’m interested in how [tool list caching][spec] behaves when tenant permissions change.

[Browse my repositories](https://github.com/Syuuuuuuuuu?tab=repositories) · [Get in touch][mail]

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=Syuuuuuuuuu&amp;label=Profile%20Views&amp;color=0e75b6&amp;style=flat" alt="Profile views" />
  <img src="https://img.shields.io/github/followers/Syuuuuuuuuu?style=flat&amp;label=Followers&amp;color=0e75b6&amp;logo=github&amp;logoColor=white" alt="GitHub followers" />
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
