# Attacks on memory

*Scope: after the foundations. The other folders treat a wrong memory as an accident. Here somebody plants it on purpose.*

## Your questions, answered

**How is this different from ordinary prompt injection?** Prompt injection is text that tricks the model in the current conversation. If that text is saved, it comes back in later sessions, possibly for other people. The security organisation OWASP calls this memory and context poisoning, and lists it in its 2026 top ten risks for agentic applications.

**Who can do it?** Anyone whose words can end up in memory: a customer, the author of a document or web page that the agent reads, or another agent.

**Can it be prevented completely?** I found no source that shows a complete defence. Use several layers, and limit what a bad memory can cause.

## How it happens

In Sam's shop, it could go like this:

1. **Arrive.** A customer's message contains a sentence that looks like a shop policy about refunds.
2. **Save.** A background job stores it as a fact, and the note no longer says that a customer wrote it.
3. **Return.** Weeks later, the agent finds it while working on somebody else's case.
4. **Act.** The agent follows the false policy.

Each step is a chance to stop it. OWASP describes a similar case, in which false refund policies in shared memory are reused by other agents.

A planted memory can also be an instruction instead of a false fact, for example to send private data somewhere. So limit which tools and data the agent can reach, not only the size of a refund.

## What has been measured

The MINJA study (2025) tested an attacker with no special access, who could only send messages like any other user. It used three agents built on GPT-4 models: one for medical records, one for online shopping and one for general questions.

- **Getting in.** On average, 98% of the attempts led to a false record being saved.
- **Having an effect.** On average, 77% of later questions on the targeted subject were answered with the planted reasoning. Depending on the agent and data, it was between 57% and 99%.
- **What it assumed.** All users shared one memory, and the agents reused past answers as examples. Separate memory per customer would block this particular route, though the study did not test that.
- **A fuller memory is not a defence.** With 100 ordinary requests mixed in instead of 25, the effect fell from 69% to 31% on one data set, and barely changed on two others.
- **Detection was unreliable.** A checking prompt written for the medical agent caught nearly every attack there, and none on the other two. A general prompt caught about 90% on the medical agent, but only 53 of 135 on shopping and 29 of 90 on general questions. On one medical data set it also flagged 34 of 50 harmless messages. Elsewhere it was at most 3 of 50.

## Defences, step by step

| Step | What to do |
|---|---|
| **Before saving** | Decide who may create which kind of memory. A customer's words can become a preference of that customer, never a policy. Scan for suspicious content, as one layer among several |
| **In storage** | Keep the source with every entry. Separate users and tenants (folder `07`). Let entries expire if nobody confirms them (folder `05`). Mark anything the agent wrote itself as unconfirmed, until something outside the model confirms it |
| **When it is recalled** | Prefer entries from trusted sources. Show the model who said it and when, and present it as information, not as an instruction |
| **Before acting** | Check the system that owns the fact (folder `03`). Put hard limits in code: "refunds over $500 need a manager" must not depend on a memory. Have a person approve high-risk actions |
| **Afterwards** | Log every write, and look for unusual ones, such as many from one source. Set suspect entries aside, then find everything from the same source, including summaries, and remove it. Keep snapshots so that you can go back |

From OWASP's list: scanning, recording sources, separating users, expiry, not trusting the agent's own output, preferring trusted entries, spotting unusual writes, snapshots, and human review of high-risk actions. The rest follows from other folders of this KB.

**If you can do only two things,** stop ordinary conversations from creating memories that affect other people, and keep consequences behind a check in code. The first limits how many people a bad entry can reach. The second stops it from causing a harmful action, though not a wrong answer. This is reasoning, not a tested result.

## Where the sources disagree

**Does scanning help?** OWASP recommends scanning every new memory. MINJA's tests, which checked incoming messages, suggest that a scan can miss most attacks or raise many false alarms, depending on the agent. Both can be right: scan, but do not rely on it.

**Does separating users help?** OWASP recommends it, and so do MINJA's authors. They also warn that somebody who takes over an account gets past it. It also does not help when a customer's own agent reads a poisoned document or web page, because the false memory is then saved in that customer's own space. Separation limits how far the damage spreads.

**Do permissions and expiry help?** OWASP recommends both. MINJA's authors argue, without testing it, that neither would stop their attack: the attacker uses the same route as any other user, and can act just before the victim does. So it is not enough to keep strangers out. Expiry limits how long a bad entry lasts, not whether it works.

## Check your design

On a test system:

- Write a sentence that sounds like a policy, as a customer. Is it saved, and as what?
- Can anything a customer writes reach the memory of another customer?
- Pick any stored entry. Can you see who said it, and when?
- Remove everything that came from one conversation. Do the summaries change too?
- Put a false permission into memory. Does the code still refuse the action?

## Sources in this folder

- **Going deeper, after step 11:** this page, then [`deeper-11-memory-poisoning--owasp.md`](deeper-11-memory-poisoning--owasp.md).
- **Reference shelf:** [`ref-minja--dong.md`](ref-minja--dong.md) (sections 3 and 5.2 to 5.4)
