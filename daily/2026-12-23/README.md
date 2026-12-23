# Daily research requirements — 2026-12-23

## Supervisor assessment
Latest commits are supervisor-authored plans/guides for 2026-12-22 (SHAs: `4ceb8564cf7a12064ceb5314c4d735b28714b77a`, `0766d01d1b93c1c497f1e29cb7bee11f7eb62dce`). No learner-authored reasoning commit is visible after the imported Day 00 notes. This is missing evidence, not proof that no study occurred.

The 2026-12-22 plan and guide are present, but the expected learner outputs `notes/03-distribution-shift/2026-12-22-invariance-critique.md` and `journal/2026-12-22.md` are not present. The overdue Todoist task "ICP & cross-house NILM: invariance assumptions and failure modes" remains active. Do not duplicate it or alter its due date. Today's new work is a distinct comparative study of invariant/robust objectives; keep the backlog visible.

## Learning Objective
Compare ICP, IRM, REx and GroupDRO by objective, assumptions, intended guarantee and failure modes. Understand why invariant or worst-group predictors are not automatically causal discovery. Translate the differences into a fair cross-house NILM evaluation protocol.

## Reading Scope
1. Peters, Bühlmann & Meinshausen (2016), [Causal inference by using invariant prediction](https://arxiv.org/abs/1501.01332): Sections 1.1–1.2, 2, 3, 5–6. Skip proof details and application-specific details initially.
2. Arjovsky et al. (2019), [Invariant Risk Minimization](https://arxiv.org/abs/1907.02893): author-hosted PDF https://leon.bottou.org/publications/pdf/tr-irm-2019.pdf; read Sections 1–3 and experiments/discussion. Skip long appendix derivations.
3. Krueger et al. (2021), [Out-of-Distribution Generalization via Risk Extrapolation](https://proceedings.mlr.press/v139/krueger21a.html): abstract, Section 1, method and discussion; skip supplementary proofs.
4. Sagawa et al. (2020), [Distributionally Robust Neural Networks for Group Shifts](https://arxiv.org/abs/1911.08731): abstract, Sections 1–2, 7–15; skip detailed dataset implementation sections if time is limited.
Source URLs and the named scope were checked on 2026-12-23. Original papers remain external; this repo contains only supervisor-authored notes.

## Input
- [Today's study guide](study-guide.md).
- [PROGRESS.md](../../PROGRESS.md) and [six-week roadmap](../../ROADMAP.md).
- [Previous ICP plan](../2026-12-22/README.md) and [previous guide](../2026-12-22/study-guide.md).
- Synthetic CPU data only; no private household data. Do not assume REFIT environment labels imply interventions.

## Output
- Learner-authored comparison: `notes/04-invariant-learning/2026-12-23-method-comparison.md`.
- Journal: `journal/2026-12-23.md`.
- Optional CPU experiment: `experiments/2026-12-23-invariant-objectives.py` and `experiments/results/2026-12-23-invariant-objectives.md`.
- Keep supervisor material separate from learner outputs; never overwrite existing notes.

## Questions for independent verification
1. Which of ICP, IRM, REx and GroupDRO explicitly targets causal-parent identification, and what assumptions make that interpretation valid?
2. Give a NILM example where GroupDRO improves worst-house risk but cannot identify causal parents.
3. What shift could preserve training-house risk parity yet break performance on a new house?

## Acceptance Criteria
- A comparison table covering objective, required environment/group information, intended claim, and at least two limitations for each method.
- One counterexample showing robust prediction is not causal identification.
- A leakage-safe cross-house protocol with held-out houses and per-house plus worst-house metrics.
- Clearly label personal reasoning versus AI-assisted material.
- No mastery score increase until learner-authored answers or a reproducible experiment are reviewed.

## Duration
120 minutes: 35 min primary reading, 45 min independent comparison/counterexample, 25 min evaluation protocol and write-up, 15 min optional CPU sanity check.

## Study guide
[study-guide.md](study-guide.md)

## Evidence status
All six topic groups in [PROGRESS.md](../../PROGRESS.md) remain Unverified. The Day 00 and Day 22 records are not substitutes for independent answers. No old task is completed, moved, deleted, or rescheduled by this plan.
