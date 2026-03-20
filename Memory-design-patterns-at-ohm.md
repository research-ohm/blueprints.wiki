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
<!--StartFragment--><html><head></head><body><h1>Ohm Analytics — Agent Memory System LLD v1.0</h1>
<blockquote>
<p><strong>Type:</strong> Low-Level Design · <strong>Status:</strong> Active · <strong>Version:</strong> 1.0<br>
<strong>Team:</strong> AI Automation · <strong>Date:</strong> March 2026 · <strong>Confidential — Internal Use Only</strong></p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#1-overview">Overview</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#2-architecture-summary">Architecture Summary</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#3-database-schemas">Database Schemas</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#4-phase-1--foundation">Phase 1 — Foundation</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#5-phase-2--procedural-memory">Phase 2 — Procedural Memory</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#6-phase-3--production-stm-with-redis">Phase 3 — Production STM with Redis</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#7-ohm-agent-memory-patterns">Ohm Agent Memory Patterns</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#8-operations--governance">Operations &amp; Governance</a></li>
<li><a href="https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#9-dependencies--migration">Dependencies &amp; Migration</a></li>
</ol>
<hr>
<h2>1. Overview</h2>
<p>This document is the Low-Level Design (LLD) companion to the Agent Memory System HLD v1.0. It translates architectural decisions into concrete implementation patterns, schema definitions, code skeletons, and operational guidelines for the Ohm Analytics AI Automation team.</p>
<p>The system serves agents that automate internal processes including <strong>news article summarisation</strong>, <strong>email classification</strong> (Data Requests, Login Requests, RFPs), and <strong>structured data extraction</strong> from unstructured text. Memory enables these agents to learn from feedback, maintain consistency, and avoid redundant processing.</p>
<h3>1.1 Scope</h3>

Dimension | In Scope | Out of Scope
-- | -- | --
Memory types | Short-term (STM), Long-term (LTM), Procedural | Episodic replay > 90 days
Infrastructure | PostgreSQL, pgvector, Redis/Valkey | Managed vector DBs (Pinecone, Weaviate)
Frameworks | LangGraph, LangMem | Raw LLM calls without memory layer
Agents | Internal Ohm agents (news, email, RFP) | Customer-facing chatbots
Memory scope | User preference & procedural memory | World-knowledge fine-tuning


<h3>9.3 Useful Queries</h3>
<pre><code class="language-sql">-- All active procedural rules for email-classifier
SELECT rule_key, rule_text, version, approved_by
FROM ohm_memory.procedural_rules
WHERE agent_id = 'email-classifier' AND is_current = TRUE
ORDER BY created_at DESC;

-- Unprocessed feedback older than 30 min (job health check)
SELECT COUNT(*) AS backlog
FROM ohm_memory.feedback
WHERE processed = FALSE
  AND created_at &lt; now() - interval '30 minutes';

-- Sliding window for a session (last 10 turns)
SELECT role, LEFT(content, 80) AS preview, created_at
FROM ohm_memory.conversations
WHERE session_id = 'email:msg-0042'
ORDER BY created_at DESC
LIMIT 10;

-- Memory table size (monitor growth)
SELECT pg_size_pretty(pg_total_relation_size('ohm_memory.memories'));
</code></pre>
<hr>
<p><em>Ohm Analytics — AI Automation Team · March 2026</em></p></body></html><!--EndFragment-->
</body>
</html># Ohm Analytics — Agent Memory System LLD v1.0

> **Type:** Low-Level Design · **Status:** Active · **Version:** 1.0  
> **Team:** AI Automation · **Date:** March 2026 · **Confidential — Internal Use Only**

---

## Table of Contents

1. [[Overview](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#1-overview)](#1-overview)
2. [[Architecture Summary](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#2-architecture-summary)](#2-architecture-summary)
3. [[Database Schemas](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#3-database-schemas)](#3-database-schemas)
4. [[Phase 1 — Foundation](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#4-phase-1--foundation)](#4-phase-1--foundation)
5. [[Phase 2 — Procedural Memory](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#5-phase-2--procedural-memory)](#5-phase-2--procedural-memory)
6. [[Phase 3 — Production STM with Redis](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#6-phase-3--production-stm-with-redis)](#6-phase-3--production-stm-with-redis)
7. [[Ohm Agent Memory Patterns](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#7-ohm-agent-memory-patterns)](#7-ohm-agent-memory-patterns)
8. [[Operations & Governance](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#8-operations--governance)](#8-operations--governance)
9. [[Dependencies & Migration](https://claude.ai/chat/db6b18a5-6bd9-4628-98e8-e0ab3b7aaf72#9-dependencies--migration)](#9-dependencies--migration)

---

## 1. Overview

This document is the Low-Level Design (LLD) companion to the Agent Memory System HLD v1.0. It translates architectural decisions into concrete implementation patterns, schema definitions, code skeletons, and operational guidelines for the Ohm Analytics AI Automation team.

The system serves agents that automate internal processes including **news article summarisation**, **email classification** (Data Requests, Login Requests, RFPs), and **structured data extraction** from unstructured text. Memory enables these agents to learn from feedback, maintain consistency, and avoid redundant processing.

### 1.1 Scope

| Dimension | In Scope | Out of Scope |
|---|---|---|
| Memory types | Short-term (STM), Long-term (LTM), Procedural | Episodic replay > 90 days |
| Infrastructure | PostgreSQL, pgvector, Redis/Valkey | Managed vector DBs (Pinecone, Weaviate) |
| Frameworks | LangGraph, LangMem | Raw LLM calls without memory layer |
| Agents | Internal Ohm agents (news, email, RFP) | Customer-facing chatbots |
| Memory scope | User preference & procedural memory | World-knowledge fine-tuning |

### 1.2 Revision History

| Date | Author | Version | Change Summary |
|---|---|---|---|
| 2026-03-12 | Viraj | 1.0 | Initial HLD draft |
| 2026-03-20 | AI Automation Team | 1.1 | LLD expansion — schemas, code skeletons, phased rollout |

---

## 2. Architecture Summary

The memory stack follows a three-layer model:

```
Request → [STM Cache] → [LTM Postgres] → [Fusion Layer] → Agent Output → [Logs → STM / LTM]
```

### 2.1 Component Decision Matrix

| Component | Technology | When to Use | Notes |
|---|---|---|---|
| STM — Production | Redis / Valkey | High-volume, low-latency, external-facing agents | TTL-bounded, sliding window |
| STM — Internal | PostgreSQL | Internal Ohm agents (news, email, RFP) | Avoids Redis dependency; uses row-based sliding window |
| LTM — Always | PostgreSQL + pgvector | All agents, all environments | Canonical source of truth |
| Semantic Search | pgvector (HNSW) | Similarity recall in LTM | Embedded via text-embedding-3-small |
| Memory Framework | LangMem | Procedural / preference extraction | Sits on top of LTM Postgres |
| Orchestration | LangGraph | Agent workflow + memory node injection | StateGraph pattern |

### 2.2 Memory Type Definitions

| Memory Type | Purpose | Storage | Lifetime | Ohm Agent Example |
|---|---|---|---|---|
| Working / STM | Active conversation context, last N turns | Redis (prod) / Postgres (internal) | Minutes–hours | Email thread being classified right now |
| Semantic LTM | Searchable facts, entity embeddings | Postgres + pgvector | Permanent (soft-delete) | Historical RFP keywords per client |
| Procedural LTM | Rules, preferences derived from feedback | Postgres (structured) | Permanent (versioned) | Analyst prefers bullet summaries; classify X as Login |
| Episodic LTM | Full turn history for auditability | Postgres (append-only) | 90-day default, then archive | Full chain-of-thought for a classified email |

---

## 3. Database Schemas

### 3.1 PostgreSQL — Master Schema

All tables live in the `ohm_memory` schema. Enable pgvector before running migrations.

```sql
-- Prerequisites
CREATE EXTENSION IF NOT EXISTS vector;
CREATE EXTENSION IF NOT EXISTS pg_trgm; -- for text similarity

CREATE SCHEMA IF NOT EXISTS ohm_memory;
```

#### 3.1.1 Conversations (STM backing for internal agents)

```sql
CREATE TABLE ohm_memory.conversations (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id      TEXT NOT NULL,          -- e.g. 'email-classifier', 'news-summariser'
    session_id    TEXT NOT NULL,          -- one logical task / email thread
    user_id       TEXT,                   -- analyst ID if human-in-loop
    role          TEXT NOT NULL           -- 'user' | 'assistant' | 'tool'
                  CHECK (role IN ('user', 'assistant', 'tool')),
    content       TEXT NOT NULL,
    token_count   INTEGER,               -- filled post-hoc for window budget
    metadata      JSONB DEFAULT '{}',    -- arbitrary k/v (source_url, email_id…)
    created_at    TIMESTAMPTZ DEFAULT now()
);

-- Sliding window query depends on this composite index
CREATE INDEX idx_conv_session_time
    ON ohm_memory.conversations (session_id, created_at DESC);
```

#### 3.1.2 Memories — Semantic LTM

```sql
CREATE TABLE ohm_memory.memories (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id      TEXT NOT NULL,
    user_id       TEXT,                   -- NULL = agent-level, not user-level
    memory_type   TEXT NOT NULL           -- 'semantic' | 'procedural' | 'episodic'
                  CHECK (memory_type IN ('semantic', 'procedural', 'episodic')),
    content       TEXT NOT NULL,          -- human-readable fact or rule
    embedding     vector(1536),           -- text-embedding-3-small output
    metadata      JSONB DEFAULT '{}',
    is_active     BOOLEAN DEFAULT TRUE,   -- soft-delete flag
    confidence    FLOAT DEFAULT 1.0,      -- 0-1; decremented on contradictions
    source        TEXT,                   -- 'feedback' | 'inference' | 'manual'
    created_at    TIMESTAMPTZ DEFAULT now(),
    updated_at    TIMESTAMPTZ DEFAULT now()
);

-- HNSW index for fast approximate nearest-neighbour search
CREATE INDEX idx_memories_embedding
    ON ohm_memory.memories USING hnsw (embedding vector_cosine_ops)
    WITH (m = 16, ef_construction = 64);

CREATE INDEX idx_memories_agent_type
    ON ohm_memory.memories (agent_id, memory_type, is_active);
```

#### 3.1.3 Procedural Rules — Priority Table

> **⚑ Ohm Design Decision**  
> Procedural memory is the most important memory type for agent consistency at Ohm. These rows define how agents should behave — e.g. `'classify X as Login Request'`, `'always include ticker in news summaries'`, `'pick these 5 fields from RFP text'`. Rules are versioned. New feedback creates a new version row; old rows are archived.

```sql
CREATE TABLE ohm_memory.procedural_rules (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id      TEXT NOT NULL,
    user_id       TEXT,                   -- NULL = global rule for that agent
    rule_key      TEXT NOT NULL,          -- stable key e.g. 'email_class_login'
    rule_text     TEXT NOT NULL,          -- the actual instruction sent to the LLM
    version       INTEGER NOT NULL DEFAULT 1,
    is_current    BOOLEAN DEFAULT TRUE,
    feedback_ref  UUID,                   -- FK to feedback table (nullable)
    approved_by   TEXT,                   -- human reviewer user_id
    approved_at   TIMESTAMPTZ,
    created_at    TIMESTAMPTZ DEFAULT now()
);

-- Only one current version per rule key per agent
CREATE UNIQUE INDEX idx_proc_rules_current
    ON ohm_memory.procedural_rules (agent_id, rule_key)
    WHERE is_current = TRUE;

CREATE INDEX idx_proc_rules_agent
    ON ohm_memory.procedural_rules (agent_id, user_id, is_current);
```

#### 3.1.4 Feedback — The Source of Procedural Memory

```sql
CREATE TABLE ohm_memory.feedback (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id        TEXT NOT NULL,
    session_id      TEXT,
    user_id         TEXT NOT NULL,         -- analyst who gave feedback
    memory_id       UUID REFERENCES ohm_memory.memories(id),
    feedback_type   TEXT NOT NULL          -- 'correction' | 'approval' | 'preference'
                    CHECK (feedback_type IN ('correction', 'approval', 'preference')),
    original_output TEXT,                  -- what the agent produced
    corrected_output TEXT,                 -- what the analyst wanted
    note            TEXT,                  -- free-text reason
    processed       BOOLEAN DEFAULT FALSE, -- has LangMem extracted a rule yet?
    created_at      TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_feedback_unprocessed
    ON ohm_memory.feedback (agent_id, processed, created_at)
    WHERE processed = FALSE;
```

### 3.2 Redis Schema (Production STM)

Redis uses a per-session sorted set for the sliding window. All keys are namespaced under `ohm:stm:` and carry a TTL.

```
# Key conventions
ohm:stm:{agent_id}:{session_id}:turns   -- Sorted set; score = Unix timestamp
ohm:stm:{agent_id}:{session_id}:meta    -- Hash; fields: user_id, created_at, token_budget

# Each member in the sorted set is a JSON blob:
{
  "role": "user",
  "content": "Please classify this email",
  "token_count": 12,
  "metadata": { "email_id": "msg-0042" }
}

# TTL: 3600 seconds (1 hour) for active sessions
# Sliding window: keep last N=20 turns via ZREMRANGEBYRANK 0 -(N+1)
```

---

## 4. Phase 1 — Foundation

> **Postgres LTM · Postgres-backed STM · Sliding Window**

Phase 1 establishes the memory substrate without Redis. All Ohm internal agents use Postgres for both STM (sliding window) and LTM. This minimises operational overhead while providing a fully auditable baseline.

### 4.1 STM: Sliding Window over PostgreSQL

#### Code Skeleton

```python
# stm_postgres.py
import asyncpg
from dataclasses import dataclass, field
from typing import Optional

@dataclass
class ConversationTurn:
    role: str
    content: str
    token_count: Optional[int] = None
    metadata: dict = field(default_factory=dict)

class PostgresSTM:
    """
    Short-term memory backed by PostgreSQL.
    Used for all internal Ohm agents.
    Implements a sliding window of the last N turns.
    """
    def __init__(self, pool: asyncpg.Pool, agent_id: str,
                 window_size: int = 20, token_budget: int = 8000):
        self.pool = pool
        self.agent_id = agent_id
        self.window_size = window_size
        self.token_budget = token_budget

    async def add_turn(self, session_id: str, turn: ConversationTurn) -> None:
        async with self.pool.acquire() as conn:
            await conn.execute(
                '''
                INSERT INTO ohm_memory.conversations
                    (agent_id, session_id, role, content, token_count, metadata)
                VALUES ($1, $2, $3, $4, $5, $6::jsonb)
                ''',
                self.agent_id, session_id,
                turn.role, turn.content,
                turn.token_count,
                json.dumps(turn.metadata),
            )

    async def get_window(self, session_id: str) -> list[ConversationTurn]:
        """Return last N turns ordered oldest-first (correct prompt order)."""
        async with self.pool.acquire() as conn:
            rows = await conn.fetch(
                '''
                SELECT role, content, token_count, metadata
                FROM (
                    SELECT role, content, token_count, metadata, created_at
                    FROM ohm_memory.conversations
                    WHERE agent_id = $1 AND session_id = $2
                    ORDER BY created_at DESC
                    LIMIT $3
                ) sub
                ORDER BY created_at ASC
                ''',
                self.agent_id, session_id, self.window_size,
            )
        return [ConversationTurn(**dict(r)) for r in rows]
```

#### Design Notes

```
# WHY subquery? We ORDER DESC to pick latest N, then re-order ASC to get
# chronological order for the prompt. The index idx_conv_session_time makes
# the inner ORDER BY DESC LIMIT N extremely fast.

# TOKEN BUDGET: Optionally enforce token_budget by accumulating token_count
# until you hit the limit — drop oldest turns beyond budget.
# This is more precise than window_size alone.

# Ohm agents that benefit most from this pattern:
#   email-classifier  — session = one email thread
#   news-summariser   — session = one article batch run
#   rfp-extractor     — session = one RFP document
```

### 4.2 LTM: Semantic Memory with pgvector

#### Code Skeleton

```python
# ltm_postgres.py
from openai import AsyncOpenAI
import asyncpg, json

class PostgresLTM:
    """Long-term memory: store and recall facts as vector embeddings."""

    def __init__(self, pool: asyncpg.Pool, agent_id: str):
        self.pool = pool
        self.agent_id = agent_id
        self.oai = AsyncOpenAI()

    async def _embed(self, text: str) -> list[float]:
        resp = await self.oai.embeddings.create(
            model="text-embedding-3-small", input=text
        )
        return resp.data[0].embedding

    async def store(self, content: str, memory_type: str = 'semantic',
                    user_id: str = None, metadata: dict = None) -> str:
        """Embed and persist a memory. Returns the new memory UUID."""
        embedding = await self._embed(content)
        async with self.pool.acquire() as conn:
            row = await conn.fetchrow(
                '''
                INSERT INTO ohm_memory.memories
                    (agent_id, user_id, memory_type, content, embedding, metadata)
                VALUES ($1, $2, $3, $4, $5::vector, $6::jsonb)
                RETURNING id
                ''',
                self.agent_id, user_id, memory_type,
                content, str(embedding), json.dumps(metadata or {}),
            )
        return str(row['id'])

    async def recall(self, query: str, top_k: int = 5,
                     memory_type: str = None) -> list[dict]:
        """Return top_k most semantically similar memories."""
        q_emb = await self._embed(query)
        type_filter = 'AND memory_type = $4' if memory_type else ''
        params = [self.agent_id, str(q_emb), top_k]
        if memory_type:
            params.append(memory_type)
        async with self.pool.acquire() as conn:
            rows = await conn.fetch(
                f'''
                SELECT id, content, memory_type, metadata,
                       1 - (embedding <=> $2::vector) AS similarity
                FROM ohm_memory.memories
                WHERE agent_id = $1
                  AND is_active = TRUE
                  {type_filter}
                ORDER BY embedding <=> $2::vector
                LIMIT $3
                ''',
                *params,
            )
        return [dict(r) for r in rows]
```

#### Design Notes

```
# Ohm use-case: recall memories for RFP classifier
#   query = 'extract contract value and delivery date from RFP'
#   top_k = 5, memory_type = 'procedural'
# The agent will get back the 5 most relevant procedural rules to include
# in its system prompt before processing the document.
```

---

## 5. Phase 2 — Procedural Memory

> **LangMem · Feedback Loop · Preference Extraction**

Phase 2 is the most strategically important phase for Ohm. It implements the **feedback → preference/rule extraction loop** using LangMem on top of the Postgres LTM established in Phase 1.

### 5.1 How Procedural Memory Works at Ohm

When an analyst corrects an agent's output, that feedback is logged to `ohm_memory.feedback`. A background LangMem job reads unprocessed feedback, calls an LLM to extract a structured rule or preference update, and upserts a new row in `ohm_memory.procedural_rules`. The rule is picked up by the agent's memory fusion layer on the next run.

> **📋 Ohm Procedural Memory Examples**
>
> **Agent:** `email-classifier`  
> **Feedback:** "This email from vendor X is a Login Request, not a Data Request"  
> **→ Rule:** "Emails mentioning password reset or access provisioning from vendor X should be classified as Login Request"
>
> **Agent:** `news-summariser`  
> **Feedback:** "Always include the stock ticker in the headline"  
> **→ Rule:** "Prepend the relevant ASX/NSE ticker in brackets at the start of every news summary headline"
>
> **Agent:** `rfp-extractor`  
> **Feedback:** "Pick contract value, delivery date, and technical requirements"  
> **→ Rule:** "Extract fields: contract_value, delivery_date, technical_requirements. Return as structured JSON matching schema v2."

### 5.2 LangMem Integration — Feedback Processor

#### Code Skeleton

```python
# procedural_memory.py
# Requires: pip install langmem
from langmem import AsyncClient as LangMemClient
import asyncpg, json

class ProceduralMemoryManager:
    """
    Reads unprocessed feedback and uses LangMem to extract
    procedural rules. Runs as a background job (e.g. cron every 5 min).
    """

    def __init__(self, pool: asyncpg.Pool, langmem_client: LangMemClient):
        self.pool = pool
        self.lm = langmem_client

    async def process_pending_feedback(self, agent_id: str) -> int:
        """Process all unprocessed feedback for an agent. Returns count processed."""
        async with self.pool.acquire() as conn:
            rows = await conn.fetch(
                '''
                SELECT id, user_id, feedback_type, original_output,
                       corrected_output, note
                FROM ohm_memory.feedback
                WHERE agent_id = $1 AND processed = FALSE
                ORDER BY created_at ASC
                LIMIT 50
                ''',
                agent_id,
            )

        processed = 0
        for row in rows:
            rule = await self._extract_rule(agent_id, dict(row))
            if rule:
                await self._upsert_rule(agent_id, row['user_id'], rule, row['id'])
            await self._mark_processed(row['id'])
            processed += 1
        return processed

    async def _extract_rule(self, agent_id: str, feedback: dict) -> dict | None:
        """Ask LangMem (LLM) to derive a procedural rule from feedback."""
        prompt = f"""
You are a memory curator for an AI agent at Ohm Analytics.
Agent: {agent_id}
Feedback type: {feedback['feedback_type']}
Original agent output: {feedback['original_output']}
Analyst correction: {feedback['corrected_output']}
Analyst note: {feedback['note'] or 'None'}

Derive a concise procedural rule or preference that the agent should
follow in future. Output JSON with keys: rule_key, rule_text.
rule_key must be snake_case, stable, and describe the behaviour.
If no clear rule can be derived, output: null
"""
        # LangMem handles the LLM call and response parsing
        result = await self.lm.extract_memory(prompt)
        return result  # dict with rule_key, rule_text OR None

    async def _upsert_rule(self, agent_id: str, user_id: str,
                           rule: dict, feedback_id: str) -> None:
        """Archive old version, insert new current version."""
        async with self.pool.acquire() as conn:
            async with conn.transaction():
                # Archive existing current rule for this key
                await conn.execute(
                    '''
                    UPDATE ohm_memory.procedural_rules
                    SET is_current = FALSE
                    WHERE agent_id = $1 AND rule_key = $2 AND is_current = TRUE
                    ''',
                    agent_id, rule['rule_key'],
                )
                # Get next version number
                ver = await conn.fetchval(
                    '''
                    SELECT COALESCE(MAX(version), 0) + 1
                    FROM ohm_memory.procedural_rules
                    WHERE agent_id = $1 AND rule_key = $2
                    ''',
                    agent_id, rule['rule_key'],
                )
                # Insert new version
                await conn.execute(
                    '''
                    INSERT INTO ohm_memory.procedural_rules
                        (agent_id, user_id, rule_key, rule_text, version,
                         is_current, feedback_ref)
                    VALUES ($1, $2, $3, $4, $5, TRUE, $6::uuid)
                    ''',
                    agent_id, user_id, rule['rule_key'],
                    rule['rule_text'], ver, feedback_id,
                )
```

#### Design Notes

```
# CONTRADICTION HANDLING: If a new rule contradicts an existing rule
# (same rule_key, different rule_text), both analyst and AI team leads
# should be notified. Set approved_by = NULL and approved_at = NULL on
# the new row to flag it for human review.

# CONFIDENCE DECAY: When a rule is superseded, decrement confidence on
# the old version in ohm_memory.memories if you stored it there.
# This helps semantic recall de-prioritise stale rules.
```

### 5.3 Loading Procedural Rules into Agent Context

#### Code Skeleton

```python
# rule_loader.py
async def load_procedural_rules(pool, agent_id: str,
                                 user_id: str = None) -> list[str]:
    """
    Fetch all current procedural rules for an agent.
    Rules are injected into the system prompt before each agent run.
    user_id-specific rules override global rules for the same rule_key.
    """
    async with pool.acquire() as conn:
        rows = await conn.fetch(
            '''
            SELECT rule_key, rule_text
            FROM ohm_memory.procedural_rules
            WHERE agent_id = $1
              AND is_current = TRUE
              AND (user_id IS NULL OR user_id = $2)
            ORDER BY
                -- User-specific rules take priority over global rules
                CASE WHEN user_id = $2 THEN 0 ELSE 1 END,
                created_at DESC
            ''',
            agent_id, user_id,
        )
    return [r['rule_text'] for r in rows]

def build_system_prompt(base_prompt: str, rules: list[str]) -> str:
    """Append procedural rules section to base system prompt."""
    if not rules:
        return base_prompt
    rules_block = '\n'.join(f'- {r}' for r in rules)
    return f"""{base_prompt}

## Procedural Rules (derived from analyst feedback — always follow these):
{rules_block}
"""
```

---

## 6. Phase 3 — Production STM with Redis

> **Redis Sliding Window · Semantic Caching · LangGraph Integration**

Phase 3 introduces Redis for high-volume, low-latency production scenarios. This applies when an Ohm agent is exposed externally or processes >100 sessions concurrently. Internal agents continue using the Postgres STM from Phase 1.

### 6.1 Redis STM Implementation

#### Code Skeleton

```python
# stm_redis.py
import redis.asyncio as redis
import json, time

WINDOW_SIZE = 20    # keep last N turns
SESSION_TTL = 3600  # seconds

class RedisSTM:
    """
    Production STM backed by Redis sorted sets.
    Score = Unix timestamp for ordered retrieval.
    Each session key auto-expires after SESSION_TTL seconds of inactivity.
    """

    def __init__(self, redis_client: redis.Redis, agent_id: str,
                 window_size: int = WINDOW_SIZE, ttl: int = SESSION_TTL):
        self.r = redis_client
        self.agent_id = agent_id
        self.window_size = window_size
        self.ttl = ttl

    def _key(self, session_id: str) -> str:
        return f'ohm:stm:{self.agent_id}:{session_id}:turns'

    async def add_turn(self, session_id: str, role: str,
                       content: str, metadata: dict = None) -> None:
        key = self._key(session_id)
        member = json.dumps({'role': role, 'content': content,
                             'metadata': metadata or {}})
        score = time.time()

        async with self.r.pipeline(transaction=True) as pipe:
            pipe.zadd(key, {member: score})
            # Trim to window: keep only the last window_size members
            pipe.zremrangebyrank(key, 0, -(self.window_size + 1))
            pipe.expire(key, self.ttl)
            await pipe.execute()

    async def get_window(self, session_id: str) -> list[dict]:
        """Return last N turns in chronological (ASC) order."""
        key = self._key(session_id)
        members = await self.r.zrange(key, 0, -1)
        return [json.loads(m) for m in members]

    async def clear_session(self, session_id: str) -> None:
        await self.r.delete(self._key(session_id))
```

#### Design Notes

```
# PIPELINE ATOMICITY: zadd + zremrangebyrank + expire run in one atomic
# pipeline. Without this, a crash between zadd and zremrangebyrank could
# cause unbounded growth of the sorted set.

# VALKEY: Drop-in replacement for Redis OSS. Swap redis.asyncio.Redis
# for valkey.asyncio.Valkey — API is identical.

# WHEN TO USE REDIS vs POSTGRES STM:
#   Redis:    External or high-concurrency agents, latency <50ms required
#   Postgres: Internal agents, audit requirement, already have Postgres conn
```

### 6.2 LangGraph Integration — Full Memory Node

#### Code Skeleton

```python
# langgraph_agent.py
from langgraph.graph import StateGraph, END
from typing import TypedDict, Annotated
import operator

# ── State definition ────────────────────────────────────────────────────────
class AgentState(TypedDict):
    session_id: str
    user_id: str
    input: str                          # current user input
    messages: Annotated[list, operator.add]  # accumulated messages
    stm_context: list                   # sliding window turns
    recalled_memories: list             # LTM semantic recall results
    procedural_rules: list[str]         # rules from procedural_rules table
    output: str

# ── Memory load node ─────────────────────────────────────────────────────────
async def memory_node(state: AgentState) -> AgentState:
    """
    Runs BEFORE the main agent node.
    1. Load STM sliding window
    2. Recall relevant LTM memories
    3. Load procedural rules
    """
    stm = get_stm(state['session_id'])  # Redis or Postgres depending on env
    ltm = get_ltm(state['session_id'])

    window    = await stm.get_window(state['session_id'])
    memories  = await ltm.recall(state['input'], top_k=5)
    rules     = await load_procedural_rules(pool, AGENT_ID, state['user_id'])

    return {
        **state,
        'stm_context': window,
        'recalled_memories': memories,
        'procedural_rules': rules,
    }

# ── Main agent node ──────────────────────────────────────────────────────────
async def agent_node(state: AgentState) -> AgentState:
    """Call the LLM with full memory-augmented context."""
    system = build_system_prompt(BASE_PROMPT, state['procedural_rules'])

    context_msgs = [
        {'role': t['role'], 'content': t['content']}
        for t in state['stm_context']
    ]
    if state['recalled_memories']:
        mem_text = '\n'.join(m['content'] for m in state['recalled_memories'])
        context_msgs.insert(0, {
            'role': 'system',
            'content': f'Relevant context from memory:\n{mem_text}',
        })

    response = await llm.chat(system=system,
                               messages=context_msgs + state['messages'])
    return {**state, 'output': response.content}

# ── Memory save node ─────────────────────────────────────────────────────────
async def memory_save_node(state: AgentState) -> AgentState:
    """Runs AFTER agent node. Persists input/output to STM and LTM."""
    stm = get_stm(state['session_id'])
    ltm = get_ltm(state['session_id'])

    await stm.add_turn(state['session_id'], 'user', state['input'])
    await stm.add_turn(state['session_id'], 'assistant', state['output'])

    # Store output in LTM as episodic memory
    await ltm.store(
        content=f"User: {state['input']}\nAgent: {state['output']}",
        memory_type='episodic',
        user_id=state['user_id'],
        metadata={'session_id': state['session_id']},
    )
    return state

# ── Graph assembly ────────────────────────────────────────────────────────────
def build_agent_graph() -> StateGraph:
    graph = StateGraph(AgentState)
    graph.add_node('memory_load', memory_node)
    graph.add_node('agent', agent_node)
    graph.add_node('memory_save', memory_save_node)

    graph.set_entry_point('memory_load')
    graph.add_edge('memory_load', 'agent')
    graph.add_edge('agent', 'memory_save')
    graph.add_edge('memory_save', END)
    return graph.compile()
```

#### Design Notes

```
# GRAPH PATTERN:
#   memory_load → agent → memory_save → END
#
# memory_load injects context; agent produces output; memory_save persists.
# For agents with tool use, add tool nodes between agent and memory_save.

# OHM-SPECIFIC ADAPTATION for email-classifier:
#   Replace agent_node body with classification logic.
#   recalled_memories carries past classifications for the same sender.
#   procedural_rules carry 'classify X as Login Request' rules.
#   The agent returns a structured JSON: { category, confidence, fields }
```

---

## 7. Ohm Agent Memory Patterns

These are memory-wiring skeletons to accelerate development — not complete agent implementations.

### 7.1 Email Classifier Agent

> **Agent:** `email-classifier`  
> **STM:** Postgres sliding window (session = email thread ID)  
> **LTM Procedural:** Rules like "emails from vendor X mentioning password = Login Request"  
> **LTM Semantic:** Past classifications for the same sender domain  
> **Feedback → Rule:** Analyst corrects a misclassification → new procedural rule

#### Code Skeleton

```python
# email_classifier_memory.py

EMAIL_AGENT_ID = 'email-classifier'

EMAIL_CATEGORIES = ['Data Request', 'Login Request', 'RFP']

EMAIL_BASE_PROMPT = '''
You are an email classifier for Ohm Analytics.
Classify the provided email into exactly one category:
- Data Request: requesting data sets, reports, or analysis
- Login Request: access provisioning, password reset, credentials
- RFP: request for proposal, vendor evaluation

Return JSON: { 'category': '...', 'confidence': 0.0-1.0,
               'key_signals': ['signal1', 'signal2'] }
'''

async def classify_email(email_id: str, sender: str,
                          subject: str, body: str,
                          analyst_id: str = None) -> dict:
    session_id = f'email:{email_id}'

    # Load procedural rules (analyst corrections become rules here)
    rules = await load_procedural_rules(pool, EMAIL_AGENT_ID, analyst_id)

    # Recall past classifications for this sender domain
    sender_domain = sender.split('@')[-1]
    past_clf = await ltm.recall(
        f'email classification from {sender_domain}',
        top_k=3, memory_type='episodic'
    )

    state = AgentState(
        session_id=session_id,
        user_id=analyst_id,
        input=f'Subject: {subject}\n\n{body}',
        messages=[{'role': 'user',
                   'content': f'Subject: {subject}\n\n{body}'}],
        procedural_rules=rules,
        recalled_memories=past_clf,
        stm_context=[],
        output='',
    )
    result_state = await agent_graph.ainvoke(state)
    return json.loads(result_state['output'])

async def record_correction(email_id: str, analyst_id: str,
                             original: str, corrected: str,
                             note: str = None) -> None:
    """Log an analyst correction — triggers procedural rule extraction."""
    async with pool.acquire() as conn:
        await conn.execute(
            '''
            INSERT INTO ohm_memory.feedback
                (agent_id, session_id, user_id, feedback_type,
                 original_output, corrected_output, note)
            VALUES ($1, $2, $3, 'correction', $4, $5, $6)
            ''',
            EMAIL_AGENT_ID, f'email:{email_id}', analyst_id,
            original, corrected, note,
        )
    # The ProceduralMemoryManager background job picks this up next run
```

### 7.2 News Summariser Agent

#### Code Skeleton

```python
# news_summariser_memory.py

NEWS_AGENT_ID = 'news-summariser'

NEWS_BASE_PROMPT = '''
You are a financial news summariser for Ohm Analytics.
Produce a concise summary of the article.
Always include: ticker symbol (if applicable), key event,
market implication, and a one-line headline.
Output JSON: { headline, ticker, summary, implication }
'''

async def summarise_article(article_url: str, body: str,
                             analyst_id: str = None) -> dict:
    session_id = f'news:{hash(article_url)}'

    # Procedural rules may say: 'always include ASX ticker',
    # 'limit summary to 3 sentences for energy sector' etc.
    rules = await load_procedural_rules(pool, NEWS_AGENT_ID, analyst_id)

    # Recall past summaries for same company / ticker
    past = await ltm.recall(body[:200], top_k=3, memory_type='episodic')

    state = AgentState(
        session_id=session_id,
        user_id=analyst_id or 'system',
        input=body,
        messages=[{'role': 'user', 'content': body}],
        procedural_rules=rules,
        recalled_memories=past,
        stm_context=[],
        output='',
    )
    result = await agent_graph.ainvoke(state)
    return json.loads(result['output'])
```

### 7.3 RFP Extractor Agent

#### Code Skeleton

```python
# rfp_extractor_memory.py

RFP_AGENT_ID = 'rfp-extractor'

RFP_BASE_PROMPT = '''
You are an RFP data extraction agent for Ohm Analytics.
Extract structured fields from the RFP document provided.
Return JSON conforming to the active schema (see procedural rules).
If a field is absent, set its value to null.
'''

# Default extraction schema — procedural rules can override fields
DEFAULT_RFP_SCHEMA = [
    'client_name', 'contract_value', 'delivery_date',
    'technical_requirements', 'evaluation_criteria', 'submission_deadline',
]

async def extract_rfp(rfp_id: str, document_text: str,
                       analyst_id: str = None) -> dict:
    session_id = f'rfp:{rfp_id}'

    # Procedural rules may override which fields to extract
    rules = await load_procedural_rules(pool, RFP_AGENT_ID, analyst_id)

    # Recall how similar RFPs were handled
    past = await ltm.recall(
        document_text[:300], top_k=3, memory_type='episodic'
    )

    state = AgentState(
        session_id=session_id,
        user_id=analyst_id or 'system',
        input=document_text,
        messages=[{'role': 'user', 'content': document_text}],
        procedural_rules=rules,
        recalled_memories=past,
        stm_context=[],
        output='',
    )
    result = await agent_graph.ainvoke(state)
    return json.loads(result['output'])
```

---

## 8. Operations & Governance

### 8.1 Memory Pruning Policy

| Memory Type | Retention | Action at Expiry |
|---|---|---|
| Episodic (conversations) | 90 days | Soft-delete (`is_active=FALSE`); move to cold storage table |
| Semantic | Permanent | Manual soft-delete only; surfaced in quarterly memory audits |
| Procedural | Permanent (versioned) | Old versions archived (`is_current=FALSE`); never deleted |
| Redis STM keys | TTL 1 hour | Automatic eviction by Redis; session summarised to LTM before expiry if needed |

### 8.2 Contradiction Handling Flow

When a new feedback row contradicts an existing procedural rule (same `rule_key`, conflicting `rule_text`):

1. New feedback row inserted into `ohm_memory.feedback` with `processed=FALSE`.
2. `ProceduralMemoryManager` detects same `rule_key` exists with different `rule_text`.
3. New rule row inserted with `is_current=TRUE` but `approved_by=NULL` (pending approval).
4. Notification sent to AI Automation Team lead for human-in-loop review.
5. Team lead approves: `approved_by` and `approved_at` filled. Old version remains archived.
6. Agents only load rules where `is_current=TRUE`. Pending rules are excluded until approved.

### 8.3 Risk Register

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Memory pruning at scale (embeddings table grows large) | Medium | High | Partition `ohm_memory.memories` by `created_at`. Use `pg_partman`. Run VACUUM weekly. |
| Contradicting procedural rules | Medium | High | Human-in-loop approval gate; timestamping; version history. |
| Vector search cost (HNSW on large table) | Medium | Medium | Limit `top_k`; add WHERE filters before ANN; use IVFFlat for > 1M rows. |
| Feedback not processed (job failure) | Low | Medium | Dead-letter queue; alert on feedback rows older than 1 hour with `processed=FALSE`. |
| Redis key eviction before LTM write | Low | Medium | Write to LTM before responding; Redis is cache, not primary store. |
| Governance drift (rules not audited) | Medium | Medium | Quarterly memory audit: surface all `is_current=TRUE` rules for human review. |

### 8.4 Environment Configuration

```env
# .env — Ohm Agent Memory System

# PostgreSQL (LTM + Internal STM)
POSTGRES_DSN=postgresql+asyncpg://ohm_user:***@db.ohm.internal:5432/ohm_db
POSTGRES_POOL_MIN=2
POSTGRES_POOL_MAX=10

# Redis (Production STM only)
REDIS_URL=redis://redis.ohm.internal:6379/0
REDIS_STM_TTL=3600
REDIS_STM_WINDOW=20

# Embeddings
OPENAI_API_KEY=sk-***
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIMS=1536

# LangMem
LANGMEM_API_KEY=lm-***

# Memory behaviour flags
USE_REDIS_STM=false          # true for production/external agents only
PROCEDURAL_MEMORY_JOB_INTERVAL=300  # seconds between feedback processing runs
EPISODIC_RETENTION_DAYS=90
```

---

## 9. Dependencies & Migration

### 9.1 Python Dependencies

```txt
# requirements.txt — Agent Memory System
langgraph>=0.2.0
langmem>=0.1.0
asyncpg>=0.29.0
redis[asyncio]>=5.0.0       # or valkey[asyncio]>=6.0.0
openai>=1.30.0
pgvector>=0.3.0             # asyncpg vector type support
pydantic>=2.0.0
python-dotenv>=1.0.0
```

### 9.2 Migration Runbook (Phase 1 → 3)

| Step | Action | Command / Note |
|---|---|---|
| 1 | Enable extensions | `CREATE EXTENSION vector; CREATE EXTENSION pg_trgm;` |
| 2 | Create schema | Run schema DDL from Section 3.1 in order |
| 3 | Seed agent IDs | INSERT agent configs into a config table (optional) |
| 4 | Deploy Phase 1 | Postgres STM + LTM; no Redis |
| 5 | Collect feedback | Run agents; analysts submit corrections via feedback API |
| 6 | Deploy Phase 2 | Enable `ProceduralMemoryManager` cron job |
| 7 | Monitor rules | `SELECT * FROM procedural_rules WHERE approved_by IS NULL` |
| 8 | Deploy Phase 3 (if needed) | Set `USE_REDIS_STM=true`; provision Redis; test failover |

### 9.3 Useful Queries

```sql
-- All active procedural rules for email-classifier
SELECT rule_key, rule_text, version, approved_by
FROM ohm_memory.procedural_rules
WHERE agent_id = 'email-classifier' AND is_current = TRUE
ORDER BY created_at DESC;

-- Unprocessed feedback older than 30 min (job health check)
SELECT COUNT(*) AS backlog
FROM ohm_memory.feedback
WHERE processed = FALSE
  AND created_at < now() - interval '30 minutes';

-- Sliding window for a session (last 10 turns)
SELECT role, LEFT(content, 80) AS preview, created_at
FROM ohm_memory.conversations
WHERE session_id = 'email:msg-0042'
ORDER BY created_at DESC
LIMIT 10;

-- Memory table size (monitor growth)
SELECT pg_size_pretty(pg_total_relation_size('ohm_memory.memories'));
```

---

*Ohm Analytics — AI Automation Team · March 2026*