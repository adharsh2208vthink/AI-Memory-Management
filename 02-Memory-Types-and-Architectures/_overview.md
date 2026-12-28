# Memory types and architectures

*Scope: many sessions. Folder `01` showed that a model sees only what is sent in one call. This folder names the kinds of things worth keeping between calls, and the main ways to store them.*

## Your questions, answered

**What are the four types?**

| Type | Holds | For Sam's support agent | Usual form | Main risk |
|---|---|---|---|---|
| **Working** | What is in play right now | The open refund case | The context window plus a scratch area | It gets crowded |
| **Episodic** | What happened | "In March, a retry bug caused a double charge" | Past sessions or case summaries, searchable | Old cases get treated as current facts |
| **Semantic** | What is true | "Sam prefers email" | A profile or a list of facts | It goes out of date |
| **Procedural** | How to do things | "Refunds over $500 need a manager" | Instructions, skills, code | One bad change affects every later run |

**Short-term or long-term?** The terms are not standard. LangGraph calls everything within one thread short-term. Others mean only the context window. Say "this call", "this session" or "across sessions", and nobody has to guess.

**What about entity, conversation and summary memory?** You will meet these names too. They fit inside the picture above:

- **Entity memory** is facts filed under one customer, project or ticket, such as everything known about Sam. It is semantic memory, sorted by who or what it is about. It suits agents whose work centres on one thing at a time, because they can load only what concerns that thing. The label helps with finding. It does not keep customers apart on its own (folder `07`).
- **Conversation memory** is the stored chat, which is the session log in folder `03`.
- **Summary memory** is a shortened version of that chat, which is compaction in folder `04`.

**Which kind of agent needs which?**

| Agent | Needs first | Can usually wait |
|---|---|---|
| Chat assistant | A small profile the user can correct, and search over past chats | Rules it writes for itself |
| Coding agent | Project rules in files, repository facts with evidence, progress notes | A personal profile |
| Support agent | The exact state of the case from the systems that own it, then similar past cases | Personal details beyond the basics |
| Background workflow | Durable state (folder `03`) | Long-term memory, until you can show that it improves later runs |
| Research agent | Notes with their sources, and a list of open questions | A profile of the user |
| Data analysis agent | What each table and metric means, from the data catalogue if there is one, and queries that worked before | Past conversations |
| Company knowledge assistant | Document search that respects each reader's permissions | Personal memory |
| Voice agent | A small profile, loaded before the phone call starts, and a short running view of the conversation | Saving new memories, until the phone call is over |
| Team of agents | One shared record of the task, with a single writer per section (folder `07`) | Shared long-term memory |

The first four rows combine how several real products work. The last five are reasoned from the rest of this KB. No study in this KB tests either.

**Which service or library?** See [`04d-services-comparison.md`](04d-services-comparison.md). First decide which of the four designs below you need.

## The names describe content, not design

Calling something semantic memory tells you that it holds facts. It does not tell you where they are stored, who writes them, how they are found or how they are corrected. The rule "refunds over $500 need a manager" could be a line in a prompt, a file, a database row or a check in code. All four are procedural memory, and only the last one cannot be talked around.

Sarah Wooders of Letta puts the objection more strongly: a model turns tokens into tokens and is not a brain, so human memory names mislead. The first read in this KB reports the argument. I found no longer independent critique.

A workable position is to use the four names as labels, and then answer four design questions:

1. **Form:** one document, many small items, raw transcripts, or a graph?
2. **Writer:** the agent while it works, a background job, the user, or a developer?
3. **Finding:** always loaded, searched automatically, or looked up by the agent? (folder `06`)
4. **Change:** overwritten, added to, or closed with an end date? (folder `05`)

## One profile, or many small items?

| | Profile: one document | Collection: many small items |
|---|---|---|
| Reading | Load it whole, no search needed | Depends on good search |
| Writing | Rewritten each time, so details can get lost | Easy to add to, but duplicates and conflicts build up |
| Good for | A few stable facts about a user | Many facts, past cases, repository knowledge |

The two are often combined: a small profile in every call, and a larger collection behind a search.

## Four designs, from simple to complex

1. **Files the agent reads and edits.** Examples are Claude's memory tool, today's Letta, and project instruction files. Easy to read and fix by hand. Weak when many agents write at once.
2. **Past conversations with search, plus a small profile.** According to Khemani (folder `08`), ChatGPT and Claude had both arrived here by mid-2026. The original words are kept.
3. **Extracted facts in a searchable store.** A model pulls facts out of conversations, as in Mem0, LangMem or AgentCore Memory. Compact and cheap to search. A wrong extraction becomes a wrong memory, so keep the transcript as evidence.
4. **A graph with dates.** Zep and its open-source core Graphiti link people, things and time periods. Good for "what was true in March?" There is more to run and to get wrong.

Start with the simplest one that passes your tests. Move up when you can name a question that the simpler design gets wrong.

## Learning from experience: lessons and skills

A record of past events does not, by itself, tell an agent what to do differently. Something has to turn "what happened" into "what to do next time". Two papers from 2023 show two ways. In the terms above, a skill is procedural memory, and a lesson sits between an event and a rule.

| | Lessons | Skills |
|---|---|---|
| Example | Reflexion | Voyager, an agent that plays Minecraft |
| What is saved | A short note: what went wrong and what to try next | Working code, filed under a description |
| When it is saved | After an attempt, with no check of the note itself | Only after a second model call judges that the code did its job |
| How it comes back | The last one to three notes are in the prompt | A search for the five closest skills |
| Tested on | Trying the same task again | New tasks |
| Result | Better than one attempt by GPT-4 on four of five coding tests (91% against 80% on the best known), worse on the fifth (77% against 80%) | On four new tasks, 18 to 21 rounds with the saved skills, 26 to 36 without. Three runs each |

**Notes without a check can do harm.** On 50 hard coding problems, GPT-4 alone solved 60%. With notes but no tests to check its code, Reflexion's agent fell to 52%. With tests but no notes it stayed at 60%, and with both it reached 68%. Voyager also depends on its check: without it, the agent found 73% fewer items. (That check also decides when to try again or move on, so the paper does not show how much of this comes from bad skills.)

**A wrong lesson protects itself.** Suppose the agent notes "the payment system rejects partial refunds" after one failure that had another cause. It stops trying them, so it never finds out that it was wrong. Neither paper tests this, so treat it as a risk to plan for:

- Save a lesson only when something outside the model confirms the outcome: a test, a payment record, a customer's reply. That proves what happened, not why. Record the cause as a guess until it has been seen more than once.
- Keep its source and give it an expiry date (folder `05`), so that the agent tries again.
- If it would change how every case is handled, it is a rule. See "Where the sources disagree" below.

## Where MemGPT fits

This 2023 paper gave the field its operating-system picture. The context window is like fast, small RAM, and storage is like a slow, large disk. The agent moves text between them with tool calls. When the window is about 70% full, the agent is warned to save what matters. When it is full, about half the messages move out and a running summary stays behind. Compaction (folder `04`) and memory files that agents edit themselves are both close to this idea.

## Memory is not RAG

RAG searches a library that someone else maintains. An agent with memory also writes to the library. That one difference creates every problem in folder `05`: what to save, what to do when a fact changes, what to delete, and how to undo a bad entry.

## Where the sources disagree

**May the agent write its own rules?** CoALA warns that writing to procedural memory is much riskier than writing facts or events, because it can add bugs or defeat the designer's intentions. Product documentation is more relaxed, and shows agents improving their own instructions from feedback. A sensible line is to let the agent propose a rule and have a person approve it.

## Sources in this folder

- **Core path, step 4:** this page, then [`04a-agent-memory--jones.md`](04a-agent-memory--jones.md) (stop at the Oracle section), [`04b-memory-overview--langchain-docs.md`](04b-memory-overview--langchain-docs.md), [`04c-from-rag-to-agent-memory--monigatti.md`](04c-from-rag-to-agent-memory--monigatti.md) and [`04d-services-comparison.md`](04d-services-comparison.md)
- **Reference shelf:** [`ref-coala--sumers.md`](ref-coala--sumers.md) (sections 4.1, 4.3, 4.5), [`ref-memgpt--packer.md`](ref-memgpt--packer.md) (section 2), [`ref-reflexion--shinn.md`](ref-reflexion--shinn.md) (sections 3 and 4.3), [`ref-voyager--wang.md`](ref-voyager--wang.md) (sections 2.2, 2.3, 3.3 and 3.4)

Next: [03-Session-and-Conversation-State](../03-Session-and-Conversation-State/_overview.md)
