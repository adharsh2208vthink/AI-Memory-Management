# Long-running context

*Scope: one long task. The log is safe (folder `03`), but the window is limited and quality falls as it fills (folder `01`). A long task therefore needs a shorter view of its own past.*

## Your question: what does each technique lose?

| Technique | How it works | What it loses | Safety net |
|---|---|---|---|
| **Hiding old tool output** (masking) | Outputs older than a set number of turns become a short placeholder | The raw text, which can usually be fetched again | Keep the path or link |
| **Compaction** | A model summarises the history, and the same agent carries on | Exact details: error codes, file names, which files were changed. Also the signs that an approach is failing | The full log on disk, searchable |
| **Notes and progress files** | The agent writes key facts to a file as it works | Whatever it did not think to write down. Notes also go stale | Tests and version history, which record what really happened |
| **Context reset** | Write a handoff, then start a new agent with an empty window | Everything that is not in the handoff | A fixed handoff template |
| **Sub-agent** | A helper works in its own window and returns a short result | The reasoning and the small choices behind the result | Give helpers the full task, and keep a single writer |

Every one of these is a bet on what the future will need. So use the ones you can undo first:

1. Keep big outputs out in the first place: save them to a file and show a preview.
2. Hide old tool output.
3. Summarise.
4. Reset, if the model behaves badly in long windows.

## What the measurements say

**Summaries lose exact facts first.** Factory compressed real coding sessions and then quizzed the agent about them. It compared three methods: its own, OpenAI's and Anthropic's. All three did worst on the same question, which files had been touched, with 2.2 to 2.5 points out of 5. In one example the original problem was a 401 error on a named login address. The weakest summary kept only the idea that login had failed. The fix is to let the program keep the list of changed files, not the summary. (Factory's own method won. It designed the test, and another model graded it, so trust the pattern more than the ranking.)

**A summary may not be worth paying for.** The Complexity Trap study compared hiding old output with summarising, on coding tasks with five model setups.

- **Cost.** Hiding cut the cost by more than half in four of the five setups, summarising in three.
- **Tasks solved.** The two were about level in four setups, and hiding was five points better in the fifth. With Qwen3-Coder 480B it was 54.8% for hiding, 53.8% for summaries and 53.4% with no shortening.
- **Length of runs.** With two of the models, summaries made runs 13 to 15% longer than hiding did. The authors think a tidy summary encourages the agent to keep going.
- **Shortening is not always free.** With Gemini 2.5 Flash (thinking), keeping everything solved more tasks, by more than chance would explain: 40.4%, against 36.4% for hiding and 31.4% for summaries. With Qwen3-32B (without thinking) it was also ahead, 17.0% against 15.0% and 16.0%, but that gap is small enough to be chance. In the other three setups, both kinds of shortening scored slightly higher, also within the range of chance.

All of these were software tasks, where tool output is huge. An agent that mostly talks has less to hide.

**Thresholds in a real product.** LangChain's Deep Agents saves any tool result over 20,000 tokens to a file and keeps a ten-line preview. At 85% of the window it replaces old file edits with a pointer. Only when that is not enough does it summarise, and it still keeps the original messages on disk.

## Notes and handoffs

Anthropic's setup for multi-day coding uses two roles. A first agent prepares a feature list, a progress file and a version history. Every later agent reads those, builds one feature, tests it, commits, and updates the notes. The notes can be trusted because they are checked against something real: the tests and the commits.

A handoff that covers the usual losses:

```
Goal, in the user's words:
Done, and how it was checked:
In progress:
Decisions, with the reason for each:
Tried and failed, with the reason:
Files changed:
Next step:
```

**Resets come and go with the model.** Anthropic needed full resets for Sonnet 4.5, which wrapped up its work early as the window filled. With Opus 4.5 that habit largely disappeared, so they dropped the resets and relied on compaction. These techniques patch the weaknesses of a particular model. Test them again whenever you change models.

## Sub-agents: the real disagreement

- **Against** (Cognition, June 2025). Every action contains hidden decisions. Ask two helpers for the two halves of a Flappy Bird clone, and you get a background and a bird that do not match, because neither saw the other's choices.
- **For** (Anthropic, September 2025). In research, each helper can read tens of thousands of tokens and return one or two thousand. The main agent stays clear-headed.
- **Update** (Cognition, April 2026). It works when only one agent writes and the others add thinking. A reviewer that starts with an empty window finds bugs the author no longer sees.

One rule fits all three: **split the reading, not the writing.**

## Which technique when

| Situation | Start with |
|---|---|
| Long conversation with a person | Compaction, with the log kept |
| Coding or data work with big outputs | Save outputs to files, then hide old ones |
| Days of work with clear milestones | Progress file, tests, one milestone per session |
| Broad research | Sub-agents that only read |
| A model that wraps up early or drifts in long windows | Reset with a handoff |

## Check your design

- After a compaction, ask the agent four things: what was the original error, which files have you changed, what did you decide and why, and what comes next? Factory's test asks the same four kinds of question.
- Mention a fact early, force a compaction, then ask for it. Can the agent find it again in the log?

## Sources in this folder

- **Core path, step 6:** this page, then [`06a-evaluating-context-compression--factory.md`](06a-evaluating-context-compression--factory.md) and [`06b-dont-build-multi-agents--cognition.md`](06b-dont-build-multi-agents--cognition.md)
- **Going deeper:** [`deeper-06a-effective-harnesses--anthropic.md`](deeper-06a-effective-harnesses--anthropic.md) (notes and progress files), [`deeper-06b-harness-design-and-resets--anthropic.md`](deeper-06b-harness-design-and-resets--anthropic.md) (resets), [`deeper-06c-long-running-agents--osmani.md`](deeper-06c-long-running-agents--osmani.md) (survey), [`deeper-06d-context-management-deep-agents--langchain.md`](deeper-06d-context-management-deep-agents--langchain.md) (thresholds and tests)
- **Reference shelf:** [`ref-the-complexity-trap--lindenbauer.md`](ref-the-complexity-trap--lindenbauer.md)
- **Read in another folder:** [`deeper-09-multi-agents-working--cognition.md`](../07-Shared-and-Multi-Tenant-Memory/deeper-09-multi-agents-working--cognition.md) (the 2026 update)

Next: [05-Write-Update-and-Forget](../05-Write-Update-and-Forget/_overview.md)
