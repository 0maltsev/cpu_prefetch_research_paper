# Prefetching and Tail Latency in Lock-Free Inter-Core Queues

## Dissertation edition

The English-language dissertation continues the protocol with the D532 exploratory results. Sections 7 and 8 report the retained measurements, paired prefetch comparisons and limits on inference. [Dissertation PDF](paper/dissertation.pdf) · [LaTeX source](paper/dissertation.tex) · [Evidence index](research/D532_DISSERTATION_EVIDENCE.md). Build this edition from `paper/` with the sequence below, using `dissertation` as the job name. The original protocol edition and its handoff are described below.

The revised dissertation can also be built offline from the sources in the accompanying `D532-review-supplement.zip`. Run `python3 verify.py` in the extracted supplement to reproduce the reported tables. The [response to the 42 review findings](research/D532_REVIEW_RESPONSE.md) records the changes and their checks. The proposed changes for a future confirmatory study are recorded in the [methods amendment](handoff/PROPOSED-PROSPECTIVE-METHODS-v1.md).

This repository contains the English-language pre-experiment research paper and the authoritative, non-executable protocol handoff for:

> *Prefetching and Tail Latency in Lock-Free Inter-Core Queues: Effects of Access Pattern, Placement, and Offered Load*

The current protocol version is **`2.0.0-pre.1`**. It is a major prerelease revision because the logical primary-data and lifecycle schemas are incompatible with `1.x`; prior hashes remain preserved in the handoff lineage. Its target state is **`READY_FOR_IMPLEMENTATION`** in a separate coding repository, while pilot and confirmatory execution remain blocked on documented implementation, physical raw encoding, platform, calibration, pilot, budget, and authorization evidence.

## Repository layout

- `paper/`: LaTeX manuscript, BibTeX database, and verified final PDF.
- `research/`: corpus index, style guide, evidence matrix, claims ledger, open questions, architecture, search log, and revision report.
- `resources/`: 28 inspected local papers plus source and checksum inventories; the corpus index adds eight external records.
- `handoff/`: protocol version/amendment lineage, implementation-decision boundaries, data dictionary, access/sealing protocol, readiness report, and seven non-executable JSON schemas.
- `EXPERIMENT_IMPLEMENTATION_SPEC.md`: normative experimental behavior and later implementation contract.
- `PROTOCOL_FREEZE_CHECKLIST.md`: normative fixed/open decision and execution-gate register.
- `AGENTS.md`: authoritative repository instructions; `AGENT.md` is a compatibility pointer only.
- `STATUS.md` and `REVISION_NOTES.md`: current state and verification trail.

## Build the manuscript

From `paper/`, use the documented sequence:

```text
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```

The verified publication artifact is `paper/main.pdf`. LaTeX intermediates are ordinary build products and are ignored by the repository packaging policy.

## Authority and amendment rule

`EXPERIMENT_IMPLEMENTATION_SPEC.md` and `PROTOCOL_FREEZE_CHECKLIST.md` are normative. The handoff schemas instantiate their logical record contracts; cross-record arithmetic, chronology, hashes, namespaces, and factorial completeness additionally require the documented semantic validator. If two normative artifacts disagree, implementation must stop at the ambiguity and a versioned, append-only amendment must resolve it.

Any change to queue algorithms, language memory ordering, record immutability, workload or phase semantics, timestamps, factors, estimands, quantiles, H1/H2 contrasts, H3 selection/access, exclusions, replacement, or the raw-data join requires an amendment and new hashes. No blocked decision may be resolved from confirmatory treatment outcomes.

## Explicit boundary

This repository contains no benchmark, analysis, plotting, build-system, hardware-control, or other experiment implementation code. It authorizes no pilot or confirmatory run, contains no empirical Results or Discussion, and makes no performance recommendation. A later implementation repository may implement the fixed semantics, but must satisfy the open readiness gates before pilot and confirmation.

The evidence-backed readiness verdict and grouped blockers are in `handoff/HANDOFF_READINESS_REPORT.md`; detailed unresolved questions are in `research/OPEN_QUESTIONS.md`.
