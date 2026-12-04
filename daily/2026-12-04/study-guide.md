# Study guide — Week 1 checkpoint: predictive invariance
AI-authored, 2026-12-04; not learner evidence.
## Reading (10 min)
[Schölkopf et al. (2012), On Causal and Anticausal Learning](https://arxiv.org/pdf/1206.6471), §2.1.1 and §3.1.1 (verified against PDF). Focus on assumptions and finite-data caveat; skip SSL and Section 4. Reuse [Day 01 corrected scope](../2026-12-01/review-and-reading-update.md).
## Theory
A stable conditional does not imply stable risk: R_e(f)=sum_x P_e(x) E_e[L(f(x),Y)|X=x]. Even if the conditional loss is unchanged, its weighting can shift. In anticausal prediction, P_e(Y|X) may change with the prior even when P(X|Y) is stable. In a binary model with a=P(X=1|Y=1), b=P(X=1|Y=0), q=P(Y=1), the observable marginal m=b+(a-b)q. If a,b are known and invariant and distinct, q=(m-b)/(a-b); estimation becomes ill-conditioned as a-b approaches zero. This is target-unlabeled adaptation, not zero-shot domain generalization. In NILM, background load may invalidate the invariant likelihood assumption. No real-house performance claim follows.
## Independent checkpoint (25 min)
1. Complete the existing Day 00 Bayes exercise with a=.9,b=.2,q=.1 and .7. Then explain why stable P(X|Y) does not guarantee stable P(Y|X), and why the inverse formula fails at a=b.
2. Draw chain X→M→Y and fork X←M→Y. Give one conditional independence shared by both and predict how intervening on X affects Y in each (assume nonzero linear coefficients and independent noise). Explain why observational equivalence is not interventional equivalence.
3. In the NILM DAG A→S←B, explain why conditioning on S can induce dependence and why changing a recorded meter value is not an intervention on appliance load.
## CPU verification (15 min)
Reuse Day 01 experiment: n=10000, seed 42, independent standard Gaussian errors, simulate chain, fork and collider as in original guide. Compare marginal and residualized correlations; write predictions before running. If time is short, do only collider and explicitly mark remaining cases pending. Gaussianity is needed to infer independence from zero correlation here.
## Output (10 min)
Write independent answers in journal/2026-12-04.md, link existing Day 00/01 outputs if already done; save experiment in experiments/day01_dseparation.py without overwriting existing work. Record seed, commands, results, limitations and AI assistance. Commit. Do not rewrite imported notes.
## Acceptance
Correct derivation and assumptions, correct graph reasoning, reproducible results for attempted cases. Partial completion is acceptable but not proof of mastery of remaining cases.