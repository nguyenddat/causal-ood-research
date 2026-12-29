# Daily research requirements — 2026-12-29

## Supervisor audit
Repository: [nguyenddat/causal-ood-research](https://github.com/nguyenddat/causal-ood-research). GitHub connector successfully read the repository and confirmed the latest commit is supervisor-authored requirements dated 2026-12-28 (`d890e17603639eb606b7257f0f9ea52ae69debe3`). The immediately preceding study guide commit is `7d8db2ef63dd180a8a2f1746b2317fee15870dc3`. No later commit is present in the current commit search.

The requested `journal/2026-12-28.md` is absent (404). `journal/2026-11-30.md` exists and explicitly says the learner's independent diagnostic answers and self-assessment were not recorded; it distinguishes learner-provided reading-scope notes from AI-authored commentary. `questions/README.md` and `experiments/README.md` remain templates/instructions. `PROGRESS.md` still marks all six topics Unverified. `ROADMAP.md` retains the six-week sequence.

## Mastery audit (0–5)
Scale: 0 not approached; 1 definitions; 2 ideas/assumptions; 3 independent reasoning; 4 implementation/verification; 5 critique/gap identification. Unverified is not zero.

| Topic | Verified score | Evidence |
|---|---|---|
| Causal foundations | Unverified | Historical reading notes exist; no new independent derivation reviewed. |
| Causal inference / DML | Unverified | No learner-authored estimator derivation or implementation reviewed. |
| Distribution shift / causal-anticausal | Unverified | Earlier learner-provided reading-scope record exists, but independent diagnostic answers remain absent. |
| ICP / IRM / REx / GroupDRO | Unverified | Comparison and failure-mode tasks remain active; no learner-authored output reviewed. |
| Causal representation / identifiability | Unverified | COGS guide/paper exist, but no independent critique is recorded. |
| Temporal causality / OOD | Unverified | 28 Dec protocol task exists, but requested journal is absent; no evidence that its protocol was completed. |

AI-authored guides, requirements and reviews are not learner mastery evidence. Missing journal output does not prove that no study occurred.

## Todoist workload decision
Target project `6j66Wrx693xFV8w5` has eight active overdue tasks, dated 30 Nov through 28 Dec. The account-wide `overdue` filter returned the same eight items, all in this project. Do not complete, move, delete, or edit any of them. The 28 Dec task already covers initial protocol design; today's task is a distinct independent stress test and audit, not a duplicate. Limit new work to 90 minutes and prioritize clearing the evidence gap.

## Learning Objective
Independently stress-test the leakage-safe temporal/cross-house NILM evaluation protocol. Make purge-gap logic, environment inference scope, and the boundary between predictive robustness and causal identification precise.

## Reading Scope
1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning*, ICML 2024:
   - [Official PMLR page](https://proceedings.mlr.press/v235/liu24ae.html)
   - [Official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf)
   - Read §2.1, §2.2, §3, §4.3 and §4.4.
   - Skip backbone-specific implementation details and appendix proofs.
2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26:
   - [Official AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714)
   - Read “Temporal Causal Generative Process”, “Identifiability of Latent Variables”, “Latent Causal Graph Discovery”, and “Domain Inference”.
   - Skip supplementary proof algebra and dataset-specific hyperparameter tables.

Official URLs and named sections were checked on 2026-12-29. Do not redistribute copyrighted source papers.

## Input
- [Today's supervisor-authored study guide](study-guide.md).
- [Previous requirements](../2026-12-28/README.md) and [previous guide](../2026-12-28/study-guide.md).
- [PROGRESS.md](../../PROGRESS.md), [ROADMAP.md](../../ROADMAP.md), and [journal/2026-11-30.md](../../journal/2026-11-30.md).
- Prerequisites: time-series window indexing, SCM/DAG, Python/NumPy. No basic mathematics review.

## Output
Required: `journal/2026-12-29.md` with:
1. independent answers to the five guide exercises;
2. explicit raw-index/purge-gap derivation for L=60 and H=10;
3. inductive versus transductive environment-inference contract;
4. claim/evidence table separating predictive robustness, empirical invariance and causal identification;
5. unresolved assumptions and AI-assistance disclosure.

Optional CPU artifacts:
- `experiments/2026-12-29-protocol-audit.py`
- `experiments/results/2026-12-29-protocol-audit.md`

Do not modify prior notes/results or commit private household data.

## Questions for assessment
1. For lookback 60 and horizon 10, what exact raw timestamp overlap must be excluded between the final training window and first test window under your endpoint convention?
2. Which components of environment inference must be frozen from source training data for an inductive cross-house evaluation? What changes if unlabeled test covariates are used?
3. Why does improved worst-house F1 not identify the physical causal latent variables in aggregate NILM?

## Acceptance Criteria
- Explicit raw-index sets and a correctly derived purge rule; no hand-wavy “gap=H” without endpoint definitions.
- Temporal, cross-house and combined OOD remain separate.
- Every preprocessing, threshold, selection and environment-inference object has a declared fit scope.
- Inductive and transductive results are not conflated.
- Predictive robustness, empirical invariance and causal identification are separate claims with evidence limits.
- Answers are learner-authored before AI critique; no mastery increase from this plan/guide alone.

## Time budget
90 minutes:
- 20 min targeted reading/review;
- 35 min independent derivation and protocol stress test;
- 25 min write journal and claim/evidence table;
- 10 min uncertainty and AI disclosure.
Optional CPU audit adds 25–35 minutes only after required output is complete.

## Study guide
[Study guide — independent NILM temporal OOD protocol stress test](study-guide.md)
