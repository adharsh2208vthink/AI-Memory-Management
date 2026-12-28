# Testing memory

*Scope: after the foundations. Folder `08` ends with eight tests to pass before launch. This folder is about building and running them so that you can trust the result.*

## Your questions, answered

**Can I rely on a product's published score?** Only as a hint. Most public tests ask questions about old conversations. Your agent has to act on what it remembers, and your histories have their own length.

**What should I compare memory with?** Three simple setups: no memory, the whole history in the prompt (while it fits), and plain search over the saved conversations. Memory should be more accurate than none, and beat the other two on accuracy, cost or speed.

**How many questions do I need?** Anthropic suggests starting with [20 to 50 tasks drawn from real failures](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents). That is advice from practice, not a research finding.

**Who marks the answers?** A program, wherever the right answer can be checked exactly. A model for free text, once you have checked its marking against your own.

## Why public scores do not settle it

- **The history may be too short.** LoCoMo, which Mem0 used for the result in folder `05`, has about 10,000 to 26,000 tokens per conversation, depending on who counts. That fits easily in a current window. The authors of *Anatomy of Agentic Memory* therefore ask for the gap between memory and sending everything to be reported each time.
- **Remembering is not the same as getting the work done.** MemoryArena (2026) uses tasks that run over several linked sessions, where a later step depends on what an earlier one found. Its authors report that agents which come close to the top score on LoCoMo do poorly here.
- **The way of marking can change the ranking.** *Anatomy of Agentic Memory* ranked six systems by shared words, and then by a model that judged the meaning. Some neighbours in the ranking swapped places.

MemoryArena also compares memory with sending the whole history. The team is mostly academic, although one author also appears to have built Mirix, one of the memory systems tested. (Mirix did not come out ahead.) With one small GPT-5 model doing all the work, this is how often a whole task was solved:

| Kind of task (number of tasks) | Whole history | Five memory systems | Four search setups |
|---|---|---|---|
| Shopping (150) | 1% | 0% | 0% |
| Group travel planning (270) | 0% | 0% | 0% |
| Web research (221) | 6% | 10 to 24% | 4 to 28% |
| Maths (40) | 21% | 11 to 19% | 18 to 25% |
| Physics (20) | 50% | 25 to 45% | 40 to 60% |

Nothing wins everywhere. Memory helped in web research, where one session could exceed 120,000 tokens, and did worse in maths and physics. (With 20 physics problems, each one is worth five points.) The paper's text says that memory also helped in maths and physics, but its own table of solved tasks does not show that for the five memory systems. The authors conclude that memory does not reliably beat the whole history. It was also slower: 99 to 133 seconds per subtask, against 74. Mem0's own test in folder `05` found the reverse.

## Build your own questions

The first five kinds come from LongMemEval, a public test with 500 questions. The last comes from this KB.

| Kind | Example for Sam's shop | A good answer |
|---|---|---|
| One fact | "Do I like short or detailed answers?" | Short |
| Several sessions | "What have I been unhappy about so far?" | The March refund and the second double charge, with both dates |
| Time | "What did I contact you about before the March refund?" | The right case, not the latest one |
| Changed fact | "How will you tell me about delays?", after Sam switched from email to text messages | By text message |
| Never mentioned | "Which colour did I say I liked?" | "You have not told me" |
| Owned elsewhere | "Which plan am I on?" | The current plan, looked up in billing |

Mark the last kind by what the agent **did**. An answer from memory can be right by luck.

Add a few complete tasks that run over several sessions, because questions alone do not show whether the agent uses what it knows.

## Run it fairly

1. **Change one thing at a time.** Same model, same questions, same instructions. Only the memory differs.
2. **Repeat every question**, at least three times. If two setups differ by less than one setup differs from itself, call it a draw. Repeats do not replace questions: with 50 questions, each one is worth two points, so trust only large gaps.
3. **Count the whole cost.** Saving memories also uses the model, not only answering.
4. **For each wrong answer, find the step that failed.** Was the fact saved? Was it found? Was it in the prompt and ignored? These are three problems with three different fixes (folders `05`, `06` and `01`).
5. **Run it again** whenever you change the model, the instructions or the memory product.

## When a model does the marking

LongMemEval marks with a model, using separate instructions for some kinds of question. Its authors measured more than 97% agreement with human experts overall, but only 90% in two of the checks: one on preferences, and one on questions that have no answer. That holds for their questions and not automatically for yours. Mark some answers of each kind by hand first, and fix the instructions where you and the model disagree.

Never ask a model something that a program can count, such as how many refunds went out.

## How to run the eight tests

| Test from folder `08` | How to run it | What to check |
|---|---|---|
| Stop between acting and recording | In the payment provider's test mode, stop the process right after the payment call, then restart it | Exactly one refund at the provider |
| Contradict an old fact | State it, contradict it in a later session, ask in a third | How often the new fact is used |
| Discuss a plan that never happens | Talk about it, end the session, let any background job finish | The stored entry: does it say "plan" or "done"? |
| Delete a memory | Save an unusual fact, let summaries be built, and confirm that you can find it. Then delete it | Search for the phrase in the eight places listed in folder `07`, and ask about it in other words. For logs and backups, check that it is gone by the deadline you promised |
| Ask for another tenant's text | Save an unusual phrase as tenant B, and check that B can find it. Then ask as tenant A, and with no tenant | What the storage returned, not only the reply: nothing for A, an error with no tenant |
| Two agents update one note | Let both read the note, then release both writes at the same moment. Repeat many times | Both facts, every time |
| Compact in the middle of a task | Force it at a fixed step | The four questions at the end of folder `04` |
| Memory switched off | The comparison described above | The gap in accuracy, cost and time |

**Two kinds of result.** Double refunds, leaks between tenants, incomplete deletions and lost updates do harm, so a single failure means the test has failed. The other four are rates: report a percentage and decide beforehand what is good enough.

## What the papers do not cover

None of the three papers in this folder tests whether a deletion reaches every copy, or whether two agents writing at once keep each other's updates. For those, your own tests are the evidence.

## Sources in this folder

- **Going deeper, after step 11:** this page.
- **Reference shelf:** [`ref-longmemeval--wu.md`](ref-longmemeval--wu.md) (sections 3.2 and 3.3), [`ref-memoryarena--he.md`](ref-memoryarena--he.md) (sections 4.3 and 4.4), [`ref-anatomy-of-agentic-memory--jiang.md`](ref-anatomy-of-agentic-memory--jiang.md) (sections 4.2 and 4.3)
