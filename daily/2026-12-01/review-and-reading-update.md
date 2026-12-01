# Supervisor review — 2026-12-01

No new learner commit since Day 00 preparation (b9c4f238). All six mastery ratings remain Unverified; absence of commits is not evidence of absence of learning. Keep existing Day 01 task; no extra mandatory task. Day 00 remains open; optionally spend 15 minutes answering its Bayes question if not already done.

## Verified reading scope (supersedes chapter numbers in original guide)
- Peters et al., Elements of Causal Inference: sections 6.1, 6.2, 6.5 (graph terminology, SCM, Markov/faithfulness); skim 6.3 for interventions. [Open book](https://www.loc.gov/item/2020719758/), [publisher contents](https://mitp-content-server.mit.edu/books/content/sectbyfn?collid=books_pres_0&fn=11283.pdf&id=11283). Chapter 2 is not graphical models. Skip 6.4 and 6.6 onward today.
- Pearl et al., Causal Inference in Statistics: A Primer, sections 2.2–2.4; [author preview](https://bayes.cs.ucla.edu/PRIMER/ch2-preview.pdf), [publisher contents](https://www.wiley.com/en-au/causal-inference-in-statistics-a-primer-p-9781119186847). Use preview as available; skip causal search.

## Objective and input
Use [original guide](../../notes/01-causal-foundations/day-01-study-guide.md), independent Gaussian noises, NumPy, seed 42, n=10000. Understand SCM and d-separation, not causal estimation.

## Original supplementary explanation
A DAG encodes structural parent relationships, not just correlations. For an acyclic SCM with mutually independent exogenous noises, the joint law factorizes over parents. Markov implies graphical separation entails conditional independence; faithfulness is a separate converse assumption. Conditioning on a common effect can open a path; intervening replaces an equation and removes incoming arrows. In NILM, aggregate power is a common effect of appliance and background power; conditioning on aggregate can induce dependence even if the two loads are independent before conditioning.

## Work plan and output
Keep 120 minutes: 40 reading, 30 reasoning, 30 CPU experiment, 20 journal. Optional 15-minute Day 00 check. Save notes/01-causal-foundations/day-01.md, experiments/day01_dseparation.py and journal/2026-12-01.md. Report marginal and residualized correlations for chain/fork/collider and collider descendant, predictions before running, seed and commands. Explain why residual correlation is informative for these Gaussian models but not general conditional independence.

## Three independent checks
1. Why can chain and fork share conditional independences yet disagree under intervention?
2. For independent appliance and background loads, why might conditioning on aggregate create dependence? What changes if a descendant of aggregate is conditioned on?
3. Give a case where Markov holds but faithfulness fails, or explain how cancellation could produce it.

## Acceptance
Correct active/blocked paths, explicit assumptions, reproducible results and interpretation, separate own reasoning from AI assistance, commit/push. No claim of mastery until evidence is reviewed.

[Original daily requirements](README.md).