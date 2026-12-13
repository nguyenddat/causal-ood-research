# Study guide — 2026-12-13: Independent checkpoint, additive noise
Original supervisor-authored material, not learner evidence.
## Primary source
Schölkopf et al. (2012), [On Causal and Anticausal Learning](https://arxiv.org/pdf/1206.6471), Introduction: Causal sufficiency, Independence of mechanism and input, Additive noise models. Verified 2026-12-13. Skip sections 2–4 today.
## Theory
SCM mô tả cơ chế sinh dữ liệu và intervention. ANM X -> S: S=f(X)+B với B độc lập X; residual independence mạnh hơn zero correlation. Linear Gaussian là ngoại lệ: cả hai chiều có thể có residual độc lập. Trong NILM, background load có thể phụ thuộc trạng thái do thói quen đồng sử dụng; khi đó ANM đơn giản không phù hợp. Cơ chế vật lý cố định không đồng nghĩa với conditional distribution cố định nếu phân phối B thay đổi. Không suy ra causal direction chỉ từ regression fit.
## Independent questions
1. Với X và B độc lập N(0,1), S=X+B, tự suy ra hệ số regression S on X và X on S; chứng minh residual độc lập predictor ở cả hai chiều.
2. Thay B bằng H+U, X=H+V, H,U,V độc lập N(0,1). Vì sao giả định noise độc lập bị phá vỡ? Vẽ DAG và phân biệt conditioning với do(X).
3. Trong NILM, nêu một phép đo bổ sung giúp kiểm tra background dependence, và giải thích vì sao source evidence không bảo đảm target invariance.
## CPU exercise
NumPy seed 42, 10000 samples per SCM. Fit both regressions with intercept; report residual-predictor correlation and binned residual mean/variance. Explain why OLS correlation is zero by construction and why these diagnostics cannot prove independence. Predict before running; compare to theory. Optional nonlinear case S=X²+B. No GPU.
## Deliverables and acceptance
Write independent answers in journal/2026-12-13.md (if exists use supplemental filename); optional experiments/anm_checkpoint_20261213.py. Include derivations, DAG, assumptions, limitations, seed/command/results if run, AI disclosure. Do not overwrite existing work.