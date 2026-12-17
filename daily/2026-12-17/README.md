# Daily requirements — 2026-12-17
## Learning Objective
Verify Day 00/01 foundations with backdoor adjustment as bridge to DML; no mastery upgrade without independent evidence.
## Reading Scope
Hernán & Robins, Causal Inference: What If, https://miguelhernan.org/whatifbook, Chapter 7 sections 7.1 and 7.3 (verified 2026-12-17); skip other sections and estimation chapters.
## Input
[Study guide](study-guide.md), [Day 01 guide](../../notes/01-causal-foundations/day-01-study-guide.md), prior SCM knowledge, NumPy.
## Output
journal/2026-12-17.md; experiments/backdoor_checkpoint_20261217.py; experiments/results/backdoor_checkpoint_20261217.md. Preserve existing files.
## Questions
1. Derive naive and adjusted slopes in guide SCM.
2. Explain hidden confounding and invalid adjustment.
3. Derive target slope and intervention mean under changed H; distinguish adaptation from DG.
## Acceptance Criteria
Correct DAG, independent algebra, identification assumptions, reproducible simulation with seed and commands, analytical/empirical comparison, explicit AI attribution and no target-label tuning.
## Duration
120 minutes: 20 reading, 40 reasoning, 45 CPU, 15 journal. Consolidates existing Day 00/01 tasks; no duplicate Todoist task.