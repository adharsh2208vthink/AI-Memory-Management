# Shared and multi-tenant memory

*Scope: many agents and many customers. In the running example, 500 shops share one support system, and each shop is a tenant. This folder uses everything before it.*

There are two opposite problems here. **Sharing:** agents on the same job should see the same facts. **Isolation:** one customer (a "tenant") must never see another's.

## Your questions, answered

**How do agents share memory safely?** Share agreed facts and finished results through one store, and give every part of it a single writer. Do not assume that one agent knows what another knows.

**How strict must tenant isolation be, and where does it live?** It lives in the storage layer, and it uses the identity from the login. A tenant name in a prompt or in a search filter is a label, not a lock.

**What about caches?** A cache is another copy of the data and needs the same rules: the tenant is part of every key, and the owner is checked on every read.

## Sharing: the update that disappears

```
Billing agent reads Sam's note:    "Refund pending"
Shipping agent reads Sam's note:   "Refund pending"
Billing agent writes:              "Refund pending. Card expired."
Shipping agent writes:             "Refund pending. New address confirmed."
Result:                            the expired card is gone, and nobody sees an error
```

Databases have dealt with this problem for decades. In the product documentation checked for this KB, almost nobody says how agent memory handles it. Letta's older documentation is the exception, and its table applies everywhere:

| Way of writing | Safe with several writers? |
|---|---|
| Add a new line or record | Yes |
| Replace one exact piece of text | Mostly. It fails visibly if the text has changed |
| Rewrite the whole thing | No. The last writer wins, silently |

Fixes, simplest first:

1. One writer per section.
2. Only add entries, and merge them later in one place.
3. Save with a version number, and refuse the save if someone else got there first.
4. Use database transactions.

Letta now recommends sharing through a Git repository. That keeps history and makes clashes visible, but its page does not say how conflicting edits should be resolved.

Oracle tested the point directly. Several workers writing to one plain file were fast and lost entries. File locks fixed that, but made correctness the developer's job. A database handled it by default. Oracle sells databases, though this particular result is standard computing knowledge.

Cognition reached the same rule from the other side. In the multi-agent systems that work for them, one agent writes and the others contribute thinking. They also report that agents wrongly assume their helpers know what they know.

## Isolation: three layouts

| Layout | How | Strength | Cost |
|---|---|---|---|
| **Silo** | A separate database per tenant | Strongest separation, easy to delete a tenant | Most expensive, many to run |
| **Bridge** | One database server, a separate schema per tenant | In between | Setup and maintenance get complicated |
| **Pool** | Shared tables with a tenant ID on every row | Cheapest and simplest to run | One forgotten filter leaks data |

The pool is tempting because it is the cheapest. If you choose it, let the database enforce the rule. **Row-level security** attaches a condition to the table itself, "only rows of the current tenant", and applies it to every query, including the one where a developer forgot. Three traps:

- Table owners, superusers and roles with the `BYPASSRLS` right skip the rule by default. Connect as an ordinary role.
- Database connections are reused. Set the current tenant every time you take one, or the last tenant's identity may still be active.
- Test it. [With the feature on and no rule defined, PostgreSQL returns nothing](https://www.postgresql.org/docs/current/ddl-rowsecurity.html), which is the safe way to fail.

The products' own documentation says the same about their labels. Zep [states that a namespace filter does not replace authorization](https://help.getzep.com/graphiti/core-concepts/graph-namespacing). AWS [warns that a deny rule on a namespace does not apply when the request leaves the namespace out](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/specify-long-term-memory-organization.html).

## Where tenant data hides

Isolation has to cover every copy, not just the main table:

1. Rows and files
2. The vector index and the graph
3. Extracted facts, summaries and profiles
4. Session logs and debugging traces
5. Caches: search results, model replies, prompts
6. Background jobs that read across sessions
7. "Lessons learned" that are shared with everyone
8. Backups and test copies

## Two ways caches leak

**The wrong person's data.** In March 2023, ChatGPT showed some users the titles of other people's chats. Payment details of 1.2% of the Plus subscribers active in one nine-hour window may also have been visible. The model was not at fault. A cancelled request left its answer in a shared cache connection, and the next request received it. One of OpenAI's fixes is worth copying: check that what comes back from the cache belongs to the user who asked.

**Timing.** A reply arrives faster if someone else has already sent the same opening text. In a 2024 audit, Stanford researchers detected prompt caching at 8 of 17 providers, and at 7 of those it was shared between all customers. This reveals that somebody sent a certain prompt. Reading out its content was much harder. At least five providers made changes afterwards.

**Today, on Claude:** [caches are never shared between organisations, and on some platforms they are also separate per workspace](https://platform.claude.com/docs/en/build-with-claude/prompt-caching). But your own customers all sit inside **your** organisation. Keep one tenant's private text out of any prompt beginning that other tenants also use.

## When permissions change

Memory outlives permission. An employee of the shop loses access to a supplier contract, but a fact taken from that contract is still in shared memory.

The Collaborative Memory paper (2025) has a clean rule. Store with each memory who created it and which resources it came from. On every read, return it only if this user and this agent may use all of those **today**. It is a research design, and the authors say that large systems with many simultaneous users are still unexplored.

## Where the sources disagree

**Files or a database?** Files win for one agent and one user, because people can read and fix them. Databases win once several writers or tenants are involved. A common compromise gives the agent something that looks like files, with a database underneath.

## Check your design

- As tenant A, search for text that exists only in tenant B's data. Expect nothing.
- Send a request without any tenant. Expect an error, not everything.
- Let two agents update one note at the same moment. Are both facts there afterwards?
- Delete a tenant, then search all eight places above for one phrase of theirs.

## Sources in this folder

- **Core path, step 9:** this page, then [`09a-shared-memory-blocks--letta.md`](09a-shared-memory-blocks--letta.md), [`09b-postgresql-row-level-security--aws.md`](09b-postgresql-row-level-security--aws.md) and [`09c-march-20-outage--openai.md`](09c-march-20-outage--openai.md)
- **Going deeper:** [`deeper-09-multi-agents-working--cognition.md`](deeper-09-multi-agents-working--cognition.md)
- **Reference shelf:** [`ref-collaborative-memory--rezazadeh.md`](ref-collaborative-memory--rezazadeh.md) (section 3), [`ref-auditing-prompt-caching--gu.md`](ref-auditing-prompt-caching--gu.md) (sections 2.3, 4.2 and 6), [`ref-files-vs-databases--oracle.md`](ref-files-vs-databases--oracle.md) (the concurrency test)

Next: [08-Putting-It-Together](../08-Putting-It-Together/_overview.md)
