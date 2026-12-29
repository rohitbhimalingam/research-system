# Evidence Review Report

## Overall assessment

The report has a generally coherent and cautious structure. Core descriptions of Anthropic, OpenAI, LangGraph, MCP, and OWASP prompt-injection behavior are supported by the cited primary or official sources. The report correctly separates many source-derived facts from interpretation, and it avoids claiming that the NIST PDF was fully reviewed.

The central weakness is that several architectural recommendations and practical use cases are presented with source citations even though the sources support capabilities or patterns more narrowly. The report does not introduce a major contradicted finding, but it contains unsupported comparative claims and one broad NIST claim that could not be passage-verified.

## High-priority issues

1. **Database-suitability claim is stronger than the evidence.**  
   The report states that database-backed checkpoints/stores may be more suitable for concurrency, validation, retention, or transactions. LangGraph documents persistence and retention concerns, but does not compare Markdown files against databases across those properties or establish that the database options are inherently superior.

2. **Markdown limitations are stated too categorically.**  
   “A Markdown file is not automatically a complete state-management system” is reasonable, but “it lacks built-in conventions for concurrency, validation, transactions, or retention” is a general unsupported assertion. Markdown itself has no such conventions, but an application can add all of them around Markdown; the cited LangGraph source does not evaluate that design.

3. **NIST support is unresolved.**  
   The NIST source is verified as a 2024 publication, but the report's statement that it provides governance and risk controls relevant to these systems was not verified passage-by-passage. It should remain a bibliographic or broad-framework reference only until the PDF is actually inspected.

4. **Subagent sharing/isolation claim needs human verification.**  
   The report says parent agents can share or isolate selected files and memory. The Anthropic source mentions subagents maintaining their own auto memory, but it does not establish the report's broader filesystem sharing/isolation architecture.

5. **Absence of benchmarks should not be treated as a search-proven result.**  
   The report and brief say no production benchmark was found. This is a reasonable uncertainty statement, but it cannot prove exhaustive absence. It would be safer to phrase it as “No benchmark was identified in the evidence reviewed.”

## Claim-by-claim findings

### Supported

- Claude Code sessions begin with a fresh context window and persistent instructions/memory carry context across sessions.
- CLAUDE.md and auto memory are context rather than enforced configuration, and PreToolUse hooks are a cited blocking mechanism.
- Codex discovers global/project instructions and uses nested precedence and a 32 KiB default size limit.
- LangGraph distinguishes checkpointers and stores.
- LangGraph checkpointers support thread continuity and stores support cross-thread application data.
- In-memory state does not survive restart, and checkpoint growth requires pruning.
- LangGraph overview-supported features include graph-based state, durable execution, streaming, persistence, and human-in-the-loop behavior.
- MCP supports tools, read-only resources, and prompts.
- MCP tools can modify files and may require approval or permission controls.
- OWASP directly supports indirect prompt injection through external files and the risks it identifies.
- OWASP directly supports least privilege and human approval as mitigations.

### Partially supported

- Filesystem context is durable and inspectable/versionable. Persistence is directly supported; versionability depends on source-control or document-management practices.
- Files may become stale or malicious. Stale or untrusted context is an inference supported by repository instruction behavior and OWASP file risks. The exact “malicious persisted instruction file” risk is not independently benchmarked.
- Repository instructions reduce repeated prompting or align teams. Vendor documentation supports project conventions and reusability, but not the claimed productivity benefit.
- Plans and patches can support resumed work. LangGraph supports resumability, but the report's specific artifact examples are practical interpretations.
- MCP resources can provide document context. The retrieval capability is supported; efficiency claims about avoiding copying are implementation-dependent.
- OWASP agentic threat guidance supports the existence of a threat-model reference. Detailed mitigations in the report should not be attributed to this document unless individually checked in the PDF.
- Logging and validation safeguards are partially supported: OWASP supports deterministic validation and human approval, while MCP shows activity logs and permission settings as application options.

### Unsupported

- Markdown lacks built-in concurrency, validation, transactions, and retention as a broad categorical claim.
- Databases are universally more suitable than files for concurrency, validation, retention, or transactions.

These are architectural conclusions, not findings demonstrated by the cited sources.

### Unable to verify

- Subagents can share or isolate selected files and memory.
- The NIST profile's passage-level governance guidance for filesystem agents.
- The absence of every possible production benchmark across the literature.
- A quantitative statement that filesystem memory improves task success or accuracy.

## Citation and source problems

- The report uses source links consistently near major source-derived claims.
- NIST is linked to the PDF and its role is described cautiously, but the report calls it a source for broader governance and risk controls without passage-level PDF verification.
- The OWASP agentic page is a thin HTML page with a PDF download. The report uses it only for a broad role statement, but not for its detailed threat list.
- Vendor documentation is often phrased as behavior or intended support, not independent evidence. The report does acknowledge this in the limitation section.
- The report has no citation for the exact general assertion that a Markdown file lacks concurrency, validation, transaction, or retention features. This is also not necessary to answer the research question and should be removed or recast as an application-design caveat.
- The practical-use-case bullet about subagents is not tied to a sufficiently specific source passage.

## Contradictions and misleading certainty

No direct contradiction was found among the inspected sources.

Potential certainty problems:

- “Filesystem-based approaches are changing AI workflows” is a broad conclusion supported by documented behavior and examples, not by causal or adoption evidence.
- “The most effective designs combine durable project context with explicit orchestration” is an interpretation/recommendation, not a measured conclusion.
- “A typical mature design may use all of these layers together” is explicitly general and is not a source-derived fact.
- “Reliable agent systems should use them as data and artifacts” is a defensible recommendation but should be recognized as an engineering judgment.
- The report does not overstate its use-case findings as benchmarks.

## Recommended corrections

1. Rephrase database-versus-Markdown statements as conditional design guidance, such as “Databases may be preferable when the application requires transactions or schema validation.”
2. Remove or qualify the assertion that Markdown inherently lacks concurrency, validation, transactions, or retention. Explain that these are application-level requirements.
3. Keep NIST references limited to bibliographic confirmation and broad risk-management context until the PDF has been inspected with specific passages.
4. Qualify or remove the subagent share/isolate use case unless a source explicitly documents the filesystem boundary.
5. Change “No production benchmark” to “No production benchmark was identified in the evidence reviewed.”
6. Label repository productivity and team alignment claims as plausible interpretations rather than demonstrated outcomes.
7. Preserve explicit uncertainty that MCP consent and approval dialogs are application options, not guarantees.

## Remaining uncertainties

- No independent controlled study or benchmark in the evidence set demonstrates the effect of filesystem memory on agent accuracy or success.
- The exact security properties of specific MCP implementations vary by server and client.
- Markdown's behavior depends on surrounding application code, permissions, retention policy, and schema validation.
- The NIST profile's passage-level findings were not checked.
- The detailed OWASP agentic threat PDF was not extracted.
- The report's use-case examples should be treated as architecture possibilities rather than verified deployment outcomes.

## Evidence files created or populated

- [source-register.md](C:/Users/rohit/OneDrive/Desktop/research-system/evidence/source-register.md)
- [claim-evidence.md](C:/Users/rohit/OneDrive/Desktop/research-system/evidence/claim-evidence.md)
- [review-report.md](C:/Users/rohit/OneDrive/Desktop/research-system/artifacts/review-report.md)
