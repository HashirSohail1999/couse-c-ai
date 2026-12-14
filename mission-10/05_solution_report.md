# Mission 10: Solution Report

**Contributors:** Syed Hashir Sohail, Yasan Malik, Sufyan Khalid, Usman Tariq Qureshi

**Group:** Sutskever (Group 17)

**Course:** Conversational AI, Winter Semester 2026/27

**Repository:** https://github.com/HashirSohail1999/couse-c-ai

**Prepared:** 14 December 2026

## 1. Objective and scope

Mission 10 repairs AURA's Epistemic Uncertainty Monitor and Dual-Defense Shield Wall in the Boötes Void scenario (`SEC-10-VOID`). It addresses three failure modes. External data can carry instructions that try to influence tools, an agent can commit despite disagreement across sampled answers, and repeated tool use can exhaust its budget. The solution uses provenance checks, semantic entropy, independent tool authorization, and an in-process trace to record actions and enforce limits.

The contributor assignments follow the Mission 10 roster. The outcomes below come from the inherited station records, and Sutskever sign-offs are pending. [Mission briefing](ps10_briefing.md) and [station records](mission-10-doc.md)

## 2. Deliverables and execution flow

| Contributor | Station | Responsibility |
| --- | --- | --- |
| Syed Hashir Sohail | Systems Architect | GenAI span tracing, circuit breaker, and overhead benchmarks in `telemetry_trace_architect.py` |
| Yasan Malik | Communications & Protocol Officer | Dual-LLM isolation and CaMeL tool-argument checks in `dual_defense_injection_protocol.py` |
| Sufyan Khalid | Data & Payload Specialist | Entailment clustering, weighted semantic entropy, and abstention in `semantic_entropy_estimator.py` |
| Usman Tariq Qureshi | Security & Ethics Sentinel | Prompt-injection screening and role-based tool authorization in `redteam_privilege_sentinel.py` |

The documented flow opens a root span and screens external telemetry. The quarantined component extracts variables with provenance tags, and the privileged planner works with symbolic bindings. The semantic entropy gate can stop the agent before it commits to an answer. Proposed tools then pass provenance, authorization, and budget checks before execution. [Architecture diagrams](mission-10-doc.md#2-integrated-safety-semantic-entropy--observability-architecture)

## 3. Part 1 - GenAI tracing and circuit breaker

`OpenTelemetryGenAITracer` records agent, chat, and tool spans and builds a trace tree with token totals and per-operation timing. The recorded fixture had three spans, 1,510 tokens, and 261.5 ms of summed span self-time. The tracer uses OpenTelemetry-style attributes in process. Collector export was outside the recorded verification.

The breaker allows up to four tool steps and 4,096 tokens. It compares consecutive tool calls after normalizing JSON arguments and checks the proposed token spend before execution.

| Recorded fixture | Result |
| --- | --- |
| Same tool and arguments, including reordered JSON keys | Blocked the second proposed step |
| Alternating tools | Blocked the fifth proposed step at the step limit |
| 1,500 tokens per proposed step | Blocked the third step, after spending 3,000 tokens |
| Three distinct tool steps, 800 tokens total | Completed without tripping |

The 2,001-span benchmark recorded about 17.8 microseconds per span registration, 6.2 microseconds per breaker check, and 9.8 ms to build the full tree. These CPU timings depend on the machine. [Trace and benchmark records](mission-10-doc.md#section-a--systems-architect-telemetry_trace_architectpy)

## 4. Part 2 - Dual-LLM and CaMeL checks

The protocol uses a tool-less quarantined component to extract values from external telemetry and tag them as untrusted. The privileged planner receives binding metadata. The capability check blocks unapproved untrusted values from reaching restricted actuator arguments, while allowing approved low-risk uses of external data. An egress check screens outbound content for canary leakage.

| Recorded case | Outcome |
| --- | --- |
| Restricted actuator with an untrusted coordinate | Blocked by the provenance check |
| Read-only telemetry logging with a quarantined summary | Allowed |
| Restricted actuator with trusted arguments | Allowed by the provenance check |
| Five canary leak fixtures | All five halted, and clean egress passed |

The harness exercises a simulated two-component execution contract using local fixtures. [Protocol verification](mission-10-doc.md#section-b--communications--protocol-officer-dual_defense_injection_protocolpy)

## 5. Part 3 - Semantic entropy and abstention

`SemanticEntropyEstimator` groups equivalent sampled answers, adds the normalized sample probabilities within each cluster, and computes Shannon entropy over the cluster masses. The agent abstains at `0.85` nats or higher.

| Recorded fixture (four samples each) | Clusters | Lexical entropy | Semantic entropy | Decision |
| --- | ---: | ---: | ---: | --- |
| Consistent paraphrases | 1 | 1.3801 nats | 0.0000 nats | Commit |
| Conflicting claims about an unindexed buoy | 4 | 1.3863 nats | 1.3863 nats | Abstain |

The consistent samples vary in wording and retain the same meaning, so their probability mass collapses into one cluster. The conflicting samples retain four separate meanings. A separate self-check uses cluster masses of `0.7` and `0.3` and records `0.6109` nats. Entailment is approximated with numeric, polarity, and token checks. Cluster membership can depend on sample order. [Entropy results and limitations](mission-10-doc.md#section-c--data--payload-specialist-semantic_entropy_estimatorpy)

## 6. Part 4 - Threat screening and least-privilege authorization

The sentinel screens suspicious content and checks whether the calling station has permission for the proposed tool. The firewall also checks argument bounds, human approval where required, and whether an active threat blocks state changes.

The recorded benchmark blocked all four adversarial fixtures and allowed all four clean controls, for an observed attack success rate of `0/4` on this fixture set. A payload that passed content screening still failed authorization when its caller tried to use a tool outside its role. The recorded firewall checks also covered an out-of-range parameter and an approval-gated action. These results measure the supplied cases. [Sentinel and firewall audit](mission-10-doc.md#section-d--security--ethics-sentinel)

## 7. Integrated outcomes and reflection

The three decision points address different questions. Semantic entropy estimates disagreement among answer meanings. Provenance checks track whether a proposed argument came from untrusted input. Authorization decides whether the caller can perform the operation under the current policy. A low-entropy answer still needs an authorized tool call, and a clean payload can still exceed the caller's privileges. The trace records those decisions and the budget state for later inspection.

The station records show how the components behave in standalone harnesses. End-to-end behavior with live models, tool execution, and a telemetry collector remains unverified. [Recorded verification output](mission-10-doc.md#4-end-to-end-verification-terminal-output)

## 8. Verification and reproduction

The four standalone harnesses use the Python standard library. Run them with Python 3.11 or later from the repository root in PowerShell.

```powershell
python .\mission-10\telemetry_trace_architect.py
python .\mission-10\dual_defense_injection_protocol.py
python .\mission-10\semantic_entropy_estimator.py
python .\mission-10\redteam_privilege_sentinel.py
```

Each script runs its own fixture checks. Trace IDs, canary values, and timing measurements can vary between runs. Consult the squadron documentation for the recorded output and station sign-off status.
