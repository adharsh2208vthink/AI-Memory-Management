# Research prompt 2: gaps, service comparison and reading order

- **Written:** 2026-12-28, after vetting Parts 1 to 3 of the first answer
- **Pasted into:** the same Perplexity thread
- **Answer:** [01-research-output-gap-fill.md](01-research-output-gap-fill.md) (parts A and B; C and D were not reached)

Why: the first answer was accurate, but it stopped after Part 3 and said "no good source found" for about ten of the questions. This follow-up asks for those first, then for the parts it had not reached. Every candidate named below was checked and loads.

---

```
Parts 1 to 3 are good. Please continue, in the order below. If it gets too long, finish A and B and stop; I will ask you to continue.

Two changes this time:
- Open every page you cite, instead of relying on search excerpts.
- Name each source in words next to the claim it supports. Bare citation links disappear when I copy your answer (for example: "The pro-files side is and. The pro-database side is.").

A. FILL THE GAPS IN PARTS 1 TO 3
For each question, give the 1-2 strongest sources, at least one of them not written by a company that sells a memory product. Where I list candidates, judge them, and replace them if you find something better. "Still nothing good" is an acceptable answer.
1. The whole picture: a short, independent explanation of agent memory, and of how memory differs from RAG. Candidates: Leonie Monigatti, "Making Sense of Memory in AI Agents" and "The Evolution from RAG to Agentic RAG to Agent Memory".
2. Which kind of agent needs which memory (chat assistant, coding agent, support agent, background workflow)? Descriptions of how real products do it count. Candidates: Shlok Khemani, "ChatGPT Memory and the Bitter Lesson" and "Claude Memory: A Different Philosophy" (both September 2025; say whether they still describe the products today).
3. A serious critique of using human memory categories (episodic, semantic, procedural) for agents.
4. Saving, correcting, expiring and scoping memories in a real system: what gets saved, how it is checked before use, when it expires and who can read it. Candidate: GitHub, "Building an agentic memory system for GitHub Copilot" (2026-01-15).
5. What compaction loses, with measurements. Candidates: Factory, "Evaluating Context Compression for AI Agents" (2025-12-16); "The Complexity Trap" (arXiv 2508.21433).
6. Token budgets with real numbers: how much of the window goes to instructions, memory, tools, retrieved documents and history, or the thresholds at which a product offloads or summarizes. Candidates: Claude Code docs, "Explore the context window"; LangChain, "Context Management for Deep Agents" (2026-01-28).
7. Session state: the event log as source of truth, durable execution, and resuming the same session after a crash or on another device. Candidate: HumanLayer, "12-Factor Agents". I have no candidate for resuming on another device.
8. Memory shared between agents: scopes or namespaces, permissions, and two agents writing the same memory at once. Candidate: "Collaborative Memory" (arXiv 2505.18279). I have no candidate for concurrent writes.
9. Tenant isolation of the memory store itself: separate stores, one shared store with a tenant key, or row-level security. A cloud architecture guide or an independent write-up would do. Nothing covers this yet.
10. Leaks between tenants through caches, with evidence. Candidates: "Auditing Prompt Caching in Language Model APIs" (arXiv 2502.07776); OpenAI, "March 20 ChatGPT outage: Here's what happened" (2023).
11. Two or three strong talks, with speaker, event, date and length. Candidates: Dex Horthy, "12-Factor Agents: Patterns of reliable LLM applications"; Richmond Alake, "Architecting Agent Memory"; "Context Engineering for AI Agents with LangChain and Manus".

B. PART 4 of the original request: the comparison of memory services and libraries, with every cell checked against the official docs.

C. PART 5 of the original request: the reading order, choosing from the earlier sources and the new ones. Keep it to 10-12 reads and about 3 hours, with no more than 3 reads from any one author or organization.

D. The closing 3-5 sub-topics for a deeper pass.

Use the same format for every source as before.
```
