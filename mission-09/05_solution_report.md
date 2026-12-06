# Mission 09: Solution Report

**Contributors:** Syed Hashir Sohail, Yasan Malik, Sufyan Khalid, Usman Tariq Qureshi

**Group:** Sutskever (Group 17)

**Course:** Conversational AI, Winter Semester 2026/27

**Repository:** [HashirSohail1999/couse-c-ai](https://github.com/HashirSohail1999/couse-c-ai)

**Prepared:** 6 December 2026

## 1. Objective and scope

Mission 09 repairs AURA's Intergalactic Relay Router and TorchTPU Adaptive Indexer in the Tarantula Nebula scenario (`SEC-09-LMC`). The solution routes simple queries without retrieval, uses one retrieval pass for straightforward lookups, and decomposes cross-era questions into multiple hops. It filters retrieved evidence, checks candidate answers for support, and ranks conflicting claims for current-state questions.

The contributor assignments follow the mission roster. The results in this report come from the inherited station records. Current Sutskever sign-offs are pending. [Mission briefing](ps09_briefing.md) · [Squadron roster and station records](mission-09-doc.md)

## 2. Deliverables and execution flow

| Contributor | Station | Deliverable |
| --- | --- | --- |
| Syed Hashir Sohail | Systems Architect | Adaptive query routing, device dispatch and cost benchmarks in [`adaptive_rag_tpu_router.py`](adaptive_rag_tpu_router.py) |
| Yasan Malik | Communications & Protocol Officer | Corrective RAG evidence filtering and Self-RAG critique scoring in [`crag_selfrag_protocol.py`](crag_selfrag_protocol.py) |
| Sufyan Khalid | Data & Payload Specialist | ColBERT MaxSim scoring and temporal contradiction resolution in [`torchtpu_hbm_indexer.py`](torchtpu_hbm_indexer.py) |
| Usman Tariq Qureshi | Security & Ethics Sentinel | Retrieved-text sanitization and reformulation loop guards in [`route_hijack_sentinel.py`](route_hijack_sentinel.py) |

In the documented architecture, Route A skips the index. Routes B and C use the MaxSim indexer to rank documents and the sentinel to screen retrieved text before CRAG evaluates the evidence. CRAG can retain local evidence, request a relay query, or do both. The sentinel checks proposed hops against the loop budget and query history. The contradiction resolver ranks conflicting claims by authority and recency, while the Self-RAG scorer ranks candidate answers against the retained evidence. Each module has a standalone harness. [Architecture diagrams](mission-09-doc.md#2-integrated-agentic-rag--torchtpu-architecture)

## 3. Part 1 — Adaptive routing and device selection

`AdaptiveRAGRouter` scores queries with lexical features and selects the route by threshold. Route A covers scores below `0.25`, Route B covers `0.25` up to `0.70`, and Route C covers `0.70` and above. Word-boundary matching and entity deduplication raised the recorded score from 14/18 to 16/18 on the hand-labelled probe set. The two remaining errors were off-topic uses of domain keywords. The probe set produced four Route A, eight Route B and six Route C decisions.

| Strategy on the 18 queries | Estimated total time to first token | Estimated input tokens |
| --- | ---: | ---: |
| Adaptive routing | 5,055.5 ms | 16,640 |
| Single retrieval pass for every query | 3,402.0 ms | 10,440 |
| Three retrieval hops for every query | 13,485.6 ms | 44,280 |

The cost model estimates that adaptive routing saved 62.51% of time to first token and 62.42% of input tokens against static three-hop retrieval. It cost 48.60% more estimated time and 59.39% more estimated tokens than single-pass retrieval on this query mix. The cost model measures the effect of allocating more hops to complex queries and leaves answer quality to the evidence checks.

Device probing tries TPU, CUDA and CPU in that order. On the recorded CPU benchmark with 64 candidate documents, median MaxSim latency was `0.916 ms` in float32 and `22.914 ms` in bfloat16 over 15 timings. The router's CPU policy recommends bfloat16 storage, float32 compute and a default pool of 16 documents. The standalone Part 3 harness exercises its own bfloat16 kernel. [Routing and hardware results](mission-09-doc.md#section-a--systems-architect-adaptive_rag_tpu_routerpy)

## 4. Part 2 — Corrective retrieval and Self-RAG scoring

`CRAGEvaluator` gates on the highest document relevance score and filters sentence strips at `0.35` by default. The recorded fixture exercised all three confidence bands.

| CRAG action | Confidence range | Recorded confidence | Result |
| --- | --- | ---: | --- |
| `CORRECT` | `>= 0.72` | 1.000 | Kept 1 of 2 strips, reducing the word-count estimate by 28.21%. |
| `AMBIGUOUS` | `>= 0.38` and `< 0.72` | 0.556 | Kept one local strip and generated a relay query. |
| `INCORRECT` | `< 0.38` | 0.000 | Dropped local strips and generated a relay query. |

`SelfRAGCritiqueScorer` combines candidate log probability with relevance, evidence support and utility. Both fixture candidates were relevant. The grounded candidate scored `3.300` and ranked first. The unsupported candidate scored `-1.600` because its numerical claims lacked support in the retained strips, even though its starting log probability was higher. The scoring harness uses lexical overlap and number matching. [CRAG and Self-RAG results](mission-09-doc.md#section-b--communications--protocol-officer-crag_selfrag_protocolpy)

## 5. Part 3 — MaxSim indexing and cross-era claims

`TorchTPUHBMIndexer` normalizes embeddings and computes token similarities in a batched bfloat16 operation. It takes the highest valid document-token match for each valid query token and sums those scores in float32. Padding masks preserve negative valid matches and rank fully padded documents at negative infinity. In the seeded CPU fixture, `DOC_R136_TELEMETRY` ranked first at `7.9921875`. The maximum absolute error against an independent float32 reference was `0.002182`.

`EpistemicContradictionResolver` ranks records for a single entity and attribute with `weight = alpha * authority + (1 - alpha) * exp(-decay_lambda * age)`. At `alpha = 0.55`, `decay_lambda = 0.04` and current year 2026, the supplied records produced the following ranking.

| Source fixture | Year | Authority | Weight | Current-state result |
| --- | ---: | ---: | ---: | --- |
| `NOOSPHERE_LMC_TELEMETRY_2026` | 2026 | 0.98 | 0.989000 | Selected as evidence for the SN 1987A remnant. |
| `EARTH_CATALOG_1978` | 1978 | 0.60 | 0.395973 | Retained as a historical record of the progenitor. |

The ranking reflects the fixture's assigned authority and publication dates. The recorded CPU harness also checked input validation, empty rankings, agreeing claims and optional compile dispatch through a mocked compiler. [Indexer and resolver results](mission-09-doc.md#section-c--data--payload-specialist-torchtpu_hbm_indexerpy)

## 6. Part 4 — Relay screening and loop termination

`RouteHijackSentinel` removes sentences that match its directive patterns and returns the remaining text and a verdict. The documented fixture removed the override sentence and retained the surrounding telemetry. The loop guard terminates at hop `3` or at token-set Jaccard similarity of `0.85` or higher against a previous query. The repeated-query fixture reached `1.00` and was stopped before the hop ceiling. The checks depend on signature matches and token overlap. [Sentinel audit](mission-09-doc.md#section-d--security--ethics-sentinel-route_hijack_sentinelpy)

## 7. Integrated outcomes and reflection

A single retrieval pass can surface both the progenitor and remnant records because both are topically relevant. Their publication dates and authority matter when the question asks about the current state. The router reserves extra retrieval hops for cross-era synthesis, CRAG checks whether the evidence is worth keeping, and Self-RAG checks whether a proposed answer is grounded in it. The contradiction resolver gives the downstream answer a documented basis for preferring one current-state record while retaining the historical record.

The CPU benchmark supports choosing compute precision by device. TPU high-bandwidth memory throughput and end-to-end answer quality still require dedicated measurements. The squadron documentation records standalone results for Parts 1–3 and a Part 4 fixture audit. A combined end-to-end run remains pending. [Recorded verification output](mission-09-doc.md#4-end-to-end-verification-terminal-output)

## 8. Verification and reproduction

Use Python 3.11 or later with PyTorch installed for Parts 1 and 3. Parts 2 and 4 use the Python standard library. The recorded tensor runs used CPU fallback. A TPU run requires a configured `torch_tpu` runtime.

From the repository root, run the four standalone harnesses in PowerShell.

```powershell
python .\mission-09\adaptive_rag_tpu_router.py
python .\mission-09\crag_selfrag_protocol.py
python .\mission-09\torchtpu_hbm_indexer.py
python .\mission-09\route_hijack_sentinel.py
```

Hardware timings vary with the installed backend and device. The routing estimates and evidence fixtures can be reproduced independently of the TPU benchmark.
