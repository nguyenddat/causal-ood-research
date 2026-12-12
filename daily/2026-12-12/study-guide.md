# Checkpoint: causal direction and non-identifiability
AI-authored study guide; not learner evidence.
## Original reading
Schölkopf et al. (2012), On Causal and Anticausal Learning, https://arxiv.org/pdf/1206.6471 — Introduction (causal sufficiency, independence of mechanism and input), Section 3 opening and 3.1.1 (Robustness w.r.t. Input Changes). Skip SSL and Section 4 algorithms. Source checked 2026-12-12.
## Theory
Trong NILM, trạng thái Y sinh công suất thiết bị A, tổng S=A+B. Dự đoán Y từ S là anticausal. Cơ chế A=100Y cố định không đảm bảo P(S|Y) cố định vì B có thể thay đổi. Bayes cần cả likelihood và prior. Từ marginal S đơn thuần, nếu cả prior và background được phép đổi, decomposition có thể không duy nhất.
Ví dụ rời rạc: S=100(Y+Z), Y,Z độc lập Bernoulli với tham số p,q. Z biểu diễn tải nền. Hoán đổi p,q giữ nguyên phân phối S nhưng có thể đổi posterior Y|S. Đây là phản ví dụ tự biên soạn, không phải kết quả thực nghiệm của paper.
## Independent questions
1. Vẽ DAG Y→A→S←B, phân biệt conditioning và do(S=s), giải thích collider.
2. Với (p,q)=(0.2,0.8) và (0.8,0.2), tự tính P(S=0,100,200) và P(Y=1|S=100). Điều gì không nhận dạng được?
3. Nếu biết q cố định từ source, cần giả định gì để suy ra p từ aggregate target? Phân biệt domain generalization (không dùng target để fit) và adaptation (dùng aggregate target).
## Optional CPU verification
NumPy seed 42, 100000 samples per environment; report histogram S and posterior at S=100 using labels only for evaluation. Compare to analytic values, note Monte Carlo uncertainty. Do not claim real NILM evidence. Record predictions before running.
## Completion
Independent answers with equations, DAG and explicit assumptions; identify at least one additional measurement that could resolve ambiguity; label AI assistance. Save new journal/2026-12-12.md (or supplemental file if exists); optional experiments/aggregate_nonidentifiability.py with seed, command and results. This checkpoint consolidates Day 00/01, not a new prerequisite.
