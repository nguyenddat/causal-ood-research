# Day 01 — SCM, DAG and d-separation

## Reading (40 min)
- Peters, Janzing & Schölkopf (2017), [Elements of Causal Inference](https://mitpress.mit.edu/9780262037310/elements-of-causal-inference/): Chapter 2 (graphical models) and Chapter 3 (structural causal models), focus on DAGs, Markov property and structural assignments.
- Pearl, Glymour & Jewell (2016), [Causal Inference in Statistics: A Primer](https://bayes.cs.ucla.edu/PRIMER/): Chapter 2, graphical models and d-separation, if available.

## Core ideas (30 min)
An SCM consists of structural assignments X_i := f_i(Pa_i,U_i) and a distribution over exogenous variables U. A DAG represents directed acyclic dependencies. Under the causal Markov assumption, its d-separation relations imply conditional independences. The converse requires faithfulness (and appropriate assumptions). A path is active given Z if each noncollider is outside Z and every collider has itself or a descendant in Z. Two sets are d-separated if no active path connects them.

## CPU experiment (30 min)
Use NumPy with independent standard normal noise and seed 42, n=10000. Simulate chain X=U_X, M=X+U_M, Y=M+U_Y; fork M=U_M, X=M+U_X, Y=M+U_Y; collider X=U_X, Y=U_Y, M=X+Y+U_M. Compare marginal correlation of X,Y with partial correlation obtained by residualizing each on M using least squares. Predict signs and independence BEFORE running. Report sampling uncertainty; zero correlation implies independence here because of joint Gaussianity, not generally. Extend collider with D=M+U_D and test conditioning on D. Do not confuse conditioning with intervention.

## Independent assessment (20 min)
1. Why do chain and fork have the same observational conditional independence relations?
2. Why does conditioning on a collider induce dependence? Explain via a smart-home example.
3. Can an observational DAG always determine a unique causal direction? State assumptions and limitations.
4. Draw a toy NILM SCM including appliance state, appliance load, background load, household and aggregate signal. Identify what is causal and what is anticausal in prediction.

## Deliverables
- Own explanations in notes/01-causal-foundations/ (label AI-assisted text separately).
- Reproducible experiment in experiments/ with seed, commands, predictions, results and interpretation.
- journal/YYYY-MM-DD.md with unanswered questions and self-assessment.

This is an original study guide, not a reproduction of the textbooks. No GPU required.
