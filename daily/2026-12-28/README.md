# Daily research requirements — 2026-12-28

## Supervisor audit

Repository: [nguyenddat/causal-ood-research](https://github.com/nguyenddat/causal-ood-research). Connector confirms push permission and default branch `main`.

Latest commit is [`9694907`](https://github.com/nguyenddat/causal-ood-research/commit/969490753558cbdb3023cc48afb8fe72fd77e685), authored by the supervisor on 2026-12-27. The immediately preceding commits are also supervisor-generated study material. No learner-authored commit appears after the previous review. This is not evidence that no study occurred.

The previous plan requested `journal/2026-12-27.md`; the recursive tree contains no such file. `journal/2026-11-30.md` and `journal/TEMPLATE.md` are present. `questions/README.md` and `experiments/README.md` remain instructions/templates. Topic-note folders exist, but the six topic README files are only index stubs. No user notes/results are modified.

## Mastery audit (0–5)

Scale: 0 not approached; 1 definitions; 2 ideas/assumptions; 3 independent reasoning; 4 implementation/verification; 5 critique/research gap. Unverified is not zero.

| Topic | Verified score | Evidence |
|---|---|---|
| Causal foundations | Unverified | Existing notes are present, but no new learner-authored derivation reviewed today. |
| Causal inference / DML | Unverified | No learner-authored estimator derivation or implementation found in reviewed evidence. |
| Distribution shift / causal-anticausal | Unverified | Prior supervisor synthesis exists; independent written reasoning is not yet verified. |
| ICP / IRM / REx / GroupDRO | Unverified | Existing comparison task is active and overdue; no learner-authored comparison located. |
| Causal representation / identifiability | Unverified | COGS paper/guide available; no independent learner critique in current evidence. |
| Temporal causality / OOD | Unverified | FOIL/COGS describe temporal OOD, but no learner-authored leakage-safe evaluation protocol found. |

AI-authored guides, plans, and this review are not mastery evidence. Do not interpret missing output as proof of no study.

## Todoist workload decision

The target project `6j66Wrx693xFV8w5` contains eight active tasks, including two foundational tasks and several later review tasks. The last six dated review tasks remain outstanding; do not complete, move, delete, or rewrite them. The account-wide `overdue` query returned no items, while the target-project query still exposes tasks with past due timestamps; treat this as a connector/filter inconsistency and rely on the project-scoped active-task list for workload planning. A separate `today` query returned no tasks.

Today's task is a distinct protocol-design output, not a duplicate of the existing calibration-vs-mechanism falsification task. Limit new work to 90 minutes and do not add more paper-reading tasks.

## Learning Objective

Construct a leakage-safe evaluation protocol for temporal OOD, cross-house OOD, and their combination in NILM. Distinguish predictive generalization evidence from mechanism invariance and causal identification.

## Reading Scope

1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning*, ICML 2024:
   - [Official PMLR page](https://proceedings.mlr.press/v235/liu24ae.html)
   - [Official PDF](https://raw.githubusercontent.com/mlresearch/v235/main/assets/liu24ae/liu24ae.pdf)
   - Read §2.1 “Time-Series Forecasting: An Out-of-Distribution Generalization View”; §2.2 “Invariant Learning: Out-of-Distribution Generalization with Environments”; §3 “Challenges”; §4.3 “The Time-Series Environment Inference Module”; §4.4 “The Time-Series Invariant Learning Module”.
   - Skip §4.2 derivation details, backbone implementation details, appendix proofs, and full benchmark tables.

2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series*, AAAI-26:
   - [Official AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714)
   - Read “Temporal Causal Generative Process”; “Identifiability of Latent Variables”; “Latent Causal Graph Discovery”; “Domain Inference”.
   - Skip supplementary proof algebra, optimizer settings, and dataset-specific hyperparameter details.

Official URLs and named sections were verified on 2026-12-28. Do not redistribute copyrighted source papers.

## Input

- [Today's supervisor-authored study guide](study-guide.md).
- [PROGRESS.md](../../PROGRESS.md) and [ROADMAP.md](../../ROADMAP.md).
- [Previous requirements](../2026-12-27/README.md) and [previous guide](../2026-12-27/study-guide.md).
- Existing project tasks; do not modify them.
- Assumed prerequisites: SCM/DAG basics, time-series windows, Python/NumPy. No basic mathematics review.

## Output

Required: `journal/2026-12-28.md` containing:
1. a timeline/split diagram and leakage threat model;
2. nested leave-one-house-out protocol pseudocode;
3. a clear inductive test-time environment-assignment rule;
4. metric table template (per-house F1/MAE, macro and worst-house);
5. claim/evidence table and uncertainty log;
6. explicit AI-assistance disclosure.

Optional CPU artifacts:
- `experiments/2026-12-28-split-audit.py`
- `experiments/results/2026-12-28-split-audit.md`

Do not edit existing learner notes/results or commit private household data.

## Questions for assessment

1. Why is a random split of overlapping NILM windows optimistic, and how should the purge gap be derived from lookback and prediction horizon?
2. If FOIL infers environments using all timestamps before the outer split, what leakage occurs? Define a valid inductive alternative.
3. What does leave-one-house-out worst-house F1 establish, and what additional evidence would be needed to claim causal latent-variable identification?

## Acceptance Criteria

- Temporal OOD, cross-house OOD, and combined OOD are defined as separate evaluation settings.
- No raw timestamps or overlapping target windows cross train/test boundaries.
- Scaling, threshold choice, model selection, and environment inference use source/training data only.
- Test-time environment assignment is specified without access to test targets; any transductive alternative is separately labeled.
- Report per-house metrics, macro-average, worst-house metrics, and uncertainty where feasible.
- Explicitly distinguish predictive robustness, mechanism invariance, and causal identification.
- Answers are learner-authored before AI critique; no mastery increase until reviewed.

## Time budget

90 minutes:
- 20 min targeted reading;
- 35 min independent split design and pseudocode;
- 25 min metric/claim table;
- 10 min uncertainty and AI disclosure.

Optional CPU toy experiment adds 30–40 minutes only after the required protocol is complete.

## Study guide

[Study guide — leakage-safe temporal and cross-house OOD evaluation](study-guide.md)
