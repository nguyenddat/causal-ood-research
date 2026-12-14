# 14/12 — Causal checkpoint: mechanism shift versus prior shift
AI-authored study guide; not evidence of learner mastery.
## Source
Schölkopf et al. (2012), [On Causal and Anticausal Learning](https://arxiv.org/pdf/1206.6471), Introduction (Causal sufficiency; Independence of mechanism and input). Verified 14/12. Skip ANM details and Sections 2–4 today.
## Theory
Trong NILM, trạng thái Y sinh ra công suất S; dự đoán Y từ S là anticausal. Nếu P(S|Y) cố định nhưng P(Y) thay đổi, posterior có thể đổi theo Bayes. Không đồng nhất independence of mechanism and input với độc lập thống kê giữa Y và S. Nếu tải nền phụ thuộc thói quen hoặc thay đổi giữa nhà, P(S|Y) cũng có thể đổi. Không thể mặc định prior shift.
## Independent exercise
Y binary, S binary (thresholded aggregate). Source P(Y=1)=0.2, target=0.8; P(S=1|Y=1)=0.9, P(S=1|Y=0)=0.2 in both.
1. Tính posterior cho S=1 và S=0 ở hai môi trường; xác định quyết định Bayes dưới 0–1 loss.
2. Vẽ DAG Y→S←B, H→Y và H→B; giải thích conditioning S khác do(S), và tại sao thay đổi H có thể phá giả định likelihood bất biến.
3. Nếu chỉ có aggregate target, nêu điều kiện để suy ra prior từ P(S=1); điều gì xảy ra nếu hai likelihood bằng nhau hoặc không biết?
## Optional CPU check
NumPy seed 42, 10000 independent samples per environment; estimate likelihood, posterior, source-fixed classifier balanced accuracy and accuracy in both environments. Predict before running. Target labels only for evaluation. Explain why synthetic iid is not evidence of temporal generalization.
## Deliverables
journal/2026-12-14.md: independent derivations, DAG, assumptions, self-rating, AI assistance separately. Optional experiments/prior_shift_checkpoint_20261214.py with seed, command and results. Acceptance: correct Bayes calculations, distinction intervention/conditioning, explicit identifiability condition and limitation.