# Research answer 1, Parts 1 to 3: foundations of AI agent memory management

- **Received:** 2026-12-28, from Perplexity
- **Prompt:** [00-research-prompt.md](00-research-prompt.md)
- **Follow-up:** [00-research-prompt-2026-12-28-gap-fill.md](00-research-prompt-2026-12-28-gap-fill.md) asks for Parts 4 and 5 and for the gaps listed below

## Vetting notes (added while checking; not part of the answer)

- **Links:** all 27 sources in its tables load. Oracle's site refuses automated downloads, so it needed the reader proxy. The KB does not use the tullie.ai post.
- **Claims checked against the pages, and correct:** Mem0's ADD-only extraction; LangGraph's thread-scoped versus cross-thread split; the grep paper's main result; prompt-cache order and isolation by organization and workspace; context resets versus compaction; Cognition's single-threaded writes; the memory tool's mapping to storage you control.
- **Corrections:**
  - "Is Grep All You Need?" was submitted on 14 May 2026, not 15 May.
  - The KV cache governance article cannot date from 2025-09-12: it cites an August 2026 paper (arXiv 2608.09225).
  - The Managed Agents talk is by Priyanka Phatak and Gabe Cemaj and runs 17:39. 2026-10-12 is its upload date.
- **Map decision:** recall (finding and ranking stored memories) becomes a seventh topic.
- **Balance:** LangChain and Anthropic each supply 5 of the 27 sources, so both need trimming in the build.
- **Copy damage:** some sentences lost their source names, for example "The pro-files side is and."
- **Gaps it admits:** token budgets per component; what compaction loses, measured; concurrent writes and shared memory; tenant isolation of the memory store; memory versus RAG; which agent needs which memory; expiry and read access; resuming on another device; a critique of human memory categories; talks.

---

## The answer (verbatim)

Parts 1–3 are below. I stopped there, as you allowed, so Part 4 (service comparison), Part 5 (reading order) and the closing sub-topics are still to come. Say "continue" and I'll do them.

**Verification.** I didn't open any page with fetch_url. Every source marked "VERIFIED (excerpt)" came back from search with page text, and I checked its title, author and date against that text. Sources marked UNVERIFIED are named from memory or from another page's citation. I didn't find a strong video for every topic. I haven't found three solid talks yet, so Part 5 will need a further search.

## Part 1. Check the map

**Retrieval needs its own topic.** It should sit between topics 2 and 3 and be called "Recall: finding and ranking memories". Three things in the map depend on it:
- Choosing a store (files, vector or graph) is a retrieval decision.
- Whether the agent or the system triggers recall is a context-assembly decision.
- Ranking by recency, importance and relevance comes from the original Generative Agents design, where the memory stream is retrieved as a compact subset. [arxiv](https://arxiv.org/html/2304.03442)

**Other changes:**
- **Missing: memory vs RAG and the harness/stateful-agent view.** One short paragraph in topic 1 covers it.
- **Misplaced: durable execution, checkpoints and replay.** They belong with session state (topic 3), not long-running context.
- **Duplicated: sub-agent isolation.** It appears in topic 4 (what isolation loses) and topic 6 (shared memory). Keep the context-loss argument in 4 and move the concurrent-writes argument to 6.
- **Missing: provenance and user control.** Who can see, edit or delete a memory is part of the forget policy in topic 2.

**Corrections to your working definitions:**
- "Memory is beyond one session" is contested. LangGraph calls thread-scoped checkpoints "short-term memory" and cross-thread stores "long-term memory". [docs.langchain](https://docs.langchain.com/oss/python/langgraph/persistence)
- Anthropic's cookbook defines memory as notes persisted outside the context window and pulled back later, which can happen inside one long task. [platform.claude](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools)
- The cleaner split is by lifetime and owner. Context is per call. Session state is the log of one run. Memory is anything the system deliberately re-injects across runs.

**Learning order:**
1. Topic 5 (context assembly) comes first. It explains why anything outside the window is needed and what to budget.
2. Topic 3 (session state) is next, because the log is the simplest durable thing.
3. Topic 4 (long-running context) follows, since it uses the log and notes to survive limits within one task.
4. Topic 1 (types and architectures) gives names to what you've now seen.
5. Topic 2 (write, update and forget) and then the new retrieval topic make up the cross-session core.
6. Topic 6 (shared and multi-tenant) goes last, because it adds scope and concurrency on top of everything else.

## Part 2. Vocabulary

Flags: S = synonym, C = contested, SUP = superseded, M = partly marketing.

| Term | Topic | Plain definition | Flag |
|---|---|---|---|
| Stateless model call | 5 | Each API call sees only what is sent in it | — |
| Context window | 5 | Maximum tokens per call; not the amount used well  [trychroma](https://www.trychroma.com/research/context-rot) | — |
| Context engineering | 5 | Curating the smallest high-signal token set at inference  [anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | M (rebranded prompt engineering, but now the common term) |
| Working memory | 1 | What is in the current context, plus scratch state (CoALA's term)  [arxiv](https://arxiv.org/abs/2309.02427) | S of context |
| Short- vs long-term | 1 | Thread-scoped vs cross-thread  [docs.langchain](https://docs.langchain.com/oss/python/langgraph/persistence) | C (varies by framework) |
| Episodic | 1 | Records of past events or action sequences  [langchain](https://www.langchain.com/blog/memory-for-agents) | C (analogy to humans) |
| Semantic | 1 | Facts about the world or the user  [langchain](https://www.langchain.com/blog/memory-for-agents) | C |
| Procedural | 1 | Instructions and skills; CoALA includes weights and code  [langchain](https://www.langchain.com/blog/memory-for-agents) | C |
| In-context vs external | 1 | Held in the prompt vs fetched from storage | — |
| Memory vs RAG | 1 | RAG reads a corpus the agent didn't write; memory is written by the agent or system from its own experience | C (blurring) |
| Memory stores | 1/3 | Files, vector, graph, relational or key-value backends | — |
| Profile vs collection | 2 | One curated document vs a growing set of items | LangMem term; UNVERIFIED |
| Memory extraction | 2 | An LLM turns conversation into candidate memories | — |
| Hot-path vs background writes | 2 | Write during the turn vs after it  [langchain](https://www.langchain.com/blog/memory-for-agents) | — |
| Consolidation | 2 | Merging or summarising memories offline | S of reflection |
| Reflection | 2 | Synthesising higher-level inferences from memories  [arxiv](https://arxiv.org/html/2304.03442) | — |
| Deduplication | 2 | Detecting that a new fact already exists | — |
| Update in place vs append-only | 2 | Overwrite vs keep history | C |
| Supersession | 2 | A newer fact retires an older one without erasing it | — |
| Temporal validity | 2 | Each fact carries the time span in which it was true  [arxiv](https://arxiv.org/pdf/2501.13956.pdf) | — |
| Decay and TTL | 2 | Time-based expiry or down-weighting | — |
| Deletion | 2 | Explicit removal, including user-requested | — |
| Recency, importance, relevance | R | The three retrieval scores in Generative Agents  [arxiv](https://arxiv.org/html/2304.03442) | — |
| Hybrid retrieval | R | Combining semantic and keyword search, often with reranking | — |
| Agent-initiated vs automatic recall | R | The model calls a tool vs the system injects memories  [platform.claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) | — |
| Scope and namespace | 2/6 | The key that decides who can read a memory | — |
| Session vs thread vs run | 3 | Vendor-specific names for one task's record | S/C |
| Event log | 3 | Append-only record of everything that happened  [anthropic](https://www.anthropic.com/research/managed-agents) | — |
| Checkpoint | 3 | Snapshot of graph state at a step  [docs.langchain](https://docs.langchain.com/oss/python/langgraph/checkpointers) | — |
| Resume, replay, fork | 3 | Continue, re-run, or branch from a checkpoint | — |
| Durable execution | 3 | The workflow engine survives crashes and continues  [langchain](https://www.langchain.com/blog/how-and-when-to-build-multi-agent-systems) | — |
| Compaction | 4 | Summarise a near-full context and restart with the summary  [anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | — |
| Tool-result clearing | 4 | Drop old tool outputs from context  [platform.claude](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools) | — |
| Notes and progress files | 4 | Agent-written files that carry state across windows  [anthropic](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | S of "structured note-taking" |
| Context reset and handoff | 4 | Clear the window and start fresh with a structured handoff  [anthropic](https://www.anthropic.com/research/harness-design-long-running-apps) | — |
| Sub-agent isolation | 4/6 | A sub-agent works in its own context and returns a summary | C  [cognition](https://cognition.com/blog/dont-build-multi-agents) |
| Context rot | 5 | Accuracy falls as input length grows  [trychroma](https://www.trychroma.com/research/context-rot) | M, but measured |
| Lost in the middle | 5 | Worse use of information in the middle of a long context  [arxiv](https://arxiv.org/abs/2307.03172) | Possibly SUP for newer models; UNVERIFIED |
| Attention budget | 5 | Each token depletes a finite budget  [anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | Metaphor |
| Token budget | 5 | The allocation per context component | No good source found |
| Just-in-time retrieval | R/5 | Load data by reference when needed, not up front  [platform.claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) | — |
| Prompt caching, stable prefix | 5 | Reuse computed prefix state; a stable prefix and append-only context keep hits high  [manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) | — |
| Shared memory, blackboard | 6 | A common store several agents read and write | Blackboard is a legacy AI term; UNVERIFIED |
| Concurrent writes | 6 | Two agents modifying one memory at once | No good source found |
| Tenant isolation | 6 | Hard separation of customers' data | — |
| Cache isolation | 6 | Prompt caches are per organization, and per workspace on some platforms  [platform.claude](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | — |

**Terms you're missing:**
- Harness: the loop around the model, which is where memory lives. [anthropic](https://www.anthropic.com/research/managed-agents)
- Memory block: Letta's always-in-context editable unit. UNVERIFIED.
- Virtual context management: the MemGPT idea of paging between memory tiers. [arxiv](https://arxiv.org/abs/2310.08560)
- Context offloading: writing bulky data out of context and keeping a reference. [zenml](https://www.zenml.io/llmops-database/context-engineering-for-production-ai-agents-at-scale)
- Agentic search: the model drives retrieval through tools such as grep. [arxiv](https://arxiv.org/pdf/2605.15184.pdf)
- Bi-temporal: valid time versus ingestion time. UNVERIFIED.
- Provenance: where a memory came from.
- Idempotent append: needed for safe resume. [businessdatasolutions.github](https://businessdatasolutions.github.io/ai-wiki/sources/2026-05-07-anthropic-managed-agents-decoupling-brain-hands)
- Pending writes: partial results preserved after a failure. [reference.langchain](https://reference.langchain.com/python/langgraph/checkpoints)

## Part 3. Sources

Dates come from the search metadata or the page excerpt. "V" means a vendor that sells a memory product. Anthropic is capped at four sources.

### Topic 1: Types and architectures

| Source | Author | URL | Date | Type / role | V | Status | Why |
|---|---|---|---|---|---|---|---|
| Cognitive Architectures for Language Agents (CoALA) | Sumers, Yao, Narasimhan, Griffiths | [https://arxiv.org/abs/2309.02427](https://arxiv.org/abs/2309.02427) | 2023-09 (v3 Mar 2024) | Original paper / explanatory | No | VERIFIED (excerpt)  [arxiv](https://arxiv.org/abs/2309.02427) | Origin of the working/episodic/semantic/procedural split for agents |
| MemGPT: Towards LLMs as Operating Systems | Packer et al. (Berkeley) | [https://arxiv.org/abs/2310.08560](https://arxiv.org/abs/2310.08560) | 2023-10 | Original paper | No at the time; the authors later founded Letta | VERIFIED (excerpt)  [arxiv](https://arxiv.org/abs/2310.08560) | Origin of tiered memory and self-editing context |
| Memory for agents | Harrison Chase (LangChain) | [https://www.langchain.com/blog/memory-for-agents](https://www.langchain.com/blog/memory-for-agents) | 2024-10-19 | Analysis | Yes | VERIFIED (excerpt)  [langchain](https://www.langchain.com/blog/memory-for-agents) | Maps CoALA's types onto practice, with hot-path vs background writes |
| Memory overview | LangChain docs | [https://docs.langchain.com/oss/python/concepts/memory](https://docs.langchain.com/oss/python/concepts/memory) | 2026-11-13 | Official docs / reference | Yes | VERIFIED (excerpt)  [docs.langchain](https://docs.langchain.com/oss/python/concepts/memory) | Current type table: facts, experiences and rules |

**Dissent: are human categories useful?** The pro side is CoALA and the LangChain mapping, which admits the taxonomy is "borrowed from cognitive science". I found no strong standalone critique. The practical counter-position is Anthropic's memory tool, which is just files with no type system. I'd treat the types as labels for what is stored, not as architecture. [platform.claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)

**Which agent needs what:** nothing answers this well. LangChain's Deep Agents docs come closest, with their three dimensions of information type, scope and retrieval. For coding agents, procedural memory is the main one. The rest is my own inference. [langchain](https://www.langchain.com/blog/how-to-give-your-agent-memory)

### New topic: Recall (retrieval)

| Source | Author | URL | Date | Type / role | V | Status | Why |
|---|---|---|---|---|---|---|---|
| Generative Agents | Park et al. | [https://arxiv.org/html/2304.03442](https://arxiv.org/html/2304.03442) | 2023-04 (from arXiv ID) | Original paper | No | VERIFIED (excerpt)  [arxiv](https://arxiv.org/html/2304.03442) | Memory stream plus retrieval of a compact subset; I recall the recency/importance/relevance formula, but the excerpt didn't show it |
| Is Grep All You Need? | arXiv 2605.15184 (authors not shown) | [https://arxiv.org/pdf/2605.15184.pdf](https://arxiv.org/pdf/2605.15184.pdf) | 2026-05-15 | Paper | Unknown | VERIFIED (excerpt)  [arxiv](https://arxiv.org/pdf/2605.15184.pdf) | Grep beat vector retrieval on LongMemEval across four harnesses, though harness and delivery mode could erase the gap |
| Why grep Is Beating Your Vector DB | tullie.ai (author unconfirmed) | [https://tullie.ai/blog/grep-vs-vector-db-retrieval](https://tullie.ai/blog/grep-vs-vector-db-retrieval) | 2026-04-23 | Analysis | Unknown | VERIFIED (excerpt)  [tullie](https://tullie.ai/blog/grep-vs-vector-db-retrieval) | Plain-language case for files and grep |
| Comparing File Systems and Databases for Agent Memory | Oracle blog | [https://blogs.oracle.com/developers/comparing-file-systems-and-databases-for-effective-ai-agent-memory-management](https://blogs.oracle.com/developers/comparing-file-systems-and-databases-for-effective-ai-agent-memory-management) | 2026-02-05 | Analysis | Sells databases | VERIFIED (excerpt)  [blogs.oracle](https://blogs.oracle.com/developers/comparing-file-systems-and-databases-for-effective-ai-agent-memory-management) | Strongest opposing view: files win as an interface, databases as a substrate |

**Files vs vector or graph stores.** The pro-files side is  and. The pro-database side is. A practical reconciliation is that files are a good interface, and databases are what you need once memory is shared, audited or concurrent. [arxiv](https://arxiv.org/pdf/2605.15184.pdf)

**Memory vs RAG:** no dedicated, neutral source found. The best proxy is Anthropic's framing of just-in-time retrieval. [anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

### Topic 2: Write, update and forget

| Source | Author | URL | Date | Type / role | V | Status | Why |
|---|---|---|---|---|---|---|---|
| Mem0 paper | Chhikara et al. | [https://arxiv.org/abs/2504.19413](https://arxiv.org/abs/2504.19413) | 2025-04-28 | Original paper | Yes | VERIFIED (excerpt)  [arxiv](https://arxiv.org/abs/2504.19413) | Extract, consolidate, retrieve pipeline; the paper's ADD/UPDATE/DELETE/NOOP loop is reported by a secondary source  [aiagentmemory](https://aiagentmemory.org/articles/what-is-mem0-ai/) |
| mem0ai/mem0 README | Mem0 | [https://github.com/mem0ai/mem0](https://github.com/mem0ai/mem0) | Repo 2023; README undated | Code / reference | Yes | VERIFIED (excerpt)  [github](https://github.com/mem0ai/mem0) | States that extraction is now single-pass ADD-only, with no UPDATE or DELETE |
| Zep: A Temporal Knowledge Graph Architecture | Rasmussen et al. | [https://arxiv.org/abs/2501.13956](https://arxiv.org/abs/2501.13956) | 2025-01-20 | Paper | Yes | VERIFIED (excerpt)  [arxiv](https://arxiv.org/pdf/2501.13956.pdf) | Keeps historical relationships and has tiers for episodes, entities and communities |
| Memory for agents | LangChain | (see topic 1) | 2024-10-19 | Analysis | Yes | VERIFIED (excerpt)  [langchain](https://www.langchain.com/blog/memory-for-agents) | Hot-path vs background writes |

**Dissent: update in place vs append-only.** Mem0 moved from LLM-chosen updates  to append-only. Zep keeps history in a temporal graph. I found no neutral, evidence-based head-to-head. Mem0 reports that a new fact is stored next to the old one and that corrections are manual, which is a weak, secondary source. [arxiv](https://arxiv.org/pdf/2501.13956.pdf)

**Who can read it, and expiry:** nothing answers this well in one place. The LangGraph persistence page does show checkpoints being cleaned by age with a cron job. [docs.langchain](https://docs.langchain.com/oss/python/langgraph/persistence)

### Topic 3: Session and conversation state

| Source | Author | URL | Date | Type / role | V | Status | Why |
|---|---|---|---|---|---|---|---|
| Scaling Managed Agents: decoupling the brain from the hands | Lance Martin et al. (Anthropic) | [https://www.anthropic.com/research/managed-agents](https://www.anthropic.com/research/managed-agents) | 2026-04-08 | Original source / explanatory | No | VERIFIED (excerpt)  [anthropic](https://www.anthropic.com/research/managed-agents) | Session is an append-only log outside the harness; `wake(sessionId)` resumes from the last event |
| Persistence | LangChain docs | [https://docs.langchain.com/oss/python/langgraph/persistence](https://docs.langchain.com/oss/python/langgraph/persistence) | 2026-11-12 | Official docs / reference | Yes | VERIFIED (excerpt)  [docs.langchain](https://docs.langchain.com/oss/python/langgraph/persistence) | Checkpointer (thread) vs store (cross-thread) |
| Checkpointers | LangChain docs | [https://docs.langchain.com/oss/python/langgraph/checkpointers](https://docs.langchain.com/oss/python/langgraph/checkpointers) | 2026-12-14 | Reference | Yes | VERIFIED (excerpt)  [docs.langchain](https://docs.langchain.com/oss/python/langgraph/checkpointers) | Threads, checkpoints and time travel |
| Decoupling the Brain from the Hands (talk, Part 1 of 4) | Anthropic, on ai.engineer | [https://ai.engineer/talks/Uv0nAf_7tyU-decoupling-brain-from-hands-claude-managed-agents](https://ai.engineer/talks/Uv0nAf_7tyU-decoupling-brain-from-hands-claude-managed-agents) | 2026-10-12 | Talk | No | VERIFIED (excerpt); length not shown  [ai](https://ai.engineer/talks/Uv0nAf_7tyU-decoupling-brain-from-hands-claude-managed-agents) | The log can be sliced for context without losing history |

The source-of-truth question is answered best by. Cross-device resume follows from keeping the log server-side, and I found no source that treats it explicitly. Durable execution is covered only briefly in. [anthropic](https://www.anthropic.com/research/managed-agents)

### Topic 4: Long-running context

| Source | Author | URL | Date | Type / role | V | Status | Why |
|---|---|---|---|---|---|---|---|
| Effective context engineering for AI agents | Anthropic | [https://www.anthropic.com/research/effective-context-engineering-for-ai-agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | 2025-09-29 | Original / explanatory | No | VERIFIED (excerpt)  [anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) | Names compaction, structured note-taking and multi-agent architectures |
| Effective harnesses for long-running agents | Anthropic | [https://www.anthropic.com/research/effective-harnesses-for-long-running-agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | 2025-11-26 | Original | No | VERIFIED (excerpt)  [anthropic](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) | Progress file plus git history as handoff |
| Long-running Agents | Addy Osmani | [https://addyosmani.com/blog/long-running-agents/](https://addyosmani.com/blog/long-running-agents/) | 2026-04-28 | Analysis | No | VERIFIED (excerpt)  [addyosmani](https://addyosmani.com/blog/long-running-agents/) | Synthesises the plan-file, progress-file, handoff pattern |
| Don't Build Multi-Agents | Walden Yan (Cognition) | [https://cognition.com/blog/dont-build-multi-agents](https://cognition.com/blog/dont-build-multi-agents) | 2025-06-12 | Original / opinion | No | VERIFIED (excerpt)  [cognition](https://cognition.com/blog/dont-build-multi-agents) | The strongest source against isolated sub-agents |

I held back Anthropic's "Harness design for long-running application development"  because of the four-source cap. It covers context resets as an alternative to compaction. The Claude cookbook's comparison of compaction, tool clearing and memory  was held back for the same reason. Both are worth swapping in. [platform.claude](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools)

**What each approach loses:**
- **Compaction** loses detail, and I found no quantified source.
- **Resets** keep only what the handoff carries. [anthropic](https://www.anthropic.com/research/harness-design-long-running-apps)
- **Sub-agents** lose shared decisions: they can't see each other's work, so outputs become inconsistent. [cognition](https://cognition.com/blog/dont-build-multi-agents)

**Sub-agents vs one shared context.** Against isolation is Cognition. By 2026 Cognition found that multi-agent setups work when writes stay single-threaded and the extra agents add intelligence rather than actions. For isolation is Anthropic's context-engineering post, and LangChain's reconciling post. [anthropic](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

### Topic 5: Context assembly and token budgeting

| Source | Author | URL | Date | Type / role | V | Status | Why |
|---|---|---|---|---|---|---|---|
| Lost in the Middle | Liu et al. | [https://arxiv.org/abs/2307.03172](https://arxiv.org/abs/2307.03172) | 2023-07 (TACL 2024) | Original paper | No | VERIFIED (excerpt)  [arxiv](https://arxiv.org/abs/2307.03172) | The U-shaped position effect |
| Context Rot | Hong, Troynikov, Huber (Chroma) | [https://www.trychroma.com/research/context-rot](https://www.trychroma.com/research/context-rot) | 2025-07-14 | Original / research | Vector DB vendor, not memory | VERIFIED (excerpt)  [trychroma](https://www.trychroma.com/research/context-rot) | 18 models degrade with input length; coined the term |
| Context Engineering: Lessons from Building Manus | Manus | [https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) | 2025-07-18 | Practitioner post | No | VERIFIED (excerpt)  [manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) | Stable prefix, append-only context and tool masking |
| Prompt caching | Anthropic docs | [https://platform.claude.com/docs/en/build-with-claude/prompt-caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | Undated | Official docs / reference | No | VERIFIED (excerpt)  [platform.claude](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) | Cache order is tools, then system, then messages; changes invalidate everything after them |

Context rot is best answered by, with  as the original positional result. No source gives per-component budgets (instructions vs memory vs tools vs documents). Anthropic's guidance is qualitative: keep context "informative, yet tight". [trychroma](https://www.trychroma.com/research/context-rot)

**Larger windows vs external memory.** The pro-large-context side includes Chroma's own caveat that "whether relevant information is present... is not all that matters". One blog argues that 1M-token windows let you dump grep results in directly. [trychroma](https://www.trychroma.com/research/context-rot)

### Topic 6: Shared and multi-tenant memory

| Source | Author | URL | Date | Type / role | V | Status | Why |
|---|---|---|---|---|---|---|---|
| How and when to build multi-agent systems | Harrison Chase | [https://www.langchain.com/blog/how-and-when-to-build-multi-agent-systems](https://www.langchain.com/blog/how-and-when-to-build-multi-agent-systems) | 2025-06-16 | Analysis | Yes | VERIFIED (excerpt)  [langchain](https://www.langchain.com/blog/how-and-when-to-build-multi-agent-systems) | Reconciles Cognition and Anthropic |
| Multi-Agents: What's Actually Working | Walden Yan (Cognition) | [https://cognition.com/blog/multi-agents-working](https://cognition.com/blog/multi-agents-working) | 2026-04-22 | Practitioner update | No | VERIFIED (excerpt)  [cognition](https://cognition.com/blog/multi-agents-working) | Single-threaded writes as a concurrency rule |
| Prompt caching, Amazon Bedrock | AWS docs | [https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html) | Undated | Official docs | No | VERIFIED (excerpt)  [docs.aws.amazon](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html) | Cache entries live on the server that handled the request |
| KV Cache Governance | Tejasvi Addagada | [https://www.tejasviaddagada.com/article/kv-cache-governance-how-to-secure-prompt-caching-in-multi-tenant-llm-inference](https://www.tejasviaddagada.com/article/kv-cache-governance-how-to-secure-prompt-caching-in-multi-tenant-llm-inference) | 2025-09-12 (shown) | Analysis | No | VERIFIED (excerpt)  [tejasviaddagada](https://www.tejasviaddagada.com/article/kv-cache-governance-how-to-secure-prompt-caching-in-multi-tenant-llm-inference) | Self-hosted serving needs `cache_salt`; managed APIs isolate already |

**Cache isolation:** Anthropic isolates caches by organization, and by workspace on the Claude API, Claude Platform on AWS and Microsoft Foundry. Bedrock and Google Cloud's Claude models isolate by organization only. An AWS sample notebook shows per-tenant cache keys using a SHA-256 prefix. That notebook is code and UNVERIFIED beyond its description. [platform.claude](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

**Memory-store tenancy:** the Claude memory tool maps `/memories` to a per-user directory in your own storage. I found no neutral source on namespaces, shared blackboards or concurrent writes. The Oracle post argues that shared and concurrent use pushes you toward database guarantees, and it's a vendor source. [platform.claude](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
