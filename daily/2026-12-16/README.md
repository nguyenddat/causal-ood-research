# Daily requirements — 2026-12-16
## Learning Objective
Consolidate existing Day 00/01: SCM, conditioning/intervention, anticausal identifiability and temporal shift. Verify independent reasoning before advancing to DML.
## Reading Scope
Schölkopf et al. (2012), https://icml.cc/2012/papers/625.pdf — opening paragraphs of Sections 2 and 3; skip SSL and Section 4. Verified 2026-12-16.
## Input
[Study guide](study-guide.md), [Day 01 guide](../../notes/01-causal-foundations/day-01-study-guide.md), Day 00 notes, NumPy.
## Output
journal/2026-12-16.md; experiments/foundations_checkpoint_20261216.py; experiments/results/foundations_checkpoint_20261216.md. Preserve existing files.
## Questions
1. Derive observational vs interventional expectation in confounded Gaussian SCM.
2. Prove aggregate non-identifiability under swapped appliance/background priors.
3. Construct two Markov chains with identical stationary prior but distinct persistence.
## Acceptance Criteria
Independent derivations, correct DAG and assumptions, reproducible CPU experiment with seed and commands, analytical/empirical comparison, no target-label tuning, explicit AI attribution and limitations.
## Duration
120 minutes: 15 reading, 50 independent reasoning, 40 CPU, 15 journal. Consolidates existing Day 00/01 tasks; no duplicate task required.