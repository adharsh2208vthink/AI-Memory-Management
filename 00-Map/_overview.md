# The map: AI memory management in one picture

**In one paragraph.** A language model remembers nothing between calls. Each time, your code sends everything the model should know, and once it has replied, the model forgets all of it. An agent that seems to remember is really a program that saves things and puts the right ones back. Memory management is the set of decisions behind that: what to keep, where, for how long, who may read it, and what to send back this time.

## The picture

```
┌────────────────── ONE CALL: all the model can see (1) ───────────────────┐
│ tools | instructions | profile | history | retrieved items | new message │
└─────▲───────────────────────────▲────────────────────────┬───────────────┘
      │                           │                        │ everything that happens
      │ recall (6)                │ shortened view (4)     ▼
      │                           └──────────────── SESSION LOG (3)
      │                                                    │
 LONG-TERM MEMORY (2) ◄──── write, update, forget (5) ─────┘
      │
      └── shared between agents, walled off between customers (7)

 SYSTEMS OF RECORD: payments, orders, permissions.
 They sit outside the agent and own the facts. Memory never overrules them.
```

The numbers are the folders of this KB. Folder 08 puts the pieces together, and folder 09 tests them.

## Three words that get mixed up

| Word | What it is | Question it answers | How long it lives |
|---|---|---|---|
| **Context** | The text sent in this one call | What can the model see right now? | One call |
| **State** | Where the work stands, and facts about the real world | What has actually happened? | Until the work is done, or as long as the owning system keeps it |
| **Memory** | What is kept on purpose to help later | What should we already know next time? | Days to years, until corrected or expired |

Most design mistakes in this field come from using one of these as another:

- **Context used as state.** The conversation says "refund sent", so the agent believes it. The payment never went through.
- **Memory used as state.** The agent remembers that a customer has the Basic membership. They upgraded last week.
- **State used as memory.** Every step of every task is saved for ever, and search results fill up with noise.

## Three questions to ask about anything you store

1. **Lifetime:** is it needed for one call, one session, or longer?
2. **Owner:** who may read it? One user, one customer organisation, one agent, everyone?
3. **Authority:** may the agent act on it, or must it check somewhere else first?

People disagree about the names of memory types. These three questions work whatever names you use, and the answers tell you where an item belongs.

## The route: one problem at five widening scopes

Each folder follows the same invented example. Sam is a customer of an online shop. The shop uses a support agent, and so do 500 other shops that share the same system.

| Scope | What happens to Sam | The question | Folder |
|---|---|---|---|
| One call | Sam writes: "I was charged twice for order 812" | What does the model need to see to answer well? | `01` |
| One session | The server crashes in the middle of the refund, and Sam continues on their phone | Where does the work stand, and who knows for sure? | `03` |
| One long task | The agent reads 40 log files to find the cause | How does it keep going when the window is full? | `04` |
| Many sessions | Sam comes back in three months | What should have been kept, is it still true, and how is it found? | `02`, `05`, `06` |
| Many agents and customers | A billing agent and a shipping agent share Sam's case, in the same system as 500 other shops | Who may read and write what? | `07` |

Folder `02` is read early, although it belongs to a wide scope, because the later folders use the names it introduces.

## Words that mean different things to different people

- **Short-term memory.** In LangGraph, everything saved within one conversation thread. Elsewhere, only the context window.
- **Working memory.** Often just the context window. In the CoALA paper, a scratch area that survives between calls, from which each prompt is built.
- **Session, thread, run.** Different products' names for one stretch of work. Check what each one saves.
- **Agent memory and agentic memory.** The first is any memory an agent can use. The second usually means that the agent itself decides what to write.

When a text uses one of these, translate it into lifetime, owner and authority before comparing it with anything else.

## What this KB leaves out

Knowledge stored in the model's own weights, attacks on memory such as planted false memories, benchmark rankings, and interoperability standards. These build on the foundations here.

## Sources in this folder

- **Core path, step 1:** [`01-making-sense-of-memory--monigatti.md`](01-making-sense-of-memory--monigatti.md). Read it before this page.
- **Core path, step 2:** this page.

Next: [01-Context-Assembly-and-Token-Budgeting](../01-Context-Assembly-and-Token-Budgeting/_overview.md)
