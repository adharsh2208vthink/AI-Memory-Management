# Session and conversation state

*Scope: one session. Folder `01` showed that every call is put together from scratch. This folder is about what it is put together from.*

## Your questions, answered

**Where does session state live?** Outside the program that runs the agent, in storage that survives a crash. Keeping it in the program's own memory is only good enough for a demo.

**What is the source of truth?** There are two, because there are two kinds of facts:

- For the conversation and the agent's own steps, it is the **session log**: a list of events that is only ever added to.
- For anything in the outside world, it is **the system that owns the fact**. Only the payment provider knows whether a refund happened. The log knows what the agent tried.

**How does a session resume after a restart?** A new process loads the log by its session ID and continues from the last event. Before repeating an action that may already have happened, it asks the owning system, or sends the same idempotency key again. That is a unique ID which makes a repeated request count only once.

**And across devices?** Keep the log on a server and let every device be a window onto it. "Continue on my phone" can mean three different promises, listed below.

## The core idea: a loop over a list of events

Picture the agent as a small loop around one list. The list holds user messages, tool calls, tool results, errors and approvals. On each turn the loop reads the list, builds a prompt, lets the model choose the next step, and adds the result to the list. The loop itself keeps nothing.

That one choice gives you several things for free:

- **Resume:** load the list and carry on.
- **Fork:** copy the list up to some event and try another path.
- **Debug:** read the list to see what happened.
- **Pause for a human:** stop, wait for an approval event, continue.

## Three things that look alike

| | What it holds | Can it be rebuilt? |
|---|---|---|
| **Session log** | Every event, never edited | No, this is the original |
| **Checkpoint** | A snapshot of the agent's state after one step | From a complete log, yes. LangGraph saves the checkpoints themselves, so there they are the original |
| **Context window** | The part of the log chosen and shortened for this call | Yes, as long as the log exists |

**The rule that follows:** never let the shortened view be the only copy. Summarising throws detail away. If the full log is stored, you have only changed the view. If it is not, the detail is gone. Anthropic's post on Managed Agents makes this point, and lets the agent go back and re-read earlier parts of the log.

## The dangerous moment

```
1. the agent decides to refund order 812     saved in the log
2. the payment provider sends the money      happens in the real world
3. the server crashes
4. "refund done" is written to the log       never happens
```

The log now says the refund was started and does not say how it ended. An agent that simply tries again pays twice. Reading the conversation more carefully does not help, because the missing line is the whole problem.

Protections, in the order to add them:

1. Save the intention and an idempotency key **before** acting.
2. On a retry, send the same key. The provider recognises the repeat and pays once.
3. If the provider has no such keys, ask it whether the action happened before trying again.
4. For long or costly workflows, use a durable execution engine. It records each finished step and picks up after the last one. You still need the key, because the crash can fall between the payment and the record of it.

Temporal's page shows this with a refund agent. Temporal sells such an engine, but steps 1 to 3 need no product.

## Three promises behind "continue on another device"

| Promise | What must be true | Example |
|---|---|---|
| **See and steer from another device** | The transcript is synced, and the original machine is still running | [Claude Code Remote Control](https://code.claude.com/docs/en/remote-control): the phone steers, the code still runs on the laptop |
| **Recover after a crash** | The log and any pending steps are stored outside the process | Anthropic's Managed Agents: a new loop wakes with the session ID and reads the log |
| **Move the work elsewhere** | All of the above, plus the files, tools and access rights on the new machine | Needs a sandbox or workspace that can be recreated |

The first promise does not include the second. While the laptop sleeps, the phone can show the conversation, but nothing runs.

## What common tools save

| Tool | Saves | Watch out for |
|---|---|---|
| [OpenAI Agents SDK sessions](https://openai.github.io/openai-agents-python/sessions/) | Messages and tool calls, by session ID | A run paused for approval needs its run state saved separately. A cancelled run can leave a tool call or its result missing |
| LangGraph checkpointers | A snapshot after each step, by thread ID | The in-memory version is lost on restart. Old snapshots pile up unless you delete them |
| Anthropic Managed Agents | An event log | It is a hosted service |
| Temporal | Every finished step of a workflow | You write the agent as a workflow, and outside actions still need keys |

## Where the sources disagree

**One list for everything, or separate owners?** 12-Factor Agents says to keep execution state (which step we are on) and business state (what has happened) together in one list. Temporal says to separate state by who owns it. They fit together once you see that they answer different questions. Put everything that only the agent knows into one list. Never let that list overrule a system that owns a fact.

Permissions are the clearest case. A log or memory that says "this user may issue refunds" was true when it was written. Look it up live every time.

## Check your design

- Stop the process between any two steps. Does it resume without repeating an outside action?
- Can you rebuild the exact prompt of turn 12?
- Does any fact exist only in the prompt?
- When a client sends a session ID, do you check that this user owns that session?

## Sources in this folder

- **Core path, step 5:** this page, then [`05a-12-factor-agents-state--humanlayer.md`](05a-12-factor-agents-state--humanlayer.md), [`05b-scaling-managed-agents--anthropic.md`](05b-scaling-managed-agents--anthropic.md), and two sections of [`05c-agent-memory-and-state--temporal.md`](05c-agent-memory-and-state--temporal.md) ("Context, memory, and state" and "More on memory, state, and authority")
- **Reference shelf:** [`ref-checkpointers--langgraph.md`](ref-checkpointers--langgraph.md)

Next: [04-Long-Running-Context](../04-Long-Running-Context/_overview.md)
