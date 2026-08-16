# memory-brain — Add / Search API for AML evaluation

The service speaks plain HTTP JSON. Two operations constitute the AML surface;
everything else is operational.

## Add — `POST /api/intake`

```json
{ "text": "<conversation turn / event / document chunk>",
  "factual": false,
  "batch": true }
```

- `batch: true` — deterministic, LLM-free ingestion path (used for all
  evaluation ingestion).
- Response: `{ "node_id": "...", "summary": "...", "edges_created": 2 }`
  (plus bookkeeping fields; none carry semantic assumptions)
- Chunks are indexed with bge-m3 (1024-d, local) and linked into the memory
  network.

Throughput (reference hardware: Apple Silicon, 24 GB unified): sustained
>50 turns/s in batch mode; a full 32k-token FactConsolidation context or a
500-session LongMemEval haystack ingests in seconds.

## Search — `POST /api/recall`

```json
{ "query": "<natural language question>",
  "no_writeback": true }
```

- Read-only when `no_writeback: true` — no state change, safe under
  concurrent evaluation.
- Response:

```json
{ "recalled": [
    { "id": "node-uuid", "summary": "<verbatim memory text>",
      "activation": 0.83 },
    ...
  ]}
```

- `summary` is the verbatim stored memory text (no LLM rewriting), ranked by
  relevance. Default cap 10; raise via `top_k` on request.
- p50 latency (500–5k nodes resident): <300 ms; scales with resident graph
  size, not history length.

## Operational endpoints

| Endpoint | Purpose |
|---|---|
| `POST /api/reset` | Clear all memory (used between evaluation contexts) |
| `GET /api/stats` | Node/edge counts, level distribution (monitoring) |
| `GET /api/health` | Liveness |

## AML evaluation deployment notes (planned)

- A versioned endpoint (e.g. `membrain-eval.<tld>`) will be held publicly
  reachable and unmodified for the full evaluation window (≥30 days from
  submission), fronted by the issued evaluation key's auth scheme.
- Capacity and rate limits will be published on this page before the smoke
  test; timeouts: Add ≤ 60 s, Search ≤ 10 s (p99 targets).
- Model note: memory-brain performs **no answer generation** — the answer
  model is entirely the AML platform's (per protocol). Our surface is purely
  Add/Search; changing the answer model has zero effect on our side.
