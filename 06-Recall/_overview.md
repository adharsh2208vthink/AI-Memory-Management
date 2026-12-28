# Recall: finding the right memory

*Scope: many sessions, at the moment of use. Choosing a store, ranking memories and trusting them all depend on this topic.*

## The short answer

Recall is three decisions: who starts the search, how to search, and how to rank what comes back. Then there is a fourth that is often forgotten: how far to trust the result.

## 1. Who starts the search?

| | How it works | Fails when |
|---|---|---|
| **Always loaded** | A small profile is part of every call | It grows |
| **Automatic** | The system searches with the user's message before each turn | The message does not resemble the memory. "It happened again" matches nothing |
| **The agent asks** | The agent calls a search tool or opens files | The agent does not know there is something to find |

A common mix is to load a small profile every time, include one line in it about what else can be searched, and let the agent ask for the rest.

## 2. How to search?

| Method | Matches | Good for | Weak for |
|---|---|---|---|
| Text search (grep) | Exact words | Names, order numbers, error codes, a small set of files | Different wording |
| Keyword ranking (BM25) | Exact words, best matches first | The same, on a larger scale | Different wording |
| Vector search | Similar meaning | "Unhappy with the price" finds "too expensive" | Exact numbers. An old fact and its replacement look alike |
| Graph search | Linked facts | "Who approved refunds for this company?" | Effort to build and maintain |
| Hybrid | Several of these, combined | Larger stores with mixed questions | More to tune |

## 3. How to rank?

The best-known recipe comes from the 2023 Generative Agents paper. Each memory gets three scores, scaled from 0 to 1 and added up:

- **Recency:** fades with the time since the memory was last used
- **Importance:** the model rates it once, when it is saved
- **Relevance:** how similar it is to the current question

Sam writes: "I was charged twice again." The scores here are made up to show the idea.

| Memory | Recency | Importance | Relevance | Total |
|---|---|---|---|---|
| In March, a retry bug caused a double charge | 0.2 | 0.8 | 0.9 | **1.9** |
| Sam prefers email | 0.9 | 0.4 | 0.1 | 1.4 |
| Sam asked about delivery times yesterday | 1.0 | 0.1 | 0.2 | 1.3 |

Ranking by recency alone would have put the useful memory last.

The recipe leaves out two things: whether the memory is still valid, and whether this user may see it. **Filter on permission and validity first, then rank.**

**How much to bring back?** Little. Folder `01` showed that irrelevant text costs quality. Include each memory's date and source, so the model can weigh it.

## 4. How far to trust it?

A recalled memory is a claim about the past.

| Use | What to do |
|---|---|
| Tone and preferences | Use it |
| Advice | Use it, and mention its date |
| An action with consequences | Check the system that owns the fact first |

Temporal's example is the clearest. A memory that says "not refunded yet" must never trigger a refund. Copilot does the same for code: it reads the cited lines before relying on a memory.

## Text search or vectors: what the evidence says

"Is Grep All You Need?" (May 2026) tested both on 116 questions about long chat histories.

- When results went straight into the conversation, text search won for every combination of agent program and model. The widest gap was 86.2% against 62.9%, the narrowest 76.7% against 75.0%.
- When results were written to files for the agent to open, vector search won five of the ten combinations.
- The same model scored 76.7% in one agent program and 93.1% in another.

The program around the model therefore mattered about as much as the search method. The authors say plainly that they do not claim text search wins in general, because their questions often repeat the exact words of the answer.

Oracle's test points the other way: on a large document collection, meaning-based search scored 87.1% and file search 29.7%. Oracle sells the database that won.

**A practical order:** start with text search while the store is small. Add vectors when you can show real questions that failed because the wording differed.

## How recall goes wrong

- **Nothing is found**, or only half of the story. The Generative Agents authors list this among their most common errors.
- **Embellishment:** the right memory is found, and the model adds details to it.
- **Stale and always present:** Khemani's list of saved memories kept telling ChatGPT about a trip to Bengaluru that was no longer happening.

## Sources in this folder

- **Core path, step 8:** this page, then sections 4.1 and 4.2 of [`08-generative-agents--park.md`](08-generative-agents--park.md)
- **Reference shelf:** [`ref-is-grep-all-you-need--sen.md`](ref-is-grep-all-you-need--sen.md) (sections 4.1 and 5)
- **Read in another folder:** [`ref-files-vs-databases--oracle.md`](../07-Shared-and-Multi-Tenant-Memory/ref-files-vs-databases--oracle.md) (large document test)

Next: [07-Shared-and-Multi-Tenant-Memory](../07-Shared-and-Multi-Tenant-Memory/_overview.md)
