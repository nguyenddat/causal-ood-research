# Week 1 exit check — causal direction and decision risk
AI-authored guide, 2026-12-07.
## Original reading
Schölkopf et al. (2012), [On Causal and Anticausal Learning](https://arxiv.org/pdf/1206.6471), §2.1.1 and opening §3. Read only these passages; skip SSL and §4.
## Theory
A stable forward conditional P(X|Y) need not imply stable inverse P(Y|X). Under binary label shift, let a=.9, b=.2 denote P(X=1|Y=1), P(X=1|Y=0). With equal misclassification costs, predict ON when the posterior exceeds .5. A source-trained decision rule can be suboptimal in a new environment even if the physical conditional is unchanged. For a fixed rule g, risk is the sum over x,y of P(x,y) times the indicator g(x) differs from y. This is a toy model, not a claim about real NILM.
## Independent questions
1. For source q=.1 and target q=.7, derive both posteriors for x=0 and x=1, and the optimal decision rule in each. Compute target error of the frozen source rule and target oracle rule.
2. Draw a DAG with household H, appliance state Y, appliance power A, background B, aggregate S=A+B. Explain why P(S|Y) may change even if appliance physics is invariant.
3. Explain which information is permitted in strict domain generalization versus unlabeled target adaptation. Why is the target oracle not a deployable DG baseline?
## Optional CPU
Generate 10000 samples per environment with NumPy seed 42, estimate errors of both fixed rules on target samples. Use target labels only for evaluation; oracle is explicitly privileged. Report analytical and empirical errors and limitations.
## Completion
Write own derivations and DAG in journal/2026-12-07.md, label AI assistance. Optional code experiments/week1_decision_risk.py. Reuse Day 00/01 tasks; no duplicate.