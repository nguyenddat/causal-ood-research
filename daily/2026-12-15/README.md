# Daily requirements — 2026-12-15
## Learning Objective
Consolidate Day 00/01: distinguish stable causal mechanism, inverse posterior and environment risk; verify independent reasoning before DML.
## Reading Scope
Schölkopf et al. (2012), https://icml.cc/2012/papers/625.pdf — introductory paragraphs of Sections 2 and 3 (Predicting Effect from Cause / Predicting Cause from Effect); skip algorithms and Section 4.
## Input
[Study guide](study-guide.md), Day 00 reading notes, Day 01 SCM guide, conditional probability; NumPy optional.
## Output
journal/2026-12-15.md; optional experiments/risk_checkpoint_20261215.py.
## Questions
1. Derive source and target posteriors, Bayes decisions and fixed-source risk for the binary model in the guide.
2. Explain collider conditioning vs intervention and how background shift affects likelihood.
3. State assumptions for unlabeled target prior identification; distinguish adaptation and generalization.
## Acceptance Criteria
Independent derivation with numerical results, DAG and explicit assumptions; distinguish AI assistance; optional reproducible CPU check with seed and no target-label tuning.
## Duration
60 min (10 reading, 35 reasoning, 15 journal); optional 20 min CPU. Consolidates existing Day 00/01 rather than adding duplicate tasks.