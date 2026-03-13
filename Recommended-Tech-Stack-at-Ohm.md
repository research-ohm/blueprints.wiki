Added: 3/13/2026 | By: Viraj

Agentic Stack 

Databases & Storage

Postgres + pgvector

* Purpose: Persistent memory + semantic retrieval.
* Advantages:
* pgvector enables efficient similarity search over embeddings.
* Postgres provides structured, auditable storage for long-term memory.
* Hybrid queries (structured + semantic) possible across Policy and VPP tables.

Redis (Production / client Facing agents only)

* Purpose: Short-term memory + caching.
* Advantages:
* Ultra-fast in-memory store for chat turns.
* TTL support for ephemeral memory.
* Stores compressed session summaries to keep context lean.



ORCHESTRATION

LangGraph

* Purpose: Agent orchestration + dynamic routing.
* Advantages:
* Graph-based design makes agent flows modular and auditable.
* Supports multi-node workflows (router → retriever → summarizer).
* Easy to extend with new tools or memory modules.

Memory Management

LangMem

* Purpose: Fusion of short-term and long-term memory.
* Advantages:
* Summarizes and prunes past interactions to prevent context overflow.
* Deferred persistence into Postgres for durable memory.
* Provides structured hooks for STM ↔ LTM transitions.



Obeservability

LangSmith

* Purpose: Experiment tracking, debugging, and monitoring.
* Advantages:
* Provides detailed traces of agent runs (router decisions, retrieval calls, summarization).
* Enables evaluation of agent performance with metrics and feedback loops.
* Helps debug routing errors or memory misalignment.
* Audit-friendly logs for compliance and reproducibility.


Vector Database

Pinecone

* Purpose: Cloud-native vector database for large-scale semantic search.
* Advantages:
* Optimized for storing and querying billions of embeddings with low latency.
* Fully managed infrastructure → no need to handle scaling or sharding manually.
* Integrates seamlessly with OpenAI embeddings, making it a natural fit when using OpenAI as the LLM.
* Provides high availability and fault tolerance for production workloads.

OpenAI Embedding Models

* Purpose: Generate embeddings for semantic search and retrieval.
* Advantages:
* Same provider as the LLM → ensures embedding space is aligned with the model’s reasoning.
* High-quality embeddings capture semantic meaning beyond keyword matching.
* Regularly updated and optimized by OpenAI, reducing maintenance overhead.
* Simplifies architecture by keeping both embeddings and LLM inference within the same ecosystem.



Graph Database

Neo4j

* Purpose: Graph-based storage and reasoning for relationships.
* Advantages:
* Ideal for modeling complex relationships (e.g., Quarterly Reports).
* Enables graph queries (Cypher) to uncover patterns and connections not visible in tabular/vector data.
* Complements vector search by adding relational context → hybrid RAG (semantic + graph).
* Strong visualization and analytics ecosystem for exploring knowledge graphs.

