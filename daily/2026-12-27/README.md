# Daily research requirements — 2026-12-27

## Supervisor review
Latest repository commits are supervisor-authored on 2026-12-26:
- [Daily requirements commit](https://github.com/nguyenddat/causal-ood-research/commit/01691ed3b110b7f289e6be3748170d65f01465a3)
- [Study guide commit](https://github.com/nguyenddat/causal-ood-research/commit/a0369488243cd00979aa1fef521c1fb87beeadb1)

No learner-authored commit followed them. This is not evidence that no study occurred. The prior plan requested `journal/2026-12-26.md`; direct lookup returned 404. `journal/README.md` and `notes/README.md` also returned 404. `questions/README.md` and `experiments/README.md` remain templates. Do not infer that nested folders are empty from these failed probes.

## Mastery audit (0–5)
Scale: 0 not approached; 1 definitions; 2 ideas/assumptions; 3 independent reasoning; 4 implementation/verification; 5 critique/research gap. Unverified is not zero.

| Topic | Score | Evidence |
|---|---:|---|
| Causal foundations | Unverified | No new learner-authored derivation found. |
| Causal inference / DML | Unverified | No learner-authored estimator derivation or implementation found. |
| Distribution shift / causal-anticausal | Unverified | No independent cross-environment argument found in latest reviewed files. |
| ICP / IRM / REx / GroupDRO | Unverified | Existing comparison task remains overdue; no learner output located. |
| Causal representation / identifiability | Unverified | Supervisor guide exists; learner-authored identifiability critique not located. |
| Temporal causality / OOD | Unverified | FOIL/COGS material exists; no learner experiment/protocol located. |

AI-authored plans and guides are not mastery evidence.

## Workload decision
The target Todoist project has seven active overdue tasks dated 2026-11-30 through 2026-12-26. The account-wide overdue query surfaced the same seven target-project tasks; the connector did not expose a separate additional overdue task in this run. Do not move, complete, delete, or duplicate them. Keep today's work to one 90-minute consolidation block, rather than adding another paper-reading assignment.

## Learning Objective
Convert the FOIL/COGS critique into falsifiable NILM shift hypotheses, distinguishing calibration-induced distribution shift from a change in the appliance mechanism. Specify what predictive evaluation can and cannot prove about causal identification.

## Reading Scope
1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning*, ICML 2024: [official PMLR page](https://proceedings.mlr.press/v235/liu24ae.html), [official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf). Read problem setup, unobserved core-variable and environment-label challenges, FOIL method, experiments/ablations, conclusion. Skip appendix proofs and backbone implementation details.
2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26: [official AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714). Read Introduction; Background → Temporal Causal Generative Process; Latent Variable Identification Module → Identifiability of Latent Variables; Method → Causal Featurizer/graph discovery and Domain Inference; experiments/conclusion. Skip supplementary proof algebra and hyperparameter minutiae.

Official source URLs and section headings were checked on 2026-12-27. Do not redistribute source-paper text.

## Input
- [Today's supervisor-authored study guide](study-guide.md).
- [PROGRESS.md](../../PROGRESS.md), [ROADMAP.md](../../ROADMAP.md).
- [Previous daily requirements](../2026-12-26/README.md) and [previous study guide](../2026-12-26/study-guide.md).
- Existing Todoist tasks in project `6j66Wrx693xFV8w5`; keep all old tasks unchanged.
- Basic probability and Python/NumPy are assumed; no basic-math review.

## Output
- Required: `journal/2026-12-27.md` — five independent answers, claim table, uncertainty log, AI-assistance disclosure.
- Optional CPU experiment: `experiments/2026-12-27-calibration-vs-mechanism.py` and `experiments/results/2026-12-27-calibration-vs-mechanism.md`.
- Do not edit existing learner notes/results or commit private household data.

## Questions for assessment
1. Give two SCMs: one with meter calibration shift only, one with a true appliance power-mechanism change. What observable evidence could distinguish them?
2. Under what assumptions can temporal nonstationarity help identify latent variables in COGS, and which assumption is most questionable in cross-house NILM?
3. If worst-house F1 improves but the latent coordinates are not independently validated, what is the strongest defensible research claim?

## Acceptance Criteria
- Explain predictive robustness vs mechanism invariance vs causal identification.
- Specify two falsifiable shift hypotheses and a diagnostic for each.
- State a COGS identifiability assumption and a plausible failure mode.
- Give a leakage-safe evaluation design; if using house data later, fit preprocessing on training houses only and report per-house/worst-house metrics.
- Write learner-authored answers before AI critique; disclose any AI assistance. Do not update mastery until the answers are reviewed.

## Time budget
90 minutes: 15 min targeted rereading, 45 min independent SCM construction and answers, 20 min claim table, 10 min uncertainty/AI disclosure. Optional CPU toy test adds 30–40 minutes only if core output is complete.

## Study guide
[Study guide — calibration shift vs mechanism shift](study-guide.md)
