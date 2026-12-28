# Research answer 2: gaps and service comparison

- **Received:** 2026-12-28, from Perplexity
- **Prompt:** [00-research-prompt-2026-12-28-gap-fill.md](00-research-prompt-2026-12-28-gap-fill.md)
- **Answers:** parts A (gaps 1 to 11) and B (service comparison). It stopped before C (reading order) and D (closing sub-topics), so the README's reading order was designed for this KB and did not come from the answer.

## Vetting notes (added while checking; not part of the answer)

- **Links:** all 27 newly cited pages and transcripts load and were read or searched for the claims used here.
- **Claims checked against the pages, and correct:** GitHub's 90-day default expiry and its voting; Letta's table of safe and unsafe writes, and the page's "legacy" status; Temporal's split of memory and state; Mem0's change to adding facts only; Zep's namespace warning; the Google, AWS, Microsoft, OpenAI and Cognee rows of the comparison; the masking, grep, caching-audit and Collaborative Memory findings.
- **Read with care:**
  - The sentence about persisted chat history letting "a new process decide again" is Perplexity's paraphrase of Temporal, not a quotation.
  - It corrects its own first answer: "VERIFIED (excerpt)" there meant search snippets only.
  - The first answer read Chroma's closing line as support for large windows. The report argues the opposite: how information is presented matters as much as whether it is there.
- **Missing text:** the opening words of one list item, about Letta, could not be read from the page. The place is marked in the text. The KB uses Letta's own documentation for that point.
- **Its closing point, which this KB adopts:** nobody has yet shown independently that corrections reliably replace stale facts, that deletions reach every derived copy, or that agents writing at the same time keep each other's updates.

---

## The answer (verbatim, except the marked gap)

## Scope and verification
This reply completes A and B. I’m stopping before the reading order, as you permitted.

Every cited page below was opened in this session. “VERIFIED” means I inspected the page text—not that I independently reproduced a paper’s experiments or tested a product.

Two corrections to the earlier answer matter:

- “VERIFIED (excerpt)” was too generous. Search snippets are discovery aids, not page verification.
- Several products have changed materially. In particular, current Letta documentation favors Git-backed memory rather than its legacy shared blocks; Mem0 documents a redesigned extraction/retrieval pipeline; and GitHub’s current retention policy differs from its early preview. The specific official sources appear alongside those findings below.

For vendor labeling, I use a conservative interpretation: a company selling a memory-enabled agent platform counts as vendor-written, even if memory is not sold separately. An infrastructure vendor without a dedicated memory product is identified separately.

# A. Fill the gaps in Parts 1–3

## A1. The whole picture, and memory versus RAG

## Best sources: keep both Monigatti candidates, with qualifications
Leonie Monigatti’s *Making Sense of Memory in AI Agents* is the best short starting point I found for your level. It covers the actual lifecycle: information inside the context window, information outside it, movement between the two, writes, updates and forgetting. It also explicitly contrasts cognitive categories with architecture-oriented categories. However, it is labeled “working study notes,” and some terminology is deliberately provisional. Read it as an orientation, not a normative taxonomy.[leoniemonigatti](https://www.leoniemonigatti.com/blog/memory-in-ai-agents.html)

Monigatti’s *The Evolution from RAG to Agentic RAG to Agent Memory* makes the distinction click through pseudocode: fixed retrieval → tool-directed retrieval → persistent read/write management. Crucially, its “Limitations” section acknowledges that memory is more than adding a write tool to RAG.[leoniemonigatti](https://www.leoniemonigatti.com/blog/from-rag-to-agent-memory.html)

My corrected foundation:

RAG is a retrieval-and-generation technique. Agent memory is a lifecycle for retaining and reusing information from an agent’s interactions and work. A memory system may use RAG for recall, but it also needs policies for writing, correcting, retaining and deleting information.

Do not make “the agent wrote it” a necessary condition for memory: Monigatti’s *Making Sense of Memory* includes background, application-controlled formation, while *The Evolution* intentionally illustrates the narrower agent-managed case. Likewise, RAG is not inherently limited to documents that never change.leoniemonigatti+1

**Source records**

- [Making Sense of Memory in AI Agents](https://www.leoniemonigatti.com/blog/memory-in-ai-agents.html) — Leonie Monigatti. Published November 20, 2025; modified December 5, 2025, both displayed. Topics 1, 2, 4, retrieval. Type: analysis; role: explanatory. Vendor-written: No dedicated memory-product vendor; the article discloses connections to Weaviate work, so not entirely infrastructure-neutral. VERIFIED. Why it matters: the clearest compact map of the moving parts.[leoniemonigatti](https://www.leoniemonigatti.com/blog/memory-in-ai-agents.html)
- [The Evolution from RAG to Agentic RAG to Agent Memory](https://www.leoniemonigatti.com/blog/from-rag-to-agent-memory.html) — Leonie Monigatti. November 3, 2025, displayed. Topics 1, retrieval. Type: analysis; role: explanatory. Vendor-written: same qualification above. VERIFIED. Why it matters: a useful read/write distinction, with an explicit warning against taking the simplification literally.[leoniemonigatti](https://www.leoniemonigatti.com/blog/from-rag-to-agent-memory.html)

## A2. Which agent needs which memory?

## Best independent product explanation: replace the old Khemani articles with his 2026 follow-up
Shlok Khemani’s September articles remain useful historical investigations, but neither should describe the products “today.”

- *ChatGPT Memory and the Bitter Lesson*, September 8, 2025, inferred an architecture largely by asking ChatGPT to expose its supplied context. Its categorical claims—“No RAG,” “everything … every time”—go beyond what inspecting a prompt can establish about hidden infrastructure. Treat those as hypotheses from that account and period, not architectural guarantees.[shloked](https://www.shloked.com/chatgpt-memory)
- *Claude Memory: A Different Philosophy*, September 11, 2025, was overtaken almost immediately: its own update says Anthropic announced a more ChatGPT-like memory feature hours after publication.[shloked](https://www.shloked.com/claude-memory)
- Khemani’s July 2026 *Lessons from Studying Every Memory System* is the better replacement. It describes convergence toward two complementary mechanisms: a running profile available immediately and search over past conversations on demand. His reported profile sizes and refresh schedules are observations, not contractual product limits.shloked+1

Current official documentation supports the broader correction. OpenAI’s *Memory in ChatGPT* describes changing remembered context, past-chat references, a memory summary and account-dependent controls—not a guaranteed “always inject everything” architecture. Anthropic’s *Bringing memory to Claude* describes editable summaries and project-specific memory, contradicting the original “raw-history search only” characterization.openai+1

## Practical mapping
This is a synthesis of the sources, not a claim that four standardized agent classes require four standardized memory stacks.

| Agent | Foundation to prioritize | Why |
|---|---|---|
| Chat assistant | A small, correctable user profile plus searchable conversation history | Khemani’s *Lessons* shows why immediate personalization and detailed recall are complementary. [ai](https://ai.engineer/talks/5ZGyKWjQDr0-lessons-from-studying-every-memory-system) |
| Coding agent | Repository facts with evidence, current task state, and durable artifacts | GitHub’s *Building an agentic memory system* grounds reusable facts in code citations; its current *About Copilot Memory* separates repository facts from personal preferences. github+1 |
| Support agent | Exact case/workflow state first; relevant past cases second | Temporal’s *Agent memory and state* uses a refund agent to separate reusable case memory from execution progress and the payment system’s authoritative record. [temporal](https://docs.temporal.io/ai/featured/memory-state-stripe) |
| Background workflow | Durable execution state, pending work and side-effect reconciliation; long-term memory only where experience helps later runs | Temporal’s *Agent memory and state* explains why a remembered conversation cannot establish that a refund actually happened or safely resume a partially executed operation. [temporal](https://docs.temporal.io/ai/featured/memory-state-stripe) |

The important distinction is not “coding agents need procedural memory; support agents need episodic memory.” It is **authoritative state** versus useful remembered context. Temporal’s refund example makes that distinction unusually concrete.[temporal](https://docs.temporal.io/ai/featured/memory-state-stripe)

**Source records**

- [ChatGPT Memory and the Bitter Lesson](https://www.shloked.com/chatgpt-memory) — Shlok Khemani. September 8, 2025, displayed. Topics 1, 2, 5. Type: independent analysis; role: historical explanation. Vendor-written: No. VERIFIED; historical and partly superseded. Why it matters: a revealing product investigation whose inference limits should remain visible.[shloked](https://www.shloked.com/chatgpt-memory)
- [Claude Memory: A Different Philosophy](https://www.shloked.com/claude-memory) — Shlok Khemani. September 11, 2025, displayed; subsequent update displayed without a separate timestamp. Topics 1, retrieval. Type: independent analysis; role: historical explanation. Vendor-written: No. VERIFIED; superseded as a whole-product description. Why it matters: demonstrates how quickly apparent architectural differences can disappear.[shloked](https://www.shloked.com/claude-memory)
- [[AIE Talk] Lessons from Studying Every Memory System](https://www.shloked.com/aie-2026-talk) — Shlok Khemani. July 2, 2026, displayed. Topics 1, 2, 5, retrieval. Type: original annotated talk/post; role: explanatory. Vendor-written: No. VERIFIED. Why it matters: the author’s own later correction and synthesis. Recording details are in A11.[shloked](https://www.shloked.com/aie-2026-talk)
- [Memory in ChatGPT](https://help.openai.com/en/articles/8590148-memory-in-chatgpt) — OpenAI. Original publication date not displayed; page says “Updated: yesterday,” corresponding to December 27, 2026 at this check. Topics 1, 2, retrieval. Type: official docs; role: reference. Vendor-written: Yes. VERIFIED. Why it matters: current documented behavior and controls, without pretending to disclose the full backend.[openai](https://help.openai.com/en/articles/8590148-memory-in-chatgpt)
- [Bringing memory to Claude](https://claude.com/resources/articles/memory) — Anthropic. September 11, 2025; October 23, 2025 expansion update displayed; later editorial note also present. Topics 1, 2, 6. Type: official product post; role: explanatory/reference. Vendor-written: Yes. VERIFIED. Why it matters: direct evidence that the September “search only” account ceased to describe the complete product.[claude](https://claude.com/resources/articles/memory)

## A3. A serious critique of human memory categories

## Still no strong independent, dedicated critique
The best short treatment remains Monigatti’s *Making Sense of Memory in AI Agents*. It reports Sarah Wooders’s objection that an LLM is a tokens-in/tokens-out function rather than a brain, and contrasts CoALA-style categories with Letta’s architectural categories. But this is a secondary account of the objection, not a sustained empirical critique. I would not inflate it into one.[leoniemonigatti](https://www.leoniemonigatti.com/blog/memory-in-ai-agents.html)

The useful disagreement is about two different classification axes:

- Semantic / episodic / procedural: what the retained information represents.
- In-context / external, profile / collection, transcript / derived fact: how the system represents and accesses it.

Monigatti’s comparison shows these do not map one-to-one. A stored instruction can be a file, an always-loaded profile field or a retrieved record; “procedural” alone tells you none of that.[leoniemonigatti](https://www.leoniemonigatti.com/blog/memory-in-ai-agents.html)

Recommendation for the foundations map: retain the cognitive labels as optional content labels, but teach lifetime, representation, retrieval and authority as the engineering axes. That recommendation is my synthesis, not a settled research conclusion.

**Source:** Monigatti’s *Making Sense of Memory in AI Agents*, recorded in A1. No stronger qualifying independent critique found.

## A4. Saving, correcting, expiring and scoping memory in a real system

## Best pair: GitHub’s engineering post plus its current concepts page
Your GitHub candidate is excellent. Tiferet Gazit’s *Building an agentic memory system for GitHub Copilot* explains a deliberately simple design:

1. Agents save compact facts likely to help future tasks.
2. Each fact carries supporting code citations and a reason for retention.
3. Before use, the agent checks the cited code against the current branch.
4. Contradictions can produce a corrected memory rather than requiring exhaustive offline curation.[github](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)

However, use GitHub’s current *About GitHub Copilot Memory* for present-day policy. It now documents:

| Question | Current documented answer |
|---|---|
| What gets saved? | Durable repository facts and clearly stated personal preferences; short-lived task instructions are discouraged. |
| What is checked? | Repository citations against the current branch. GitHub explicitly says this is agent judgment, not a system-enforced guarantee. |
| What happens to bad memories? | Copilot can downvote them; sufficiently downvoted memories stop being used and later expire. Hidden is not necessarily deleted. |
| When do memories expire? | Default **90 days** without reinforcement. Repository retention is configurable from 7–180 days; personal preferences use the default. Retrieval alone does not reset expiry; an upvote does. |
| Who can write/read? | Repository facts require appropriate write access to create and apply only to that repository. Personal preferences follow the user, with additional ownership/admin rules on managed plans. |
| Can users edit them? | GitHub.com settings support review/deletion, not direct creation/editing of an individual memory. Explicit statements can influence future creation. |

These answers come from GitHub’s *About GitHub Copilot Memory*, not the early preview policy.[github](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)

The engineering post itself was updated on November 12, 2026 to replace preview references with general availability. Its older description of “most recent memories” being inserted at startup should not override the newer concepts page’s usefulness-based selection and voting description.github+1

Independence gap: I did not find an independent audit that verifies this complete lifecycle. These are strong first-party implementation accounts, not independent evidence that verification always succeeds.

**Source records**

- [Building an agentic memory system for GitHub Copilot](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/) — Tiferet Gazit, GitHub. January 15, 2026; November 12, 2026 update displayed. Topics 1, 2, 6, retrieval. Type: original engineering post; role: explanatory. Vendor-written: Yes. VERIFIED. Why it matters: a concrete alternative to elaborate offline memory reconciliation.[github](https://github.blog/ai-and-ml/github-copilot/building-an-agentic-memory-system-for-github-copilot/)
- [About GitHub Copilot Memory](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory) — GitHub. No publication/update date displayed in retrieved page. Topics 2, 6, retrieval. Type: official docs; role: reference. Vendor-written: Yes. VERIFIED. Why it matters: unusually complete current policy for retention, reinforcement, ownership and permissions.[github](https://docs.github.com/en/copilot/concepts/prompting-and-context/copilot-memory)

## A5. What compaction loses, with measurements

## Keep both candidates: they answer different questions
Factory Research’s *Evaluating Context Compression for AI Agents* measures what survives compression. On 36,611 production-session messages, it probes factual recall, artifact tracking, continuation and decisions. Its weakest aggregate dimension was artifact tracking: 2.45/5 for Factory, 2.33 for Anthropic and 2.19 for OpenAI. Accuracy scores were 4.04, 3.74 and 3.43 respectively.[factory](https://factory.com/news/evaluating-compression)

That supports a specific conclusion: file paths, modifications and exact technical details can be lost even when the response remains fluent and follows instructions. It does not establish a universal percentage of information loss. The study is vendor-run, uses an LLM judge, and the reported quality scores are not end-to-end task-completion rates. Factory’s *Evaluating Context Compression* also does not provide an uncompressed quality baseline in its main result table.[factory](https://factory.com/news/evaluating-compression)

Tobias Lindenbauer and colleagues’ *The Complexity Trap* supplies the stronger non-memory-vendor counterweight. Across five model configurations in SWE-agent, observation masking roughly halved cost relative to raw histories while matching—and sometimes exceeding—LLM summarization’s solve rate. The study also reports “trajectory elongation”: summaries can smooth over evidence that an approach is failing, encouraging the agent to continue longer.[arxiv](https://arxiv.org/html/2508.21433v3)

These results are not contradictory:

- Factory asks: “Can the agent answer detailed questions about compressed history?”
- *The Complexity Trap* asks: “Does summarization buy better task outcomes than discarding old observations?”

A mechanism can preserve more detail without earning its extra cost on a particular task. Both studies remain setting-specific.arxiv+1

**Source records**

- [Evaluating Context Compression for AI Agents](https://factory.com/news/evaluating-compression) — Factory Research. December 16, 2025, displayed. Topics 4, 5. Type: original evaluation post; role: explanatory. Vendor-written: Yes—agent platform, not a standalone memory service. VERIFIED. Why it matters: directly probes the details that summaries lose.[factory](https://factory.com/news/evaluating-compression)
- [The Complexity Trap: Simple Observation Masking Is as Efficient as LLM Summarization for Agent Context Management](https://arxiv.org/html/2508.21433v3) — Tobias Lindenbauer, Igor Slinko, Ludwig Felder, Egor Bogomolov, Yaroslav Zharov; JetBrains Research/TUM. Opened version dated October 27, 2025; original submission August 29, 2025. Topics 4, 5. Type: original paper; role: explanatory, especially §§3–6. Vendor-written: No dedicated memory-product vendor; commercial coding-tool affiliation disclosed. VERIFIED. Why it matters: tests a simpler alternative using task success and cost rather than summary quality alone.[arxiv](https://arxiv.org/html/2508.21433v3)

## A6. Token budgets with real numbers

## Best concrete pair: Claude Code’s walkthrough and Deep Agents’ thresholds
Anthropic’s *Explore the context window* now includes an illustrative per-component accounting:

| Component | Example tokens |
|---|---|
| System prompt | 4,200 |
| Auto memory | 680 |
| Global + project CLAUDE.md | 320 + 1,800 |
| MCP tool names | 120 |
| Skill descriptions | 450 |
| Environment information | 280 |
| One source-file read | 2,400 |
| One test output | 1,200 |
| Returned subagent summary | 420 |

The page’s example goes from 22,225 tokens before compaction to 10,195 afterward; the subagent separately consumes 9,890 tokens in its own window. Anthropic explicitly labels these illustrative, not defaults or recommended allocations.[code.claude](https://code.claude.com/docs/en/context-window)

Chester Curme and Mason Daugherty’s *Context Management for Deep Agents* supplies actual implementation thresholds:

- Tool response above 20,000 tokens: offload to the filesystem; retain a path and the first 10 lines.
- Context above 85% of the available window: offload older write/edit arguments.
- If offloading cannot free enough space: summarize, while preserving the original messages on disk.[langchain](https://www.langchain.com/blog/context-management-for-deepagents)

For a non-memory-vendor measurement, *The Complexity Trap* reports observations accounting for roughly 84% of an average SWE-agent turn in its preliminary setting. That is evidence to measure tool-output volume first—not a proposal to allocate 84% of every context window to tools.[arxiv](https://arxiv.org/html/2508.21433v3)

Still missing: a credible universal allocation such as “10% instructions, 15% memory, 40% documents.” None of these sources justifies one.

**Source records**

- [Explore the context window](https://code.claude.com/docs/en/context-window) — Anthropic. No publication date displayed. Topics 4, 5. Type: official interactive docs; role: explanatory/reference. Vendor-written: Yes. VERIFIED. Why it matters: unusually clear numerical accounting plus a table of what reloads after compaction.[code.claude](https://code.claude.com/docs/en/context-window)
- [Context Management for Deep Agents](https://www.langchain.com/blog/context-management-for-deepagents) — Chester Curme and Mason Daugherty, LangChain. January 28, 2026, displayed. Topics 4, 5, retrieval. Type: original implementation post; role: explanatory. Vendor-written: Yes. VERIFIED. Why it matters: explicit thresholds and recoverability tests rather than vague budgeting advice.[langchain](https://www.langchain.com/blog/context-management-for-deepagents)

## A7. Session state, durable execution and cross-device continuation

## Best explanatory pair: HumanLayer and Temporal
Dex Horthy’s *12 Factor Agents*, especially factors 5, 6 and 12, is a strong foundation. It advocates an application-owned, serializable thread containing events, tool requests, results and execution metadata, exposed through launch/pause/resume APIs. Its unification of business and execution state is a design simplification, not a requirement imposed by LLMs.[humanlayer](https://www.humanlayer.dev/blog/12-factor-agents)

Temporal’s *Agent memory and state* is the stronger source for the difficult boundary:

Persisted chat history lets a new process decide again; durable execution resumes the decision already made.

Its refund example separates context, long-term memory, execution state and effect state. Event History reconstructs workflow progress; the payment system remains authoritative about whether the refund occurred. A step interrupted before its result was recorded may run again, so external side effects still need idempotency/reconciliation.[temporal](https://docs.temporal.io/ai/featured/memory-state-stripe)

## Cross-device continuation: a concrete product reference
Anthropic’s *Continue local sessions from any device with Remote Control* explicitly documents the same local Claude Code session being controlled from a phone, tablet or browser. Execution remains local; the transcript is stored server-side to synchronize clients and support reconnection. This is not transparent migration of a running process to another device: the host machine and agent process remain necessary while it runs.[code.claude](https://code.claude.com/docs/en/remote-control)

This distinction belongs in the foundations:

- Cross-device access: another client attaches to the same session.
- Crash recovery: another process reconstructs execution state.
- Execution migration: a replacement environment also has the required files, tools and credentials.

Remote Control documents the first; Temporal’s example explains the second. Neither alone establishes the third.temporal+1

**Source records**

- [12 Factor Agents](https://www.humanlayer.dev/blog/12-factor-agents) — Dex Horthy, HumanLayer. April 3, 2025, displayed. Topics 3, 5. Type: original practitioner guide; role: explanatory, factors 3, 5, 6, 12. Vendor-written: No dedicated memory product; agent-development tooling vendor. VERIFIED. Why it matters: makes application ownership and serialization of state explicit.[humanlayer](https://www.humanlayer.dev/blog/12-factor-agents)
- [Agent memory and state](https://docs.temporal.io/ai/featured/memory-state-stripe) — Temporal. Undated. Topics 1, 3. Type: official tutorial/demo; role: explanatory. Vendor-written: No dedicated memory product; durable-execution vendor. VERIFIED. Why it matters: distinguishes remembered beliefs from execution progress and external facts.[temporal](https://docs.temporal.io/ai/featured/memory-state-stripe)
- [Continue local sessions from any device with Remote Control](https://code.claude.com/docs/en/remote-control) — Anthropic. Undated. Topic 3. Type: official docs; role: narrow product reference. Vendor-written: Yes. VERIFIED. Why it matters: direct evidence of cross-device continuation, with the local-runtime limitation documented.[code.claude](https://code.claude.com/docs/en/remote-control)

## A8. Shared memory, permissions and concurrent writes

## Best pair: Collaborative Memory and Letta’s explicit concurrency documentation
Alireza Rezazadeh and colleagues’ *Collaborative Memory* is a good candidate. It distinguishes private and shared fragments, records immutable provenance, and evaluates access using current user–agent–resource permissions. The important foundation is that having been allowed to create a fragment does not imply everyone remains allowed to retrieve it forever.[arxiv](https://arxiv.org/pdf/2505.18279.pdf)

However, *Collaborative Memory* does not provide a production concurrency-control design for simultaneous updates. Its write-policy formalism should not be mistaken for locking, compare-and-swap or transaction isolation.[arxiv](https://arxiv.org/pdf/2505.18279.pdf)

Letta’s legacy *Shared memory* page is unusually explicit about that missing issue:

| Operation | Documented concurrency behavior |
|---|---|
| `memory_insert` | Append-only; documented as concurrent-safe |
| `memory_replace` | Can fail if the target text changed |
| `memory_rethink` | Full rewrite; last writer wins; lost updates possible |

Letta recommends one owner for heavy rewrites and append operations for other agents. But this page is explicitly legacy: it now recommends shared memory repositories instead. Do not copy its concurrency guarantees onto the newer Git-backed design.[docs.letta](https://docs.letta.com/v1-sdk/memory/shared-memory)

Current Letta *Shared memory* documents organization-owned Git repositories: agents commit and push changes; other agents pull them. The page does not specify a complete automatic conflict-resolution policy, so “Git-backed” must not be read as “concurrent semantic edits are solved.”[letta](https://docs.letta.com/concepts/shared-memory)

**Source records**

- [Collaborative Memory: Multi-User Memory Sharing in LLM Agents with Dynamic Access Control](https://arxiv.org/pdf/2505.18279.pdf) — Alireza Rezazadeh, Zichao Li, Ange Lou, Yuying Zhao, Wei Wei, Yujia Bao; Accenture. May 23, 2025, confirmed on the paper’s arXiv record. Topic 6. Type: original paper; role: explanatory, especially §3. Vendor-written: No dedicated memory product identified; commercial consultancy affiliation. VERIFIED. Why it matters: permission-aware memory sharing and provenance, rather than a universally visible blackboard.arxiv+1
- [Shared memory—legacy v1 SDK](https://docs.letta.com/v1-sdk/memory/shared-memory) — Letta. Undated. Topics 2, 6. Type: official docs; role: reference. Vendor-written: Yes. VERIFIED; legacy, discouraged for new work. Why it matters: rare explicit documentation of lost-update behavior in agent memory.[docs.letta](https://docs.letta.com/v1-sdk/memory/shared-memory)
- [Shared memory](https://docs.letta.com/concepts/shared-memory) — Letta. Undated. Topic 6. Type: official docs; role: current reference. Vendor-written: Yes. VERIFIED. Why it matters: the current replacement and its actual commit/push/pull visibility model.[letta](https://docs.letta.com/concepts/shared-memory)

## A9. Tenant isolation in the memory store

## Best pair: AWS architecture explanation plus PostgreSQL’s authoritative reference
Michael Beardsley’s AWS article, *Multi-tenant data isolation with PostgreSQL Row Level Security*, directly covers the three choices:

- Silo: separate database instance per tenant.
- Bridge: shared instance, separate schemas.
- Pool: shared schema/tables, tenant identifier on records.

It explains the operational-cost/isolation trade-off and why relying on every developer to remember a tenant filter is fragile.[aws.amazon](https://aws.amazon.com/blogs/database/multi-tenant-data-isolation-with-postgresql-row-level-security/)

PostgreSQL’s *Row Security Policies* is the strongest non-memory-vendor reference. It documents default-deny behavior once RLS is enabled without an applicable policy, separate read/write checks, and important bypasses: superusers and `BYPASSRLS` roles bypass policies; owners normally do too unless forced under RLS.[postgresql](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)

Applied to memory, the same boundary must cover transcripts, extracted facts, summaries, embeddings and their source references. That is my architectural application of these database rules, not a memory-specific guarantee supplied by PostgreSQL.

For your Java background, the AWS article includes a JDBC example setting tenant context when acquiring a connection. Read its pooling caveat carefully; it explicitly warns that server-side pooling can change session-state assumptions.[aws.amazon](https://aws.amazon.com/blogs/database/multi-tenant-data-isolation-with-postgresql-row-level-security/)

**Source records**

- [Multi-tenant data isolation with PostgreSQL Row Level Security](https://aws.amazon.com/blogs/database/multi-tenant-data-isolation-with-postgresql-row-level-security/) — Michael Beardsley, AWS. May 18, 2020, displayed. Topic 6. Type: original cloud architecture guide; role: explanatory. Vendor-written: Yes—AWS now sells agent memory, although this article is general database architecture. VERIFIED. Why it matters: a clear comparison of silo, bridge and pool.[aws.amazon](https://aws.amazon.com/blogs/database/multi-tenant-data-isolation-with-postgresql-row-level-security/)
- [Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) — PostgreSQL Global Development Group. Undated living documentation. Topic 6. Type: official docs; role: reference. Vendor-written: No. VERIFIED. Why it matters: actual enforcement semantics and exceptions, independent of memory-product claims.[postgresql](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)

## A10. Cache leakage, with evidence

## Keep both candidates, but distinguish the mechanisms
Chenchen Gu and colleagues’ *Auditing Prompt Caching in Language Model APIs* reports global cache sharing across users in seven providers. The privacy issue is a timing signal: observing a cache hit can reveal that a prompt was previously submitted. That is evidence of potential information leakage, not evidence that the API returned another user’s full prompt. It is also a historical audit, not a December 2026 assessment of every named provider.[arxiv](https://arxiv.org/abs/2502.07776)

OpenAI’s *March 20 ChatGPT outage: Here’s what happened* documents an actual cross-user data exposure caused by the Redis client connection pool. Canceled requests could leave a response on a reused connection; another request could receive data belonging to someone else. Chat titles—and potentially first messages—were exposed; payment-related information may have been visible for 1.2% of Plus subscribers active during the specified nine-hour window.[openai](https://openai.com/index/march-20-chatgpt-outage/)

The distinction to teach:

| Cache layer | What the evidence establishes |
|---|---|
| Prompt/prefix computation cache | A shared cache can expose whether particular input was previously processed, through timing. Gu et al.’s *Auditing Prompt Caching* studies this. [arxiv](https://arxiv.org/abs/2502.07776) |
| Application data cache and connection pool | Incorrect response ownership can directly return another user’s records. OpenAI’s *March 20 outage* documents this. [openai](https://openai.com/index/march-20-chatgpt-outage/) |

Neither is an agent-memory-store attack. Both show why correct storage tenancy alone is insufficient.

**Source records**

- [Auditing Prompt Caching in Language Model APIs](https://arxiv.org/abs/2502.07776) — Chenchen Gu, Xiang Lisa Li, Rohith Kuditipudi, Percy Liang, Tatsunori Hashimoto. February 11, 2025; revised July 13, 2025; ICML 2025 acceptance shown. Topic 6. Type: original paper; role: explanatory/evidence. Vendor-written: No. VERIFIED. Why it matters: independent empirical evidence that cache isolation cannot simply be assumed.[arxiv](https://arxiv.org/abs/2502.07776)
- [March 20 ChatGPT outage: Here’s what happened](https://openai.com/index/march-20-chatgpt-outage/) — OpenAI. March 24, 2023, displayed. Topic 6. Type: original incident report; role: explanatory/evidence. Vendor-written: Yes. VERIFIED. Why it matters: a documented cross-user cache/pooling failure with concrete consequences.[openai](https://openai.com/index/march-20-chatgpt-outage/)

## A11. Three strong talks
I would choose these three. Together they cover application-owned state, the memory lifecycle, and real consumer-product evolution.

| Talk | Speaker; event | Date and length | What to watch for |
|---|---|---|---|
| [12-Factor Agents: Patterns of reliable LLM applications](https://ai.engineer/talks/8kMaTybvDUw-12-factor-agents) | Dex Horthy, HumanLayer; AI Engineer World’s Fair 2025 | June 4, 2025 scheduled session according to the schedule mirror; recording published July 3, 2025; 17:06 | 7:20–10:26: execution/business state, pause/resume, context ownership; 14:26: stateless reducer. The recording page and AIE Talks metadata confirm title, speaker and duration. ai+2 |
| [Architecting Agent Memory: Principles, Patterns, and Best Practices](https://ai.engineer/talks/W2HVdB4Jbjs-architecting-agent-memory-principles-patterns-best) | Richmond Alake, then MongoDB; AI Engineer World’s Fair 2025 | June 4, 2025 scheduled session according to the schedule mirror; upload date not verified; 17:37 | 5:51–13:18: lifecycle, separation of memory manager from database, workflow and conversation records. Commercial framing and historical model-window figures need discounting. ai+1 |
| [Lessons from Studying Every Memory System](https://ai.engineer/talks/5ZGyKWjQDr0-lessons-from-studying-every-memory-system) | Shlok Khemani, independent; AI Engineer World’s Fair 2026 | Author’s annotated version dated July 2, 2026; exact presentation day not independently established; 19:31 | 6:59–12:43: product convergence and compute trade-offs; 15:32 onward: missing real-world context and unresolved uncertainty. ai+1 |

I would replace the LangChain/Manus webinar candidate with Khemani’s talk in this short set: it supplies the independent product perspective missing from the other two. That is a selection judgment, not a negative assessment of the webinar.

**Source records**

- *12-Factor Agents*, Dex Horthy — URL in table. Topics 3, 5. Type: original talk/video; role: explanatory. Vendor-written: No dedicated memory product; HumanLayer affiliation. VERIFIED. Why it matters: makes the harness/state boundary concrete. Date corroboration: [AIE Talks metadata](https://aietalks.com/talks/12-factor-agents-patterns-of-reliable-llm-applications.md), undated page carrying a July 3, 2025 publication field; and [2025 schedule mirror](https://worlds-fair-schedule.agpallav.com/), undated code/site reference, maintained by Pallav. Both opened; the mirror is secondary, not an official event record.ai+2
- *Architecting Agent Memory*, Richmond Alake — URL in table. Topics 1–3, retrieval. Type: original talk/video; role: explanatory. Vendor-written: Yes/commercial database perspective. VERIFIED. Why it matters: distinguishes the storage provider from the memory-management system.[ai](https://ai.engineer/talks/W2HVdB4Jbjs-architecting-agent-memory-principles-patterns-best)
- *Lessons from Studying Every Memory System*, Shlok Khemani — URL in table. Topics 1, 2, 5, retrieval. Type: original talk/video; role: explanatory. Vendor-written: No. VERIFIED. Why it matters: independently observed architectures and corrections to the author’s earlier conclusions.[ai](https://ai.engineer/talks/5ZGyKWjQDr0-lessons-from-studying-every-memory-system)

# B. Comparison of the main services and libraries

## How to read the table
These are not interchangeable products. OpenAI SDK sessions primarily preserve conversation history; the Claude memory tool exposes storage operations; Mem0/Zep/Cognee provide memory-processing layers; Letta supplies a stateful-agent architecture.

“Current status” below means what the opened documentation establishes. I do not label a service GA merely because its documentation exists. Scope identifiers are also not automatically authorization boundaries.

Each row names its official evidence; the source register immediately afterward provides dates, provenance and verification metadata.

| Product | Kind | What it stores and where | Who decides what is written? | Retrieval | Scope | Open source? | Current documented status and official evidence |
|---|---|---|---|---|---|---|---|
| Mem0 | Library/self-hosted server + hosted service | Extracted facts and metadata in configured vector storage; OSS also has history storage. Hosted platform manages infrastructure and adds native graph-derived ranking. | Developer supplies messages/policies; LLM pipeline extracts facts. Current extraction is ADD-only; explicit update/delete APIs still exist. Hosted Dream adds background consolidation. | Semantic + BM25 + entity signals where configured; optional reranking. Hosted features add graph, decay and temporal signals. | Both: user, agent, run. Hosted: app-level separation and org/project management. OSS tenancy is developer-owned. | OSS engine: Yes. Hosted platform: proprietary service. | Active documentation for redesigned pipeline. Old ADD/UPDATE/DELETE extraction descriptions are historical. **Mem0’s Platform vs Open Source, Migration, and OSS Overview** support this row. docs.mem0+2 |
| Zep / Graphiti | Hosted context service / self-hosted graph framework | Source episodes, extracted entities/relations and temporal facts. Graphiti uses pluggable graph backends; Zep uses its managed Konig-backed Context Lake. | Developer submits episodes/data; extraction pipeline derives graph facts. | Vector + full-text + graph methods; Zep offers managed search and budgeted Context Blocks. | Graphiti `group_id`; Zep user graphs/shared graph UUIDs, managed users/threads and access policies. App authorization is still required. | Graphiti: Yes. Zep managed system: not the same OSS product. | Current docs are v4; Graphiti is the OSS framework, not simply “self-hosted Zep.” **Zep vs Graphiti, Searching the Graph, Graph Namespacing** support this row. getzep+2 |
| Letta | Stateful-agent platform + cloud service/SDK | Current MemFS: agent-owned Git-backed Markdown memory; `system/` files are supplied every turn, other files read on demand. Shared repositories belong to the organization. | Agent edits memory; developer initializes it; background dreaming can consolidate conversations. Edits persist through commit/push. | Always-loaded system memory plus file-tree discovery and normal file tools. Shared updates become visible through Git synchronization. | Agent-owned MemFS; organization-owned repositories attached to agents. | Public OSS platform/code; managed cloud features distinct. | Major architectural evolution: legacy shared blocks are discouraged for new work. Old repository points to `letta-code` as current source. **Letta Memory, Shared memory, legacy Shared memory, and official repository** support this row. letta+3 |
| LangGraph / LangMem | Framework persistence feature / memory library | LangGraph checkpoints thread state; Store holds cross-thread key-value documents. LangMem transforms profiles/collections and can use those stores or another backend. | Developer defines state/writes; LangMem can expose agent-managed operations or run LLM extraction/consolidation in background. | Checkpoint lookup by thread; Store direct lookup, metadata filters and optional semantic search; agent-triggered search tools available. | Threads for checkpoints; hierarchical namespaces for organization/user/agent/application data. Enforcement remains application/backend responsibility. | Yes; managed deployment infrastructure is separate. | Both remain documented; LangMem is a library, not a required LangGraph subsystem. **LangGraph Persistence, LangMem Core Concepts, and LangMem repository** support this row. docs.langchain+2 |
| Claude memory tool | Model-provider tool interface; client-executed | Files under logical `/memories`, mapped by your handler to filesystem/database/cloud storage. It is not automatically an Anthropic-hosted memory database. | Claude requests create/read/update/delete operations; application implements and authorizes them. | Model-directed directory listing and file reads; just-in-time recall. No built-in vector-search promise. | Whatever per-user/tenant store your handler serves; same tool schema can map to different authorized stores. | Provider feature: not an OSS memory service. Handler/storage implementation is yours. | Available tool; docs say no beta header required, although some SDK helper names remain in beta namespaces. **Anthropic’s Memory tool docs** support this row. [platform.claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) |
| OpenAI Agents SDK sessions | Framework feature, with optional provider-hosted backend | Ordered inputs, outputs, tool calls/results. Backends include SQLite, Redis, SQLAlchemy, MongoDB and OpenAI Conversations. | Runner automatically appends conversation items; developer controls filters, backend and compaction. No default fact-extraction pipeline. | Load saved session history, optionally limit/filter it; compaction wrapper available. Not semantic cross-session recall by default. | Session ID. User/tenant ownership and authorized ID resolution are application concerns. | SDK: Yes. Hosted Conversations backend: service. | Active session feature. Saved RunState is separately needed to resume interrupted execution at the right point. **Sessions docs and SDK repository** support this row. openai.github+1 |
| Google ADK / Memory Bank | Framework abstraction + managed cloud memory service | ADK session events/state are separate from MemoryService. In-memory service stores transcripts in RAM; Memory Bank extracts/consolidates persistent memories in Google Cloud. | Developer invokes ingestion or callbacks; Memory Bank LLM pipeline extracts/consolidates. Direct memory insertion also documented. | In-memory keyword matching; Memory Bank semantic search. Automatic preload or agent-selected `load_memory`. | ADK application + user, with separate session IDs; cloud resource/project boundaries also apply. | ADK: Yes. Memory Bank: managed service, not OSS. | Active. Current ADK repository uses Agent Runtime on Gemini Enterprise Agent Platform, formerly Vertex AI Agent Engine; class name remains `VertexAiMemoryBankService`. **ADK Memory docs and ADK repository** support this row. google+1 |
| Amazon Bedrock AgentCore Memory | Managed service; optional harness integration | Short-term raw session events; extracted long-term facts, preferences, summaries and episodes in AWS-managed memory resources. | Developer selects strategies; built-in pipelines extract/consolidate. BYO configurations allow customization; APIs also permit direct access. | Semantic record retrieval. Harness can automatically retrieve and inject per-strategy results. | Memory resource, actor + session, hierarchical strategy namespaces; custom organization/team dimensions supported. IAM conditions must enforce access. | Service: No. | Active documented service. Harness memory and standalone Memory are related but distinct; custom namespaces may require BYO attachment. **AgentCore Harness Memory and Namespace docs** support this row. docs.aws.amazon+1 |
| Microsoft Agent Framework | Framework feature + pluggable providers | Session history/state locally or service-side; `ChatHistoryMemoryProvider` stores embedded messages in your selected vector store. | Developer configures providers; history provider automatically saves selected requests/responses. Custom providers can implement different memory policies. | Semantic message retrieval before invocation or through a model-callable search function. | Application, agent, user and session; separate storage scope and search scope. Missing scope dimensions broaden retrieval. | Yes; attached cloud services separate. | Successor to Semantic Kernel and AutoGen. Capabilities differ by language; this semantic history provider is documented for C#/Go, not Python. Go framework is labeled preview. **Agent Framework Overview and Chat History Memory Provider** support this row. learn.microsoft+1 |
| Cognee | OSS library/platform + hosted service | Relational provenance/doc metadata, vectors, graph entities/relations and session memory. Cloud workspace has its own managed PostgreSQL database. | Developer supplies content; processing pipeline derives graph memory; `improve` can distill sessions into reusable lessons. | Semantic + graph retrieval; `recall` selects search behavior; dataset/session-aware access. | Cloud workspace/tenant, dataset ownership and permissions, user/session; node sets are tags, not tenant boundaries. | Engine: Yes. Cloud: managed service. | Active v1.0 workflow uses `remember`, `recall`, `improve`, `forget`; older `add`/`cognify`/`search` remain lower-level operations. **Cognee Core Concepts and Cloud Core Concepts** support this row. cognee+1 |

## What changed enough to invalidate older comparisons?

Three changes deserve explicit flags:

1. Mem0's *Migrating to the New Memory Algorithm* says the ingestion pipeline now adds facts without automatically overwriting/deleting old ones; retrieval combines semantic, keyword and entity signals. Its *Platform vs Open Source* page says queryable graph memory is no longer an OSS capability. Do not describe the 2025 paper as the current implementation. docs.mem0+1
2. **[Item about Letta. Its opening words could not be read from the page and are missing here. It ends:]** complete historical description.docs.letta+2
3. Google’s ADK repository now names Gemini Enterprise Agent Platform / Agent Runtime while retaining older `VertexAi…` class names. Product branding and SDK identifiers should not be silently normalized into one name.google+1

A separate caution: Microsoft’s *Chat History Memory Provider* warns that semantic recall is not exact conversation persistence. OpenAI’s *Sessions* docs similarly distinguish stored history from saved run state and warn about missing tool results after cancellation. A “memory” checkbox does not establish durable execution.openai.github+1

## Official source register for the comparison
All entries below are VERIFIED: opened in this session. Unless otherwise stated, they are official documentation, role: reference, vendor-written: Yes. “Undated” means no reliable publication date appeared on the opened page; search-engine dates were not substituted.

| Source title and URL | Organization; checked date | Topics | Why it matters |
|---|---|---|---|
| [Platform vs Open Source](https://docs.mem0.ai/platform/platform-vs-oss) | Mem0; undated | 1, 2, 6, retrieval | Separates shared core behavior from hosted-only graph, decay, temporal and governance features. [docs.mem0](https://docs.mem0.ai/platform/platform-vs-oss) |
| [Open Source: Migrating to the New Memory Algorithm](https://docs.mem0.ai/migration/oss-v2-to-v3) | Mem0; undated | 2, retrieval | Explicit breaking changes: ADD-only extraction, hybrid search and removal of OSS graph integration. [mem0](https://docs.mem0.ai/migration/oss-v2-to-v3) |
| [Open Source Overview](https://docs.mem0.ai/open-source/overview) | Mem0; undated | 1 | Documents library/server deployment and actual default stores. [docs.mem0](https://docs.mem0.ai/open-source/overview) |
| [Zep vs Graphiti](https://help.getzep.com/zep-vs-graphiti) | Zep; undated, v4 | 1, 6, retrieval | Separates the OSS framework from the managed proprietary system. [getzep](https://help.getzep.com/zep-vs-graphiti) |
| [Searching the Graph](https://help.getzep.com/searching-the-graph) | Zep; undated, v4 | 5, retrieval | Details hybrid retrieval, reranking and context-budgeted output. [getzep](https://help.getzep.com/searching-the-graph) |
| [Graph Namespacing](https://help.getzep.com/graphiti/core-concepts/graph-namespacing) | Zep; undated, v4 | 6 | Explicitly says namespace filters do not replace application authorization. [getzep](https://help.getzep.com/graphiti/core-concepts/graph-namespacing) |
| [Memory](https://docs.letta.com/agent-sdk/memory) | Letta; undated | 1, 2, 4, retrieval | Current MemFS model, system-memory loading and dreaming. [letta](https://docs.letta.com/agent-sdk/memory) |
| [letta-ai/letta](https://github.com/letta-ai/letta) | Letta; undated repository | 1 | Official code/reference; identifies current source location and public license. Type: code. [github](https://github.com/letta-ai/letta) |
| [Persistence](https://docs.langchain.com/oss/python/langgraph/persistence) | LangChain; undated | 1, 3, 6 | Checkpointer versus cross-thread Store; warns RAM implementations do not survive restart. [docs.langchain](https://docs.langchain.com/oss/python/langgraph/persistence) |
| [Long-term Memory in LLM Applications](https://langchain-ai.github.io/langmem/concepts/conceptual_guide/) | LangChain; undated | 1, 2, 6, retrieval | Profiles, collections, extraction timing, namespaces and retrieval interfaces. [langchain-ai](https://langchain-ai.github.io/langmem/concepts/conceptual_guide/) |
| [langchain-ai/langmem](https://github.com/langchain-ai/langmem) | LangChain; undated repository | 1, 2, retrieval | Confirms separate library, background manager and agent memory tools. Type: code. [github](https://github.com/langchain-ai/langmem) |
| [Memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) | Anthropic; undated | 1, 2, retrieval | Makes client-side execution and application-owned storage unambiguous. [platform.claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) |
| [Sessions](https://openai.github.io/openai-agents-python/sessions/) | OpenAI; undated | 3, 4, 6 | Backend choices, automatic history loading, run-state separation and cancellation caveats. [openai.github](https://openai.github.io/openai-agents-python/sessions/) |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | OpenAI; undated repository | 1, 3 | Confirms open-source SDK and session feature. Type: code. [github](https://github.com/openai/openai-agents-python) |
| [Memory: Long-term knowledge with MemoryService](https://google.github.io/adk-docs/sessions/memory/) | Google; undated | 1, 2, 3, retrieval | Distinguishes RAM transcripts, managed extraction and raw-transcript RAG backends. [google](https://google.github.io/adk-docs/sessions/memory/) |
| [google/adk-python](https://github.com/google/adk-python) | Google; undated repository | 1 | Confirms OSS framework and current platform naming. Type: code. [github](https://github.com/google/adk-python) |
| [Memory—AgentCore harness](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-memory.html) | AWS; undated | 1, 2, 3, retrieval | Explains automatic retrieval, strategy selection and the distinction between long-term summary memory and context summarization. [docs.aws.amazon](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-memory.html) |
| [Specify long-term memory organization with namespaces](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/specify-long-term-memory-organization.html) | AWS; undated | 2, 6 | Namespace hierarchy, custom tenant dimensions and IAM condition behavior. [aws.amazon](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/specify-long-term-memory-organization.html) |
| [Microsoft Agent Framework Overview](https://learn.microsoft.com/en-us/agent-framework/overview/) | Microsoft; last updated October 28, 2026, displayed | 1, 3 | Establishes successor relationship and language/status differences. [learn.microsoft](https://learn.microsoft.com/en-us/agent-framework/overview/) |
| [Chat History Memory Provider](https://learn.microsoft.com/en-us/agent-framework/concepts/agents/conversations/chat-history-memory-provider) | Microsoft; last updated October 28, 2026, displayed | 2, 6, retrieval | Exact write/retrieval behavior, storage/search scope distinction and language limitations. [learn.microsoft](https://learn.microsoft.com/en-us/agent-framework/concepts/agents/conversations/chat-history-memory-provider) |
| [Core Concepts Overview](https://docs.cognee.ai/core-concepts/overview) | Cognee; undated | 1, 2, retrieval | Current v1.0 operations and three-store architecture. [cognee](https://docs.cognee.ai/core-concepts/overview) |
| [Core Concepts in Cognee Cloud](https://docs.cognee.ai/cognee-cloud/core-concepts) | Cognee; undated | 1, 2, 6 | Physical workspace storage, dataset permissions and session-to-memory distillation. [cognee](https://docs.cognee.ai/cognee-cloud/core-concepts) |

The two Letta shared-memory sources are recorded in A8 and reused here rather than duplicated.

The largest remaining foundational gap is not another taxonomy or storage engine. It is independently verified evidence about lifecycle correctness: whether corrections reliably supersede stale facts, deletion propagates through derived representations, and concurrent agents preserve each other’s valid updates. The sources above document pieces of that problem, but do not establish that it is solved.
