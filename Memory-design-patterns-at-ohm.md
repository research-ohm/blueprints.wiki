# HLD

![hld_memory](https://github.com/user-attachments/assets/8ca50d4f-3e1c-4583-9879-9206276bc15c)

Project: Agent Memory System v1.0
Objective: 
Agents need both short-term and long-term memory to deliver coherent, context-aware responses. STM provides fast recall of recent context; LTM ensures durable, auditable knowledge.

Goals: scalable memory, auditability, semantic search, balance speed + durability.

Stakeholders
Owners: AI Automation Team
Affected: All Agents across Ohm
System Context
User input → STM cache → LTM database (deferred) → Fusion layer → Output → Logs back to STM/LTM.

Components
- STM: Redis/Valkey, TTL cache for recent turns 
- Use Redis cache/ semantic caching only when low latency is required or high volume of redundant queries
- use summarization to control cache bloating
- For internal agent - Sliding window over postgres conversation log might suffice
- LTM: Postgres + PGVector, durable facts + semantic search
- Procedural memory is priority



Risks / Open Questions
Memory pruning at scale
Governance for fact updates across teams
contradicting updates by user in procedural memory - use time stamping - human in loop
Vector search cost optimization


Revision History
2026-03-12 | Viraj | Initial draft
