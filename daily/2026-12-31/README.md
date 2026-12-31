# Daily research requirements — 2026-12-31

## Repository audit
Repository: [nguyenddat/causal-ood-research](https://github.com/nguyenddat/causal-ood-research). Latest commits are supervisor-authored: [7a4114a](https://github.com/nguyenddat/causal-ood-research/commit/7a4114a154dee8ea9aa456a4b18e88af2522e86c) (30 Dec requirements) and [72bc418](https://github.com/nguyenddat/causal-ood-research/commit/72bc4181b03076b0c972ccf9bba1434727a0d6ca) (30 Dec guide). No newer learner-authored commit appears in the recent commit list. The 30 Dec plan and guide exist, but journal/2026-12-30.md is absent; absence is not proof that no study occurred.

Read PROGRESS.md, ROADMAP.md, questions/README.md, experiments/README.md, the 30 Dec plan/guide, and latest Todoist tasks. journal/2026-12-29.md and journal/2026-12-30.md were not found. Existing notes/results were not modified.

## Mastery assessment (0–5)
Scale: 0 not approached; 1 definitions; 2 ideas/assumptions; 3 independent reasoning; 4 implementation/verification; 5 critique/gap identification. Unverified is not zero.

| Topic | Verified score | Evidence / next step |
|---|---:|---|
| Causal foundations | Unverified | 30 Nov reading-scope notes exist; independent diagnostic answers unavailable. Re-test SCM and intervention reasoning. |
| Causal inference / DML | Unverified | No learner-authored DML derivation or implementation reviewed. |
| Distribution shift / causal-anticausal | Unverified | Reading notes/tasks exist; independent counterexample not reviewed. |
| ICP / IRM / REx / GroupDRO | Unverified | Comparison task exists; no learner-authored comparison available. |
| Causal representation / identifiability | Unverified | COGS guide is supervisor-authored; no learner-authored critique available. |
| Temporal causality / OOD | Unverified | FOIL/temporal OOD plans exist; no learner-authored stress-test journal available. |

Supervisor-authored plans and guides do not count as personal mastery evidence.

## Workload decision
Todoist contains 10 active overdue tasks in the target project; account-wide overdue query returned the same 10 tasks, all in this project. Preserve all existing tasks unchanged. Add only one focused 90-minute task today; prioritize independent reasoning and a compact journal over another broad reading backlog.

## Learning Objective
Critically test FOIL-style temporal invariant learning assumptions for NILM: distinguish hidden-core-variable failure, calibration shift, mechanism shift and sampling/aggregation shift; state when inferred temporal environments can and cannot support cross-house OOD claims.

## Reading Scope
1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning* (ICML 2024), [official PMLR page](https://proceedings.mlr.press/v235/liu24ae.html), [official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf). Read §2.1–§2.2, §3, §4.3–§4.4 and §5 experimental discussion. Skip backbone implementation details and appendix proof algebra.
2. Sadeghi et al., *Causal discovery from nonstationary time series* (open access), [official Springer article](https://link.springer.com/article/10.1007/s41060-024-00679-7). Read Introduction, CD-NOTS method and lagged-dependency treatment, experimental design/comparison, limitations/conclusion. Skip exhaustive parameter tables.

## Input
- [Today's study guide](study-guide.md).
- [30 Dec requirements](../2026-12-30/README.md) and [30 Dec study guide](../2026-12-30/study-guide.md).
- PROGRESS.md, ROADMAP.md, questions/README.md, experiments/README.md.
- Prerequisites: SCM/DAG, NILM aggregate-vs-appliance distinction, time-series windows and Python/NumPy. No basic mathematics review.

## Output
Required: journal/2026-12-31.md with four independent exercise answers, a shift/falsification table, explicit inductive/transductive fit scope, one conservative conclusion, one unresolved causal claim and AI-assistance disclosure. Optional CPU outputs: experiments/2026-12-31-foil-assumption-audit.py and experiments/results/2026-12-31-foil-assumption-audit.md.

## Acceptance Criteria
- Hidden-variable, calibration, mechanism and sampling shifts are distinguished.
- At least two competing environment interpretations include falsification tests.
- Target-label leakage is absent; temporal split/purge logic is explicit.
- Predictive robustness, empirical invariance and causal identification are kept separate.
- Learner-authored first-pass answers are distinguishable from AI critique.

## Questions for assessment
1. How can a stable physical appliance mechanism yield non-invariant observed P(Y|X) when a core variable is hidden?
2. What observable evidence distinguishes a calibration-only shift from a true activation-mechanism shift?
3. Why does successful temporal environment inference not by itself identify causal environments?

## Time budget
90 minutes: 25 min targeted reading; 35 min independent exercises and falsification table; 20 min journal write-up; 10 min uncertainty and AI disclosure. CPU experiment is optional and must not displace the required journal.

## Study guide
[Study guide — FOIL assumptions and temporal NILM OOD falsification](study-guide.md)
