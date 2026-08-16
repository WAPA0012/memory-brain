# memory-brain

**A CPU-native long-term memory module for digital-life agents.**

> Status: closed-source evaluation build — submitted to the
> [Agent Memory Leaderboard](https://agentmemoryleaderboard.ai/) (Commercial / Closed track).
> Source code is not public at this stage; this repository provides the technical
> description, evaluation results, and API contract required for evaluation.

---

## What it is

memory-brain is a standalone memory service for agents that live for months —
not a context window, and not a vector store. It exposes exactly two
operations (**Add** and **Search**, per the AML evaluation protocol) over an
internal memory network that:

- **Ingests with zero LLM calls.** Conversations, events and documents are
  chunked, embedded, and woven into a graph-structured memory store in batch
  mode. No LLM extraction per memory entry — 10k+ turns ingest in seconds on a
  laptop. This is a structural cost advantage over LLM-extraction memory
  systems (Mem0, Cognee, Zep-class designs).
- **Retrieves structurally, not just semantically.** Search combines
  vector similarity with graph traversal, usage-based reinforcement, and
  recency signals.
- **Self-organizes over time.** Frequently used memories are reinforced and
  consolidated; unused ones decay toward archive. The memory store reflects
  usage history, not a static transcript of everything ever said.

## Why this design

Long-lived agents need memory that (a) stays cheap as history grows,
(b) keeps working when the surrounding LLM changes, and (c) reflects *usage
patterns*, not only text similarity. memory-brain treats memory as a living
network maintained by local, CPU-cheap dynamics rather than as a static index
refreshed by LLM calls.

## Independent benchmark results (self-run)

Measured on [MemoryAgentBench](https://arxiv.org/abs/2507.05257) (ICLR 2026),
local reproduction, answer model step-3.7-flash (censored-thinking mode);
compared against the paper's published numbers (memory arms use GPT-4o-mini).

| Capability | memory-brain | Best published memory method | Best overall |
|---|---|---|---|
| **Conflict Resolution, single-hop (FactCon-SH 32k)** | **62.0** | MemGPT / Cognee = 28 | GPT-4o long-context = 60 |
| **Conflict Resolution, multi-hop (FactCon-MH 32k)** | **13.0** | all memory methods ≤ 3 | NV-Embed-v2 RAG = 6 |
| **Test-Time Learning (ICL macro-avg, exact match)** | **52.0** | Cognee = 35.4 (Mem0 = 3.4) | GPT-4o = 87.6 |
| Accurate Retrieval (LongMemEval-S*) | 31.7 | Mem0 = 36 | NV-Embed-v2 = 55 |

Highlights, in plain words:

- **Knowledge updates & conflict resolution: #1 overall**, ahead of GPT-4o
  full-context and all retrieval baselines on single-hop, and 2.2× the best
  score ever published on multi-hop.
- **Test-time learning: best of all memory systems tested in the paper**
  (15× Mem0, +16.6 pts over Cognee), with a pure retrieval-style ICL mechanism
  and zero training.
- **Zero-LLM ingestion** across all of the above.

Full methodology, per-task numbers, and an honest accounting of failure modes
(AR translation-layer losses, short-query classification) are in
[EVALUATION.md](EVALUATION.md).

## API contract (AML Add / Search)

The service exposes an OpenAI-agnostic HTTP JSON API (default port 18234):

| AML operation | Endpoint | Semantics |
|---|---|---|
| **Add** | `POST /api/intake` | `{text, factual?, batch?}` — writes a conversation/event/document into the memory network. Batch mode is deterministic and LLM-free. |
| **Search** | `POST /api/recall` | `{query, no_writeback: true}` — returns ranked memory records `{id, summary, activation}`; read-only, no side effects. |

Lifecycle & hygiene: `POST /api/reset` clears state between evaluation
contexts; every search is issued with write-back disabled so evaluation never
pollutes memory. Latency/capacity figures and deployment notes for the
evaluation window are in [API.md](API.md).

## Closed-source note

This repository currently contains no source code. We are submitting
through the AML closed track: a versioned, publicly reachable Add/Search
endpoint held stable for the evaluation window, with the internal
implementation private for now. **We are considering open-sourcing the core
after the first evaluation cycle.**

## Contact

Evaluation access & endpoint coordination: *（联系方式待填 — email / X / HF id）*

---

*All benchmark numbers above are self-run reproductions of public benchmarks
and are clearly separable from any future official AML results. Last updated:
2026-08-16.*
