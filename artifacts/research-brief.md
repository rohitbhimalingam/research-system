# Research Brief: Filesystem-Based AI Workflows and Agents

## Research question

How are filesystem-based approaches changing the way AI workflows and agents are designed?

## Scope and assumptions

This brief examines:

- Files as persistent context and state for AI coding agents and knowledge workflows.
- The relationship between filesystem-based approaches and agent frameworks.
- Practical use cases and architecture patterns.
- Reliability, security, governance, and cost trade-offs.

The term **filesystem-based** is used broadly. It includes human-readable instruction files, notes and memory files, repository artifacts, local databases or checkpoints stored on disk, and protocol-mediated access to files. It does **not** mean that every agent stateful design necessarily uses a conventional local filesystem. LangGraph, for example, separates thread-scoped checkpoints from cross-thread stores and can use PostgreSQL or SQLite rather than a raw local folder. [LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

## Executive summary

Filesystem-based approaches are shifting agent design from fully ephemeral prompts toward durable, inspectable, versionable project context. Instruction files such as `AGENTS.md` or `CLAUDE.md` allow teams to specify repository conventions once and have them loaded across runs. Agent-specific memory files can capture preferences and recurring project knowledge. Protocols such as MCP also let agents treat files and other resources as standardized, controllable inputs and expose file-modifying operations through tools.

This is not simply a replacement for agent frameworks. Filesystem context supplies **durable information and artifacts**, while frameworks supply **control flow, tool orchestration, durable execution, retries, and human approval points**. In mature designs, these layers are combined: a graph or agent loop manages work, a filesystem or database stores state, and tools or MCP servers provide mediated access.

The main benefit is legibility: developers can inspect, review, edit, and version the context that affects an agent. The main risk is that persisted files become a high-privilege attack surface. Files may contain stale instructions, sensitive data, or indirect prompt-injection content. Therefore, instruction files should be treated as untrusted inputs where appropriate, access should follow least privilege, and consequential actions should require validation or human approval.

## Key findings

### 1. Persistent instructions turn projects into agent-readable operating context

Claude Code reads `CLAUDE.md` or compatible `AGENTS.md` files at session start and can also maintain an automatic memory file containing user corrections and project-specific patterns. Claude distinguishes written instructions from enforced configuration: it presents memory as context rather than a security boundary, and requires hooks or other code for actions that must be blocked regardless of model judgment. [Anthropic, “How Claude remembers your project”](https://code.claude.com/docs/en/memory)

Codex uses `AGENTS.md` as a precedence-based instruction chain. Global files define personal or organizational defaults, project files define repository expectations, and nested files can add directory-specific overrides. Codex merges files from broad to specific scope, with closer files later in the combined guidance and a default size limit of 32 KiB. [OpenAI, “Custom instructions with AGENTS.md”](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

**Interpretation:** These systems move part of application configuration out of individual prompts and into the project itself. This improves repeatability and onboarding, but also creates a persistent behavioral dependency on repository content.

### 2. Filesystem state gives agents continuity beyond the chat window

Three distinct kinds of state should be separated:

1. **Prompt or instruction state**: files defining how work should be performed.
2. **Working state**: plans, intermediate artifacts, drafts, tool outputs, and task logs.
3. **Domain or memory state**: preferences, facts, records, or knowledge that should survive across conversations or threads.

LangGraph describes short-term, thread-scoped state as checkpoints and long-term, cross-thread state as stores. A store can hold user preferences or shared knowledge, while a checkpointer supports continuity, fault recovery, human intervention, and replay. The framework also warns that in-memory implementations do not survive process restarts, and that checkpoints can grow without a retention policy. [LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

**Interpretation:** A plain Markdown file can be a convenient human-readable memory surface, but database-backed checkpoints or stores may be more suitable when concurrency, schema validation, retention, or transactional updates matter.

### 3. MCP standardizes read and write access to filesystem-adjacent resources

The Model Context Protocol (MCP) defines tools, resources, and prompts. Resources are passive read-only context sources such as file contents or API documentation; tools are model-requested operations whose schemas and server code perform actions; prompts are reusable templates. MCP servers can expose filesystem access and may require user consent before tool execution. [MCP, “Understanding MCP servers”](https://modelcontextprotocol.io/docs/learn/server-concepts)

**Interpretation:** MCP changes the architectural boundary between the model and the filesystem. Instead of embedding a direct file API in every agent, a client can discover server capabilities and call them through a common protocol. However, discovery and consent do not replace authorization or sandboxing.

### 4. Frameworks and filesystem approaches operate at different levels

LangGraph is a low-level orchestration runtime for long-running, stateful agents. It represents workflows as graphs of shared state, nodes, and edges, and supports both deterministic steps and model-driven steps. It provides durable execution, streaming, persistence, and human-in-the-loop checkpoints while not prescribing prompts or a fixed agent architecture. [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)

Filesystem-based instruction and artifact patterns, by contrast, act as project-local interfaces: they make context visible and portable across compatible agents and tools. They are particularly easy to use in coding environments, but may be less structured than typed framework state.

**Practical comparison**

| Dimension | Filesystem-oriented approach | Agent framework/runtime |
|---|---|---|
| Strength | Human-readable, editable, inspectable, versionable | Typed state, control flow, retries, resumability |
| Persistent context | Markdown, JSON, plans, logs, repositories | Checkpoints, stores, databases |
| Security boundary | Weak unless tool and OS permissions enforce it | Can incorporate policy gates and human approval |
| Best fit | Project conventions and artifacts | Long-running or branching multi-step workflows |
| Limitations | Ambiguity, stale files, inconsistent formats | Greater setup and infrastructure complexity |

The approaches are complementary rather than mutually exclusive. An agent framework can read repository instructions and write durable artifacts while a graph runtime separately checkpoints execution state.

### 5. Practical use cases are expanding beyond chat memory

- **Repository-aware software work:** instruction files encode build commands, review rules, architecture conventions, and path-specific overrides. This can reduce repeated prompting and coordinate multiple agents over the same codebase.
- **Long-running coding or review sessions:** agents maintain plans, patches, test logs, and intermediate findings as artifacts, allowing work to resume after interruption.
- **Knowledge work:** a local or shared document directory can serve as a searchable resource base. MCP resources expose approved documents to a model without necessarily copying all of them into the prompt.
- **Human-in-the-loop workflows:** checkpoints or files can hold a proposed change until a person reviews it, after which the agent continues or rolls back.
- **Team and organizational defaults:** global instruction files can encode preferred tools and policies, while project overrides adapt behavior for individual repositories.
- **Subagents:** parent agents can distribute specialized tasks to subagents that share or isolate selected files and memory, depending on the design.

These use cases are supported by the combination of the sources above, but some are design patterns or interpretations rather than independently benchmarked claims. No production benchmark demonstrating broad accuracy improvements was located in the sources consulted.

## Supporting evidence and source links

1. **Anthropic, “How Claude remembers your project”** — Issuing organization: Anthropic. Publication date: not displayed in the fetched page. The page says each session starts with a fresh context window and that `CLAUDE.md`/`AGENTS.md` files and automatic memory carry knowledge across sessions. It also states that memory is context rather than enforced configuration. [Source](https://code.claude.com/docs/en/memory)

2. **OpenAI, “Custom instructions with AGENTS.md”** — Issuing organization: OpenAI. Publication date: not displayed in the fetched page. It documents global, project, and nested discovery, precedence, merge behavior, size limits, and repository-specific instruction use. [Source](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

3. **LangGraph, “Persistence”** — Issuing organization: LangChain. Publication date: not displayed in the fetched page. It distinguishes thread-scoped checkpointers from cross-thread stores and explains SQLite/PostgreSQL options, memory limitations, and retention risks. [Source](https://docs.langchain.com/oss/python/langgraph/persistence)

4. **LangGraph, “LangGraph overview”** — Issuing organization: LangChain. Publication date: not displayed in the fetched page. It defines LangGraph as a low-level runtime for stateful agents and identifies durable execution, human-in-the-loop, and persistence as core capabilities. [Source](https://docs.langchain.com/oss/python/langgraph/overview)

5. **Model Context Protocol, “Understanding MCP servers”** — Issuing organization: Model Context Protocol project. Documentation version in the fetched URL: 2026-07-28. It defines resources, tools, prompts, schema-based tool execution, and consent-oriented tool calling. [Source](https://modelcontextprotocol.io/docs/learn/server-concepts)

6. **OWASP, “LLM01:2025 Prompt Injection”** — Issuing organization: OWASP GenAI Security Project. Label: 2025. It documents direct and indirect prompt injection, including instruction text in external files, and recommends least privilege, filtering, constrained behavior, and deterministic output validation. [Source](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

7. **OWASP, “Agentic AI – Threats and Mitigations”** — Issuing organization: OWASP Agentic Security Initiative. Publication date: February 17, 2025. It provides a threat-model-oriented reference for risks introduced by increasingly autonomous LLM systems. [Source](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)

8. **NIST, “Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile”** — Issuing organization: NIST. Publication date: 2024; DOI: 10.6028/NIST.AI.600-1. It provides a risk-management context for generative-AI systems, including governance and risk considerations. The PDF was consulted, but direct text extraction in this environment was unreliable. [Source](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)

## Conflicting evidence

No direct factual contradiction was found among the consulted sources. However, the sources reveal a conceptual distinction rather than disagreement:

- Instruction-file documentation presents Markdown memory as persistent context, while the same documentation cautions that it is not an enforced security boundary.
- Framework documentation describes databases or stores as production-grade state, while filesystem approaches demonstrate greater inspectability and simplicity. The choice is therefore contextual, not a settled winner.
- MCP documentation describes resources as passive data and tools as actions, but filesystem-based tools can still receive untrusted content and produce consequential writes. Protocol boundaries do not eliminate prompt-injection or authorization risk.

## Limitations and uncertainties

- The public web search results were incomplete and not consistently relevant; the final set emphasizes first-party documentation and established security guidance.
- The Claude, OpenAI, LangGraph, and MCP pages did not expose clear publication dates in the fetched material, so exact publication dates are not asserted.
- The NIST PDF could be identified bibliographically, but its text could not be reliably extracted for a detailed claim-by-claim review in this session.
- No quantitative benchmark or controlled study was located that measures whether filesystem memory improves task success across agent systems.
- Vendor documentation demonstrates intended behavior and supported features, not independent evidence of security or reliability in all deployments.
- The 2026 MCP and current 2026 documentation pages may reflect APIs and behavior beyond the question writer's expected context. The brief does not assume backward compatibility with older MCP or agent implementations.

## Unanswered questions

- At what memory size or update frequency do Markdown files become less reliable than structured stores?
- How do organizations version, audit, and revoke agent-written memory without losing useful history?
- What benchmarks best compare filesystem context, retrieval systems, graph state, and database-backed memory?
- How should agent instructions distinguish immutable policy from editable project context?
- What permission model most effectively prevents indirect prompt injection from repository files or local documents?
- How do hidden or nested instruction files affect the behavior of multi-agent systems?

## Sources consulted

- [Anthropic, “How Claude remembers your project”](https://code.claude.com/docs/en/memory)
- [OpenAI, “Custom instructions with AGENTS.md”](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [LangGraph, “LangGraph overview”](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph, “Persistence”](https://docs.langchain.com/oss/python/langgraph/persistence)
- [Model Context Protocol, “Understanding MCP servers”](https://modelcontextprotocol.io/docs/learn/server-concepts)
- [OWASP, “LLM01:2025 Prompt Injection”](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [OWASP, “Agentic AI – Threats and Mitigations”](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
- [NIST, “Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile”](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
