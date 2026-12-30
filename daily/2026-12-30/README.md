# Daily research requirements — 2026-12-30

## Repository audit
Repository: [nguyenddat/causal-ood-research](https://github.com/nguyenddat/causal-ood-research). Latest commits remain supervisor-authored: `d43fd020a2a15d603665387af32cb849a65dc5da` (29 Dec requirements) and `27cd87f4263a194a6f42bb15eea8eccb7a3fd924` (29 Dec guide). No learner-authored commit newer than those was found.

Read `PROGRESS.md`, `ROADMAP.md`, `questions/README.md`, `experiments/README.md`, `journal/2026-11-30.md`, and the 29 Dec daily requirements/guide. `journal/2026-12-29.md` and today's files were absent at audit time. The 30 Dec plan/guide are new supervisor-authored files. The 29 Dec learner output remains unverified; absence of a journal is not proof that no study occurred.

## Mastery audit (0–5)
Scale: 0 not approached; 1 definitions; 2 ideas/assumptions; 3 independent reasoning; 4 implementation/verification; 5 critique/gap identification. Unverified is not zero.

| Topic | Verified score | Evidence |
|---|---:|---|
| Causal foundations | Unverified | 30 Nov reading notes exist, but the journal explicitly says independent diagnostic answers were not recorded. |
| Causal inference / DML | Unverified | No learner-authored derivation or implementation reviewed. |
| Distribution shift / causal-anticausal | Unverified | Learner-supplied reading-scope notes exist; no independently answered diagnostic reviewed. |
| ICP / IRM / REx / GroupDRO | Unverified | Prior supervisor comparison tasks exist; no learner-authored comparative analysis reviewed. |
| Causal representation / identifiability | Unverified | COGS source/guide reviewed by supervisor; no learner-authored critique available. |
| Temporal causality / OOD | Unverified | 29 Dec stress-test task exists but no learner-authored output is recorded. |

AI-authored plans/guides/reviews do not count as personal mastery evidence.

## Workload decision
Todoist project `6j66Wrx693xFV8w5` contains nine active overdue tasks dated 30 Nov–29 Dec; account-wide overdue search returned the same nine tasks, all in this project. Preserve all existing tasks unchanged. Because the backlog is substantial, assign only one focused 90-minute task today; do not add a broad new reading workload.

## Learning Objective
Independently distinguish predictive robustness, empirical invariance and causal identification in NILM OOD; construct competing SCM explanations for robust prediction; specify an honest inductive versus transductive environment-inference contract.

## Reading Scope
1. Liu et al., *Time-Series Forecasting for Out-of-Distribution Generalization Using Invariant Learning* (ICML 2024): [official PMLR page](https://proceedings.mlr.press/v235/liu24ae.html). Read §2.1, §2.2, §3, §4.3 and §4.4. Skip backbone engineering and appendix proofs.
2. Song et al., *COGS: A Causal Representation Learning Framework for Out-of-Distribution Generalization in Time Series* (AAAI-26): [official AAAI PDF](https://ojs.aaai.org/index.php/AAAI/article/download/39753/43714). Read “Temporal Causal Generative Process”, “Identifiability of Latent Variables”, “Latent Causal Graph Discovery” and “Domain Inference”. Skip supplementary proof algebra and dataset-specific hyperparameter tables.

## Input
- [Today's study guide](study-guide.md).
- [29 Dec requirements](../2026-12-29/README.md) and [29 Dec guide](../2026-12-29/study-guide.md).
- `PROGRESS.md`, `ROADMAP.md`, `journal/2026-11-30.md`, `questions/README.md`, `experiments/README.md`.
- Prerequisites: SCM/DAG, time-series windows, NILM aggregate-versus-appliance distinction, Python/NumPy. No basic mathematics review.

## Output
Required: `journal/2026-12-30.md` with four independent exercise answers, two competing NILM SCM explanations, an inductive/transductive fit-scope table, claim/evidence table, falsifiable predictions, unresolved assumptions and AI-assistance disclosure. Optional CPU diagnostic: `experiments/2026-12-30-causal-claim-audit.py` and `experiments/results/2026-12-30-causal-claim-audit.md`.

## Acceptance Criteria
- Predictive robustness, empirical invariance and causal identification are defined separately.
- At least two observationally compatible/competing NILM explanations are articulated.
- Every fitted object has a declared source/target fit scope.
- Target labels are never used; transductive covariate use is declared separately.
- At least one falsifiable prediction and one limitation per explanation.
- Learner-authored answers precede AI critique and are labeled distinctly.

## Questions for assessment
1. Why can two distinct causal structures yield similar worst-house F1 in aggregate NILM?
2. Which environment-inference components must be frozen for inductive cross-house OOD, and what exactly changes under transductive use?
3. What evidence beyond predictive performance would be needed to support a latent causal-identification claim?

## Time budget
90 minutes: 20 min targeted reading; 35 min independent SCM/protocol reasoning; 25 min journal and evidence table; 10 min uncertainty/AI disclosure. Optional CPU experiment only after required output, and only if time permits.

## Study guide
[Study guide — independent causal-claim audit for NILM OOD](study-guide.md)
