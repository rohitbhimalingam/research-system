# How Filesystem-Based Approaches Are Changing AI Agents

## Executive summary

Filesystem-based approaches are making AI workflows more durable and inspectable. Instead of relying only on a prompt that disappears after a chat, agents can read project instructions, maintain memory files, and preserve plans, logs, and intermediate artifacts. Files such as `AGENTS.md` or `CLAUDE.md` can provide persistent project conventions, while tools and protocols can give agents standardized access to documents and write operations.

Files do not replace agent frameworks. They provide a human-readable place for context and artifacts, but frameworks provide control flow, state management, retries, and approval points. LangGraph, for example, separates short-term thread checkpoints from long-term stores and can use databases rather than ordinary folders for persistence. [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview) [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

The change offers clear benefits: users can review, edit, and version the context influencing an agent. It also introduces risk. Instructions stored in files may be stale, inaccurate, or malicious; files can expose sensitive data or contain indirect prompt-injection instructions. Access controls, least privilege, validation, and human approval remain necessary.

## Introduction and scope

This report asks how filesystem-based approaches are changing the design of AI workflows and agents. It considers:

- persistent context and state in files;
- differences and overlaps between filesystem approaches and agent frameworks;
- practical use cases;
- security, reliability, and governance concerns.

For this report, “filesystem-based” includes instruction files, memory files, repository artifacts, local databases or checkpoints, and protocol-mediated access to files. It does not mean that every stateful agent stores data in a conventional local folder.

The intended audience is a first-year computer science student learning AI engineering. The report distinguishes documented features from interpretations and explicitly identifies limitations in the evidence.

## Main findings and analysis

### Persistent instructions move behavior outside individual prompts

Many coding agents begin a session with a fresh model context. To preserve useful information between sessions, they can read instruction and memory files.

Claude Code reads `CLAUDE.md` or compatible `AGENTS.md` files at session start and can maintain automatic memory based on corrections and project patterns. The documentation distinguishes instructions from enforced configuration: memory and instruction files provide context, but hooks or application code are needed to block an action regardless of model judgment. [Anthropic, “How Claude remembers your project”](https://code.claude.com/docs/en/memory)

OpenAI Codex similarly uses `AGENTS.md` as an instruction chain. Global files define personal or organizational defaults, repository files define project expectations, and nested files can add directory-specific rules. Codex merges these files from broad to specific scope, with closer files overriding earlier guidance. It also limits the combined instructions to a configured size, with 32 KiB as the default. [OpenAI, “Custom instructions with AGENTS.md”](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

The architectural effect is significant. Team conventions can live in the project instead of in every chat message. This can reduce repeated prompting and make agent behavior easier for developers to inspect. At the same time, repository instructions become persistent behavioral dependencies: a missing, outdated, or malicious file can affect many future sessions.

### Agent state can be divided into context, working state, and domain memory

Persistent state has more than one purpose. It can contain:

1. **Prompt or instruction state**, such as build commands and review rules.
2. **Working state**, such as plans, patches, test logs, and intermediate outputs.
3. **Domain memory**, such as preferences, facts, and knowledge intended to survive across conversations.

LangGraph describes two related persistence mechanisms. A checkpointer stores thread-scoped graph snapshots for conversation continuity, recovery, human review, and replay. A store holds application-defined information across threads, such as user preferences or shared facts. Both mechanisms can be combined. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

A Markdown file is convenient for human-readable instructions and artifacts, but it is not automatically a complete state-management system. It lacks built-in conventions for concurrency, validation, transactions, or retention. Database-backed checkpoints and stores may be more suitable when these properties matter. LangGraph documentation also warns that in-memory state is lost when a process restarts and that checkpoints can grow without a retention policy. [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

### Protocol-based tools make filesystem access more standardized

The Model Context Protocol (MCP) separates an agent application's interface into tools, resources, and prompts:

- **Resources** are passive, read-only context sources such as file contents or API documentation.
- **Tools** are operations requested by the model and executed by server code.
- **Prompts** are reusable templates that guide interaction.

MCP servers can expose filesystem access and other capabilities. Tool definitions use schemas, and MCP documentation says tool execution may require user consent. [Model Context Protocol, “Understanding MCP servers”](https://modelcontextprotocol.io/docs/learn/server-concepts)

This changes the design boundary. An agent can discover file-related capabilities from a server instead of containing a separate filesystem API in every integration. Standardization can improve interoperability, but consent and protocol discovery do not replace filesystem permissions, authorization, sandboxing, or output validation.

### Filesystem approaches and agent frameworks solve different parts of the problem

An agent framework and a filesystem are complementary rather than mutually exclusive. LangGraph is a low-level orchestration runtime for stateful agents. It organizes workflows as graphs of shared state, nodes, and edges and can combine deterministic steps with model-driven steps. It provides durable execution, streaming, persistence, and human-in-the-loop checkpoints while allowing developers to choose the agent architecture. [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)

Filesystem-based approaches are more about where durable context and artifacts live. They provide visible, editable, and potentially versionable information. Frameworks provide stronger structures for control flow and execution.

| Dimension | Filesystem-oriented approach | Agent framework or runtime |
|---|---|---|
| Main strength | Human-readable, editable, inspectable, and versionable context | Typed state, control flow, retries, resumability, and approvals |
| Typical persistent state | Markdown, JSON, plans, logs, repositories | Checkpoints, stores, and databases |
| Security boundary | Depends on OS and tool permissions | Can include policy gates and human approval points |
| Main benefit | Simple project conventions and portable artifacts | Reliable orchestration of long-running or branching work |
| Main limitation | Ambiguity, stale files, inconsistent formats | More infrastructure and configuration |

A typical mature design may use all of these layers together: repository instructions guide the agent, a graph runtime controls execution, a database or store holds state, and a mediated tool or MCP server accesses files.

### The approach enables practical agent workflows

Several use cases follow from the evidence and the brief's architecture analysis:

- **Repository-aware software work:** instruction files can define build commands, review rules, architecture conventions, and path-specific overrides. This may reduce repeated setup prompts and align agents working on the same codebase.
- **Long-running coding or review:** plans, patches, test logs, and findings can be saved as artifacts so work can resume after interruption.
- **Knowledge work:** approved document directories or MCP resources can provide context without adding every document to a model prompt.
- **Human-in-the-loop review:** checkpoints or proposed artifacts can remain pending while a person inspects or edits them.
- **Team defaults:** global instructions can define organization-level conventions, while project overrides adapt behavior to individual repositories.
- **Subagents:** parent agents can distribute specialized tasks while sharing or isolating selected files and memory, depending on the design.

These are plausible design patterns. The research brief found no production benchmark demonstrating broad accuracy improvements from filesystem memory, so they should not be presented as proven performance gains.

## Security and reliability implications

Filesystem context creates a high-privilege attack surface if an agent can read and modify both instructions and consequential resources.

OWASP identifies indirect prompt injection as a risk when a model processes external content such as websites or files. Malicious or accidental instructions embedded in that content can alter behavior and lead to unauthorized access, sensitive-data disclosure, arbitrary commands, or harmful decisions. OWASP recommends least privilege, constrained behavior, input and output filtering, and deterministic validation where possible. [OWASP, “LLM01:2025 Prompt Injection”](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)

OWASP's agentic security guidance also treats increasingly autonomous agent behavior as a distinct threat area and provides a threat-model-based reference for threats and mitigations. [OWASP, “Agentic AI – Threats and Mitigations”](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)

For filesystem-based agents, relevant safeguards include:

- separate trusted policy from editable project context;
- restrict read and write access to approved directories;
- validate file formats and tool arguments;
- treat external documents and repository content as untrusted data;
- require human approval for consequential writes or commands;
- log changes and retain an audit trail;
- apply retention and deletion rules to memory and checkpoints.

Instruction files are context, not an enforcement mechanism. Meaningful security boundaries must be implemented by the application, operating system, tools, and permissions.

NIST's 2024 Generative Artificial Intelligence Profile provides broader risk-management context for governance and risk controls, although the PDF could not be reliably extracted for a detailed review in this workflow. [NIST AI RMF: Generative Artificial Intelligence Profile](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)

## Limitations

- The research brief relied mainly on first-party vendor and framework documentation, MCP documentation, OWASP guidance, and a bibliographic record for NIST. It did not contain a controlled benchmark.
- Exact publication dates for several vendor and framework pages were not available in the fetched material.
- The NIST PDF was identified, but detailed claim-by-claim extraction was not reliable in this environment.
- No quantitative evidence established that filesystem memory improves task success across agent systems.
- Use cases and architectural comparisons that involve subagents or human-review workflows are informed interpretations, not independently verified benchmarks.
- MCP behavior in the consulted documentation may reflect newer protocol versions; backward compatibility with older implementations is not established.

These limitations do not invalidate the documented behaviors, but they prevent stronger conclusions about universal effectiveness or benchmarked security.

## Conclusion

Filesystem-based approaches are changing AI agent design by making context and artifacts persist outside a single conversation. Instruction files allow project conventions to travel with the repository, memory files carry useful knowledge across sessions, and MCP or other tools provide standardized access to documents and operations.

However, files are only one part of the architecture. Agent frameworks remain important for control flow, recovery, and long-running state, while databases or stores may be more appropriate when state needs to scale or require validation. The most effective designs combine durable project context with explicit orchestration and enforceable security boundaries.

For a first-year student, the central trade-off is clarity versus control: files are easy to inspect and edit, but they are not inherently safe or durable state. Reliable agent systems should use them as data and artifacts, not as substitutes for authorization, validation, and human oversight.

## References

- [Anthropic, “How Claude remembers your project”](https://code.claude.com/docs/en/memory)
- [OpenAI, “Custom instructions with AGENTS.md”](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [LangGraph, “LangGraph overview”](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangGraph, “Persistence”](https://docs.langchain.com/oss/python/langgraph/persistence)
- [Model Context Protocol, “Understanding MCP servers”](https://modelcontextprotocol.io/docs/learn/server-concepts)
- [OWASP, “LLM01:2025 Prompt Injection”](https://genai.owasp.org/llmrisk/llm01-prompt-injection/)
- [OWASP, “Agentic AI – Threats and Mitigations”](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
- [NIST, “Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile”](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf)
