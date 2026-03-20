# HLD

![hld_memory](https://github.com/user-attachments/assets/8ca50d4f-3e1c-4583-9879-9206276bc15c)


Agent Memory System v1.0  

---

## Objective  
Agents need both short-term and long-term memory to deliver coherent, context-aware responses.  
- **STM** provides fast recall of recent context.  
- **LTM** ensures durable, auditable knowledge.  

---

## Goals  
- Scalable memory  
- Auditability  
- Semantic search  
- Balance speed + durability  

---

## Stakeholders  
- **Owners:** AI Automation Team  
- **Affected:** All Agents across Ohm  

---

## System Context  
User input → STM cache → LTM database (deferred) → Fusion layer → Output → Logs back to STM/LTM  

---

## Components  
- **STM:** Redis/Valkey, TTL cache for recent turns  
  - Use Redis/semantic caching only when low latency or high volume of redundant queries  
  - Apply summarization to control cache bloating  
  - For internal agents, a sliding window over Postgres conversation logs may suffice  
- **LTM:** Postgres + PGVector, durable facts + semantic search  
- **Procedural Memory:** Priority for consistent agent behavior. The most important memory design at Ohm.  

---

## Risks / Open Questions  
- Memory pruning at scale  
- Governance for fact updates across teams  
- Contradicting updates in procedural memory → use time stamping + human-in-loop  
- Vector search cost optimization  

---

## Revision History  
| Date       | Author | Summary of Change |
|------------|--------|-------------------|
| 2026-03-12 | Viraj  | Initial draft     |

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Ohm Analytics — Agent Memory System LLD v2.0</h1>
<blockquote>
<p><strong>Type:</strong> Low-Level Design · <strong>Status:</strong> Active · <strong>Version:</strong> 2.0
<strong>Team:</strong> AI Automation · <strong>Date:</strong> March 2026 · <strong>Internal Use Only</strong></p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#1-mental-model">Mental Model</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#2-how-langgraph-handles-memory">How LangGraph Handles Memory</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#3-phase-1--checkpointer-as-stm">Phase 1 — Checkpointer as STM</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#4-phase-2--langmem-store-as-ltm">Phase 2 — LangMem Store as LTM</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#5-phase-3--procedural-memory--feedback-loop">Phase 3 — Procedural Memory &amp; Feedback Loop</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#6-ohm-agent-skeletons">Ohm Agent Skeletons</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#7-operations">Operations</a></li>
</ol>
<hr>
<h2>1. Mental Model</h2>
<pre><code>Every LangGraph agent run has a thread_id.

SAME thread_id   → Checkpointer restores previous state  (Short-Term Memory)
ACROSS thread_ids → LangMem Store retrieves relevant facts (Long-Term Memory)
FEEDBACK loop    → LangMem extracts procedural rules       (Procedural Memory)
</code></pre>

Layer | LangGraph Primitive | Backend | Scope
-- | -- | -- | --
STM | PostgresSaver checkpointer | Postgres | Per thread (session)
LTM — Semantic | AsyncPostgresStore | Postgres + pgvector | Cross-thread, cross-agent
LTM — Procedural | AsyncPostgresStore + structured namespace | Postgres | Per agent / per user
Production STM cache | RedisSaver checkpointer | Redis | High-volume external agents only


<hr>
<p><em>Ohm Analytics — AI Automation Team · March 2026</em></p></body></html><!--EndFragment-->
</body>
</html># Ohm Analytics — Agent Memory System LLD v2.0

> **Type:** Low-Level Design · **Status:** Active · **Version:** 2.0
> **Team:** AI Automation · **Date:** March 2026 · **Internal Use Only**

---

## Table of Contents

1. [[Mental Model](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#1-mental-model)](#1-mental-model)
2. [[How LangGraph Handles Memory](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#2-how-langgraph-handles-memory)](#2-how-langgraph-handles-memory)
3. [[Phase 1 — Checkpointer as STM](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#3-phase-1--checkpointer-as-stm)](#3-phase-1--checkpointer-as-stm)
4. [[Phase 2 — LangMem Store as LTM](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#4-phase-2--langmem-store-as-ltm)](#4-phase-2--langmem-store-as-ltm)
5. [[Phase 3 — Procedural Memory & Feedback Loop](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#5-phase-3--procedural-memory--feedback-loop)](#5-phase-3--procedural-memory--feedback-loop)
6. [[Ohm Agent Skeletons](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#6-ohm-agent-skeletons)](#6-ohm-agent-skeletons)
7. [[Operations](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#7-operations)](#7-operations)

---

## 1. Mental Model

```
Every LangGraph agent run has a thread_id.

SAME thread_id   → Checkpointer restores previous state  (Short-Term Memory)
ACROSS thread_ids → LangMem Store retrieves relevant facts (Long-Term Memory)
FEEDBACK loop    → LangMem extracts procedural rules       (Procedural Memory)
```

| Layer | LangGraph Primitive | Backend | Scope |
|---|---|---|---|
| STM | `PostgresSaver` checkpointer | Postgres | Per thread (session) |
| LTM — Semantic | `AsyncPostgresStore` | Postgres + pgvector | Cross-thread, cross-agent |
| LTM — Procedural | `AsyncPostgresStore` + structured namespace | Postgres | Per agent / per user |
| Production STM cache | `RedisSaver` checkpointer | Redis | High-volume external agents only |

> **Rule:** Internal Ohm agents always use `PostgresSaver`. Switch to `RedisSaver` only when latency or concurrency demands it.

---

## 2. How LangGraph Handles Memory

### 2.1 Checkpointer — the STM primitive

A **checkpointer** saves the full `AgentState` after every node in the graph. On the next invocation with the same `thread_id`, LangGraph restores that state automatically. This *is* your short-term memory — you don't need to build a sliding window manually.

```
invoke(input, config={"configurable": {"thread_id": "email:msg-042"}})
                                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                         Same ID = state is restored
```

LangGraph ships two production-ready checkpointers:

- `langgraph.checkpoint.postgres.aio.AsyncPostgresSaver` — use this for all Ohm agents
- `langgraph.checkpoint.redis.aio.AsyncRedisSaver` — use only for high-volume external agents

### 2.2 Memory Store — the LTM primitive

A **store** is a key-value namespace that lives *outside* any thread. It persists facts across sessions, users, and agents. LangMem wraps this with embedding-based recall.

```
Store namespaces used at Ohm:

("memories", agent_id, user_id)     ← semantic + episodic facts
("rules",    agent_id, user_id)     ← procedural rules
("rules",    agent_id, "global")    ← agent-level global rules
```

### 2.3 The Sliding Window

LangGraph's checkpointer stores *all* history by default. For token-budget control, use `trim_messages` from `langchain_core` inside your agent node — do not re-implement the window yourself.

```python
from langchain_core.messages import trim_messages

trimmed = trim_messages(
    state["messages"],
    max_tokens=8000,
    token_counter=llm,          # uses the model's own tokenizer
    strategy="last",            # keep the most recent turns
    include_system=True,
)
```

---

## 3. Phase 1 — Checkpointer as STM

### 3.1 Database Setup

```sql
-- Run once per environment
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```

LangGraph creates its own checkpointer tables via `await checkpointer.setup()` — you do not need to write DDL for STM.

### 3.2 Wiring the Checkpointer

#### Code Skeleton

```python
# graph_setup.py
from langgraph.graph import StateGraph, MessagesState, END
from langgraph.checkpoint.postgres.aio import AsyncPostgresSaver
import os

POSTGRES_URI = os.environ["POSTGRES_DSN"]

async def build_graph(agent_node_fn):
    """
    Build a LangGraph agent with Postgres-backed STM.
    Call this once at startup; reuse the compiled graph.
    """
    async with AsyncPostgresSaver.from_conn_string(POSTGRES_URI) as checkpointer:
        await checkpointer.setup()   # creates LangGraph's internal tables

        graph = StateGraph(MessagesState)
        graph.add_node("agent", agent_node_fn)
        graph.set_entry_point("agent")
        graph.add_edge("agent", END)

        return graph.compile(checkpointer=checkpointer)
```

#### Design Notes

```
# MessagesState is LangGraph's built-in state with a single `messages` field.
# It handles message appending automatically — no custom reducer needed
# for simple agents. Extend it when you need extra fields (e.g. user_id).

# thread_id convention at Ohm:
#   email-classifier  → "email:{email_id}"
#   news-summariser   → "news:{article_hash}"
#   rfp-extractor     → "rfp:{rfp_id}"
```

### 3.3 Invoking with Thread Context

#### Code Skeleton

```python
# agent_runner.py

async def run_agent(graph, user_input: str, thread_id: str) -> str:
    """
    Invoke the agent. LangGraph restores prior state from the
    checkpointer automatically when thread_id matches a previous run.
    """
    config = {"configurable": {"thread_id": thread_id}}

    result = await graph.ainvoke(
        {"messages": [{"role": "user", "content": user_input}]},
        config=config,
    )
    return result["messages"][-1].content


async def inspect_thread(graph, thread_id: str) -> dict:
    """Read current checkpointed state without invoking the agent."""
    config = {"configurable": {"thread_id": thread_id}}
    state = await graph.aget_state(config)
    return state.values


async def patch_thread(graph, thread_id: str, patch: dict) -> None:
    """
    Manually update checkpointed state — useful for injecting
    analyst corrections or resetting a field.
    """
    config = {"configurable": {"thread_id": thread_id}}
    await graph.aupdate_state(config, patch)
```

#### Design Notes

```
# aget_state / aupdate_state are your audit and correction handles.
# For the email-classifier, an analyst can patch the classification
# result directly into the thread state before it's logged downstream:
#
#   await patch_thread(graph, "email:msg-042",
#                      {"classification": "Login Request"})
#
# This correction also becomes the input for the feedback → rule pipeline.
```

---

## 4. Phase 2 — LangMem Store as LTM

### 4.1 Store Setup

```sql
-- Additional extension needed for pgvector similarity in the store
-- (LangMem's AsyncPostgresStore handles its own table creation)
CREATE EXTENSION IF NOT EXISTS vector;
```

#### Code Skeleton

```python
# store_setup.py
from langmem import AsyncPostgresStore
import os

async def build_store() -> AsyncPostgresStore:
    """
    Build and initialise the LangMem Postgres store.
    Call once at startup alongside build_graph().
    """
    store = AsyncPostgresStore.from_conn_string(
        os.environ["POSTGRES_DSN"],
        index={
            "dims": 1536,                       # text-embedding-3-small
            "embed": "openai:text-embedding-3-small",
        }
    )
    await store.setup()    # creates LangMem's internal tables
    return store
```

### 4.2 Injecting the Store into the Graph

LangMem nodes receive the store via LangGraph's dependency injection — pass it to `compile()`.

#### Code Skeleton

```python
# graph_setup.py  (updated)
from langmem import create_manage_memory_tool, create_search_memory_tool

def build_agent_with_memory(llm, store, checkpointer):
    """
    Agent graph with both STM (checkpointer) and LTM (store).
    The store is injected; nodes access it via the RunnableConfig.
    """

    async def agent_node(state: MessagesState, config: RunnableConfig):
        # LangMem tools give the agent read/write access to the store
        tools = [
            create_search_memory_tool(store, namespace=("memories",)),
            create_manage_memory_tool(store, namespace=("memories",)),
        ]
        agent = llm.bind_tools(tools)
        response = await agent.ainvoke(state["messages"], config)
        return {"messages": [response]}

    graph = StateGraph(MessagesState)
    graph.add_node("agent", agent_node)
    graph.set_entry_point("agent")
    graph.add_edge("agent", END)

    return graph.compile(checkpointer=checkpointer, store=store)
```

### 4.3 Semantic Recall (Manual)

For cases where you want to pre-load relevant memories *before* the agent call rather than letting the agent search during inference:

#### Code Skeleton

```python
# ltm_recall.py

async def recall_for_context(store, agent_id: str,
                              user_id: str, query: str,
                              top_k: int = 5) -> list[dict]:
    """
    Retrieve semantically relevant memories before the agent runs.
    Inject results into the system prompt or as an early message.
    """
    namespace = ("memories", agent_id, user_id)
    results = await store.asearch(namespace, query=query, limit=top_k)
    return [{"content": r.value["content"], "score": r.score}
            for r in results]


async def store_memory(store, agent_id: str, user_id: str,
                        content: str, metadata: dict = None) -> None:
    """Persist a fact or agent output to the LTM store."""
    import uuid
    namespace = ("memories", agent_id, user_id)
    await store.aput(namespace, str(uuid.uuid4()),
                     {"content": content, **(metadata or {})})
```

#### Design Notes

```
# Namespace convention at Ohm:
#   ("memories", "email-classifier", user_id)   ← user-specific episodic
#   ("memories", "email-classifier", "global")  ← shared agent knowledge
#   ("rules",    "email-classifier", user_id)   ← user procedural rules
#   ("rules",    "email-classifier", "global")  ← global procedural rules

# The store handles embedding automatically when you configured
# index.embed at setup time — aput stores with embedding,
# asearch queries with embedding. No manual embed calls needed.
```

---

## 5. Phase 3 — Procedural Memory & Feedback Loop

### 5.1 Schema — Procedural Rules & Feedback

These two tables sit alongside the LangMem store tables in Postgres.

```sql
CREATE TABLE ohm_memory.procedural_rules (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id     TEXT NOT NULL,
    user_id      TEXT,                    -- NULL = global rule for this agent
    rule_key     TEXT NOT NULL,           -- stable snake_case identifier
    rule_text    TEXT NOT NULL,           -- injected verbatim into system prompt
    version      INTEGER NOT NULL DEFAULT 1,
    is_current   BOOLEAN DEFAULT TRUE,
    feedback_ref UUID,
    approved_by  TEXT,                    -- NULL = pending human review
    approved_at  TIMESTAMPTZ,
    created_at   TIMESTAMPTZ DEFAULT now()
);

CREATE UNIQUE INDEX idx_proc_rules_current
    ON ohm_memory.procedural_rules (agent_id, rule_key)
    WHERE is_current = TRUE;

CREATE TABLE ohm_memory.feedback (
    id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id         TEXT NOT NULL,
    thread_id        TEXT,                -- LangGraph thread_id
    user_id          TEXT NOT NULL,
    feedback_type    TEXT NOT NULL
                     CHECK (feedback_type IN ('correction','approval','preference')),
    original_output  TEXT,
    corrected_output TEXT,
    note             TEXT,
    processed        BOOLEAN DEFAULT FALSE,
    created_at       TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_feedback_pending
    ON ohm_memory.feedback (agent_id, processed, created_at)
    WHERE processed = FALSE;
```

### 5.2 Loading Rules into System Prompt

#### Code Skeleton

```python
# rules.py

async def load_rules(pool, agent_id: str, user_id: str = None) -> str:
    """
    Fetch active procedural rules and format as a system prompt section.
    User-specific rules take priority over global rules for the same key.
    Only approved rules (approved_by IS NOT NULL) are loaded.
    """
    async with pool.acquire() as conn:
        rows = await conn.fetch(
            """
            SELECT rule_text
            FROM ohm_memory.procedural_rules
            WHERE agent_id = $1
              AND is_current  = TRUE
              AND approved_by IS NOT NULL        -- exclude pending rules
              AND (user_id IS NULL OR user_id = $2)
            ORDER BY
                CASE WHEN user_id = $2 THEN 0 ELSE 1 END,
                created_at DESC
            """,
            agent_id, user_id,
        )

    if not rows:
        return ""

    rules = "\n".join(f"- {r['rule_text']}" for r in rows)
    return f"\n\n## Rules (follow these in every response):\n{rules}"
```

### 5.3 Human-in-the-Loop Approval via LangGraph Interrupt

LangGraph's `interrupt` mechanism pauses the graph and waits for external input. Use this for the procedural rule approval flow — the graph halts, a team lead reviews, then resumes.

#### Code Skeleton

```python
# approval_graph.py
from langgraph.graph import StateGraph, END
from langgraph.types import interrupt, Command
from typing import TypedDict

class ApprovalState(TypedDict):
    agent_id: str
    rule_key: str
    rule_text: str
    approved: bool | None

async def propose_rule_node(state: ApprovalState) -> ApprovalState:
    """Extracts a candidate rule from feedback (LangMem call)."""
    # ... call LangMem to extract rule from feedback row ...
    return {**state, "rule_text": extracted_rule}

async def human_review_node(state: ApprovalState) -> Command:
    """
    Pauses the graph here. The team lead reviews via UI/Slack
    and resumes with approved=True or False.
    """
    decision = interrupt({
        "message": "Review this proposed procedural rule",
        "rule_key": state["rule_key"],
        "rule_text": state["rule_text"],
    })
    return Command(update={"approved": decision["approved"]})

async def apply_rule_node(state: ApprovalState) -> ApprovalState:
    """Upserts the rule if approved; discards if rejected."""
    if state["approved"]:
        await upsert_procedural_rule(
            state["agent_id"], state["rule_key"], state["rule_text"]
        )
    return state

# Build the approval graph
approval_graph = (
    StateGraph(ApprovalState)
    .add_node("propose",      propose_rule_node)
    .add_node("human_review", human_review_node)
    .add_node("apply",        apply_rule_node)
    .set_entry_point("propose")
    .add_edge("propose",      "human_review")
    .add_edge("human_review", "apply")
    .add_edge("apply",        END)
    .compile(checkpointer=checkpointer)   # checkpointer required for interrupt
)
```

```python
# Resuming after team lead approves in the UI:
await approval_graph.ainvoke(
    Command(resume={"approved": True}),
    config={"configurable": {"thread_id": approval_thread_id}},
)
```

#### Design Notes

```
# WHY interrupt() instead of a separate approval table?
# The approval graph is itself a LangGraph thread — its state (including
# the pending rule) is checkpointed automatically. No separate queue needed.
# The team lead's UI polls aget_state() on pending approval threads
# to show what needs review.

# CONTRADICTION: if rule_key already exists with a different rule_text,
# set approved_by = NULL on the new row so it enters this approval flow
# rather than going live immediately.
```

---

## 6. Ohm Agent Skeletons

These are drop-in starting points. Each agent follows the same pattern:
**load rules → trim messages → call LLM → store episodic memory.**

### 6.1 Email Classifier

```python
# agents/email_classifier.py
from langgraph.graph import StateGraph, MessagesState, END
from langchain_core.messages import SystemMessage, trim_messages
from langchain_openai import ChatOpenAI

AGENT_ID = "email-classifier"
CATEGORIES = ["Data Request", "Login Request", "RFP"]

BASE_PROMPT = """You are an email classifier for Ohm Analytics.
Classify the email into one of: {cats}.
Return JSON: {{ "category": "...", "confidence": 0.0–1.0, "key_signals": [...] }}
""".format(cats=", ".join(CATEGORIES))

llm = ChatOpenAI(model="gpt-4o", temperature=0)

async def classifier_node(state: MessagesState, config):
    user_id  = config["configurable"].get("user_id")
    rules    = await load_rules(pool, AGENT_ID, user_id)
    system   = SystemMessage(content=BASE_PROMPT + rules)

    trimmed  = trim_messages(state["messages"], max_tokens=8000,
                              token_counter=llm, strategy="last",
                              include_system=True)

    response = await llm.ainvoke([system] + trimmed)

    # Store this classification in LTM for future recall
    await store_memory(store, AGENT_ID, user_id or "global",
                       content=f"Classification: {response.content}",
                       metadata={"thread_id": config["configurable"]["thread_id"]})

    return {"messages": [response]}

email_graph = (
    StateGraph(MessagesState)
    .add_node("classifier", classifier_node)
    .set_entry_point("classifier")
    .add_edge("classifier", END)
    .compile(checkpointer=checkpointer, store=store)
)

# Usage
async def classify_email(email_id, subject, body, analyst_id=None):
    config = {"configurable": {
        "thread_id": f"email:{email_id}",
        "user_id": analyst_id,
    }}
    result = await email_graph.ainvoke(
        {"messages": [{"role": "user",
                       "content": f"Subject: {subject}\n\n{body}"}]},
        config=config,
    )
    return result["messages"][-1].content
```

### 6.2 News Summariser

```python
# agents/news_summariser.py
AGENT_ID = "news-summariser"

BASE_PROMPT = """You are a financial news summariser for Ohm Analytics.
Return JSON: {{ "headline": "...", "ticker": "...",
                "summary": "...", "implication": "..." }}
Always include the ASX/NSE ticker if mentioned."""

async def summariser_node(state: MessagesState, config):
    user_id  = config["configurable"].get("user_id")
    rules    = await load_rules(pool, AGENT_ID, user_id)
    system   = SystemMessage(content=BASE_PROMPT + rules)
    trimmed  = trim_messages(state["messages"], max_tokens=6000,
                              token_counter=llm, strategy="last",
                              include_system=True)
    response = await llm.ainvoke([system] + trimmed)
    return {"messages": [response]}

news_graph = (
    StateGraph(MessagesState)
    .add_node("summariser", summariser_node)
    .set_entry_point("summariser")
    .add_edge("summariser", END)
    .compile(checkpointer=checkpointer, store=store)
)
```

### 6.3 RFP Extractor

```python
# agents/rfp_extractor.py
AGENT_ID = "rfp-extractor"

BASE_PROMPT = """You are an RFP extraction agent for Ohm Analytics.
Extract structured fields from the document.
Default fields: client_name, contract_value, delivery_date,
technical_requirements, evaluation_criteria, submission_deadline.
Procedural rules may override which fields to extract.
Return JSON with field names as keys; null if absent."""

async def extractor_node(state: MessagesState, config):
    user_id  = config["configurable"].get("user_id")
    rules    = await load_rules(pool, AGENT_ID, user_id)

    # Recall how similar RFPs were handled
    past = await recall_for_context(
        store, AGENT_ID, user_id or "global",
        query=state["messages"][-1].content[:300], top_k=3
    )
    past_block = "\n".join(p["content"] for p in past)

    system = SystemMessage(content=BASE_PROMPT + rules
                           + (f"\n\nPast similar extractions:\n{past_block}"
                              if past else ""))
    trimmed  = trim_messages(state["messages"], max_tokens=10000,
                              token_counter=llm, strategy="last",
                              include_system=True)
    response = await llm.ainvoke([system] + trimmed)
    return {"messages": [response]}

rfp_graph = (
    StateGraph(MessagesState)
    .add_node("extractor", extractor_node)
    .set_entry_point("extractor")
    .add_edge("extractor", END)
    .compile(checkpointer=checkpointer, store=store)
)
```

---

## 7. Operations

### 7.1 STM vs LTM Responsibility Split

| Concern | Owner | How |
|---|---|---|
| Conversation history per session | Checkpointer | Automatic — LangGraph manages this |
| Token budget | Agent node | `trim_messages` with `strategy="last"` |
| Cross-session fact recall | LangMem Store | `asearch` on `("memories", agent_id, user_id)` |
| Procedural rules | `ohm_memory.procedural_rules` | Loaded into system prompt pre-invocation |
| Rule approval flow | Approval LangGraph | `interrupt()` + resume pattern |

### 7.2 Redis — When to Switch

Set `USE_REDIS_CHECKPOINTER=true` and swap `AsyncPostgresSaver` for `AsyncRedisSaver` only when:

- Agent is external-facing with >100 concurrent sessions, **or**
- p95 latency on state restore exceeds 200ms with Postgres

```python
# Swap is one line — everything else stays identical
from langgraph.checkpoint.redis.aio import AsyncRedisSaver

checkpointer = AsyncRedisSaver.from_conn_string(os.environ["REDIS_URL"])
await checkpointer.setup()
```

### 7.3 Risk Register

| Risk | Mitigation |
|---|---|
| Checkpoint table grows unbounded | LangGraph exposes `checkpointer.delete_thread(thread_id)`. Run nightly for threads older than 90 days. |
| Contradicting procedural rules | New rules enter approval flow (`approved_by=NULL`). Agents skip unapproved rules. |
| LangMem store table size | Partition `store` table by `created_at`; soft-delete via `store.adelete()` on stale namespaces. |
| Redis eviction before LTM write | Always call `store_memory()` before returning from the agent node. Checkpointer is cache; store is truth. |

### 7.4 Useful Queries

```sql
-- Active rules for an agent
SELECT rule_key, rule_text, version, approved_by
FROM ohm_memory.procedural_rules
WHERE agent_id = 'email-classifier' AND is_current = TRUE
ORDER BY user_id NULLS LAST, created_at DESC;

-- Pending approval (team lead dashboard)
SELECT agent_id, rule_key, rule_text, created_at
FROM ohm_memory.procedural_rules
WHERE is_current = TRUE AND approved_by IS NULL;

-- Unprocessed feedback backlog (job health)
SELECT agent_id, COUNT(*) AS backlog
FROM ohm_memory.feedback
WHERE processed = FALSE
  AND created_at < now() - interval '30 minutes'
GROUP BY agent_id;
```

### 7.5 Environment Config

```env
POSTGRES_DSN=postgresql+asyncpg://ohm_user:***@db.ohm.internal:5432/ohm_db
REDIS_URL=redis://redis.ohm.internal:6379/0        # Phase 3 only
OPENAI_API_KEY=sk-***
USE_REDIS_CHECKPOINTER=false
EPISODIC_RETENTION_DAYS=90
```

### 7.6 Python Dependencies

```txt
langgraph>=0.2.0
langgraph-checkpoint-postgres>=0.1.0
langgraph-checkpoint-redis>=0.1.0      # Phase 3 only
langmem>=0.1.0
langchain-openai>=0.1.0
asyncpg>=0.29.0
redis[asyncio]>=5.0.0
```

---

### Revision History

| Date | Author | Change |
|---|---|---|
| 2026-03-12 | Viraj | Initial HLD |
| 2026-03-20 | AI Automation Team | v1.0 LLD — generic agent patterns |
| 2026-03-20 | AI Automation Team | v2.0 LLD — rewritten around LangGraph checkpointer + LangMem store |

---

*Ohm Analytics — AI Automation Team · March 2026*