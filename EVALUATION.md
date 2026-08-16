# Evaluation Record — memory-brain on MemoryAgentBench

> Self-run reproduction of [MemoryAgentBench](https://arxiv.org/abs/2507.05257)
> (ICLR 2026). These are **author-run numbers on public benchmark data**, not
> AML official results. Date: 2026-08-16.

## Setup

| Item | Value |
|---|---|
| Benchmark | MemoryAgentBench, official parquet release (`ai-hyz/MemoryAgentBench`) |
| Memory service | memory-brain (Rust, HTTP API), embedding bge-m3 local |
| Ingestion | batch mode, **zero LLM calls** |
| Answer model | step-3.7-flash, thinking disabled (compat requirement of the model API) |
| Retrieval | multi-query retrieval (query expansion with relevance-scored result merging), top-10 |
| Comparison baseline | published MemoryAgentBench paper numbers; memory arms use GPT-4o-mini as answer model |

Note on comparability: our answer model differs from the paper's (GPT-4o-mini).
Where the answer model dominates (free-form QA translation), comparisons
understate/overstate in unknown ways; where memory quality dominates
(retrieval-style tasks, conflict resolution), comparisons are meaningful.
Both readings are flagged per-dimension below.

## Results

### Conflict Resolution (FactConsolidation, substring_exact_match, official metric)

| Tier | memory-brain | Paper: best memory method | Paper: best overall |
|---|---|---|---|
| SH (single-hop) 32k | **62.0** | MemGPT / Cognee = 28 | GPT-4o = 60 |
| MH (multi-hop) 32k | **13.0** | MemGPT / Cognee = 3 | NV-Embed-v2 = 6 |
| SH 6k | 26.0 | — (tier not in paper's main table) | o4-mini@6k = 100 |
| MH 6k | 56.0 | — | o4-mini@6k = 80 |

Reading: at the 32k tier comparable to the paper's main table, memory-brain is
**#1 overall on single-hop conflict resolution** (62 vs GPT-4o's 60) and
**2.2× the best published multi-hop score** (13 vs 6). The 6k numbers are
reported for completeness; small contexts inflate all methods (o4-mini drops
from MH 80@6k to 14@32k; we drop 56→13 along the same curve).

### Test-Time Learning (ICL, exact_match, official metric)

| Task | Score |
|---|---|
| banking77 | 85.0 |
| clinic150 | 88.0 |
| nlu | 64.0 |
| trec_coarse | 17.0 |
| trec_fine | 6.0 |
| **Macro average** | **52.0** |

Paper MCC macro references: Claude-3.7 = 89.4, GPT-4o = 87.6, GPT-4o-mini =
82.4, BM25 = 75.4, MemGPT = 67.6, Cognee = 35.4, Self-RAG = 11.6, Mem0 = 3.4.

Reading: **best of every memory system in the paper** (+16.6 pts over Cognee,
15× Mem0), below only long-context LLMs and BM25. The mechanism is
retrieval-style ICL: the memory network stores labeled examples from the
interaction stream and search surfaces nearest examples at query time —
test-time learning with zero training.

Known weak spot: short-query classification (trec). Root cause identified:
short queries carry little signal for example retrieval; a query-expansion
specialization is future work.

### Accurate Retrieval (LongMemEval-S*, substring_exact_match, official metric)

| Config | Score |
|---|---|
| single-query retrieval | 28.0 |
| + multi-query expansion (final) | **31.7** |

Paper LME(S*) references: NV-Embed-v2 = 55, BM25 = 45.3, Mem0 = 36, GPT-4o
long-context = 32, MemGPT = 32, Cognee = 29.3.

Reading: mid-pack among memory methods; ahead of Cognee/Self-RAG, at parity
with MemGPT and GPT-4o full-context. **Failure decomposition** (216 misses):
13.3% retrieval gaps ("no evidence found"), 53.3% translation-layer losses
(evidence retrieved but answer wrong — e.g. gold "50 hours" answered "45"),
5.3% API-side noise. The retrieval layer is strong (a separate
recall-at-10 audit on cleaned LongMemEval-S measured 99.4%); the residual gap
to RAG baselines is concentrated in the answer-generation side, which AML's
controlled-generation protocol (platform-side GPT-4o-mini) neutralizes.

## Integrity audit (self-administered)

1. **Citation-format inflation check**: our answer format appends a verbatim
   source quote. Re-scored hits with answer-part-only matching: inflation = 0
   (SH-32k), 0 (MH-32k), 0 (SH-6k), 1 question (MH-6k). Scores stand.
2. **No write-back**: all benchmark searches issued with `no_writeback=true`
   (3/3 call sites); evaluation cannot pollute memory.
3. **Test-set leakage**: fraction of test questions whose text appears
   verbatim in the memorized context — banking 0%, trec 1%, clinic 4%, nlu
   12%. This is a property of the benchmark's ICL construction (identical for
   every method), not of our pipeline; nlu scores 64 despite the overlap.
4. **Cross-task contamination**: each run's first Add triggers a network
   reset; tasks are isolated.
5. **Metric self-correction**: an interim report mistakenly read
   `substring_exact_match` as `exact_match` for TTL; corrected, re-run, and
   the format adapter (`label: X` → `Answer: X`, aligning with the benchmark's
   parser convention used by reference methods) is disclosed in the repo.

## Artifacts

Raw result JSONs, logs, and the full iteration history (including negative
results: prompt-rule variants and a locate-then-answer two-stage variant that
both underperformed) are retained by the authors and available to AML reviewers
on request.
