# Research prompt 1: foundations of AI agent memory management

- **Written:** 2026-12-28, with the /research-prompt skill
- **Pasted into:** Perplexity
- **Answer:** [01-research-output.md](01-research-output.md) (Parts 1 to 3)

Scope: a fresh start, foundations only, built around six starting topics. Standards work, attacks on memory, benchmark leaderboards and model-internal memory are left out.

---

```
Research task: the foundations of AI agent memory management (as of December 2026)

TOPIC. How an LLM-based agent keeps, updates, finds and drops information, both within one long task and across sessions. A model remembers nothing between calls: anything it seems to remember was put back into its context by the system around it. Working definitions (correct them if the best sources disagree):
- Context: what the model sees in one call.
- Session state: the record of one conversation or task, kept so it can continue.
- Memory: what is kept beyond one session and brought back later.

READER AND LEVEL. A software engineer who knows context windows, tool calling and basic RAG, but has not studied agent memory. This is a foundations pass: the core concepts, how each mechanism works, why it exists, and its main trade-off. A few sources that make an idea click are worth more than a long list. Keep your own explanations short and spend the effort on finding and checking sources.

OUT OF SCOPE. Memory interchange standards and standards bodies; memory inside model weights (fine-tuning, knowledge editing); training agents to manage memory; benchmark leaderboards; attacks on memory; how to build document RAG (cover only how it differs from memory).

DRAFT MAP. Six topics, each with the questions it must answer:
1. Memory types and architectures. Working, episodic, semantic and procedural memory; short-term vs long-term. Which kind of agent needs which (chat assistant, coding agent, support agent, background workflow)? How do the main memory services and libraries compare?
2. Write, update and forget policies. What gets saved? How is it merged, deduplicated, corrected or expired? Who can read it: one user, one tenant or one agent?
3. Session and conversation state. Where does session state live, and what is the source of truth (the session log)? How do sessions resume after restarts and across devices?
4. Long-running context. Compaction, notes and progress files, context resets and sub-agent isolation. What does each one lose?
5. Context assembly and token budgeting. What goes into each model call, and in what order? How much does quality drop as the context grows ("context rot")? What budget should each part get: instructions, memory, tools and retrieved documents?
6. Shared and multi-tenant memory. How do several agents share memory? How are tenants kept strictly apart, both in memory and in caches?

PART 1. CHECK THE MAP
- Is a foundational topic missing, misplaced or duplicated? Check retrieval first: none of the six names how a stored memory is found, ranked and brought back. Say whether it needs its own topic or belongs in topic 2 or 5, and give it sources in Part 3 either way.
- In what order should the topics be learned, and why?

PART 2. CHECK THE VOCABULARY
Put every term below in a table: topic number, one-line plain definition, and a flag if it is a synonym, contested, superseded or mostly marketing. Then add the foundational terms I am missing.
Terms: stateless model call; context window; context engineering; working memory; short-term vs long-term memory; episodic memory; semantic memory; procedural memory; in-context vs external memory; memory vs RAG; memory stores (files, vector, graph, relational, key-value); profile vs collection; memory extraction; hot-path vs background writes; consolidation; reflection; deduplication; update in place vs append-only; supersession; temporal validity; decay and expiry (TTL); deletion; recency, importance and relevance scoring; hybrid retrieval; agent-initiated vs automatic recall; memory scope and namespace; session vs thread vs run; event log; checkpoint; resume, replay and fork; durable execution; compaction; tool-result clearing; notes and progress files; context reset and handoff; sub-agent isolation; context rot; lost in the middle; attention budget; token budget; just-in-time retrieval; prompt caching and stable prefixes; shared memory and blackboards; concurrent writes; tenant isolation; cache isolation between tenants.

PART 3. SOURCES FOR EACH TOPIC
Find 3-5 per topic, about 25 in total. Each topic needs:
- the original source of its main ideas: the originator's own paper or post, not a summary of it
- at least two explanatory pieces
- at least one piece from someone who does not sell a memory product
Then, for each question in the draft map, name the source that answers it best, or say that nothing answers it well.
Where experts disagree about a foundation, give the strongest source on each side. Examples: whether human memory categories are a useful model for agents; correcting facts in place vs keeping an append-only history; plain files vs vector or graph stores; larger context windows vs external memory; sub-agents with separate contexts vs one shared context.

PART 4. COMPARE THE MAIN MEMORY SERVICES AND LIBRARIES
One table, at most 10 rows, each with a link to its official docs. Columns: kind (library, hosted service, framework feature or model-provider feature); what it stores and where; who decides what is written (the model, an automatic pipeline or the developer); how memories are retrieved; how they are scoped (user, agent, session, tenant); open source or not; current status. Check this starting list, correct anything renamed or discontinued, and add any major one that is missing: Mem0; Zep and Graphiti; Letta; LangGraph and LangMem; the Claude memory tool; OpenAI Agents SDK sessions; Google ADK and Memory Bank; Amazon Bedrock AgentCore Memory; Microsoft Agent Framework.

PART 5. READING ORDER
10-12 of the sources above, about 3 hours in total, in three stages: frame (why memory is needed, and the whole shape), topics (each building on earlier ones), synthesis (how the pieces fit together in one agent). For each read: what it adds, which earlier read it builds on, minutes, and which sections to read if it is long. Name the single best starting point.

FOR EVERY SOURCE GIVE: title; author or organization; URL; publication date, checked against the page; topic number; type (original source, official docs, analysis, paper, talk or video, code); role (explanatory, or reference to look up by section); vendor-written, yes or no (the author sells a memory product); VERIFIED if you opened it in this session, otherwise UNVERIFIED; one line on why it matters.

RULES
- Real URLs only. Never guess a link, title or date. "No good source found" is an acceptable answer.
- Put each citation directly next to the claim it supports.
- Prefer primary sources that are free to read in full. Older work is welcome where it originated an idea. Mark anything outdated or superseded.
- No more than 4 sources from any one author or organization.
- Include at least 3 talks or videos if strong ones exist, with speaker and length.
- Include criticism and dissent, not only consensus.
- No SEO filler, content farms or vendor listicles.
- If the answer is too long for one reply, finish Parts 1 to 3 and stop. I will ask you to continue.

End with 3-5 sub-topics worth a deeper pass after the foundations.
```
