# Memory services and libraries compared

*Written for this KB. Every row was checked against the product's official documentation on 2026-12-28. Check again before you decide: Mem0 and Letta have both replaced the design they are best known for.*

## Start here: they do different jobs

| Group | What it does for you | Products |
|---|---|---|
| **A. Keep the conversation** | Saves and reloads one session | OpenAI Agents SDK sessions, LangGraph checkpointers |
| **B. Give the agent a notebook** | Lets the agent read and write files | Claude memory tool, Letta |
| **C. Turn talk into facts** | A model extracts facts and stores them for later search | Mem0, Zep and Graphiti, LangMem, AgentCore Memory, Google Memory Bank, Cognee |
| **D. Search old messages** | Keeps the original messages and searches them by meaning | Microsoft Agent Framework's history provider |

If you compare products from different groups, you are really choosing a design. Folder `02`'s overview covers that choice.

## The comparison

| Product | What it stores | Who writes | How it is found | How it is scoped | Open source? |
|---|---|---|---|---|---|
| **OpenAI Agents SDK sessions** | Messages, tool calls and results. Backends include SQLite, Redis, SQLAlchemy, MongoDB and OpenAI's own service | The SDK, automatically | Loaded by session ID, in full or limited | Session ID. You check who owns it | Yes (MIT) |
| **LangGraph and LangMem** | Snapshots per thread, plus a store of JSON documents across threads. LangMem adds fact extraction | Your code. With LangMem, the agent or a background job | By thread, by key, by filter, or by meaning if you set it up | Thread ID, and namespaces that you define | Yes (MIT) |
| **Claude memory tool** | Files under `/memories`, in storage that you run | The model asks for file operations and your code carries them out | The model lists and opens files. No search by meaning | Whatever your code allows | No, it is an API feature. The storage code is yours |
| **Letta** | Markdown files in a Git repository for each agent | The agent. A background job ("dreaming") can also tidy up | Files under `system/` are in every prompt, the rest are opened when needed | Per agent. Shared repositories belong to your organisation | Yes (Apache 2.0). Hosted shared repositories are a cloud feature |
| **Mem0** | Extracted facts in a vector store, plus a history | A model extracts facts, and only adds | Meaning, keywords and named entities combined | User, agent and run IDs. The hosted version adds apps, projects and organisations | Library yes (Apache 2.0), hosted platform no |
| **Zep and Graphiti** | The original messages, plus facts in a graph with start and end dates | A pipeline extracts them | Meaning and keywords, optionally following links. Zep returns a ready-made text block | `group_id` in Graphiti, user and shared graphs in Zep | Graphiti yes (Apache 2.0), Zep no |
| **AgentCore Memory (AWS)** | Raw events per user and session, plus extracted facts, preferences, summaries and episodes | Built-in methods that you switch on | By meaning. Its agent runtime can add results automatically | User ("actor"), session and namespace, enforced by access policies you write | No |
| **Google ADK and Memory Bank** | Extracted memories. A test version keeps sessions in RAM | You hand over a session, and Memory Bank extracts from it | By meaning in Memory Bank, by keyword in the test version. Loaded in advance, or through a tool | App name and user ID | ADK yes (Apache 2.0), Memory Bank no |
| **Microsoft Agent Framework (history provider)** | Every message, in a vector store you choose | Automatic | By meaning, before each call or through a tool | Application, agent, user and session, set separately for storing and for searching | Yes (MIT) |
| **Cognee** | Documents, vectors and a graph | A pipeline builds the graph from what you submit | By meaning and through the graph | Datasets with permissions. In the cloud version, each workspace has its own database | Yes (Apache 2.0), plus a hosted version |

## What to watch out for

- **OpenAI sessions:** nothing carries over to other sessions. A paused run needs its run state saved separately.
- **LangGraph:** the in-memory versions lose everything on restart.
- **Claude memory tool:** your code must refuse paths outside `/memories`, and must keep users apart.
- **Letta:** many articles describe the older "memory blocks", which Letta no longer recommends for new work.
- **Mem0:** the 2025 paper describes a design that adds, updates and deletes. The current one only adds. Graph memory and fading of old facts are now in the hosted version only.
- **Zep and Graphiti:** the docs say that a namespace filter does not replace authorization.
- **AgentCore:** a deny rule on a namespace does not apply when the request leaves the namespace out.
- **Google:** the test version loses everything on restart.
- **Microsoft:** this provider works in C# and Go. The docs say it is not yet available for Python. Leaving out a search scope makes the search wider.
- **Cognee:** node sets are only tags. Permissions belong to datasets.

## How to choose

- **You only need to resume a conversation:** group A. That is session state, not long-term memory.
- **One agent, and you want to read and correct its memory by hand:** group B.
- **Many users, many small facts, and no wish to build extraction:** group C. If you already run on AWS or Google Cloud, their own service saves integration work.
- **You need to know what was true at a certain time:** Zep or Graphiti.
- **You need the exact words someone used:** keep the messages and search them (group D, or your own store). Extracted facts lose the wording.

## What none of them decides for you

What is worth saving, who may see it, whether a deletion reaches every copy, and whether memory improves your results at all. Folder `08` ends with questions for vendors and tests for these points.

## Official documentation used

- OpenAI Agents SDK: [sessions](https://openai.github.io/openai-agents-python/sessions/)
- LangGraph: [persistence](https://docs.langchain.com/oss/python/langgraph/persistence), [memory overview](https://docs.langchain.com/oss/python/concepts/memory). LangMem: [core concepts](https://langchain-ai.github.io/langmem/concepts/conceptual_guide/)
- Claude: [memory tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool)
- Letta: [memory](https://docs.letta.com/agent-sdk/memory), [shared memory](https://docs.letta.com/concepts/shared-memory)
- Mem0: [platform vs open source](https://docs.mem0.ai/platform/platform-vs-oss), [migration to the new algorithm](https://docs.mem0.ai/migration/oss-v2-to-v3), [open source overview](https://docs.mem0.ai/open-source/overview)
- Zep: [Zep vs Graphiti](https://help.getzep.com/zep-vs-graphiti), [searching the graph](https://help.getzep.com/searching-the-graph), [namespacing](https://help.getzep.com/graphiti/core-concepts/graph-namespacing)
- AWS: [AgentCore harness memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/harness-memory.html), [namespaces](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/specify-long-term-memory-organization.html)
- Google: [ADK memory](https://google.github.io/adk-docs/sessions/memory/)
- Microsoft: [chat history memory provider](https://learn.microsoft.com/en-us/agent-framework/concepts/agents/conversations/chat-history-memory-provider)
- Cognee: [core concepts](https://docs.cognee.ai/core-concepts/overview), [cloud core concepts](https://docs.cognee.ai/cognee-cloud/core-concepts)

Licences were read from each project's GitHub repository on the same day.
