# AI memory management: foundations

How an AI agent keeps, updates, finds and forgets information, from a single model call up to many agents serving many customers.

**The subject in five lines**

1. A model remembers nothing between calls. Everything it "remembers" was saved by your code and sent again.
2. Keep three things apart: **context** (what the model sees now), **state** (what has really happened) and **memory** (what is kept to help later).
3. The window is not the target. Quality falls as irrelevant text is added, so send less and choose it well.
4. Storing a memory is easy. Keeping it true, finding it at the right moment and deleting every copy are the hard parts.
5. A memory is a claim, not a fact. Before an action with consequences, check the system that owns the fact.

## Topics and folders

| Topic | Folder |
|---|---|
| Context assembly and token budgeting | `01` |
| Memory types and architectures | `02` (the product comparison is [`04d-services-comparison.md`](02-Memory-Types-and-Architectures/04d-services-comparison.md)) |
| Session and conversation state | `03` |
| Long-running context | `04` |
| Write, update and forget policies | `05` |
| Recall: finding and ranking memories | `06` |
| Shared and multi-tenant memory | `07` |
| Testing memory (after the foundations) | `09` |
| Attacks on memory (after the foundations) | `10` |
| Building a POC: instructions for the team | `11` |

Each lesson folder's `_overview.md` opens by answering the main questions for that topic.

## Building the POC

Folder `11` has the instructions for two people to build a support chat agent, give it eight kinds of memory in turn, break each one on purpose and compare the results.

Start with [the POC instructions](11-POC/_overview.md) and [the guide](11-POC/agent-memory-guide.md) that goes with them. Each stage says which lesson to read, so you don't have to finish the reading path first.

## Reading path: 11 steps, about 3 hours

Each source file is a short note with a link to the original.

Four sittings work well: steps 1 to 3 (38 min), 4 and 5 (65 min), 6 to 8 (50 min), 9 to 11 (41 min).

### Stage 1: the frame

| # | Read | Adds to your map | Builds on | Min |
|---|---|---|---|---|
| 1 | [`01-making-sense-of-memory--monigatti.md`](00-Map/01-making-sense-of-memory--monigatti.md) | What memory is, two ways of naming its types, and why forgetting is the hard part | nothing | 9 |
| 2 | [00-Map](00-Map/_overview.md) | Context, state and memory as three separate things, and the picture that every later step fills in | 1 | 4 |
| 3 | [01-Context-Assembly-and-Token-Budgeting](01-Context-Assembly-and-Token-Budgeting/_overview.md) | What goes into one call, in what order, and how to set a budget | 2 | 5 |
| | [`03a-effective-context-engineering--anthropic.md`](01-Context-Assembly-and-Token-Budgeting/03a-effective-context-engineering--anthropic.md) | Why attention is limited, and the main ways to live with that | 2 | 13 |
| | [`03b-explore-the-context-window--claude-code-docs.md`](01-Context-Assembly-and-Token-Budgeting/03b-explore-the-context-window--claude-code-docs.md) | A real token bill, line by line | 3a | 7 |

### Stage 2: the topics

| # | Read | Adds to your map | Builds on | Min |
|---|---|---|---|---|
| 4 | [02-Memory-Types-and-Architectures](02-Memory-Types-and-Architectures/_overview.md) | The four types, which agent needs which, four designs from simple to complex, and learning from experience | 1, 3 | 8 |
| | [`04a-agent-memory--jones.md`](02-Memory-Types-and-Architectures/04a-agent-memory--jones.md), only up to "How Oracle is approaching agent memory" | The type names in plain words, plus entity memory, and five questions that make memory hard | 1 | 6 |
| | [`04b-memory-overview--langchain-docs.md`](02-Memory-Types-and-Architectures/04b-memory-overview--langchain-docs.md) | One profile or many items, and writing during or after the conversation | 1 | 10 |
| | [`04c-from-rag-to-agent-memory--monigatti.md`](02-Memory-Types-and-Architectures/04c-from-rag-to-agent-memory--monigatti.md) | Memory as RAG that can also write | 1 | 6 |
| | [`04d-services-comparison.md`](02-Memory-Types-and-Architectures/04d-services-comparison.md) | Ten products, grouped by the job they do | 4 | 5 |
| 5 | [03-Session-and-Conversation-State](03-Session-and-Conversation-State/_overview.md) | The session log, the crash that causes a double refund, and what "continue on my phone" really means | 2, 3 | 5 |
| | [`05a-12-factor-agents-state--humanlayer.md`](03-Session-and-Conversation-State/05a-12-factor-agents-state--humanlayer.md) | The agent as a loop over one list of events | 3 | 7 |
| | [`05b-scaling-managed-agents--anthropic.md`](03-Session-and-Conversation-State/05b-scaling-managed-agents--anthropic.md) | That list as its own component, separate from the context window | 5a | 9 |
| | [`05c-agent-memory-and-state--temporal.md`](03-Session-and-Conversation-State/05c-agent-memory-and-state--temporal.md), only the sections "Context, memory, and state" and "More on memory, state, and authority" | Who owns each fact, and who wins when copies disagree | 5a, 5b | 9 |
| 6 | [04-Long-Running-Context](04-Long-Running-Context/_overview.md) | What each way of shortening history loses | 3, 5 | 5 |
| | [`06a-evaluating-context-compression--factory.md`](04-Long-Running-Context/06a-evaluating-context-compression--factory.md) | Measurements of what summaries forget | 3a | 12 |
| | [`06b-dont-build-multi-agents--cognition.md`](04-Long-Running-Context/06b-dont-build-multi-agents--cognition.md) | Why isolated helpers make conflicting choices | 3a | 8 |
| 7 | [05-Write-Update-and-Forget](05-Write-Update-and-Forget/_overview.md) | Four ways to handle a changed fact, and what a good entry records | 4 | 5 |
| | [`07a-agentic-memory-for-copilot--github.md`](05-Write-Update-and-Forget/07a-agentic-memory-for-copilot--github.md) | Storing evidence with a fact and checking it at the moment of use | 4 | 7 |
| | [`07b-about-copilot-memory--github-docs.md`](05-Write-Update-and-Forget/07b-about-copilot-memory--github-docs.md), only the sections "How memories are reinforced and retired" and "What Copilot does not store" | A complete, real expiry policy | 7a | 3 |
| 8 | [06-Recall](06-Recall/_overview.md) | Who starts a search, how to search, how to rank, and how far to trust the result | 3, 7 | 4 |
| | [`08-generative-agents--park.md`](06-Recall/08-generative-agents--park.md), only sections 4.1 and 4.2 | Scoring by recency, importance and relevance, from the authors who introduced it for agents | 4 | 6 |
| 9 | [07-Shared-and-Multi-Tenant-Memory](07-Shared-and-Multi-Tenant-Memory/_overview.md) | The update that disappears, three isolation layouts, and where tenant data hides | 5, 6, 7 | 5 |
| | [`09a-shared-memory-blocks--letta.md`](07-Shared-and-Multi-Tenant-Memory/09a-shared-memory-blocks--letta.md) | Which kinds of write are safe when agents share a memory (an older API, read for its table) | 6b | 4 |
| | [`09b-postgresql-row-level-security--aws.md`](07-Shared-and-Multi-Tenant-Memory/09b-postgresql-row-level-security--aws.md) | Making the database enforce the wall between customers | 9 | 10 |
| | [`09c-march-20-outage--openai.md`](07-Shared-and-Multi-Tenant-Memory/09c-march-20-outage--openai.md) | A real leak caused by a cache | 9 | 4 |

### Stage 3: putting it together

| # | Read | Adds to your map | Builds on | Min |
|---|---|---|---|---|
| 10 | [`10-lessons-from-studying-every-memory-system--khemani.md`](08-Putting-It-Together/10-lessons-from-studying-every-memory-system--khemani.md) | How ChatGPT, Claude and Gemini really do it, and what still goes wrong | 4, 7, 8 | 13 |
| 11 | [08-Putting-It-Together](08-Putting-It-Together/_overview.md) | Ten decisions in order, one case from start to finish, and eight tests before launch | all | 5 |

## Going deeper

- **After 3:** [`deeper-03a-context-rot--chroma.md`](01-Context-Assembly-and-Token-Budgeting/deeper-03a-context-rot--chroma.md) (31 min). The experiments showing that added text makes answers worse.
- **After 3:** [`deeper-03b-lessons-from-building-manus--manus.md`](01-Context-Assembly-and-Token-Budgeting/deeper-03b-lessons-from-building-manus--manus.md) (9 min). Designing the prompt around the cache.
- **After 6:** [`deeper-06d-context-management-deep-agents--langchain.md`](04-Long-Running-Context/deeper-06d-context-management-deep-agents--langchain.md) (5 min). Exact thresholds, and tests for lost information.
- **After 6:** [`deeper-06a-effective-harnesses--anthropic.md`](04-Long-Running-Context/deeper-06a-effective-harnesses--anthropic.md) (7 min). Progress files, feature lists and handoffs.
- **After 6:** [`deeper-06b-harness-design-and-resets--anthropic.md`](04-Long-Running-Context/deeper-06b-harness-design-and-resets--anthropic.md) (20 min). Resets against compaction, and why resets were dropped.
- **After 6:** [`deeper-06c-long-running-agents--osmani.md`](04-Long-Running-Context/deeper-06c-long-running-agents--osmani.md) (18 min). How several teams keep agents running for days.
- **After 9:** [`deeper-09-multi-agents-working--cognition.md`](07-Shared-and-Multi-Tenant-Memory/deeper-09-multi-agents-working--cognition.md) (12 min). The author of step 6b, ten months later: what does work.
- **After 11:** [09-Testing-Memory](09-Testing-Memory/_overview.md) (6 min). How to build a test set, compare fairly and run the eight tests.
- **After 11:** [10-Attacks-on-Memory](10-Attacks-on-Memory/_overview.md) (5 min), then [`deeper-11-memory-poisoning--owasp.md`](10-Attacks-on-Memory/deeper-11-memory-poisoning--owasp.md) (3 min). How somebody plants a false memory, and how to limit the damage.

## Reference shelf

Look these up by section. Do not read them from start to finish.

| Source | Look it up when |
|---|---|
| [`ref-lost-in-the-middle--liu.md`](01-Context-Assembly-and-Token-Budgeting/ref-lost-in-the-middle--liu.md) | You want the original evidence on position: section 2.3 |
| [`ref-checkpointers--langgraph.md`](03-Session-and-Conversation-State/ref-checkpointers--langgraph.md) | You use LangGraph, or want to see replay and fork in practice |
| [`ref-the-complexity-trap--lindenbauer.md`](04-Long-Running-Context/ref-the-complexity-trap--lindenbauer.md) | You are choosing between hiding old output and summarising it: sections 4 and 6 |
| [`ref-coala--sumers.md`](02-Memory-Types-and-Architectures/ref-coala--sumers.md) | You need the origin of the four memory types: sections 4.1, 4.3 and 4.5 |
| [`ref-memgpt--packer.md`](02-Memory-Types-and-Architectures/ref-memgpt--packer.md) | You want the operating-system idea in detail: section 2 |
| [`ref-reflexion--shinn.md`](02-Memory-Types-and-Architectures/ref-reflexion--shinn.md) | You want an agent to learn from failed attempts: sections 3 and 4.3 |
| [`ref-voyager--wang.md`](02-Memory-Types-and-Architectures/ref-voyager--wang.md) | You want an agent to build its own library of skills: sections 2.2, 2.3, 3.3 and 3.4 |
| [`ref-mem0-paper--chhikara.md`](05-Write-Update-and-Forget/ref-mem0-paper--chhikara.md) | You want the add, update, delete design or its test results: sections 2.1 and 4.3. No longer how the product works |
| [`ref-zep-paper--rasmussen.md`](05-Write-Update-and-Forget/ref-zep-paper--rasmussen.md) | You need facts with start and end dates, or test results on long histories: sections 2 and 4.3 |
| [`ref-is-grep-all-you-need--sen.md`](06-Recall/ref-is-grep-all-you-need--sen.md) | You are choosing between text search and vectors: sections 4.1 and 5 |
| [`ref-collaborative-memory--rezazadeh.md`](07-Shared-and-Multi-Tenant-Memory/ref-collaborative-memory--rezazadeh.md) | Permissions change after a memory was saved: section 3 |
| [`ref-auditing-prompt-caching--gu.md`](07-Shared-and-Multi-Tenant-Memory/ref-auditing-prompt-caching--gu.md) | You are worried about leaks through prompt caches: sections 2.3, 4.2 and 6 |
| [`ref-files-vs-databases--oracle.md`](07-Shared-and-Multi-Tenant-Memory/ref-files-vs-databases--oracle.md) | You are choosing between files and a database: "Concurrency Test". Oracle sells databases |
| [`ref-longmemeval--wu.md`](09-Testing-Memory/ref-longmemeval--wu.md) | You are writing test questions: sections 3.2 and 3.3 |
| [`ref-memoryarena--he.md`](09-Testing-Memory/ref-memoryarena--he.md) | You want memory compared with the whole history on complete tasks: section 4.3 |
| [`ref-anatomy-of-agentic-memory--jiang.md`](09-Testing-Memory/ref-anatomy-of-agentic-memory--jiang.md) | You need to judge a published score: sections 4.2 and 4.3 |
| [`ref-minja--dong.md`](10-Attacks-on-Memory/ref-minja--dong.md) | You want evidence that planted memories work: sections 3 and 5.2 to 5.4 |

## Gaps in the reading itself

The lessons cover these points, but there was no strong, independent source to read:

- **A budget per part of the prompt.** Nobody has published a tested split. The table in folder `01` is my own example.
- **Which agent needs which memory.** The table in folder `02` combines how products work, and its last five rows are reasoning. No study tested it.
- **Agents writing at the same time.** Only an older product page and a database vendor's test.
- **Continuing on another device.** One product page, and no good explanation.
- **A serious critique of the human memory names.** Only a short second-hand account.
- **Overwrite, add, or close with a date.** No neutral comparison.

## Left out on purpose

- **Talks:** Richmond Alake's "Architecting Agent Memory" ties each idea to one vendor's database, and its useful list is in step 1. The LangChain and Manus webinar and Anthropic's Managed Agents talk repeat posts already here.
- **Older posts:** Khemani's two 2025 articles are replaced by step 10. LangChain's 2024 and 2025 memory posts are covered by its current docs.
- **An article on KV cache governance:** the publication date it shows is impossible, because it cites a later paper. The Stanford audit is stronger.
- **Product documentation:** linked where it is used and not copied, because it changes.

## After the foundations

Testing and attacks have their own lessons, folders `09` and `10`. Two natural next topics: consolidating memories in the background, and privacy law on deletion.

## How this was built

- **Date:** 2026-12-28. **Sources:** 43, each with a short note and a link, plus one comparison and eleven lessons written for this KB.
- **Research:** two rounds with Perplexity: [prompt 1](00-research-prompt.md), [answer 1](01-research-output.md), [prompt 2](00-research-prompt-2026-12-28-gap-fill.md), [answer 2](01-research-output-gap-fill.md). Links and key claims were checked against the original pages, and corrections are listed at the top of each answer. The reading order was designed here.
- **Added later:** Reflexion, Voyager and the sources in folders `09` and `10` did not come from the Perplexity rounds. Their figures were checked against the original pages.
- **The guide in folder `11`** was researched separately and lists its own sources, which are not in the count above.
- **Balance:** Anthropic wrote 5 of the 43 sources, LangChain 3. Many sources are companies writing about their own products or tests, so check the author line at the top of each file.
- **Reading times** assume 230 words a minute.
- The source texts belong to their authors and are not copied here.
