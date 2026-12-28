# Context assembly and token budgeting

*Scope: one call. Builds on the map. Everything later in this KB ends up here, because stored information only matters once it is in a call.*

## Your questions, answered

**What goes into each call, and in what order?** Whatever never changes goes first, and whatever changes every turn goes last:

1. Tool definitions
2. Instructions (system prompt, project rules)
3. Always-loaded memory (a small profile)
4. Conversation history, including tool results
5. Items retrieved for this turn
6. The newest message

**How much does quality drop as the context grows?** It dropped for every model in the main study, but there is no single number. It depends on the task, and on how much of the extra text looks like a possible answer.

**What budget should each part get?** I found no published split worth copying. Measure your own agent, give each part a cap, and decide in advance what happens when a part goes over. There is a starting table below.

## Why the order matters: the cache

If the beginning of your prompt is identical to last time, the provider can reuse the work it already did on it. This is prompt caching. Claude always processes tools first, then the system prompt, then messages. A change at one level throws away the cache for that level and everything after it ([docs](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)). So:

- A clock time at the top of the instructions changes on every call, and nothing after it is ever reused.
- Adding or removing a tool halfway through a session throws away everything.
- Editing old history throws away everything after the edit. Add to the end instead.

The Manus team reported about 100 tokens read for every token written, with cached input at a tenth of the normal price (2025 prices). They call the cache hit rate their most important production number.

**The tension:** caching wants memory early and unchanged, while relevance wants it fresh. The usual way out is to split it. A small profile that rarely changes sits near the top, and items fetched for this turn go near the end.

## Why less is often better: context rot

- **2023, Lost in the Middle.** Models used facts at the start or end of the input much better than facts in the middle. At worst, GPT-3.5-Turbo did worse with 20 or 30 documents than with none.
- **2025, Chroma's Context Rot report.** The authors kept the task equally hard and only added irrelevant text. All 18 models got worse. The drop was faster when the question and the answer used different wording, and when the extra text contained convincing wrong answers. In a test on long chat histories, about 300 relevant tokens beat the full 113,000 or so.
- **Where they differ.** Chroma saw no notable effect of position in its own task. "The middle is always bad" is therefore not a law. "Irrelevant text hurts" has the better support.
- **Read with care.** Chroma sells a vector database, so short, retrieved prompts suit its business. Its report does not explain the cause, and both studies test older models.

The practical point: the window size tells you what fits, not what will be used well.

## What a real bill looks like

The Claude Code docs walk through one small bug fix. The numbers are illustrative.

| Moment | Tokens in use |
|---|---|
| Before the user types anything | 7,850 |
| After the fix and one follow-up question | 22,225 |
| After compaction (replacing the conversation with a summary) | 10,195 |

Two things stand out. A third of the total was there before the user typed. And most of the growth came from file contents and command output, not from conversation. A helper agent also read 9,890 tokens in its own window, and only 420 came back.

A study of a research coding agent points the same way: tool output made up about 84% of an average turn (cited in [`ref-the-complexity-trap--lindenbauer.md`](../04-Long-Running-Context/ref-the-complexity-trap--lindenbauer.md)).

## Setting a budget

1. Log how many tokens each part uses on real runs.
2. Cap the biggest part first. In agents that use tools, it is usually tool output.
3. Give every part an overflow rule, so that nothing is cut at random.
4. Judge the result by tokens per finished task, not per call. A cut that makes the agent read the same files again costs more than it saves.

| Part | Example cap | When it goes over |
|---|---|---|
| Tool definitions | 4,000 | Load rarely used tools only when needed |
| Instructions | 3,000 | Move rules that only sometimes apply into files loaded on demand |
| Always-loaded memory | 1,000 | Move the least useful entries to searchable memory |
| Retrieved items | 6,000 | Return fewer and shorter items, and keep the link or path |
| History and tool results | 20,000 | Save big outputs to a file and keep a preview, then shorten (folder `04`) |
| Room for the answer | 6,000 | Never borrow from this |
| **Total** | **40,000** | |

**These caps are my own example for a support agent, not published figures.** The total is far below what current windows can hold, because quality falls before the window is full. Replace them with your own numbers after step 1.

For comparison, some thresholds in real products:

- LangChain's Deep Agents moves any tool result over 20,000 tokens to a file, and starts shortening at 85% of the window.
- One observer measured always-loaded profiles of about 4,000 tokens in ChatGPT and 1,000 in Claude (folder `08`).

## Load up front, or fetch when needed?

| | Up front | On demand |
|---|---|---|
| Strength | Always there, no extra step | Costs nothing until used, and is current |
| Weakness | Paid for in every call | The agent has to realise it needs it |
| Use it for | Who the user is, and rules whose absence would do harm | Documents, past cases, old tool output |

Claude Code mixes both. It loads its instruction files at the start and finds everything else by searching.

## Where the sources disagree

**Keep failures in view, or clean them up?** Manus leaves failed attempts in the prompt, because seeing a failure makes the model less likely to repeat it. Others clear old tool output to save space. Both can be right: keep the one line that says what failed and why, and drop the bulky output.

## Sources in this folder

- **Core path, step 3:** this page, then [`03a-effective-context-engineering--anthropic.md`](03a-effective-context-engineering--anthropic.md) and [`03b-explore-the-context-window--claude-code-docs.md`](03b-explore-the-context-window--claude-code-docs.md)
- **Going deeper:** [`deeper-03a-context-rot--chroma.md`](deeper-03a-context-rot--chroma.md) (the evidence), [`deeper-03b-lessons-from-building-manus--manus.md`](deeper-03b-lessons-from-building-manus--manus.md) (designing around the cache)
- **Reference shelf:** [`ref-lost-in-the-middle--liu.md`](ref-lost-in-the-middle--liu.md)

Next: [02-Memory-Types-and-Architectures](../02-Memory-Types-and-Architectures/_overview.md)
