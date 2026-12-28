# Write, update and forget

*Scope: many sessions. Folder `02` covered what kinds of memory exist. This folder is about keeping them true.*

## Your questions, answered

**What gets saved?** Only what passes three tests: it would change a later decision, it cannot easily be looked up elsewhere, and it will probably still be true next time. Never save secrets, the progress of the current task, or copies of facts that another system owns.

**How is it merged and deduplicated?** Compare each new fact with the closest existing ones, then add, update, delete or do nothing. The alternative is to only ever add, and let search sort it out later. Real products use both.

**How is it corrected?** Close the old fact with an end date instead of overwriting it. You keep the history, and you can undo a mistake.

**How does it expire?** With a time limit that restarts when the fact is **confirmed**, not when it is merely read. GitHub Copilot's default is 90 days.

**Who can read it: one user, one tenant or one agent?** Decide when you save it, store the answer with the item, and enforce it in the storage layer (folder `07`). Copilot is a clear model: repository facts are shared with people who can read that repository, and personal preferences stay with one person.

## One changed fact, four approaches

In March, Sam had the shop's Basic plan. In June they say: "I moved to Pro."

| Approach | What is stored afterwards | Strength | Weakness |
|---|---|---|---|
| **A model decides** (Mem0's 2025 paper) | "Pro plan" | A small, tidy store | One wrong decision destroys a true fact |
| **Only add** (Mem0's current docs) | Both facts, and search must prefer the newer one | Nothing is lost when writing | The old fact can still come back |
| **Close with a date** (Zep's paper) | "Basic, March to June" and "Pro, from June" | Can answer "which plan were they on in April?" | More machinery, and dates can be misread |
| **Check evidence at use** (GitHub Copilot) | The fact, and where it was seen | Catches facts that went stale without anyone saying so | Needs evidence that can be checked, such as code |

**The best answer for this fact is none of them.** The billing system knows Sam's plan. Save nothing, or save "for the plan, ask billing". Memory is for things that no system owns, such as "Sam prefers email" or "Sam was upset about the March refund".

Note the first two rows. Mem0's paper is still widely quoted, but the product has [moved to a different design](https://docs.mem0.ai/migration/oss-v2-to-v3).

## The life of a memory

```
notice → check → save → use → confirm or correct → expire → delete everywhere
```

An entry that can go through all of these steps needs more than the fact itself:

```
fact:            Prefers email over phone
about:           customer Sam
source:          session 4821, message 12, said by the customer
who may read:    shop 17, support agents
valid:           from 2026-06-02, no end date
last confirmed:  2026-11-20
```

The **source** line does most of the work. It lets you check the fact, explain it, correct it, and find everything that was built from it.

## When to write

| | During the conversation | Afterwards, in the background |
|---|---|---|
| Strength | Usable at once, and the agent can tell the user | No delay for the user, sees the whole conversation, can merge |
| Weakness | Slows the reply and splits the agent's attention | Not usable straight away, and you must decide when it runs |

Save too much, and search returns noise. Save too little, and it returns nothing. Neither timing solves that. Only a clear list of what is worth saving does.

**A warning from practice.** Khemani's ChatGPT profile says they visited Turkey. They had only discussed going. A record of who said something, and whether it was a plan or a fact, would have prevented that.

## Three kinds of forgetting

- **Expiry** is automatic and protects against stale facts. In Copilot, organisations can set 7 to 180 days for repository facts. A successful check restarts the clock, and reading does not.
- **Fading** ranks old entries lower but keeps them (folder `06`).
- **Deletion** happens on request and has to reach every copy: the entry, its search index, the summaries and profiles built from it, shared copies, caches, logs, and in time the backups.

Deletion is the hard one because of the copies built from other copies. If a profile was built from 40 conversations and the user deletes one, the profile has to be rebuilt without it. That is only possible if you kept the source links.

## Does memory help?

- **GitHub's own numbers:** 90% of the coding agent's pull requests were merged with memory, against 83% without. Positive feedback on review comments was 77% against 75%.
- **Mem0's own paper:** on questions about long conversations (about 26,000 tokens each), memory scored 67%, the best plain retrieval 61%, and sending the whole conversation 73%. The whole conversation was much slower, though: 17 seconds against 1.4 at the 95th percentile, the slow end of replies.
- **Zep's own paper:** on a different test with much longer histories (about 115,000 tokens), memory came out ahead. It scored 64% against 55% for sending everything with GPT-4o-mini, and 71% against 60% with GPT-4o. With both models it did worse on questions about what the assistant itself had said earlier. With GPT-4o-mini it was also slightly worse on changed facts (74% against 77%).

Read the last two together. At about 26,000 tokens, memory bought speed and lower cost, but not accuracy. At about 115,000 it bought accuracy too, although everything still fitted in the window. Length is the likely reason, and it fits what folder `01` says about long prompts. But the tests used different questions and products, so this is not proof. Both were run by companies that sell memory, on older models. Test with your own history lengths. Folder `09` shows how, and has a comparison from a mostly academic team.

## Where the sources disagree

**Overwrite or add?** Neither side has published a neutral comparison. Mem0 moved from the first to the second. Zep adds and closes. GitHub avoids the question by checking the evidence each time.

**What nobody has shown.** I found no independent test proving that a correction reliably beats the old fact, or that a deletion reaches every copy. Test both on your own system.

## Check your design

- State a fact, then contradict it a week later. Which one comes back?
- Delete a memory, then search every store and summary for one unusual phrase from it.
- Discuss a plan that never happens. Is it saved as something that did?

## Sources in this folder

- **Core path, step 7:** this page, then [`07a-agentic-memory-for-copilot--github.md`](07a-agentic-memory-for-copilot--github.md) and two sections of [`07b-about-copilot-memory--github-docs.md`](07b-about-copilot-memory--github-docs.md) ("How memories are reinforced and retired" and "What Copilot does not store")
- **Reference shelf:** [`ref-mem0-paper--chhikara.md`](ref-mem0-paper--chhikara.md) (sections 2.1 and 4.3), [`ref-zep-paper--rasmussen.md`](ref-zep-paper--rasmussen.md) (sections 2 and 4.3)

Next: [06-Recall](../06-Recall/_overview.md)
