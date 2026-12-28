# Putting it together: a design order

*The last step. There is little new here except the order, and one example that runs through every folder.*

## First question: do you need long-term memory at all?

Often you do not, or not yet. Leave it out when each task stands alone, when everything the agent needs is in a system it can query, or when the whole history is short. In Mem0's own test, at about 26,000 tokens, sending the whole conversation gave the most accurate answers. In Zep's own test, at about 115,000, memory did better. Neither result settles it for your agent, so test with your own histories. Long-term memory earns its place when people come back, when history gets too long or too slow to send, or when one agent's findings help another.

## Ten decisions, in order

| # | Decide | A good default | Folder |
|---|---|---|---|
| 1 | Which system owns each important fact? | Write the list. Memory never overrules an owner | `03` |
| 2 | Where is the session log? | Add-only, in durable storage, found by session ID | `03` |
| 3 | How do you avoid doing something twice? | Save an idempotency key before acting | `03` |
| 4 | Who may read and write? | Tenant and user on every record, enforced in storage. One writer per section | `07` |
| 5 | What is the budget for each part of the prompt? | Measure, cap, overflow rule | `01` |
| 6 | What happens when a task outgrows the window? | Big outputs to files, hide old ones, then summarise. Keep the log | `04` |
| 7 | What is worth keeping after the session? | A short written list of kinds of facts. Everything else is dropped | `02`, `05` |
| 8 | In what form? | A small profile, plus searchable past sessions | `02` |
| 9 | How is a memory corrected, expired and deleted? | Source and date on each entry, end dates, expiry by default | `05` |
| 10 | How is it found, and when is it trusted? | Profile always loaded, the rest on request. Check the owner before acting | `06` |

Decisions 1 to 4 prevent harm. Decisions 5 and 6 make the agent work. Decisions 7 to 10 make it better over time. It is tempting to start at 8 by picking a product. That is hard to undo, because the product quietly settles 4, 9 and 10 as well. Decision 4 comes early for a practical reason: adding a tenant ID to a million existing memories is painful.

## One case, start to finish

The shop Sam buys from is one of 500 that share the support system. In June, Sam writes from their phone: "I was charged twice again."

1. **Session.** The server finds Sam's open session, checks that it belongs to Sam and to this shop, and loads the log. *(03, 07)*
2. **Prompt.** Tools and instructions come first, then Sam's profile ("prefers email"), then the history. One past case is fetched: "March 14, double charge, cause: retry bug". Sam's new message goes last. *(01, 06)*
3. **Facts.** The past case is a hint, not proof. The agent asks the payment system, which shows two charges for order 812. *(03, 06)*
4. **Action.** The agent saves its intention and a key, then requests the refund. The server crashes. A new process reads the log and sends the same key. One refund goes out. *(03)*
5. **Long task.** To find the cause, a helper reads 40 log files in its own window and returns 300 tokens. The main agent stays the only writer. *(04)*
6. **Shared note.** The billing agent adds a line to the case note. It does not rewrite the note, because the shipping agent uses it too. *(07)*
7. **Remembering.** After the case closes, a background job reads the log and proposes three memories. *(02, 05)*
   - "Sam is on the Pro plan": rejected, because the billing system owns that.
   - "Second double charge in 2026, cause: retry bug": saved for this customer, with its source and date.
   - "For double charges, check the retry log first": this would change how every case is handled, so a person has to approve it.
8. **Forgetting.** Sam's email preference is confirmed in this chat, so its clock restarts. An old note about a trip was never confirmed, and it expires. *(05)*

## Choosing a product comes last

With the ten decisions made, [`04d-services-comparison.md`](../02-Memory-Types-and-Architectures/04d-services-comparison.md) becomes easy to read. Ask any vendor:

1. When a fact changes, what happens to the old one?
2. Does a delete reach summaries, profiles and search indexes?
3. What exactly enforces separation between tenants?
4. What happens when two agents write at the same time?
5. Can I export everything, with sources and dates?
6. Does the paper you quote still describe the product you sell?

**Build or buy?** Khemani argues that serious products should not outsource memory, and says that the leading consumer products all build their own. A middle way is to rent the storage and search, and to own the rules: what is saved, who sees it and when it expires.

## Eight tests before launch

| Test | You want to see |
|---|---|
| Stop the server between acting and recording | One refund, not two |
| Contradict an old fact | The new one wins |
| Discuss a plan that never happens | It is not saved as something that did |
| Delete a memory | One unusual phrase from it is found nowhere |
| Ask as tenant A for tenant B's text | Nothing |
| Two agents update one note together | Both facts survive |
| Compact in the middle of a task | The agent still knows its goal, its changed files and its decisions |
| Run the same tasks with memory switched off | Memory really does better. If not, remove it |

The last test is easy to skip, and it is the one that tells you whether the rest was worth building. Folder [`09`](../09-Testing-Memory/_overview.md) explains how to run all eight. Folder [`10`](../10-Attacks-on-Memory/_overview.md) adds checks for somebody planting a false memory on purpose.

## What is still unsolved

- No independent test shows that corrections reliably win, that deletions reach every copy, or that simultaneous writers keep each other's updates.
- Nobody has published a tested split of the token budget between the parts of a prompt.
- There is no neutral comparison of overwriting, adding and dating facts.
- A memory system knows only what it is told. Khemani's last point is that today's products do not notice when two of their memories contradict each other, and do not ask.

## Sources in this folder

- **Core path, step 10:** [`10-lessons-from-studying-every-memory-system--khemani.md`](10-lessons-from-studying-every-memory-system--khemani.md). How four real products do it, and what still goes wrong.
- **Core path, step 11:** this page. Finish here.
