# Phase 2 — Persistent Associative Knowledge Store

**Status: DESIGN / NOT IMPLEMENTED**

Phase 2 builds a persistent knowledge store that can grow independently of the active working set. It preserves the Phase 1 primitive contracts while replacing the all-in-memory record store.

## 1. Goal

The system must store, retrieve, connect, update, and remove typed knowledge records and relationships without loading the complete store into Python memory.

Phase 2 targets:

- 1,000,000 nodes and 10,000,000 relationships in a reproducible synthetic benchmark.
- Exact indexed retrieval with at least 99% correctness on a declared test set. Exact lookups should reach 100%; the 99% threshold is a minimum gate, not an acceptable target for basic key lookups.
- Indexed multi-hop relationship traversal over controlled paths of 2–6 edges.
- Persistence across process restart.
- Incremental writes without rebuilding or reloading the store.
- A bounded active working set and bounded application-level caches.
- No silent full-store scans. Any deliberate scan must be explicit and instrumented.

These are acceptance targets, not current results.

## 2. Storage decision

Use **SQLite through Python's standard-library `sqlite3` module** for the first persistent backend.

SQLite is the storage engine, not the reasoning architecture. It gives Phase 2 transactions, crash recovery, indexes, and durable records while keeping the project dependency-free. The reasoning engine must interact with a storage interface, not depend directly on SQL.

Do not preload all rows into dictionaries. SQLite's own page cache and small, explicit application caches are allowed and must be measured.

## 3. Required architecture

Separate the current `ConceptNetwork` responsibilities into:

1. **NetworkStore protocol** — the methods used by the substrate: add/get/resolve nodes, add/get/update/remove edges, indexed adjacency, counts, integrity checks, and close.
2. **SQLiteNetworkStore** — persistent source of truth, schema migrations, indexes, and transactions.
3. **BoundedCache** — optional LRU caches for recently used nodes and edges. Every cache has a hard maximum entry count and can be disabled.
4. **Substrate integration** — inject a store implementation into `Substrate`; keep the ten primitive interfaces stable.
5. **Instrumentation** — report SQL queries, index lookups, rows returned, rows examined where measurable, cache hits/misses, bytes on disk, cache limits, and process memory.

The in-memory backend may remain as a test/reference backend. It must not be the production default for large stores.

## 4. Initial relational schema

Use a versioned schema and explicit migration path.

### `nodes`

- `id INTEGER PRIMARY KEY`
- `label TEXT NOT NULL`
- `kind TEXT NOT NULL`
- `payload_json TEXT NOT NULL`
- `provenance TEXT NOT NULL`
- `version INTEGER NOT NULL`
- `created_tick INTEGER NOT NULL`
- `updated_tick INTEGER NOT NULL`

Indexes:
- `(label, id)` — preserve Phase 1's deterministic lowest-id label resolution.
- `(kind, id)`

### `node_features`

- `node_id INTEGER NOT NULL`
- `feature TEXT NOT NULL`
- Primary key: `(feature, node_id)`
- Foreign key to `nodes(id)`, with deliberate cascade behavior.

### `edges`

- `src INTEGER NOT NULL`
- `relation TEXT NOT NULL`
- `dst INTEGER NOT NULL`
- `polarity INTEGER NOT NULL`
- `weight REAL NOT NULL`
- `confidence REAL NOT NULL`
- `context TEXT NOT NULL`
- `provenance TEXT NOT NULL`
- `inferred INTEGER NOT NULL`
- `version INTEGER NOT NULL`
- `created_tick INTEGER NOT NULL`
- `updated_tick INTEGER NOT NULL`
- `payload_json TEXT NOT NULL`
- Primary key: `(src, relation, dst)`

Indexes:
- `(src, relation, dst)` — outgoing adjacency.
- `(dst, relation, src)` — incoming adjacency.
- `(confidence, src, relation, dst)` — confidence pruning.
- Add relation-specific or context-specific indexes only when benchmark evidence justifies them.

### History and metadata

- `node_history` — bounded version history for a node.
- `edge_history` — bounded version history for an edge.
- `store_metadata` — schema version, store UUID, creation metadata, and logical-clock state.

All writes that affect a node/edge and its indexes/history must commit atomically. Foreign keys must be enabled and integrity checks must verify referential consistency.

## 5. Query and memory rules

- Resolve labels through the `(label, id)` index; never fetch all nodes to resolve one label.
- Fetch outgoing/incoming edges through indexed predicates and stable ordering.
- Feature lookup must use `node_features`.
- Full scans must be explicitly requested, counted, and labelled as scans.
- Multi-hop inference must retrieve only the adjacency of activated frontier nodes.
- Keep caches bounded by configuration; expose cache size and hit rate.
- Batch ingestion in transactions. Do not commit one row at a time during bulk loading.
- Do not retain a Python object for every database row.
- Use a schema version and migrations. Never silently delete or rewrite a user's store on startup.

## 6. Correctness and compatibility

Run the same behavioral test suite against both the in-memory reference backend and SQLite backend.

The SQLite implementation must preserve Phase 1 semantics:

- Stable lowest-ID resolution for duplicate labels.
- One edge per `(src, relation, dst)` key.
- Atomic facts remain distinguishable from inferred facts.
- Version increments and bounded history are preserved.
- Confidence pruning skips stale heap/index entries correctly.
- Node removal cleans all touching edges and indexes.
- Derived-fact retraction never removes atomic facts.
- Returned rows use deterministic ordering.
- Failed multi-step mutations roll back completely.

## 7. Acceptance gates

Phase 2 is complete only when all gates pass on a clean environment:

| ID | Gate | Required evidence |
|---|---|---|
| P2-1 | Persistent store | Create, close, reopen; nodes, edges, versions, and metadata survive |
| P2-2 | API parity | Phase 1 behavior tests pass against SQLite and reference backends |
| P2-3 | Indexed access | Query-plan tests prove label, feature, outgoing, and incoming lookups use intended indexes |
| P2-4 | Multi-hop | 2–6-hop benchmark agrees with known ground truth and the independent reference |
| P2-5 | Scale | Load and query 1M nodes / 10M edges; publish dataset recipe, hardware, time, disk, and memory results |
| P2-6 | Bounded memory | Application caches have enforced limits; no whole-store materialization; report process RSS and SQLite cache configuration |
| P2-7 | Incremental updates | Add/update/remove data after initial load without rebuilding; restart and verify |
| P2-8 | Integrity and recovery | Foreign-key/integrity checks pass; injected transaction failures leave no partial mutation |
| P2-9 | Retrieval accuracy | At least 99% on the declared retrieval suite; exact key and label lookups must be 100% |
| P2-10 | Reproducibility | One command regenerates acceptance results from a clean copy |

A generated report is evidence only if the acceptance command actually executes the checks. The report must identify the dataset, seed, software version, hardware, and command used.

## 8. Required benchmarks

Keep correctness separate from performance.

1. **Exact lookup:** node ID, label, feature, edge key, outgoing edge, incoming edge.
2. **Traversal:** fixed 2-, 3-, 4-, and 6-hop paths; include branching and missing paths.
3. **Mutation:** insert, update, confidence change, delete edge, delete high-degree node, retract inferred facts.
4. **Restart:** compare canonical store contents before and after process restart.
5. **Scale:** 1M nodes / 10M edges; report ingestion throughput, database size, p50/p95 lookup latency, p50/p95 traversal latency, process RSS, cache hit rate, and rows returned.
6. **Memory discipline:** prove cache bounds and show that memory does not grow linearly with the total number of records during query-only workloads.

Never report arithmetic-operation counts as total system cost. Disk I/O, page reads, serialization, query latency, cache misses, and memory must be reported separately.

## 9. Implementation order

1. Freeze Phase 1 behavior with backend-neutral contract tests.
2. Define the `NetworkStore` protocol and adapt the current in-memory store.
3. Implement SQLite schema, migrations, transactions, and indexes.
4. Implement bounded caches and instrumentation.
5. Inject the backend into `Substrate` without changing primitive APIs.
6. Run correctness, restart, rollback, and query-plan tests.
7. Build the synthetic scale generator and benchmark.
8. Run the full 1M/10M acceptance gate and publish measured results.

## 10. Explicit non-goals

Phase 2 does not build a natural-language interface, a learned language model, an automatic architecture generator, or GPT-level reasoning. It does not claim the 2,000-operations-per-token target. Those belong to later phases.

Phase 1's known high-degree node-deletion complexity issue should be fixed and covered by a regression test before the shared network contract is treated as frozen.
