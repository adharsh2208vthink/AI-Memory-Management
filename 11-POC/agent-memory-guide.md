# Agent memory architectures: a practical guide

28 December 2026

## The short answer

No single memory architecture is best. The right one depends on what your agent must remember, for how long, and whether those facts change.

For most applications, start with the recent conversation in context plus one searchable store outside it. A [2026 survey of agent memory](https://arxiv.org/html/2603.07670) calls this the workhorse pattern behind most production agents and recommends starting there. Then add one thing, based on your application:

- **Conversational assistants:** a user profile and a store of extracted facts.
- **Customer support:** the same, with your business systems as the source of truth for orders and accounts.
- **Coding and other long tasks:** plain files the agent reads and writes, plus compaction.
- **Research:** saved notes with sources, and sub-agents that return summaries.
- **Facts that change and must be traceable:** a temporal knowledge graph.
- **Repeated tasks that should improve:** a library of past attempts and reusable procedures.

The application matches in this guide are recommendations reasoned from the cited sources. No published benchmark tests every architecture on every application.

## What an agent can remember

Memory comes in four types, and most agents [blend at least two](https://arxiv.org/html/2603.07670). The type tells you what to store. The architecture, covered next, tells you where and how.

| Type | What it holds | Example | Usual form |
| --- | --- | --- | --- |
| Working | What the agent is using right now | The current chat, plan and tool results | The context window |
| Semantic | Facts | “Priya is vegetarian and lives in Pune” | A profile, or a collection of small facts |
| Episodic | Past events and attempts | “Last time, the refund failed because the card had expired” | Logs, summaries, worked examples |
| Procedural | How to do things | “Run the linter before committing” | Instructions, skills, code |

Working memory lasts for one session. The other three can persist across sessions, which is what people usually mean by “long-term memory”. LangChain’s [memory guide](https://docs.langchain.com/oss/python/concepts/memory) explains semantic, episodic and procedural memory with implementation advice.

## The eight main architectures

These run roughly from simplest to most complex. They are building blocks, so production systems usually combine two or three.

| Architecture | How it works | Good at | Main weakness |
| --- | --- | --- | --- |
| 1. Context only | Keep the conversation in the prompt. When it fills up, summarize older turns (compaction). | Short sessions, no infrastructure | Forgets between sessions, and repeated summaries lose detail |
| 2. Files and notes | The agent writes notes to files and opens or searches them when needed. | Long tasks, easy for people to read and correct | Needs a capable model and regular tidying |
| 3. Retrieval store | Save past turns or documents, then fetch the closest matches by keyword or meaning. | Large histories, finding one specific past item | Can return stale or conflicting items |
| 4. Extracted facts | A model pulls out key facts, then adds, updates or deletes them. | Personalization at low token cost | Extraction can drop or distort details |
| 5. Temporal knowledge graph | Store entities and relationships, with the dates each fact was true. | Changing facts, links between entities, audits | Costly to build, and depends on good extraction |
| 6. Tiered memory | The agent moves information between a small fast tier and larger slow tiers, as an operating system does. | Long-lived agents with a lot of state | Complex, and a wrong decision about what to move hides information |
| 7. Experience and skills | Save lessons from past attempts and reusable procedures or code. | Improving at repeated tasks | A wrong lesson gets reused |
| 8. Shared memory | Several agents read and write a common store, often beside private ones. | Multi-agent teams | Conflicting writes, stale reads, data leaks |

### Known examples

- **Files and notes:** Claude Code loads its CLAUDE.md files up front and finds other files with search tools as needed, as [Anthropic describes](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents).
- **Extracted facts:** [Mem0’s 2025 paper](https://arxiv.org/html/2504.19413v1) compares each new fact with similar stored ones, then adds, updates, deletes or ignores it. The product has since changed: its open-source version now [only adds facts](https://docs.mem0.ai/migration/oss-v2-to-v3), keeping the old one beside the new.
- **Temporal knowledge graph:** [Zep](https://arxiv.org/html/2501.13956v1) records both when a fact was true and when the system learned it. A contradicted fact is marked invalid, not erased.
- **Tiered memory:** [MemGPT](https://arxiv.org/abs/2310.08560v2) introduced the operating-system approach.
- **Experience and skills:** Reflexion saves lessons from failures, and Voyager builds a library of working code. Both are covered in the [2026 survey](https://arxiv.org/html/2603.07670).
- **Shared memory:** [Collaborative Memory](https://arxiv.org/html/2505.18279v1) separates private and shared tiers and records who contributed each item.

Researchers are also training models to manage their own memory. The survey says this has the most headroom but needs the most engineering, so it is rarely the place to start.

## Patterns for writing, tidying and retrieving

Whichever store you pick, these design choices decide how well it works.

![Diagram: Memory is a loop: write, tidy, retrieve (How memory moves in and out of the context window)](memory-loop.png)

+ Context window (working memory) (highlighted) · Instructions, current conversation, tool results, retrieved memories · Limited in size, so only what matters now should be here
+ Long-term memory (outside the model) · 2. Tidy · Merge duplicates, resolve conflicts, expire old items
  + Semantic · Facts about users and the world · Profile, fact store, graph
  + Episodic · What happened before · Logs, summaries, examples
  + Procedural · How to do things · Instructions, skills, code
+ Context window (working memory) → Long-term memory (outside the model) (in line with Semantic): 1. Write · Save what is worth keeping
+ Long-term memory (outside the model) (in line with Procedural) → Context window (working memory): 3. Retrieve · Load only what is relevant

### Writing

- **During the conversation or afterwards.** Saving during the conversation makes a memory available at once, but adds delay and splits the agent’s attention. Saving in the background avoids both, but new sessions may briefly miss recent facts. LangChain [compares the two](https://docs.langchain.com/oss/python/concepts/memory).
- **One profile or many facts.** A single profile is easy to load, but gets error-prone as it grows. A collection of small facts loses less, but needs searching and deduplication.
- **Keep the original.** Store the raw record beside any summary or extracted fact, so a mistake can be traced and rebuilt.

### Tidying

- **Reflect.** Periodically turn many events into a few higher-level lessons.
- **Resolve conflicts.** When a fact changes, replace it or mark the old one as no longer true.
- **Forget.** Give items an expiry date, and let users see and delete what is stored about them.

### Retrieving

- **Always loaded or fetched on demand.** Load a small core every time, such as the profile and rules. Fetch the rest only when needed.
- **Mix search methods.** Combine keyword and meaning-based search, then rank by relevance, recency and importance.
- **Isolate with sub-agents.** Each sub-agent works in its own context and returns a short summary, [often 1,000 to 2,000 tokens](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents).

### Protecting

Persistent memory is also an attack surface: a malicious instruction saved once can influence every later session. [OWASP lists this](https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/) as a top risk for agentic applications. It advises separating users’ data, checking content before saving it, recording where each item came from, and expiring unverified memories.

## Types of agentic applications and the memory each needs

Agentic applications differ most in how long a task runs, who the agent serves, and whether it repeats similar work. Those three things drive the memory choice. There is no standard list of types; this one groups the common ones by the job they do.

| Application | What it does | What it must remember | Start with | Add when needed |
| --- | --- | --- | --- | --- |
| Personal assistant or companion | Holds ongoing conversations with one person | Preferences, history, life changes | Context + extracted facts and a profile | Temporal graph, once facts change often |
| Customer support | Answers questions and resolves cases | The current case, past cases, policies | Context + retrieval over policies and past cases | Customer profile; order data stays in your own systems |
| Knowledge assistant | Answers questions from company documents | The documents, more than the user | Retrieval store with access permissions | Knowledge graph, for questions that link many entities |
| Coding agent | Writes, tests and fixes code | Project rules, progress, decisions | Files and notes + compaction | Skills library; sub-agents for exploration |
| Deep research | Searches many sources and writes a report | Findings, sources, open questions | Notes with sources + sub-agents | Retrieval over earlier research |
| Data analysis | Queries data and explains it | Table meanings, metric definitions, past queries | Retrieval over definitions + saved working queries | Skills library for repeated analyses |
| Workflow automation | Runs a business process, such as invoices or claims | Exactly which steps are done | A database record of each step’s state | Past exceptions and how they were resolved |
| Browser or computer use | Operates websites and apps | Current goal, steps taken, how each site works | Context, with old screenshots cleared + a progress note | Skills library, per site |
| Operations and monitoring | Watches systems and responds to incidents | Past incidents, runbooks, system layout | Retrieval over incidents and runbooks | Temporal graph of systems and changes |
| Voice or real-time | Talks or reacts live | The last few turns and key facts | Context + a small preloaded profile | Background saving after the call |
| Multi-agent team | Splits work across specialized agents | Shared plan, who did what | Private context per agent + a shared task store | Versioning and access rules |
| Games, simulation and robotics | Acts in a virtual or physical world | Places, events, learned skills | Event log + skills library | Reflection, for believable long-term behavior |

Workflow automation needs the least “AI memory” of these. Whether an invoice was paid belongs in a database, not in a similarity search.

### How autonomous they are

The same applications also vary in independence, from assistants that suggest, to fixed workflows with model steps, to agents that plan for themselves. Most deployed agents are still closely supervised. In a [study of agents in production](https://arxiv.org/html/2512.04123v3), 68% ran 10 or fewer steps before a person stepped in. Short, supervised runs rarely need elaborate memory.

## How to choose

Ask these questions in order, and stop at the first setup that passes your own tests.

1. **Does everything fit in one session?** Use context only, with compaction if it runs long.
2. **Is the information already in a database or application?** Query it there. Don’t copy it into memory.
3. **Is it one long task with milestones?** Use files and notes.
4. **Must it recall things across sessions?** Add a retrieval store. Add extracted facts if it should know the user.
5. **Do facts change, and does the history matter?** Consider a temporal knowledge graph.
6. **Does it repeat similar tasks?** Add an experience and skills library.
7. **Do several agents need the same information?** Add shared memory with clear ownership and access rules.

### What the benchmarks show

External memory usually cuts cost and delay on long histories. Whether it improves accuracy depends on the test, so treat vendor rankings with caution.

| Test | Memory system | Whole history in context |
| --- | --- | --- |
| LoCoMo, shorter histories ([Mem0’s paper](https://arxiv.org/html/2504.19413v1)) | 66.9% accuracy, 1.4 s | 72.9% accuracy, 17.1 s |
| LongMemEval, about 115,000 tokens, GPT-4o ([Zep’s paper](https://arxiv.org/html/2501.13956v1)) | 71.2% accuracy, 2.6 s | 60.2% accuracy, 28.9 s |

Both papers were written by the companies that sell the memory system, and the models are now old. Mem0’s delay is the 95th percentile, and Zep’s may be measured differently, so compare across a row, not down a column.

- **Simple can win.** Letta, also a vendor, scored [74.0% on LoCoMo](https://www.letta.com/blog/benchmarking-ai-agent-memory) with conversations stored in a file and ordinary search tools.
- **Graphs are not automatically better.** In one [2026 comparison](https://arxiv.org/pdf/2608.00009), a basic graph built with an off-the-shelf extractor found the right past turn least often. Simple retrieval did best. The test used one small model.
- **Recall tests don’t predict task success.** [MemoryArena](https://arxiv.org/abs/2602.16313), a 2026 test, uses tasks that span several linked sessions. Its authors say that agents with near-top scores on LoCoMo do poorly on it. The 13 setups they tried, with and without a memory system, fully solved only 9% to 20% of tasks, averaged across the task types.

Before choosing a product, write 20 to 50 test questions from your own use case. Include facts that changed and things the agent should not know.

## Sources

- [Memory for Autonomous LLM Agents](https://arxiv.org/html/2603.07670): the 2026 survey, a good broad overview. Check its figures against the original papers before quoting them: some of its MemoryArena figures do not match the [MemoryArena paper](https://arxiv.org/abs/2602.16313)
- [Anatomy of Agentic Memory](https://arxiv.org/html/2602.19320): a second taxonomy, with a critique of the benchmarks
- [Effective context engineering for AI agents](https://anthropic.com/engineering/effective-context-engineering-for-ai-agents): Anthropic, on compaction, notes and sub-agents
- [Memory concepts](https://docs.langchain.com/oss/python/concepts/memory): LangChain documentation
- [MemGPT](https://arxiv.org/abs/2310.08560v2), [Mem0](https://arxiv.org/html/2504.19413v1) and [Zep](https://arxiv.org/html/2501.13956v1): the original papers
- [Benchmarking AI Agent Memory](https://www.letta.com/blog/benchmarking-ai-agent-memory): Letta
- [AgentMemBench](https://arxiv.org/pdf/2608.00009): a comparison of five memory strategies
- [Multi-agent memory](https://arxiv.org/html/2603.10062v1) and [Collaborative Memory](https://arxiv.org/html/2505.18279v1): shared versus private memory
- [AI Agent Systems](https://arxiv.org/html/2601.01743v1) and [Measuring Agents in Production](https://arxiv.org/html/2512.04123v3): application types and how agents are deployed
- [Memory and context poisoning](https://genai.owasp.org/agentic-applications-2026/asi06-memory-context-poisoning/): OWASP
