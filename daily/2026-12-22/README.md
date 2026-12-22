# Daily research requirements — 2026-12-22

## Supervisor assessment
The repository is accessible and writable. The latest repository commits are supervisor-generated daily plans dated 2026-12-19; no learner-authored commit appears after the recorded Day 00 reading-note import. This absence is not evidence that no study occurred. The existing journal explicitly says the diagnostic answers, independent derivations, and mastery self-assessment are still unrecorded. Today's session therefore prioritizes a fresh, falsifiable invariance critique rather than repeating the overdue Day 00 task.

## Learning Objective
Connect causal/anticausal prediction to invariant causal prediction (ICP); identify which cross-house NILM shifts preserve or violate the target conditional mechanism; distinguish invariance evidence from causal identification; formulate a falsifiable cross-house hypothesis.

## Reading Scope
1. Schölkopf et al. (2012), [On Causal and Anticausal Learning — official ICML PDF](https://icml.cc/2012/papers/625.pdf): **1. Introduction**, **2.1.1 Robustness w.r.t. input changes**, **3. Predicting Cause from Effect**, **3.2.1 Robustness w.r.t. output changes**. Skip detailed Section 4 derivations and Section 5 empirical results.
2. Peters, Bühlmann & Meinshausen (2016), [Causal inference by using invariant prediction — author-hosted full PDF](https://people.math.ethz.ch/~peterbu/Files/Manuscripts/invariant-causal-prediction.pdf): **1.1 Data from multiple environments or experimental settings**, **1.2 New contribution**, **2 Assumed invariance of causal prediction**, and limitations/relaxations in **Sections 5 and 6.2–6.3**. Skip proofs, Section 7 application details, and appendices.
Both source URLs and section headings were checked on 2026-12-22. No copyrighted source text is reproduced in this repository.

## Input
- [Today's supervisor-authored study guide](study-guide.md).
- Existing [Day 00 journal](../../journal/2026-11-30.md) and [Day 19 checkpoint](../2026-12-19/README.md).
- Existing topic folders under `notes/03-distribution-shift/` and `notes/04-invariant-learning/`.
- Python, NumPy and scikit-learn for the optional CPU toy experiment. Do not use private household data.

## Output
- Learner-authored reasoning: `notes/03-distribution-shift/2026-12-22-invariance-critique.md`.
- Journal: `journal/2026-12-22.md`.
- Optional experiment: `experiments/2026-12-22-invariance-toy.py` and `experiments/results/2026-12-22-invariance-toy.md`.
- Keep this plan and study guide separate from learner-authored outputs. Do not overwrite existing notes.

## Questions for independent verification
1. In cross-house NILM, provide one shift that changes \(P(X)\) while plausibly preserving \(P(Y\mid X_{S^*})\), and one that changes the conditional mechanism. State the physical assumptions.
2. Why does ICP require multiple informative environments, and why can invariant predictors still fail to identify the unique direct causes?
3. How can GroupDRO improve worst-house predictive risk without establishing that its selected features are causal parents?

## Acceptance Criteria
- Draw a DAG for appliance state, device power signature, aggregate load, background load, occupancy and house; distinguish generative and predictive directions.
- State ICP's invariance assumption accurately and explain at least three limitations (e.g. hidden confounding, target mechanism change, incomplete parents, weak environment diversity, misspecification/non-identifiability).
- Write one falsifiable cross-house hypothesis with variables, environment definition, expected invariant conditional, and a concrete falsification condition.
- Separate learner-authored reasoning from AI-generated guide material. Do not claim mastery from this guide.
- Optional CPU experiment is reproducible (seed, generator, split, metrics, command) and clearly labeled as a toy illustration, not causal discovery.
- Commit learner outputs separately when completed; do not change or mark old tasks complete.

## Duration
120 minutes: 25 minutes reading, 45 minutes independent DAG/assumption critique, 30 minutes write-up and hypothesis, 20 minutes optional CPU experiment or additional critique.

## Study guide
[study-guide.md](study-guide.md)

## Previous evidence and context
- [PROGRESS.md](../../PROGRESS.md): all six mastery categories currently marked Unverified.
- [Day 00 journal](../../journal/2026-11-30.md): nine imported notes and reading-scope record exist, but independent diagnostic answers and self-assessment are explicitly absent.
- [Latest prior supervisor commit](https://github.com/nguyenddat/causal-ood-research/commit/e979c883352d7d33cadcb6d2e3d9582e03fa7ede).
