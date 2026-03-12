# HLD

![hld_memory](https://github.com/user-attachments/assets/8ca50d4f-3e1c-4583-9879-9206276bc15c)

<img width="1373" height="927" alt="Viraj" src="https://github.com/user-attachments/assets/b9948756-9462-4d89-91fa-e3fa8571cef2" />


**Project:** Age
![hld_new](https://github.com/user-attachments/assets/9c28abdd-e6e9-4e6e-919c-5064d95344d4)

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

