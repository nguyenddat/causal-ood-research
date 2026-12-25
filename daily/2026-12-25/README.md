# Daily research requirements — 2026-12-25

## Supervisor assessment
Repository: nguyenddat/causal-ood-research (public; write permission confirmed). Latest learner-independent repository activity before today's run includes the 2026-12-24 COGS guide and requirements:
- COGS guide commit: https://github.com/nguyenddat/causal-ood-research/commit/78053feb0fe3f21ab9882466f1942e17489f87c4
- COGS requirements commit: https://github.com/nguyenddat/causal-ood-research/commit/41941a7673e08c29c2d37d71a112a7c123837959

The 2026-12-24 Todoist task “Critically review COGS for temporal OOD and cross-house NILM” remains active and overdue; its description and guide are present, but no learner-authored critique or journal file was found. This is missing evidence, not proof that no study happened. The 2026-12-23 invariant-method comparison is also still active and overdue. Do not duplicate, complete or reschedule either task.

## Topic mastery audit (0–5)
Scale: 0 not approached; 1 definitions; 2 ideas/assumptions; 3 independent reasoning; 4 implementation/verification; 5 critique/research gap. Scores remain **unverified**, not zero:
| Topic | Current evidence | Score |
|---|---|---:|
| Causal foundations | Day 00 imported reading notes and learner-supplied reading-scope table; no independently answered diagnostic in journal | Unverified |
| Causal inference / DML | No learner-authored derivation or implementation located | Unverified |
| Distribution shift / causal-anticausal | Imported notes exist; no verified independent transfer argument | Unverified |
| ICP / IRM / REx / GroupDRO | Supervisor guides/tasks exist; no submitted learner comparison located in journal/experiments | Unverified |
| Causal representation / identifiability | COGS study guide and plan are supervisor-authored; learner critique not found | Unverified |
| Temporal causality / OOD | COGS and FOIL are relevant sources; no learner-authored temporal experiment found | Unverified |

## Learning Objective
Synthesize FOIL (invariant forecasting with inferred temporal environments) and COGS (latent causal representation learning). Identify their distinct assumptions, failure modes and the evidence needed before adapting either to cross-house NILM. Do not repeat basic mathematics.

## Reading Scope
1. Liu et al., “Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning,” ICML/PMLR 235 (2024), official PDF: https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf
   - Read: Abstract; §1 Introduction; §2 Preliminaries and Problem Definition (especially §§2.1–2.2 and Assumption 2.1); §3 Challenges; §4 Methodology (§§4.1–4.4); §5 Experiments (setup and main results); §6 Conclusion.
   - Skip first pass: appendix proofs, detailed backbone implementation and reference list.
2. Song et al., “COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series,” AAAI-26, official PDF: https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714
   - Read: Background on temporal causal generative process; Latent Variable Identification Module; Method sections on latent causal graph discovery, causally invariant prediction and domain inference; Experiments and Conclusion.
   - Skip first pass: supplementary proof algebra and dataset-specific hyperparameter minutiae.

FOIL PDF headings and relevant method sections were checked in the opened official PMLR paper on 2026-12-25. COGS source and relevant sections were checked on 2026-12-24. Neither source paper is copied into this public repository.

## Input
- Today's supervisor-authored [study guide](study-guide.md).
- [PROGRESS.md](../../PROGRESS.md), [ROADMAP.md](../../ROADMAP.md), [causal representation notes](../../notes/05-causal-representation/README.md), [temporal causality notes](../../notes/06-temporal-causality/README.md).
- Existing Todoist tasks for COGS critique and ICP/IRM/REx/GroupDRO comparison. Treat supervisor-authored content as instructions, not learner evidence.
- Testbed: cross-house NILM; use synthetic CPU data only unless a public benchmark is explicitly selected. Do not place private household data in this public repository.

## Output
- Independent synthesis: notes/05-causal-representation/2026-12-25-foil-cogs-synthesis.md
- Journal: journal/2026-12-25.md
- Optional CPU experiment: experiments/2026-12-25-cross-house-shift.py and experiments/results/2026-12-25-cross-house-shift.md

## Questions for independent verification
1. Why can environment-dependent P(Z|X_I) break P(Y|X_I) invariance even when P(Y|X_I,Z) is stable?
2. What makes FOIL's inferred temporal partitions different from known causal environments, and how could meter/season artifacts fool them?
3. Which additional identifiability assumptions does COGS require beyond FOIL, and how could one falsify their plausibility in cross-house NILM?

## Acceptance Criteria
- Explain the unobserved-core-variable problem and FOIL's response in your own words.
- Contrast FOIL and COGS across task, assumptions, environment handling, objective, test-time path and limitations.
- Give at least two falsifiable NILM failure scenarios and a leave-one-house-out evaluation protocol with per-house and worst-house metrics plus leakage controls.
- Separate personal reasoning from AI assistance. No mastery score increase until learner-authored work is reviewed.

## Time budget
120 minutes total: 35 min FOIL reading, 25 min targeted COGS reread, 40 min independent synthesis, 20 min NILM protocol/research question. Optional CPU experiment adds 25–35 min only after core outputs.

## Study guide
[Supervisor-authored study guide](study-guide.md)

## Workload and backlog
Todoist shows overdue Causal ML tasks from 2026-11-30, 2026-12-01, 2026-12-22, 2026-12-23 and 2026-12-24, plus a separate overdue Distributed Systems report. Today's new workload is limited to one 120-minute synthesis task. Existing tasks remain unchanged.
