# Daily research requirements — 2026-12-26

## Supervisor audit and comparison
The latest repository commits are still the supervisor-authored 2026-12-25 FOIL–COGS guide and daily requirements:
- [Daily requirements commit](https://github.com/nguyenddat/causal-ood-research/commit/356c32842fb5a79f7c0e248a2af4b661e45d3a78)
- [Study guide commit](https://github.com/nguyenddat/causal-ood-research/commit/fe03920e5ecbecdbcaa5b722de120d903dd4063a)

No newer commit appeared after those commits in the repository's latest-commits endpoint. The previous day's plan requested an independent synthesis in `notes/05-causal-representation/2026-12-25-foil-cogs-synthesis.md` and a learner journal in `journal/2026-12-25.md`; neither was evidenced in the visible commit history. This is not proof that no study occurred. Today prioritizes independent verification rather than repeating the previous reading task.

`PROGRESS.md` remains unchanged: all six areas are marked Unverified. The 2026-12-25 supervisor-created study guide and plan are not learner-authored evidence. The journal directory and topic directories could not be enumerated through the current GitHub connector call; direct checks of `journal/2026-12-24.md`, `journal/README.md`, and `notes/README.md` returned not found. `questions/README.md` and `experiments/README.md` exist but contain only instructions/templates, not learner results.

## Mastery audit (0–5)
Scale: 0 not approached; 1 definitions; 2 ideas/assumptions; 3 independent reasoning; 4 implementation/verification; 5 critique/research gap.

| Topic | Score | Evidence and interpretation |
|---|---:|---|
| Causal foundations | Unverified | Day 00 notes were imported earlier, but independent diagnostic answers were not located in journal. |
| Causal inference / DML | Unverified | No learner-authored derivation or implementation located. |
| Distribution shift / causal-anticausal | Unverified | Prior reading notes exist; independent cross-environment derivation not verified. |
| ICP / IRM / REx / GroupDRO | Unverified | Supervisor-authored comparison plan exists; learner comparison/counterexample not found. |
| Causal representation / identifiability | Unverified | COGS guide exists; no independent identifiability critique located. |
| Temporal causality / OOD | Unverified | FOIL/COGS papers and supervisor synthesis exist; no learner experiment or independent protocol located. |

Do not convert Unverified into zero and do not increase mastery based on generated guides.

## Learning Objective
Independently falsify or qualify the assumptions behind FOIL and COGS, and design a leakage-safe cross-house NILM evaluation that separates predictive robustness from causal identification.

## Reading Scope
1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning*, ICML 2024, [official PMLR PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf).
   - Read: §2 Preliminaries and Problem Definition (including Assumption 2.1); §3 Challenges; §4 Methodology (environment inference and invariant learning); §5 Experiments (setup, environment construction and ablations); §6 Conclusion.
   - Skip today: appendix proofs and backbone-specific implementation details.
2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26, [official AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714).
   - Read: temporal causal generative-process background; latent-variable identification; causal/non-causal latent graph discovery; prototype-based domain inference; experiments and conclusion.
   - Skip today: supplementary proof algebra and per-dataset hyperparameter minutiae.

URLs and named sections were checked against the official papers on 2026-12-26. Source papers are not copied into this public repository.

## Input
- [Today's supervisor-authored study guide](study-guide.md).
- [PROGRESS.md](../../PROGRESS.md) and [ROADMAP.md](../../ROADMAP.md).
- [Previous day's FOIL–COGS requirements](../2026-12-25/README.md) and [previous study guide](../2026-12-25/study-guide.md).
- Existing Todoist tasks: ICP/cross-house NILM, invariant-method comparison, COGS critique, and FOIL–COGS synthesis. These remain overdue; do not duplicate, complete, delete or reschedule them.
- Use synthetic CPU data only. Do not commit private household data.

## Output
- Required: `journal/2026-12-26.md` — independent answers to exercises 1–5, uncertainty log and AI-assistance disclosure.
- Optional: `experiments/2026-12-26-assumption-falsification.py` and `experiments/results/2026-12-26-assumption-falsification.md`.
- Do not overwrite or edit existing learner notes/results.

## Questions for assessment
1. Give a concrete SCM where inferred temporal groups reflect meter calibration or season rather than causal mechanisms. What diagnostic would reveal this?
2. Why can two observationally equivalent latent SCMs make COGS-style latent causal interpretation non-identifiable from the available NILM measurements?
3. What does leave-one-house-out evaluation establish, and what does it still fail to establish about causal identification?

## Acceptance Criteria
- Explain FOIL's inferred environments versus actual causal environments.
- Present one falsifiable FOIL failure mode and one COGS latent-identifiability challenge.
- Explain why finite-sample predictive invariance is not causal identification.
- Specify chronological, leave-one-house-out splits with preprocessing fitted only on training houses; report per-house and worst-house metrics.
- Journal answers are learner-authored and clearly distinguish AI assistance. No mastery increase until reviewed.

## Time budget
120 minutes: 20 min targeted reading, 55 min independent reasoning, 25 min write-up, 20 min evaluation protocol. Optional synthetic CPU test adds 30–40 minutes only if the core answers are complete.

## Study guide
[Study guide — Independent falsification of FOIL/COGS assumptions](study-guide.md)

## Todoist workload
Six overdue items were found in the target project, dated 2026-11-30, 2026-12-01, 2026-12-22, 2026-12-23, 2026-12-24 and 2026-12-25. A separate overdue Distributed Systems task also exists outside this project. Keep today's workload to one focused 120-minute block. The existing 2026-12-25 FOIL–COGS task is still outstanding; a new task today is a distinct independent falsification checkpoint, not a replacement. No old task is changed.
