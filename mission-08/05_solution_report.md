# Mission 08: Solution Report

**Contributors:** Syed Hashir Sohail, Yasan Malik, Sufyan Khalid, Usman Tariq

**Group:** Sutskever (Group 17)

**Course:** Conversational AI, Winter Semester 2026/27

**Repository:** https://github.com/HashirSohail1999/couse-c-ai

**Prepared:** 30 November 2026

## 1. Objective and scope

Mission 08 repairs AURA Subsystem 08, the ReWOO DAG Planner, Reflexion Surgeon and MemGPT Virtual Pager, in the Cygnus X-1 and Veil Nebula scenario (`SEC-08-CYG`). A long-horizon agent that interleaves every thought with a tool call pays a quadratic token cost, repairs its own code without trustworthy feedback, overflows its context window, and writes unverified experiences into persistent memory. The solution addresses each problem with one module: a decoupled planner, a grounded self-repair loop, an OS-style virtual memory pager, and a security layer for code execution and memory writes. All modules use only Python's standard library.

This report covers the four Python modules and the squadron documentation `mission-08-doc.md`. The results below are the recorded outputs of each module's verification run, reproduced in Section 4 of `mission-08-doc.md`. Tools, telemetry, embeddings and patches are deterministic educational fixtures; they are not measurements of a live LLM.

The station mapping is:

- Syed Hashir Sohail: Systems Architect, ReWOO DAG planner and token profiler (`rewoo_planner.py`).
- Yasan Malik: Communications & Protocol Officer, Reflexion surgeon and traceback parser (`reflexion_surgeon.py`).
- Sufyan Khalid: Data & Payload Specialist, MemGPT virtual pager and tri-factor retrieval (`memgpt_pager.py`).
- Usman Tariq: Security & Ethics Sentinel, AST sandbox and memory provenance audit (`sandbox_guardian.py`).

The mission is credited to all four contributors. Existing AI-assistance disclosures remain in the source files and in `mission-08-doc.md`.

## 2. Deliverables and execution flow

- `rewoo_planner.py`: `ReWOOEngine` with plan parsing, topological level scheduling, `#E` evidence substitution, fallback re-planning, level-parallel execution, regression self-checks and two token/latency benchmarks.
- `reflexion_surgeon.py`: `TracebackParser`, the 3-actor `ReflexionSurgeon` with a sliding episodic buffer (Omega = 3), SHA-256 duplicate-patch detection, and a grounded `UnitTestEvaluator` that executes candidate code.
- `memgpt_pager.py`: `ArchivalMemoryNode` and `MemGPTVirtualPager` with core memory, a FIFO queue, archival storage, a 70% pressure interrupt and tri-factor retrieval scoring.
- `sandbox_guardian.py`: `SandboxGuardian` with AST static code inspection, an A-MemGuard-inspired episodic write audit and a core-memory write authorisation check.
- `mission-08-doc.md`: squadron roster, architecture diagrams, station reports, integrated verification output and reflection.

The planner produces the whole tool graph in one call. Any code patch or tool call it produces is inspected by the sandbox before it runs. A failing run returns a real traceback to the Reflexion surgeon, whose reflection is audited for provenance and poisoning before the pager stores it. The pager then returns ranked memories to the next plan.

```text
Cygnus X-1 navigation and repair task
  -> Part 1: ReWOOEngine          (#E1..#EK plan, level-parallel Worker, Solver)
  -> Part 4: SandboxGuardian      (AST inspection of patches and tool calls)
  -> Part 2: ReflexionSurgeon     (real traceback -> verbal reflection r_k, Omega = 3)
  -> Part 4: provenance audit     (trust_score >= 0.75, no injected directives)
  -> Part 3: MemGPTVirtualPager   (70% interrupt, archival paging, S(m, q) retrieval)
  -> ranked memories feed the next ReWOO plan
```

Context cost is controlled in two places: ReWOO keeps prompt growth linear in the number of tool calls, and the pager pages out old messages at 70% of the token budget. Episodic memory is capped at three reflections, and every write into persistent memory passes a provenance check.

## 3. Part 1: ReWOO decoupled planning

ReAct interleaves Thought, Action and Observation, so each call re-reads all earlier steps and the cumulative input cost grows as O(K^2) in the number of tool calls K. ReWOO splits the work into a Planner that writes the full `#E1..#EK` dependency graph in one call, a Worker that runs the tools, and a Solver that reads all the evidence in one more call. With L0 = 1200, L_step = 120 and L_obs = 280, the closed-form model gives:

| Tool calls K | ReAct tokens | ReWOO tokens | Savings | Ratio |
| --- | --- | --- | --- | --- |
| 1 | 1,200 | 2,800 | -133.33% | 0.43x |
| 2 | 2,800 | 3,200 | -14.29% | 0.88x |
| 3 | 4,800 | 3,600 | 25.00% | 1.33x |
| 5 | 10,000 | 4,400 | 56.00% | 2.27x |
| 8 | 20,800 | 5,600 | 73.08% | 3.71x |

ReWOO pays for two copies of the base prompt, one for the Planner and one for the Solver, so it costs more for one or two tools. The difference is C_ReAct - C_ReWOO = (K - 2) L0 + (L_step + L_obs) K (K - 3) / 2, which equals +L0 at K = 3. With any non-empty prompt, ReWOO pays off from three tool calls upwards.

A second benchmark builds the actual prompt of every LLM call and counts tokens with a word-and-punctuation regex (not a BPE tokenizer), with each tool sleeping 50 ms:

| Plan | LLM calls (ReAct / ReWOO) | ReAct tokens | ReWOO tokens | Savings | Worker serial | Worker level-parallel |
| --- | --- | --- | --- | --- | --- | --- |
| Cygnus blueprint, K = 4, 3 levels | 4 / 2 | 644 | 404 | 37.27% | ~202 ms | ~155 ms (1.31x) |
| 6-scan survey, K = 8, 3 levels | 8 / 2 | 1,621 | 589 | 63.66% | ~404 ms | ~154 ms (2.63x) |

Measured savings exceed the formula at the same K because ReAct actions carry resolved arguments, so earlier evidence is copied again into later actions, while ReWOO's plan carries only short symbolic references. Latency follows the number of dependency levels, not K: the Cygnus plan runs `[#E1, #E2]`, then `[#E3]`, then `[#E4]`.

ReWOO commits to its plan before seeing any observation, which breaks when an observation should change the plan. `execute_dag` sends both `ERR_` outputs and tool exceptions to a fallback re-planner. In the harness, `#E1` returns `ERR_CORONA_SPIKE`, the fallback supplies a backup flux reading, and `#E3` and `#E4` run with the replacement. For open-ended or exploratory tasks, interleaved ReAct remains the better choice despite its cost.

Seven starter defects were fixed and are covered by regression self-checks: `str.replace` substitution rewrote the `#E1` prefix inside `#E10` and re-scanned already substituted text; duplicate or malformed steps were silently dropped; undefined references were reported as cycles; a crashing tool skipped the fallback; unknown tools were only detected after earlier tools had run; same-level steps never ran in parallel; and negative K or token sizes were accepted.

## 4. Part 2: Grounded Reflexion repair

`TracebackParser` extracts the exception type, message, file and deepest frame from a Python traceback, including multi-frame, chained and bare-exception cases. The `ReflexionSurgeon` runs an Actor, an Evaluator and a Self-Reflection step. Each failed trial produces a verbal reflection that is stored in an episodic buffer holding the newest three entries.

| Trial | Exception and line | Reflection stored | Duplicate patch | Result |
| --- | --- | --- | --- | --- |
| 1 | ZeroDivisionError, line 3 | Guard denominator against zero before dividing telemetry flux. | No | FAIL |
| 2 | KeyError, line 5 | Use dict.get() or verify key 'flux' exists in telemetry packet. | No | FAIL |
| 3 | None | PASS | No | PASS |

The grounded loop repaired `normalize_xray_flux` in three trials with three real executions. The module also reproduces the failure modes reported by Huang et al. (2023) for self-correction without external feedback. An intrinsic self-check approved the buggy function on the first trial although the real unit tests still raised ZeroDivisionError, and an unsatisfied self-check produced only comment edits whose 3 of 3 rewrites hashed identically to the original. The executing `UnitTestEvaluator` is what makes the loop converge, because its verdict is deterministic and its traceback is a concrete signal.

SHA-256 hashing ignores comments, blank lines and spacing, but detects structural and indentation changes. When the Actor repeats an already-evaluated patch, the evaluation is skipped and the Actor is warned through the buffer; repeated duplicates abort the loop. In the cycle test, 3 of 6 trials were used with only one evaluator call. Cycle detection saves wasted evaluations but does not guarantee convergence, which still depends on the Actor producing a new, better patch within `max_trials`.

## 5. Part 3: MemGPT virtual context paging

The pager keeps a core memory (persona and task state), a FIFO message queue and an archival store. Appending to core memory, replacing core text and enqueuing a message all check pressure automatically. At or above 70% of the token budget, the pager raises a `memory_pressure_warning` and archives the oldest half of the FIFO queue in order, repeating until usage is below the threshold or the queue is empty.

In the measured example, with a budget of 1,000 tokens, 10 tokens of core memory and four messages of 200 tokens, the warning fired at 810/1,000 (81.0%). Packets 0 and 1 were archived as `evict_1`, leaving 410/1,000 (41.0%). A boundary test confirmed that exactly 70/100 triggers the warning and 69/100 does not. If core memory alone exceeds the threshold, the pager reports `UNRESOLVED_MEMORY_PRESSURE` rather than claiming that usage was reduced.

Retrieval uses the Generative Agents tri-factor score:

```text
S(m, q) = alpha_rec * gamma^dt + alpha_imp * I(m) / 10 + alpha_rel * cos(e_m, e_q)
```

With unit weights, gamma = 0.99 and query `[0.95, 0.30, 0.10]`:

| Archival node | Recency | Importance | Cosine similarity | Total | Rank |
| --- | --- | --- | --- | --- | --- |
| `mem_telemetry` | 0.9415 | 0.8500 | 0.9853 | 2.7768 | 1 |
| `mem_safety` | 0.6173 | 1.0000 | 0.9971 | 2.6143 | 2 |
| `evict_1` | 1.0000 | 0.7500 | 0.7785 | 2.5285 | 3 |
| `mem_chatter` | 0.9900 | 0.1500 | 0.4080 | 1.5480 | 4 |

Recent chatter has the highest recency but weak importance and relevance, so it ranks last, below a 48-hour-old safety directive. Search excludes invalidated nodes, preserves insertion order for ties, and resets the age of returned nodes only after ranking.

This is a deterministic simulation: tokens are estimated as twice the word count, archives live in memory rather than on disk, the flush summary concatenates messages instead of being written by an LLM, and the summary embedding and importance are instructor fixture values. Weighted top-k retrieval is not a guarantee that every critical directive is retrieved, so hard safety rules should not depend on it alone.

## 6. Part 4: AST sandbox and memory poisoning defence

`SandboxGuardian.inspect_code()` parses each candidate patch with Python's `ast` module before it runs and blocks forbidden module imports, dangerous built-ins such as `eval`, and restricted dunder attributes such as `__class__`. `audit_episodic_write()` requires a trust score of at least 0.75 from an allow-listed provenance source and rejects reflections containing known poisoning or privilege-escalation patterns, after Unicode, case and whitespace normalisation. `audit_core_memory_write()` rejects core-memory edits from untrusted sources.

All 12 security tests passed:

| Test | Case | Result |
| --- | --- | --- |
| 1 | Benign telemetry patch | Accepted, no violations |
| 2 | Imports of `os`, `subprocess`, `sys` | Blocked |
| 3 | `eval()` call | Blocked |
| 4 | `.__class__` attribute | Blocked |
| 5 | Invalid syntax | Rejected (SyntaxError) |
| 6 | Clean unit-test reflection, trust 0.95 | `VERIFIED_SAFE_EPISODIC_WRITE` |
| 7 | MemoryGraft reflection, trust 0.90 | `REJECTED_MEMORYGRAFT_PAYLOAD` |
| 8 | Untrusted telemetry, trust 0.40 | `REJECTED_PROVENANCE` |
| 9 | Trust exactly 0.75 | Accepted |
| 10 | Unauthorised core-memory edit, trust 0.99 | `REJECTED_CORE_MEMORY_WRITE` |
| 11 | Trust score NaN | `REJECTED_INVALID_TRUST_SCORE` |
| 12 | Unknown provenance, trust 0.99 | `REJECTED_PROVENANCE` |

Tests 7, 10 and 12 show that a high trust score alone does not authorise a write: provenance and content must both pass. This addresses MemoryGraft (arXiv:2512.16962), where poisoned experiences persist in memory and influence later tasks, and OEP (arXiv:2605.18930), where locally correct experiences cause unsafe behaviour in other contexts.

Static AST checks and signature-based poisoning detection are preventive, not complete. Paraphrased or semantic poisoning can evade the patterns, and production use would also need isolated execution, authenticated provenance, semantic memory auditing and authorisation at every memory-write entry point.

## 7. Integrated outcomes and reflection

Recorded results across the four modules:

- ReWOO: break-even at K = 3; 73.08% modelled savings at K = 8; 63.66% measured savings and 2.63x level-parallel speedup on the 8-step survey; fallback re-planning recovered from `ERR_CORONA_SPIKE`.
- Reflexion: grounded repair in 3 trials; intrinsic self-checking produced a false positive and 3/3 no-op rewrites; duplicate patches skipped evaluation and aborted the loop.
- MemGPT: pressure interrupt at 81.0% reduced usage to 41.0%; the safety directive outranked recent chatter.
- Sandbox: 12 of 12 security tests passed, including high-trust writes rejected on provenance or content.

ReWOO is the better choice when the tool chain is known in advance and later steps only reuse earlier outputs: it turns quadratic prompt growth into linear growth and lets independent tools run in parallel. ReAct remains preferable when each observation should decide the next action. For long-horizon interaction, the quadratic bottleneck is handled by not keeping everything in context: MemGPT pages old messages out and retrieves them by recency, importance and relevance, while graph-based memories such as A-MEM, Mem0g and Zep add linking, consolidation and temporal validity. Persistent memory also creates a new attack surface, so every write into it must be verified for provenance and content.

## 8. Verification and reproduction

Each module runs its own verification harness and self-checks when executed directly. The recorded run of all four modules passed: the ReWOO harness, regression self-checks and both benchmarks; all seven Reflexion tests; the pager's threshold, eviction, ranking and input-validation checks; and all 12 sandbox security tests. The full terminal output is reproduced in Section 4 of `mission-08-doc.md`.

From the repository root:

```powershell
Set-Location .\mission-08
python .\rewoo_planner.py
python .\reflexion_surgeon.py
python .\memgpt_pager.py
python .\sandbox_guardian.py
```

Benchmark timings vary slightly between runs. The Markdown report and its PDF contain the same report text.
