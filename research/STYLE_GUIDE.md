# Corpus-Derived Style Guide

## Reference set

The principal style references are C05 (journal queue study), C09 and C25 (systems/concurrency conference papers), C12 and C13 (prefetch evaluation), C24 (microarchitectural measurement), C28 (workload-model argument), C30 (benchmarking methodology), E01 (queue-tail evaluation), and E06 (open-loop tail latency). C04 is additionally used for careful separation of queue variants. These sources were selected for topical proximity and methodological clarity, not for phrases to imitate.

## Organization

1. Use the sequence Abstract, Introduction, Background, Related Work, Problem Formulation, Operational Performance Model, Experimental Methodology, and a concise methodological Conclusion for this pre-freeze paper.
2. Open the Introduction from the system-level consequence, narrow to a concrete measurement gap, state research questions, then list contributions that actually exist at the current stage.
3. Organize Related Work by technical dimension rather than by source. Explicit comparison axes should include structure, access regularity, synchronization, topology, prefetch control, workload model, and response metric.
4. Put formal definitions before the cost model. Put experimental factors after the model so each factor corresponds to a term or competing explanation.
5. Defer Results, Discussion, result-bearing Conclusions, and recommendations until measurements exist; a methodological Conclusion may state protocol scope and blockers without outcomes.

## Abstract convention

Use one dense paragraph with four moves: operational context; precise gap in the reviewed literature; structures/factors and methodology; intended analytical and empirical contribution. The provisional abstract must contain no result adjectives, performance numbers, or recommendations. A repository status note, not publication prose, marks it for post-experiment revision.

## Paragraph and sentence density

- Prefer paragraphs of roughly four to seven sentences, each centered on one claim or design decision.
- Use compact technical sentences with explicit subjects. Longer sentences are acceptable for controlled lists of factors, but avoid nested promotional clauses.
- Define an abbreviation at first use and keep one term for each construct (for example, “end-to-end event latency,” not alternating with “response time”).

## Voice and claim types

- Use active voice for this paper's design choices (“We define,” “We measure”) and neutral passive voice for protocol constraints (“runs are classified invalid”).
- Mark cited observations as prior results and keep their scope attached to the source platform/workload.
- Mark unmeasured relationships as hypotheses. Use “is consistent with,” “may,” or “would support/reject,” not causal verbs, for counter correlations.
- Reserve “lock-free,” “wait-free,” and “linearizable” for source-backed or validation-backed properties.

## Terminology and notation

- Queue classes: **bounded SPSC ring**, **linked 1P1C FIFO**, and optional **NBLFQ MPSC instance**. Do not use “ring queue” as a proxy for all bounded queues.
- Latencies: producer lateness `D_late`, record lookup `D_lookup`, enqueue service `S_e`, admission delay `D_adm`, queue residence `D_res`, dequeue service `S_d`, post-dequeue delivery `D_del`, consumer action `D_act`, and end-to-end event latency `L`. State which intervals are nested diagnostics and which form the additive identity `L=D_adm+D_res+D_del`; do not add overlapping invocation/response diagnostics. Percentiles are written `p50`, `p90`, `p99`, `p99.9`, and `p99.99`.
- Prefetch: HW-PF state `H`; queue-nested SW-PF treatment `S(Q)`. A ring may use an arithmetic distance in slots/cache lines; the unchanged linked FIFO has only a one-hop successor policy. Separate timeliness, coverage, accuracy/usefulness, pollution, and bandwidth.
- Topology: same core via SMT (optional diagnostic), distinct cores sharing private-cache parent or LLC, cross-LLC/die, and cross-NUMA/socket. Only instantiate classes the platform exposes.
- Workload: unloaded ping-pong, sub-saturation open-loop steady state, bursty open-loop, near saturation, and overload. Offered load is `lambda`; achieved throughput is not substituted for it.
- Use binary capacity symbols (KiB, MiB) for memory and SI time units with units attached to every reported value.

## Citations

- Place citations immediately after the supported clause. Aim for at least one precise citation per material prior-work claim, without collecting unrelated sources at a paragraph end.
- Cite primary algorithm papers for queue properties and primary measurement papers for reported hardware behavior.
- Do not transfer numerical results across platforms. E04/Augur may support only abstract-level claims because its full text was inaccessible; E05/BatchQueue was inspected in full externally.
- Avoid quotations; paraphrase and narrow claims to the inspected evidence.

## Hypotheses and research questions

State each hypothesis in falsifiable comparative terms with treatment, response, interaction, matched comparison, practical bound, rejection rule, and equivalence rule. Pair it with at least one competing explanation. A null, heterogeneous, or inconclusive outcome must remain possible. RQ3 is conditional: a practical rule may be reported only after held-out validation.

## Experimental variables and validity

Use factor tables with a mandatory core and explicitly labeled optional extensions. Describe controls, timestamp boundaries, run independence, randomization/blocking, and invalid-run rules before data collection. Threats are grouped as internal, construct, external, and conclusion validity, with concrete mitigations rather than a generic disclaimer.

## Tables and figures

- Tables define factors, operational variables, exact contrasts, or cross-paper comparisons; captions state the table's purpose rather than repeat its title. Wide comparisons are split into readable portrait tables rather than forced into an undersized landscape font.
- Planned plots identify x/y variables, grouping, scale, uncertainty display, and target RQ.
- Use CCDFs for distribution tails and percentile-versus-load curves for load sensitivity; never infer a complete latency distribution from a few percentile bars.
- No placeholder numerical values are placed in axes or tables before experiment execution.

## Protocol and handoff conventions

- Separate fixed semantics from unresolved implementation, pilot, confirmatory, and submission decisions. A symbolic rule may be fixed while its platform-dependent output remains blocked.
- Use stable uppercase enum labels in non-publication artifacts, but explain the same concept in ordinary prose in the manuscript.
- State logical and physical data identity separately: every row carries run identity; producer/consumer rows join by accepted ordinal; external raw streams have immutable format, ordering, count, and checksum envelopes. State H3 access chronology operationally: validation remains sealed until the signed/checksummed selection record exists, and later unseal, evaluation, and H1/H2 release records must cross-reference immutable hashes.
- Separate run lifecycle from scientific outcome: an early failed run may legitimately have only provenance and a failure record; a completed confirmatory run needs raw-stream integrity, join audit, joined data, phase provenance, and all classification fields.
- Describe the warm-up transition as a controlled warm start with deterministic logical reset. Do not imply cache flushing or a cold-cache origin.
- Treat full outcomes, genuine effective-tail insufficiency, run invalidity, block completeness, and confirmatory estimability as separate statuses.

## Limitations language

State what the reviewed literature or platform does not establish, then describe the scope consequence. Prefer a narrow intersection claim over universal novelty language. Distinguish unavailable evidence from an experimental exclusion.

## Features not copied

- Venue-specific copyright blocks, category codes, author biographies, and two-column formatting are omitted because no target venue/template is present.
- Older papers' use of “lock-free” for loosely specified mechanisms, architecture-level memory terms in place of a language memory model, single-run speedups, and unsupported “significant” wording are not adopted.
- Source pseudocode and distinctive prose are not reproduced.
- Throughput-only evaluation and unqualified peak speedup claims are incompatible with this tail-latency study.
