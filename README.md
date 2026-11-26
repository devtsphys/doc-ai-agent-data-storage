# AI Agent Data Storage – Reference Card & Cheat Sheet

> Scope: how AI agents persist, retrieve, update and forget information (memory, knowledge, state, logs).
> Covers structures, commands, processes, functions, sample code, best practices, use cases, and tools (Mem0, LangMem, Memary, Graphiti, Supermemory).
> Note: library APIs evolve fast. Code is illustrative and based on documented patterns; always verify against the current docs/version.

---

## Table of Contents
1. [Big Picture](#1-big-picture)
2. [Memory Taxonomy](#2-memory-taxonomy)
3. [Storage Backends & Data Structures](#3-storage-backends--data-structures)
4. [Core Data Elements (Schemas)](#4-core-data-elements-schemas)
5. [The Memory Lifecycle (Processes)](#5-the-memory-lifecycle-processes)
6. [Function / Command Reference (generic API)](#6-function--command-reference-generic-api)
7. [Query & Command Cheat Sheets (SQL, Redis, Vector, Cypher)](#7-query--command-cheat-sheets)
8. [Retrieval Strategies](#8-retrieval-strategies)
9. [Sample Project: Minimal Memory Layer From Scratch](#9-sample-project-minimal-memory-layer-from-scratch)
10. [Tool Deep Dives](#10-tool-deep-dives)
    - Mem0 · LangMem · Memary · Graphiti · Supermemory · Others
11. [Tool Comparison & Decision Guide](#11-tool-comparison--decision-guide)
12. [Best Practices](#12-best-practices)
13. [Use Cases & Patterns](#13-use-cases--patterns)
14. [Evaluation & Benchmarks](#14-evaluation--benchmarks)
15. [Security, Privacy, Compliance](#15-security-privacy-compliance)
16. [Anti-Patterns & Troubleshooting](#16-anti-patterns--troubleshooting)
17. [Glossary](#17-glossary)
18. [One-Page Quick Card](#18-one-page-quick-card)

---

## 1. Big Picture

An LLM is stateless. Everything an agent "remembers" is data that is **stored outside the model** and **re-injected into the context window** (or into tools) at the right time.

```
        ┌───────────────────────────────────────────────┐
        │                  AGENT LOOP                   │
User ─▶ │ perceive → retrieve memory → reason → act →   │ ─▶ Response
        │          ▲                       │            │
        │          │                       ▼            │
        │      MEMORY LAYER  ◀── extract / consolidate  │
        └──────────┬────────────────────────────────────┘
                   │
   ┌───────────────┼──────────────────────────────┐
   ▼               ▼              ▼               ▼
Short-term     Vector store   Graph / temporal   Relational/KV
(context,      (semantic      KG (entities,      (profiles, state,
 buffer)        similarity)    relations)         logs, checkpoints)
```

**Three fundamental questions for every design**
| Question | Options |
|---|---|
| WHAT to store? | raw messages, summaries, extracted facts, entities/relations, procedures/prompts, tool results, state |
| WHERE to store? | context window, KV, SQL, vector DB, graph DB, file/object store, hybrid |
| WHEN to read/write? | hot path (synchronous, per turn) vs. background (async, after conversation) |

---

## 2. Memory Taxonomy

### 2.1 By duration
| Type | Scope | Typical storage | Example |
|---|---|---|---|
| **Working / short-term** | current turn/session | context window, message buffer, state object | last 10 messages, scratchpad |
| **Long-term** | across sessions | vector DB, graph DB, SQL | "User is vegetarian" |

### 2.2 By cognitive function (CoALA-style)
| Type | Meaning | Stored as | Example |
|---|---|---|---|
| **Semantic** | facts & knowledge | facts, triples, profile docs | "Alice works at ACME" |
| **Episodic** | past experiences/events | timestamped episodes, summaries, few-shot traces | "Last Tuesday deploy failed due to X" |
| **Procedural** | how to do things | system prompts, rules, tool recipes, skills/code | "Always answer in bullet points" |
| **Associative / relational** | links between things | knowledge graph edges | `(Alice)-[MANAGES]->(Bob)` |

### 2.3 By scope / ownership (namespacing)
| Scope | Key | Use |
|---|---|---|
| User | `user_id` | personal preferences |
| Agent | `agent_id` | agent-specific learned behavior |
| Session / run | `session_id` / `run_id` / `thread_id` | conversation state |
| Org / team | `org_id` / `app_id` | shared company knowledge |

### 2.4 By write path
- **Hot path (explicit):** agent calls a tool `save_memory(...)` during the conversation. Immediate, transparent, adds latency/tokens.
- **Background (implicit):** a separate process extracts/consolidates after or between turns. Cheaper at response time, eventually consistent.

---

## 3. Storage Backends & Data Structures

| Backend | Structure | Strengths | Weaknesses | Typical products |
|---|---|---|---|---|
| **In-context buffer** | list of messages | zero infra | token limit | `ConversationBufferMemory`, state `messages` |
| **Key-Value** | key → blob/JSON | O(1), simple, TTL | no semantic search | Redis, DynamoDB, LangGraph `BaseStore` |
| **Relational (SQL)** | tables, rows, FKs | ACID, filters, joins, audit | weak semantic search (unless pgvector) | PostgreSQL, SQLite, MySQL |
| **Document** | JSON docs | flexible schema | consistency varies | MongoDB, Firestore |
| **Vector DB** | embedding + payload | semantic similarity (ANN) | opaque, no relations, drift | Qdrant, Pinecone, Weaviate, Milvus, Chroma, pgvector, FAISS |
| **Graph DB** | nodes + edges + properties | multi-hop, relations, provenance | schema/ops overhead | Neo4j, FalkorDB, Kuzu, Neptune, Memgraph |
| **Temporal KG** | graph + validity intervals | "what was true when" | complexity | Graphiti/Zep |
| **Full-text** | inverted index | exact/keyword, BM25 | no semantics | Elasticsearch, OpenSearch, SQLite FTS5 |
| **Object/File store** | files, blobs | cheap, large artifacts | no query | S3, GCS, local FS (markdown memory files) |
| **Checkpoint store** | serialized graph state | resume/replay/time travel | not for knowledge | LangGraph checkpointers (SQLite/Postgres/Redis) |

### 3.1 ANN index types (vector)
| Index | Idea | Trade-off |
|---|---|---|
| Flat / brute force | compare all | exact, slow at scale |
| HNSW | layered proximity graph | fast, high recall, RAM-heavy |
| IVF / IVF-PQ | clusters (+ quantization) | memory-efficient, tune `nprobe` |
| DiskANN | SSD-based graph | huge corpora |

### 3.2 Distance metrics
`cosine` (most text embeddings, normalized), `dot product` (when magnitudes matter), `L2/euclidean`.

### 3.3 Hybrid storage (recommended default for serious agents)
```
Postgres (+pgvector)  → source of truth: users, memories, metadata, audit
Vector index          → semantic recall
Graph (optional)      → entities/relations, temporal reasoning
Redis                 → cache, session state, rate limits, TTL scratch
Object store          → raw transcripts, documents, attachments
```

---

## 4. Core Data Elements (Schemas)

### 4.1 Message
```json
{"role": "user|assistant|system|tool", "content": "...", "ts": "2026-11-25T10:00:00Z", "meta": {}}
```

### 4.2 Memory record (canonical)
```json
{
  "id": "mem_01H...",
  "user_id": "alice",
  "agent_id": "support-bot",
  "run_id": "sess_42",
  "type": "semantic|episodic|procedural",
  "content": "Prefers vegetarian restaurants",
  "embedding": [0.012, -0.44, "..."],
  "metadata": {"category": "food", "source": "chat", "confidence": 0.86},
  "importance": 0.7,
  "created_at": "...",
  "updated_at": "...",
  "last_accessed_at": "...",
  "access_count": 3,
  "valid_from": "...",
  "valid_to": null,
  "ttl": null,
  "version": 2,
  "supersedes": "mem_00...",
  "status": "active|archived|deleted"
}
```

### 4.3 Entity & relation (graph)
```json
{"entity": {"id": "e1", "name": "Alice", "type": "Person", "summary": "...", "attrs": {}}}
{"edge": {"src": "e1", "rel": "WORKS_AT", "dst": "e2", "fact": "Alice works at ACME",
          "valid_at": "2024-01-01", "invalid_at": null, "created_at": "...", "expired_at": null,
          "episodes": ["ep1", "ep7"]}}
```

### 4.4 Episode (raw event for ingestion)
```json
{"name": "chat_2026-11-25", "body": "<message/json/text>", "source": "message|json|text",
 "reference_time": "2026-11-25T10:00:00Z", "group_id": "alice"}
```

### 4.5 Procedural memory (prompt/rule)
```json
{"name": "tone_guidelines", "prompt": "Respond concisely...", "version": 5, "score": 0.81, "updated_at": "..."}
```

### 4.6 Agent state / checkpoint
```json
{"thread_id": "t1", "checkpoint_id": "c9", "step": 12, "state": {"messages": [], "plan": [], "scratch": {}},
 "next": ["tool_node"], "metadata": {}}
```

### 4.7 Operation log (audit)
```json
{"op": "ADD|UPDATE|DELETE|NONE", "memory_id": "...", "old": "...", "new": "...", "actor": "llm|user|system", "ts": "..."}
```

### 4.8 SQL reference schema (Postgres + pgvector)
```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE memories (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id       TEXT NOT NULL,
  agent_id      TEXT,
  run_id        TEXT,
  type          TEXT CHECK (type IN ('semantic','episodic','procedural')),
  content       TEXT NOT NULL,
  embedding     VECTOR(1536),
  metadata      JSONB DEFAULT '{}',
  importance    REAL DEFAULT 0.5,
  status        TEXT DEFAULT 'active',
  created_at    TIMESTAMPTZ DEFAULT now(),
  updated_at    TIMESTAMPTZ DEFAULT now(),
  last_accessed TIMESTAMPTZ,
  access_count  INT DEFAULT 0,
  valid_from    TIMESTAMPTZ DEFAULT now(),
  valid_to      TIMESTAMPTZ,
  supersedes    UUID REFERENCES memories(id)
);

CREATE INDEX ON memories USING hnsw (embedding vector_cosine_ops);
CREATE INDEX ON memories (user_id, status);
CREATE INDEX ON memories USING gin (metadata);

CREATE TABLE memory_history (
  id BIGSERIAL PRIMARY KEY, memory_id UUID, op TEXT, old_content TEXT, new_content TEXT,
  actor TEXT, ts TIMESTAMPTZ DEFAULT now()
);
```

---

## 5. The Memory Lifecycle (Processes)

```
 ┌────────┐  ┌─────────┐  ┌───────────┐  ┌─────────┐  ┌────────┐  ┌───────────┐  ┌────────┐
 │ CAPTURE│→ │ EXTRACT │→ │ RECONCILE │→ │  STORE  │→ │RETRIEVE│→ │  INJECT   │→ │ MAINTAIN│
 │ (input)│  │ (LLM)   │  │ (dedupe/  │  │ (index) │  │ (rank) │  │ (prompt/  │  │(decay,  │
 └────────┘  └─────────┘  │ conflict) │  └─────────┘  └────────┘  │  tools)   │  │ forget) │
                          └───────────┘                            └───────────┘  └────────┘
```

| Stage | What happens | Key decisions |
|---|---|---|
| **1. Capture** | collect messages, tool outputs, docs, events | what counts as memory-worthy? PII filter |
| **2. Extract** | LLM turns raw text into atomic facts / entities / relations | extraction prompt, schema, language, granularity |
| **3. Reconcile** | compare to existing memories → **ADD / UPDATE / DELETE / NOOP** (Mem0 pattern) or invalidate edges (Graphiti pattern) | similarity threshold, conflict policy, recency vs. confidence |
| **4. Store** | embed + write to vector/graph/SQL; attach metadata, timestamps | embedding model, dimension, namespace |
| **5. Retrieve** | query → embed → ANN/BM25/graph search → rerank | top-k, filters, hybrid, recency/importance weighting |
| **6. Inject** | format memories into system/user prompt or expose as tool | token budget, ordering, citation |
| **7. Maintain** | consolidate, summarize, decay, archive, delete, re-embed | schedules, TTLs, GDPR deletion |

### 5.1 Reconcile decision table
| Situation | Action |
|---|---|
| new fact, no similar memory | **ADD** |
| same fact, new details | **UPDATE** (merge) |
| contradicts older fact | **UPDATE/replace** or **invalidate** old (temporal: set `invalid_at`) |
| user says "forget X" | **DELETE** |
| duplicate/irrelevant | **NOOP** |

### 5.2 Scoring formula (generative-agents style)
```
score = α·recency + β·importance + γ·relevance
recency   = decay^(hours_since_last_access)       # e.g., decay = 0.995
relevance = cosine(query_emb, memory_emb)
importance= LLM-rated 1–10, normalized
```

### 5.3 Consolidation ("sleep") jobs
- Merge near-duplicates (cosine > 0.92).
- Summarize episodes → semantic facts.
- Roll up long threads into running summary.
- Promote repeated patterns → procedural rules.
- Archive low-score/old memories.


---

## 6. Function / Command Reference (generic API)

A tool-agnostic memory interface. Most libraries map onto these verbs.

| Function | Purpose | Typical params | Returns |
|---|---|---|---|
| `add(messages/text, scope, metadata)` | extract + store memories | `user_id`, `agent_id`, `run_id`, `metadata`, `infer` | created/updated ids, events |
| `search(query, scope, filters, limit)` | semantic/hybrid retrieval | `top_k`, `threshold`, `filters`, `rerank` | ranked memories + scores |
| `get(id)` | fetch one | `id` | record |
| `get_all(scope, filters)` | list | pagination | records |
| `update(id, data)` | modify text/metadata | `id`, `data` | record |
| `delete(id)` | remove one | `id` | ack |
| `delete_all(scope)` | wipe a scope (GDPR) | `user_id` | ack |
| `history(id)` | audit trail of changes | `id` | list of ops |
| `reset()` | drop everything (dev only) | – | – |
| `summarize(scope)` | compress | window | summary |
| `consolidate()` | dedupe/merge/decay | thresholds | stats |
| `forget(policy)` | TTL/decay-based eviction | `ttl`, `min_score` | count |
| `export(scope)` | portability | format | file |

### 6.1 Agent-facing memory tools (hot path)
```python
@tool
def save_memory(fact: str, category: str = "general") -> str:
    """Store a durable fact about the user. Use only for stable, useful info."""

@tool
def search_memory(query: str, k: int = 5) -> list[str]:
    """Look up relevant stored facts before answering personal questions."""

@tool
def update_memory(memory_id: str, new_text: str) -> str: ...

@tool
def forget_memory(memory_id: str) -> str: ...
```

### 6.2 Prompt-level building blocks
**Extraction prompt (skeleton)**
```
You extract durable facts from a conversation.
Return JSON: {"facts": [{"text": str, "category": str, "confidence": 0-1}]}
Rules: atomic, third person or neutral, no ephemeral chatter, no secrets (passwords/keys),
include dates as absolute (ISO), skip if nothing worth saving.
```
**Reconcile prompt (skeleton)**
```
Existing memories: {existing}
New facts: {new}
For each new fact output one of: ADD | UPDATE(id, merged_text) | DELETE(id) | NONE.
Prefer UPDATE over ADD for same subject. On contradiction, newer wins unless confidence is lower.
```
**Injection template**
```
## What you know about the user (may be outdated; verify if critical)
- {memory_1} (saved {date})
- {memory_2} (saved {date})
```

---

## 7. Query & Command Cheat Sheets

### 7.1 SQL / pgvector
```sql
-- semantic search (cosine distance; lower = closer)
SELECT id, content, 1 - (embedding <=> $1) AS score
FROM memories
WHERE user_id = $2 AND status = 'active'
ORDER BY embedding <=> $1
LIMIT 5;

-- operators: <=> cosine | <-> L2 | <#> negative inner product
-- hybrid filter by metadata
... AND metadata @> '{"category":"food"}'

-- soft delete / supersede
UPDATE memories SET status='archived', valid_to=now() WHERE id=$1;

-- time decay in ranking
ORDER BY (1 - (embedding <=> $1)) * exp(-extract(epoch from now()-last_accessed)/86400/30) DESC
```
Full-text: `to_tsvector('english', content) @@ plainto_tsquery('english', $q)`; combine with vector via Reciprocal Rank Fusion.

### 7.2 SQLite
```sql
CREATE VIRTUAL TABLE mem_fts USING fts5(content, user_id UNINDEXED);
SELECT * FROM mem_fts WHERE mem_fts MATCH 'vegetarian' AND user_id='alice' ORDER BY rank LIMIT 5;
```

### 7.3 Redis
```
SET  user:alice:profile '{"lang":"en"}' EX 86400     # with TTL
HSET mem:123 text "Likes jazz" user alice ts 1732530000
HGETALL mem:123
LPUSH chat:sess42 '{"role":"user","content":"hi"}'   # message buffer
LRANGE chat:sess42 0 19
LTRIM chat:sess42 0 99                                # cap size
EXPIRE chat:sess42 3600
# RediSearch vector:
FT.CREATE idx ON HASH PREFIX 1 mem: SCHEMA text TEXT user TAG emb VECTOR HNSW 6 TYPE FLOAT32 DIM 1536 DISTANCE_METRIC COSINE
FT.SEARCH idx "(@user:{alice})=>[KNN 5 @emb $vec AS score]" PARAMS 2 vec <bytes> SORTBY score DIALECT 2
```

### 7.4 Qdrant (Python)
```python
from qdrant_client import QdrantClient, models as m
c = QdrantClient(":memory:")
c.create_collection("mem", vectors_config=m.VectorParams(size=1536, distance=m.Distance.COSINE))
c.upsert("mem", points=[m.PointStruct(id=1, vector=vec, payload={"user":"alice","text":"likes jazz"})])
hits = c.query_points("mem", query=qvec, limit=5,
        query_filter=m.Filter(must=[m.FieldCondition(key="user", match=m.MatchValue(value="alice"))])).points
c.delete("mem", points_selector=m.PointIdsList(points=[1]))
```

### 7.5 Chroma
```python
import chromadb
col = chromadb.PersistentClient("./db").get_or_create_collection("mem")
col.add(ids=["1"], documents=["likes jazz"], metadatas=[{"user":"alice"}])
col.query(query_texts=["music taste"], n_results=3, where={"user":"alice"})
col.update(ids=["1"], documents=["loves jazz and blues"]); col.delete(ids=["1"])
```

### 7.6 Cypher (Neo4j / FalkorDB-style)
```cypher
// upsert entities + relation with temporal validity
MERGE (a:Entity {name:'Alice'}) MERGE (b:Entity {name:'ACME'})
MERGE (a)-[r:WORKS_AT]->(b)
  ON CREATE SET r.valid_at = datetime(), r.created_at = datetime()

// retrieve neighborhood (multi-hop)
MATCH (a:Entity {name:'Alice'})-[r*1..2]-(x) RETURN a, r, x LIMIT 50

// invalidate outdated fact
MATCH (:Entity {name:'Alice'})-[r:WORKS_AT]->(:Entity {name:'OldCo'})
SET r.invalid_at = datetime()

// vector index (Neo4j 5.x)
CREATE VECTOR INDEX entity_emb FOR (n:Entity) ON n.embedding
OPTIONS {indexConfig: {`vector.dimensions`:1536, `vector.similarity_function`:'cosine'}}
```

### 7.7 LangGraph store & checkpoints
```python
from langgraph.store.memory import InMemoryStore
store = InMemoryStore(index={"embed": "openai:text-embedding-3-small", "dims": 1536})
ns = ("memories", "alice")
store.put(ns, "k1", {"text": "likes jazz"})          # write
store.get(ns, "k1")                                   # read
store.search(ns, query="music", limit=3)              # semantic search
store.delete(ns, "k1")                                # delete
store.list_namespaces(prefix=("memories",))

from langgraph.checkpoint.memory import MemorySaver   # short-term state per thread_id
graph = builder.compile(checkpointer=MemorySaver(), store=store)
graph.invoke(inp, {"configurable": {"thread_id": "t1", "user_id": "alice"}})
```

---

## 8. Retrieval Strategies

| Strategy | How | When |
|---|---|---|
| **Top-k semantic** | embed query → ANN | default |
| **Hybrid (dense + BM25)** | fuse via RRF `score = Σ 1/(k+rank)` (k≈60) | names, IDs, rare terms |
| **Metadata-filtered** | `user_id`, category, date range | multi-tenant, precision |
| **Recency/importance weighted** | formula in 5.2 | chat assistants |
| **Graph traversal** | seed entity → N-hop neighbors | relational questions ("who reports to X's manager?") |
| **Temporal query** | filter edges valid at time T | "what did we think in March?" |
| **Query rewriting** | LLM rewrites/expands query w/ context | ambiguous follow-ups |
| **Rerank** | cross-encoder / LLM rerank of top 20–50 | quality-critical |
| **Multi-hop / recursive** | retrieve → derive new query → retrieve | complex reasoning (Memary-style) |
| **Always-on profile + on-demand search** | small static profile in prompt + search tool | best latency/quality blend |
| **Agentic retrieval** | agent decides when/what to search | tool-using agents |

**Token budgeting rule of thumb:** reserve 5–15% of context for memory; cap per-memory length (~50–100 tokens); dedupe before injecting; order by relevance, put the most important at start/end (lost-in-the-middle effect).

---

## 9. Sample Project: Minimal Memory Layer From Scratch

Goal: a dependency-light, production-shaped memory service (SQLite + numpy embeddings, LLM-based extraction & reconcile, recency-weighted retrieval, audit history, GDPR delete).

```python
# memory_layer.py
import json, math, sqlite3, time, uuid
import numpy as np
from openai import OpenAI

client = OpenAI()
EMB_MODEL, LLM_MODEL = "text-embedding-3-small", "gpt-4o-mini"   # swap for any provider

def embed(text: str) -> np.ndarray:
    v = np.array(client.embeddings.create(model=EMB_MODEL, input=text).data[0].embedding, dtype=np.float32)
    return v / np.linalg.norm(v)

def llm_json(system: str, user: str) -> dict:
    r = client.chat.completions.create(
        model=LLM_MODEL, response_format={"type": "json_object"},
        messages=[{"role": "system", "content": system}, {"role": "user", "content": user}])
    return json.loads(r.choices[0].message.content)

class MemoryStore:
    def __init__(self, path="memory.db"):
        self.db = sqlite3.connect(path)
        self.db.executescript("""
        CREATE TABLE IF NOT EXISTS mem(
          id TEXT PRIMARY KEY, user_id TEXT, content TEXT, emb BLOB, meta TEXT,
          created REAL, updated REAL, last_access REAL, hits INT DEFAULT 0, active INT DEFAULT 1);
        CREATE TABLE IF NOT EXISTS hist(
          id INTEGER PRIMARY KEY AUTOINCREMENT, mem_id TEXT, op TEXT, old TEXT, new TEXT, ts REAL);
        CREATE INDEX IF NOT EXISTS i_user ON mem(user_id, active);""")

    # ---------- low-level CRUD ----------
    def _insert(self, user, text, meta=None):
        mid, now = str(uuid.uuid4()), time.time()
        self.db.execute("INSERT INTO mem VALUES(?,?,?,?,?,?,?,?,0,1)",
                        (mid, user, text, embed(text).tobytes(), json.dumps(meta or {}), now, now, now))
        self.db.execute("INSERT INTO hist(mem_id,op,old,new,ts) VALUES(?,?,?,?,?)", (mid, "ADD", None, text, now))
        self.db.commit(); return mid

    def update(self, mid, text):
        old = self.db.execute("SELECT content FROM mem WHERE id=?", (mid,)).fetchone()[0]
        now = time.time()
        self.db.execute("UPDATE mem SET content=?, emb=?, updated=? WHERE id=?",
                        (text, embed(text).tobytes(), now, mid))
        self.db.execute("INSERT INTO hist(mem_id,op,old,new,ts) VALUES(?,?,?,?,?)", (mid, "UPDATE", old, text, now))
        self.db.commit()

    def delete(self, mid):
        self.db.execute("UPDATE mem SET active=0 WHERE id=?", (mid,))
        self.db.execute("INSERT INTO hist(mem_id,op,ts) VALUES(?,?,?)", (mid, "DELETE", time.time()))
        self.db.commit()

    def delete_all(self, user):                      # GDPR "right to erasure": hard delete
        self.db.execute("DELETE FROM mem WHERE user_id=?", (user,)); self.db.commit()

    def history(self, mid):
        return self.db.execute("SELECT op,old,new,ts FROM hist WHERE mem_id=? ORDER BY id", (mid,)).fetchall()

    # ---------- retrieval ----------
    def search(self, user, query, k=5, half_life_days=30, w_rel=0.8, w_rec=0.2):
        q, now = embed(query), time.time()
        rows = self.db.execute("SELECT id,content,emb,last_access FROM mem WHERE user_id=? AND active=1", (user,)).fetchall()
        scored = []
        for mid, content, emb, last in rows:
            rel = float(np.dot(q, np.frombuffer(emb, dtype=np.float32)))
            rec = 0.5 ** ((now - last) / 86400 / half_life_days)
            scored.append((w_rel * rel + w_rec * rec, mid, content))
        top = sorted(scored, reverse=True)[:k]
        for _, mid, _ in top:
            self.db.execute("UPDATE mem SET hits=hits+1,last_access=? WHERE id=?", (now, mid))
        self.db.commit()
        return [{"id": m, "memory": c, "score": round(s, 3)} for s, m, c in top]

    # ---------- the smart part: extract + reconcile ----------
    def add(self, user, messages: list[dict]):
        convo = "\n".join(f"{m['role']}: {m['content']}" for m in messages)
        facts = llm_json(
            'Extract durable, atomic facts about the user. JSON: {"facts":["..."]}. '
            'Skip chit-chat, secrets, and temporary info. Use absolute dates.', convo)["facts"]
        events = []
        for fact in facts:
            similar = self.search(user, fact, k=3)
            decision = llm_json(
                'Existing memories vs new fact. Reply JSON {"op":"ADD|UPDATE|DELETE|NONE","id":"<existing id or null>",'
                '"text":"<final text if ADD/UPDATE>"}. Prefer UPDATE for same subject; DELETE if user retracts.',
                json.dumps({"existing": similar, "new_fact": fact}))
            op = decision["op"]
            if op == "ADD":      events.append(("ADD", self._insert(user, decision.get("text") or fact)))
            elif op == "UPDATE": self.update(decision["id"], decision["text"]); events.append(("UPDATE", decision["id"]))
            elif op == "DELETE": self.delete(decision["id"]); events.append(("DELETE", decision["id"]))
        return events

# ---------- agent loop ----------
mem = MemoryStore()

def chat(user_id: str, user_msg: str, history: list[dict]) -> str:
    recalled = mem.search(user_id, user_msg, k=5)
    memory_block = "\n".join(f"- {r['memory']}" for r in recalled) or "(none)"
    sys = f"You are a helpful assistant.\nKnown about the user (may be outdated):\n{memory_block}"
    msgs = [{"role": "system", "content": sys}, *history, {"role": "user", "content": user_msg}]
    reply = client.chat.completions.create(model=LLM_MODEL, messages=msgs).choices[0].message.content
    # background write (use a queue/worker in production)
    mem.add(user_id, [{"role": "user", "content": user_msg}, {"role": "assistant", "content": reply}])
    return reply

if __name__ == "__main__":
    h = []
    print(chat("alice", "Hi, I'm Alice, I'm vegetarian and I moved to Berlin last month.", h))
    print(chat("alice", "Suggest a dinner place for tonight.", h))
```

**Hardening checklist for this sample:** swap numpy scan for pgvector/Qdrant when >50k memories; move `mem.add` to a background worker; add PII redaction before extraction; add unit tests with fixed fake embeddings; add idempotency keys; add per-user rate limits.

### 9.1 Project layout (recommended)
```
agent-memory/
├─ app/
│  ├─ api.py              # FastAPI: /memories (POST/GET/PATCH/DELETE), /search
│  ├─ memory/
│  │  ├─ extract.py       # extraction prompts + schema validation (pydantic)
│  │  ├─ reconcile.py     # ADD/UPDATE/DELETE/NOOP logic
│  │  ├─ store.py         # DB adapters (pg, qdrant, neo4j)
│  │  ├─ retrieve.py      # hybrid search, rerank, budgeter
│  │  └─ maintain.py      # decay, consolidate, TTL, re-embed jobs
│  ├─ workers.py          # queue consumers (Celery/RQ/Arq)
│  └─ policies.py         # PII, retention, consent
├─ evals/                 # LOCOMO-style & custom regression sets
├─ migrations/
└─ docker-compose.yml     # postgres+pgvector, redis, (neo4j)
```

---

## 10. Tool Deep Dives

> Facts below reflect publicly documented behavior as of my knowledge; benchmark numbers are vendor/paper claims and should be validated on your own data. Check each project's docs for current signatures.

### 10.1 Mem0

**What:** A memory layer ("self-improving memory") for LLM apps and agents. Open-source library (`mem0ai`) plus a managed Platform. Focus: extract salient facts from conversations, reconcile them with existing memory, and retrieve them with low latency.

**Architecture**
- **Extraction phase:** LLM reads new messages (+ summary + recent messages) and pulls candidate facts.
- **Update phase:** for each candidate, retrieves similar memories and an LLM "tool call" decides **ADD / UPDATE / DELETE / NOOP**.
- **Stores:** vector store (default local Qdrant; many supported: Chroma, pgvector, Pinecone, Weaviate, Redis, Milvus, etc.), optional **graph memory** (`Mem0^g`, e.g., Neo4j/Memgraph/Neptune/Kuzu) for entities & relations, plus a SQLite history DB for audit.
- **Scoping:** `user_id`, `agent_id`, `run_id` (+ `metadata`, org/project on the platform).
- **Claims (Mem0 research paper, 2025, LOCOMO benchmark):** higher judged accuracy than OpenAI's memory baseline, substantially lower p95 latency and ~90% fewer tokens than full-context. Treat as indicative.

**Core API (OSS)**
| Method | Purpose |
|---|---|
| `Memory()` / `Memory.from_config(cfg)` | init (also `AsyncMemory`, `MemoryClient` for platform) |
| `m.add(messages, user_id=..., agent_id=..., run_id=..., metadata=..., infer=True)` | extract + store (`infer=False` stores raw text as-is) |
| `m.search(query, user_id=..., limit=..., filters=...)` | semantic retrieval |
| `m.get(memory_id)` / `m.get_all(user_id=...)` | read |
| `m.update(memory_id, data)` | edit |
| `m.delete(memory_id)` / `m.delete_all(user_id=...)` | remove |
| `m.history(memory_id)` | change log |
| `m.reset()` | wipe |

**Sample**
```python
from mem0 import Memory

config = {
    "llm":      {"provider": "openai", "config": {"model": "gpt-4o-mini", "temperature": 0.1}},
    "embedder": {"provider": "openai", "config": {"model": "text-embedding-3-small"}},
    "vector_store": {"provider": "qdrant", "config": {"host": "localhost", "port": 6333, "collection_name": "mem0"}},
    # optional graph memory:
    "graph_store": {"provider": "neo4j", "config": {"url": "bolt://localhost:7687", "username": "neo4j", "password": "***"}},
}
m = Memory.from_config(config)

m.add([{"role": "user", "content": "I'm vegetarian and allergic to nuts."}],
      user_id="alice", metadata={"source": "onboarding"})

hits = m.search("What can Alice eat?", user_id="alice", limit=3)
for h in hits["results"]:                      # result shape may vary by version
    print(h["memory"], h.get("score"))

# Use in an agent turn
ctx = "\n".join(f"- {h['memory']}" for h in hits["results"])
# → inject ctx into system prompt, call LLM, then m.add(new_turn, user_id="alice")
```

**Platform extras:** hosted API/SDK (`MemoryClient(api_key=...)`), custom categories, custom instructions for extraction, filters, webhooks, expiration, memory export, multimodal memories, MCP/framework integrations (LangChain, LlamaIndex, CrewAI, AutoGen, Vercel AI SDK, etc.).

**Strengths:** simplest API, fast to integrate, broad backend support, good for personalization; graph option for relations.
**Weaknesses:** reconcile quality depends on the LLM; limited native bi-temporal reasoning; extra LLM calls per write (cost/latency); version-to-version API drift.
**Best for:** chatbots, support agents, personal assistants, tutoring, health/wellness companions.

---

### 10.2 LangMem

**What:** LangChain's memory SDK for LangGraph agents. Provides primitives to **extract, manage and consolidate** memories and to **optimize prompts** (procedural memory). Storage-agnostic through LangGraph's `BaseStore`.

**Concepts**
- **Semantic** (facts: "collections" of docs or a single "profile" schema), **Episodic** (experiences/few-shots), **Procedural** (instructions/prompts that evolve).
- **Hot path** (agent calls memory tools while talking) vs. **background** (a manager extracts after the conversation, with debouncing).
- **Namespaces** scope memories, often templated at runtime: `("memories", "{langgraph_user_id}")`.

**Key functions**
| Function | Role |
|---|---|
| `create_memory_manager(model, schemas=..., instructions=..., enable_inserts/updates/deletes=...)` | stateless: given messages (+ existing memories) → returns memory ops |
| `create_memory_store_manager(model, namespace=..., schemas=...)` | same, but reads/writes a `BaseStore` automatically (background) |
| `create_manage_memory_tool(namespace=...)` | agent tool to create/update/delete memories |
| `create_search_memory_tool(namespace=...)` | agent tool to search memories |
| `create_prompt_optimizer(model, kind="metaprompt|gradient|prompt_memory")` | improve a system prompt from conversations + feedback |
| `create_multi_prompt_optimizer(...)` | optimize multiple prompts jointly (multi-agent) |
| `ReflectionExecutor(manager)` | schedule delayed/debounced background memory processing |

**Sample: hot-path memory tools in a ReAct agent**
```python
from langgraph.prebuilt import create_react_agent
from langgraph.store.memory import InMemoryStore
from langmem import create_manage_memory_tool, create_search_memory_tool

store = InMemoryStore(index={"dims": 1536, "embed": "openai:text-embedding-3-small"})

agent = create_react_agent(
    "anthropic:claude-sonnet-4-5",     # any chat model id supported by your setup
    tools=[
        create_manage_memory_tool(namespace=("memories", "{langgraph_user_id}")),
        create_search_memory_tool(namespace=("memories", "{langgraph_user_id}")),
    ],
    store=store,
)
cfg = {"configurable": {"langgraph_user_id": "alice"}}
agent.invoke({"messages": [{"role": "user", "content": "Remember: I prefer dark mode."}]}, config=cfg)
out = agent.invoke({"messages": [{"role": "user", "content": "What UI theme do I like?"}]}, config=cfg)
```

**Sample: background extraction with schemas**
```python
from pydantic import BaseModel
from langmem import create_memory_store_manager, ReflectionExecutor

class Preference(BaseModel):
    category: str
    preference: str
    context: str | None = None

manager = create_memory_store_manager(
    "openai:gpt-4o-mini", schemas=[Preference],
    namespace=("memories", "{langgraph_user_id}"),
)
executor = ReflectionExecutor(manager)
# inside a graph node, after replying:
# executor.submit({"messages": state["messages"]}, after_seconds=30)   # debounced
```

**Sample: prompt optimization (procedural memory)**
```python
from langmem import create_prompt_optimizer
optimizer = create_prompt_optimizer("openai:gpt-4o", kind="metaprompt")
new_prompt = optimizer.invoke({"prompt": "You are a support bot.",
                               "trajectories": [(messages, "feedback: too verbose")]})
```

**Strengths:** native LangGraph integration, clear semantic/episodic/procedural split, prompt optimization, schema-typed memories, storage-flexible (Postgres store in prod).
**Weaknesses:** tied to LangGraph/LangChain ecosystem; no built-in graph/temporal model; you own infra and tuning.
**Best for:** teams already on LangGraph, agents that should *improve their own instructions*, structured profiles.

---

### 10.3 Memary

**What:** Open-source memory layer for autonomous agents (kingjulio8238/memary) inspired by human memory; works with local models (Ollama) or OpenAI. Stores a **knowledge graph** (Neo4j or FalkorDB) and two logs.

**Components**
- **Routing agent / ReAct agent** that uses tools (search, vision, location, etc.).
- **Memory Stream:** timeline of all entities the agent has encountered/discussed (captures breadth and recency).
- **Entity Knowledge Store:** frequency + recency of entities → used to rank what the user cares about ("what the user knows/likes").
- **Knowledge graph:** triples extracted from responses; retrieved via **recursive retrieval** (expand keywords to subgraph) and **multi-hop reasoning** (combine several subgraph paths).
- **Context compression & Chat history** modules; user-personas/system-prompt customization.

**Typical usage (illustrative)**
```python
# pip install memary   (needs Neo4j/FalkorDB + Ollama or OpenAI keys via .env)
from memary.agent.chat_agent import ChatAgent

agent = ChatAgent(
    "Memary Agent",
    memory_stream_json="data/memory_stream.json",
    entity_knowledge_store_json="data/entity_knowledge_store.json",
    system_persona_txt="data/system_persona.txt",
    user_persona_txt="data/user_persona.txt",
    past_chat_json="data/past_chat.json",
)
agent.add_chat("user", "I love Formula 1 and follow Max Verstappen.")
print(agent.get_chat("What should I read this weekend?"))
```
Constructor names/paths can differ per release—see repo README.

**Strengths:** transparent, human-inspectable memory (JSON + graph), local-first, entity-importance modeling, multi-hop via graph.
**Weaknesses:** smaller project/community, slower release cadence, less production tooling (multi-tenancy, auth, scaling), API less stable.
**Best for:** research, hobby/local agents, experiments with knowledge-graph memory, privacy-first setups.

---

### 10.4 Graphiti (by Zep)

**What:** Open-source framework (`graphiti-core`) for building **real-time, temporally-aware knowledge graphs** for agents. Powers Zep's memory. Ingests *episodes* incrementally (no batch recompute) and keeps provenance.

**Key ideas**
- **Episodes** (message / text / JSON) → LLM extracts **entities** & **facts (edges)** → resolves duplicates → stores in graph.
- **Bi-temporal model:** event time (`valid_at`, `invalid_at`) + system time (`created_at`, `expired_at`). Contradicted facts are *invalidated*, not deleted → history preserved ("what was true in March?").
- **Hybrid retrieval:** semantic embeddings + BM25 + graph traversal; optional reranking (RRF, MMR, node-distance, episode-mentions, cross-encoder); typically sub-second without LLM calls at query time.
- **Custom entity/edge types** via Pydantic models (ontology).
- **Backends:** Neo4j, FalkorDB, Kuzu, Amazon Neptune (+ OpenSearch) depending on version. Ships an **MCP server** and REST service.
- **`group_id`** partitions graphs per user/tenant.
- Paper (Zep, 2025): reported strong results on Deep Memory Retrieval and LongMemEval (temporal reasoning, multi-session synthesis).

**Core API**
| Method | Purpose |
|---|---|
| `Graphiti(uri, user, password)` | init (needs an LLM + embedder, OpenAI by default) |
| `await g.build_indices_and_constraints()` | one-time setup |
| `await g.add_episode(name, episode_body, source, source_description, reference_time, group_id=..., entity_types=..., edge_types=...)` | ingest |
| `await g.add_episode_bulk(...)` | bulk ingest |
| `await g.search(query, center_node_uuid=None, group_ids=[...], num_results=10)` | hybrid edge/fact search |
| `await g._search(query, config=SEARCH_CONFIG_RECIPE)` | advanced nodes/edges/communities search |
| `await g.retrieve_episodes(reference_time, last_n)` | recent raw episodes |
| `await g.build_communities()` | cluster entities + summaries |
| `await g.remove_episode(uuid)` | delete episode & derived data |
| `await g.close()` | cleanup |

**Sample**
```python
import asyncio
from datetime import datetime, timezone
from graphiti_core import Graphiti
from graphiti_core.nodes import EpisodeType

async def main():
    g = Graphiti("bolt://localhost:7687", "neo4j", "password")
    await g.build_indices_and_constraints()

    await g.add_episode(
        name="onboarding-1",
        episode_body="Alice joined ACME as a data engineer in January 2024.",
        source=EpisodeType.text,
        source_description="HR note",
        reference_time=datetime(2024, 1, 15, tzinfo=timezone.utc),
        group_id="alice",
    )
    await g.add_episode(
        name="update-2",
        episode_body="Alice left ACME and now works at Globex as a ML lead.",
        source=EpisodeType.text,
        source_description="chat",
        reference_time=datetime.now(timezone.utc),
        group_id="alice",
    )

    results = await g.search("Where does Alice work?", group_ids=["alice"], num_results=5)
    for r in results:
        print(r.fact, r.valid_at, r.invalid_at)   # old WORKS_AT edge is invalidated, new one valid
    await g.close()

asyncio.run(main())
```

**Strengths:** best-in-class for **changing facts over time**, provenance, relational reasoning, low-latency retrieval, ontology control, multi-tenant via `group_id`.
**Weaknesses:** heavier infra (graph DB), ingestion needs multiple LLM calls (cost/latency on write), tuning of ontology & dedup, steeper learning curve.
**Best for:** enterprise assistants, CRM/support with evolving customer state, compliance/audit, long-running agents, any "state of the world changes" domain.

---

### 10.5 Supermemory

**What:** A universal memory/context engine & API ("second brain" for AI). Available as hosted service and open-source components; products include a developer API/SDKs, a **memory router** (proxy that adds memory to existing LLM calls), **MCP server**, browser extension and consumer app for saving/searching personal content.

**Key ideas (as publicly described)**
- Ingests diverse content: text, URLs, PDFs, images, video/audio, chat, plus connectors (Google Drive, Notion, OneDrive, etc.).
- Builds a **memory graph** from content: extracts memories, tracks updates/contradictions (versioning), and relates them (e.g., updates / extends / derives).
- **Scoping with container tags** (per user/project/org) and metadata filters.
- **Hybrid search** combining documents (RAG) and extracted memories; user profile retrieval (static + dynamic facts).
- Integration surfaces: REST API, TypeScript/Python SDKs, MCP, Vercel AI SDK, LangChain, etc.

**Sample (illustrative — verify current SDK signatures in docs)**
```python
# pip install supermemory
from supermemory import Supermemory

client = Supermemory(api_key="sm_...")

client.memories.add(
    content="Alice is vegetarian and lives in Berlin.",
    container_tags=["user_alice"],
    metadata={"source": "chat"},
)

res = client.search.memories(q="Where does Alice live?", container_tag="user_alice", limit=5)
for r in res.results:
    print(r)
```
```ts
// TypeScript flavor (illustrative)
import Supermemory from "supermemory";
const client = new Supermemory({ apiKey: process.env.SUPERMEMORY_API_KEY });
await client.memories.add({ content: "Prefers dark mode", containerTags: ["user_alice"] });
const r = await client.search.execute({ q: "UI preferences", containerTags: ["user_alice"] });
```

**Strengths:** very fast onboarding, multimodal + connectors, works as drop-in (router/MCP) for existing assistants, combines RAG + memory, consumer + developer surfaces.
**Weaknesses:** younger platform → API churn; self-hosting/maturity varies; fewer public independent benchmarks; vendor dependence for hosted tier.
**Best for:** "chat with my knowledge" products, cross-app personal memory (via MCP), quick prototypes needing multimodal ingestion.

---

### 10.6 Other notable tools (context)
| Tool | One-liner |
|---|---|
| **Letta (MemGPT)** | agent runtime with OS-like tiered memory: core memory blocks (in-context, self-editable) + archival + recall; agent edits its own memory via tools |
| **Zep** | managed memory/context platform built on Graphiti (user graph, summaries, facts, context blocks) |
| **Cognee** | graph+vector "memory pipeline" (ECL: extract-cognify-load) for turning data into knowledge graphs |
| **LlamaIndex Memory** | `ChatMemoryBuffer`, `VectorMemory`, memory blocks (static, fact-extraction, vector) |
| **LangGraph checkpointers/stores** | short-term (thread state) + long-term (key-value + vector) primitives |
| **OpenAI/Anthropic native memory** | product-level memory in ChatGPT/Claude apps; Claude API offers a client-side memory tool pattern (you implement storage) |
| **AutoGen / CrewAI memory** | built-in short/long-term/entity memory modules for multi-agent crews |
| **Redis Agent Memory Server / RedisVL** | Redis-backed working + long-term memory with vector search |
| **Vector DBs** (Qdrant, Weaviate, Pinecone, Milvus, Chroma, pgvector) | storage substrate under most memory libs |

---

## 11. Tool Comparison & Decision Guide

| Dimension | Mem0 | LangMem | Memary | Graphiti | Supermemory |
|---|---|---|---|---|---|
| Primary model | vector (+opt. graph) facts | store-agnostic (LangGraph store), schemas | knowledge graph + logs | **temporal** knowledge graph | memory graph + doc RAG |
| Write pattern | extract → ADD/UPDATE/DELETE/NOOP | hot-path tools or background manager | agent responses → triples | episodes → entities/edges, invalidation | ingest content → memories |
| Temporal reasoning | limited (timestamps) | manual | recency/frequency | **native bi-temporal** | versioning/updates |
| Prompt/procedural learning | custom instructions | **prompt optimizers** | persona files | – | – |
| Infra needed | vector DB (+graph opt.) | LangGraph store (Postgres) | Neo4j/FalkorDB + LLM | Neo4j/FalkorDB/Kuzu/Neptune + LLM | hosted (or self-host) |
| Ease of start | ★★★★★ | ★★★★ | ★★★ | ★★★ | ★★★★★ |
| Multimodal / connectors | some | – | vision tool | text/JSON | **strong** |
| Multi-tenant | user/agent/run ids | namespaces | basic | `group_id` | container tags |
| Maturity/community | large | medium-large | small | large (Zep) | growing |
| License/model | OSS + SaaS | OSS (MIT) | OSS | OSS (Apache-2.0) + Zep SaaS | OSS parts + SaaS |

### Decision flow
```
Need memory fast, personalization, minimal ops?              → Mem0 or Supermemory
Already on LangGraph, want self-improving prompts?           → LangMem
Facts change over time, audit/"as-of" queries, relations?    → Graphiti (or Zep)
Local/offline experiments with graph memory?                 → Memary
Agent should self-edit its own persistent memory blocks?     → Letta
Mostly document knowledge (not conversation)?                → RAG stack (+ Supermemory/Cognee)
Strict control, compliance, custom logic?                    → Build on Postgres+pgvector (Section 9)
```

---

## 12. Best Practices

### Design
1. **Separate memory kinds** (profile, episodic log, procedures, state). One bucket = noise.
2. **Store atomic, self-contained facts** ("Alice is vegetarian"), not raw dialogue fragments with pronouns.
3. **Always namespace** (`user_id`/`org_id`/`agent_id`) and enforce filters server-side—never trust the LLM to filter.
4. **Keep provenance**: source message id, timestamp, confidence, extractor version.
5. **Prefer invalidate-over-delete** for facts that changed (history, audits) — but support hard delete for privacy.
6. **Use absolute timestamps** ("2026-11-25"), never "yesterday".
7. **Hybrid retrieval + metadata filters** beat pure vector search.
8. **Small always-on profile + on-demand search** keeps latency and tokens low.
9. **Version everything**: embedding model, extraction prompt, schema; plan re-embedding migrations.
10. **Idempotent writes** (hash of content+user) to avoid duplicates on retries.

### Writing memory
- Do extraction **asynchronously** unless the user expects immediate effect.
- Add a **memory-worthiness filter** (skip greetings, one-off requests, secrets, sensitive categories without consent).
- **Deduplicate** against top-k similar before insert; set similarity thresholds empirically.
- Cap memory length; **summarize** episodic streams periodically.
- Let users **view, edit, delete** their memories (transparency = trust).

### Reading memory
- Retrieve **top-k small (3–8)**, rerank, and **token-budget** the injection.
- Show memory with date and caveat: "may be outdated".
- Re-query with **rewritten/standalone query** (resolve "it", "that").
- Fallback: if no relevant memory, **don't hallucinate personalization**.
- Cache hot profiles (Redis) with short TTL.

### Maintenance
- Decay & archive by score (recency × importance × access).
- Nightly consolidation: merge duplicates, summarize episodes, promote rules.
- Monitor: memory count/user, retrieval hit rate, injection token share, contradiction rate, delete requests SLA.

### Operations
- Backups & PITR for the source-of-truth DB; vector index is rebuildable from it.
- Separate dev/staging/prod collections; seed with synthetic users.
- Load-test ANN (recall@k vs. latency), tune HNSW `ef`/`M` or IVF `nprobe`.
- Rate-limit and queue writes; set LLM cost budgets per user.

### Quick heuristics
| Parameter | Starting point |
|---|---|
| top-k | 5 (rerank from 20–30) |
| dedupe cosine threshold | 0.88–0.95 (embedding dependent) |
| recency half-life | 7–30 days (chat), longer for profile facts |
| memory injection budget | ≤ 500–1,500 tokens |
| consolidation cadence | nightly / after N episodes |
| chunk (documents) | 300–800 tokens, 10–15% overlap |

---

## 13. Use Cases & Patterns

| Use case | What to remember | Recommended stack |
|---|---|---|
| **Personal assistant** | preferences, routines, relationships, goals | Mem0 / Supermemory + small profile in prompt |
| **Customer support** | customer history, past tickets, product setup, sentiment | Graphiti/Zep (changing state) + SQL for tickets |
| **Coding agent** | repo conventions, past fixes, user style, tool recipes | file-based memory (AGENTS.md / CLAUDE.md-style) + LangMem procedural + vector for code notes |
| **Tutor / coach** | mastery per topic, mistakes, learning pace | SQL (skills table) + episodic summaries |
| **Healthcare/wellness companion** | symptoms timeline, meds (with consent) | temporal KG + strict encryption/consent |
| **Sales/CRM copilot** | accounts, stakeholders, deal stage changes | temporal KG (Graphiti) + CRM sync |
| **Research agent** | sources, claims, hypotheses, citations | graph + vector + object store |
| **Multi-agent crew** | shared blackboard, task state, learned procedures | shared namespace (org/team) + per-agent private memory |
| **Game NPC / roleplay** | world state, relationship arcs | episodic stream + graph + importance scoring |
| **Enterprise knowledge agent** | docs, policies, org chart | RAG + graph + ACL-aware retrieval |

### Pattern: Memory-augmented request flow
```
1. receive message
2. load thread state (checkpoint)             ← short-term
3. retrieve: profile + search(top-k)          ← long-term
4. build prompt (budgeted)
5. LLM (+ tools)
6. respond
7. enqueue background: extract → reconcile → store
8. periodic: consolidate/decay
```

### Pattern: Shared vs. private memory (multi-agent)
```
namespace = (org, team, agent)        # private
namespace = (org, team, "shared")     # blackboard; write via a single "librarian" agent to avoid conflicts
```

### Pattern: Procedural self-improvement loop
```
collect trajectories + feedback → prompt optimizer → A/B evaluate → promote new prompt version → log lineage
```

### Pattern: File-based memory (simple & transparent)
```
memory/
  profile.md        # stable facts
  preferences.md
  projects/<name>.md
  journal/2026-11-25.md
```
Agent reads index → opens relevant files via a file tool → edits with diffs (git-tracked). Great for coding/knowledge-work agents; add vector search once files grow.

---

## 14. Evaluation & Benchmarks

| Benchmark | Tests |
|---|---|
| **LOCOMO** | long-term conversational memory (single-hop, multi-hop, temporal, open-domain) |
| **LongMemEval** | info extraction, multi-session reasoning, temporal reasoning, knowledge updates, abstention |
| **DMR (Deep Memory Retrieval)** | MemGPT-originated retrieval accuracy |
| **BEAM / MemoryAgentBench / MemBench** | newer agent memory evaluations (check current state) |

**Metrics:** answer accuracy (LLM-judge/F1/BLEU), retrieval recall@k / MRR / nDCG, latency p50/p95, tokens per query, write cost per conversation, contradiction/staleness rate, abstention correctness (does the agent say "I don't know" when memory is absent?).

**Build your own eval set**
1. Script multi-session dialogues with planted facts, updates, and contradictions.
2. Ask probing questions per category (recall, update, temporal, multi-hop, negation, abstain).
3. Run regression on each change of prompt/model/embedding/index params.
4. Track cost+latency alongside accuracy (Pareto, not single score).

---

## 15. Security, Privacy, Compliance

| Risk | Mitigation |
|---|---|
| **Memory poisoning / prompt injection** (malicious content saved, later re-injected) | treat memory as untrusted data; delimit in prompt; instruction-hierarchy; validate/sanitize before write; trust levels per source; human review for high-impact procedural memory |
| **Cross-user leakage** | server-enforced namespace filters; per-tenant collections/indices; row-level security; tests for isolation |
| **PII/secret storage** | detect & redact (regex + NER) before extraction; never store credentials/API keys; field-level encryption |
| **Right to erasure (GDPR/CCPA)** | `delete_all(user)`, cascade to vectors, graph, caches, backups policy, logs; verify deletion |
| **Consent & transparency** | opt-in, memory viewer/editor, "why do you know this?" provenance |
| **Retention** | TTLs per category; legal holds; auditable policy |
| **Encryption** | TLS in transit; KMS-managed keys at rest |
| **Third-party LLM exposure** | data-processing agreements; region pinning; self-hosted models for sensitive data |
| **Over-personalization / creepiness** | surface only relevant memories; avoid sensitive inferences (health, religion, politics) unless user-initiated |

---

## 16. Anti-Patterns & Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Agent "remembers" wrong things | extraction too eager / no reconcile | stricter extraction prompt, add confidence threshold, UPDATE-first policy |
| Duplicate memories | no dedupe, retries | similarity check + idempotency key + consolidation job |
| Stale facts used | no temporal handling | timestamps, invalidation (Graphiti), recency weighting, "may be outdated" caveat |
| Irrelevant recall | top-k too large, pure vector | filters, hybrid, rerank, lower k |
| Slow responses | synchronous extraction, big k, remote DB | move writes to background, cache profile, index tuning |
| Token bloat | injecting everything | budgeter, summaries, per-memory cap |
| Memory never forgets | no decay/TTL | decay scoring + archive |
| Cross-session confusion | missing `user_id`/`thread_id` | enforce IDs at API boundary |
| Poor multi-hop answers | flat vector only | add graph or iterative retrieval |
| Embedding change breaks search | mixed vector spaces | version embeddings; re-embed all; separate collections |
| Costs explode | LLM call per message | batch/debounce writes, cheaper extraction model, `infer=False` for raw logs |
| Injection via stored content | trusted memory | sanitize + delimiters + trust levels |

**Anti-patterns:** storing entire transcripts as "memory"; one global collection for all users; letting the LLM pick `user_id`; no deletion path; no evals; embedding PII without consent; relying on context window alone for "long-term" memory.

---

## 17. Glossary

| Term | Meaning |
|---|---|
| **Context window** | tokens the model can see in one call |
| **Embedding** | vector representation of text for similarity |
| **ANN** | approximate nearest neighbor search |
| **HNSW** | hierarchical navigable small world index |
| **RAG** | retrieval-augmented generation |
| **RRF** | reciprocal rank fusion (merge ranked lists) |
| **MMR** | maximal marginal relevance (diversity-aware ranking) |
| **BM25** | keyword relevance ranking function |
| **Knowledge graph (KG)** | entities + typed relations |
| **Triple** | (subject, predicate, object) |
| **Bi-temporal** | tracks event time and ingestion time |
| **Episode** | raw unit of ingested experience |
| **Consolidation** | merging/summarizing memories over time |
| **Checkpoint** | saved agent state snapshot per step |
| **Thread** | one conversation/state lineage |
| **Namespace** | hierarchical scope key for memories |
| **Hot path** | synchronous in-conversation operation |
| **Core memory** | small always-in-context editable memory (Letta) |
| **Archival memory** | large out-of-context searchable store |
| **Memory poisoning** | attacker-controlled data stored in memory to steer future behavior |
| **MCP** | Model Context Protocol, standard for connecting tools/memory to LLM apps |

---

## 18. One-Page Quick Card

```
╔══════════════════════ AI AGENT DATA STORAGE – QUICK CARD ═══════════════════════╗
║ TYPES      working | semantic(facts) | episodic(events) | procedural(rules)      ║
║ SCOPES     user_id · agent_id · run/thread_id · org_id  (enforce server-side)     ║
║ STORES     KV/Redis (state) · SQL (truth) · Vector (similarity) · Graph (links)   ║
║            Temporal KG (changing facts) · Object/File (raw, docs)                 ║
║ LIFECYCLE  capture → extract → reconcile(ADD/UPDATE/DELETE/NOOP) → store →       ║
║            retrieve(hybrid+rerank) → inject(budgeted) → maintain(decay/merge)     ║
║ VERBS      add · search · get · get_all · update · delete · delete_all · history  ║
║ RANKING    score = α·recency + β·importance + γ·relevance ; RRF for hybrid        ║
║ DEFAULTS   k=5 (rerank 20–30) · dedupe cos≥0.9 · inject ≤1k tokens · async writes ║
║ TOOLS      Mem0 (easy, vector+graph) · LangMem (LangGraph, prompt optimize)       ║
║            Memary (local KG, research) · Graphiti/Zep (temporal KG)               ║
║            Supermemory (multimodal, router/MCP) · Letta (self-editing memory)     ║
║ MUST-DO    provenance · timestamps · delete path · PII redaction · evals ·        ║
║            treat memory as untrusted input · version embeddings & prompts         ║
╚═══════════════════════════════════════════════════════════════════════════════════╝
```

### Implementation checklist
- [ ] Define memory types & schemas
- [ ] Choose scopes/namespaces and enforce them in the API layer
- [ ] Pick stores (start: Postgres+pgvector; add graph when relations/time matter)
- [ ] Write extraction + reconcile prompts with JSON schema validation
- [ ] Implement hybrid retrieval + rerank + token budgeter
- [ ] Move writes to background workers; add idempotency
- [ ] Add decay/consolidation jobs
- [ ] Build memory viewer/editor + deletion workflow
- [ ] Add PII redaction & injection defenses
- [ ] Create eval set (recall, update, temporal, multi-hop, abstain) + dashboards
- [ ] Document versions (embedding model, prompts, schema) and migration plan

---
*Generated reference. Verify API details against official documentation: Mem0 (docs.mem0.ai), LangMem (langchain-ai.github.io/langmem), Memary (github.com/kingjulio8238/memary), Graphiti (github.com/getzep/graphiti), Supermemory (supermemory.ai / docs).*
