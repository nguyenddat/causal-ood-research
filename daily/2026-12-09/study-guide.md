# Consolidated checkpoint — causal assumptions and temporal shift
Supervisor-authored study guide; not learner evidence.

## Reading
Schölkopf et al., On Causal and Anticausal Learning (2012), https://arxiv.org/pdf/1206.6471 — Introduction (causal sufficiency and independence of mechanism and input), Section 3 opening and 3.1.1. Skip SSL and Section 4 algorithms. Read 15 min.

## Theory
Trong NILM, chiều vật lý từ trạng thái Y tới công suất S khác chiều dự đoán S tới Y. Với Y_t là Markov chain nhị phân, A_t=100Y_t, S_t=A_t+B_t, giả sử B_t độc lập với toàn bộ chuỗi Y và có cùng phân phối ở mọi môi trường. Ma trận chuyển trạng thái có p=P(Y_t=1|Y_{t-1}=0), r=P(Y_t=0|Y_{t-1}=1). Khi p,r dương, stationary prior là p/(p+r). Hai môi trường có cùng prior và emission vẫn có thể khác temporal dependence. Đây là mở rộng tự biên soạn, không phải kết quả của paper. Nếu background thay đổi, emission invariance cũng có thể mất.

## Independent questions
1. So sánh p=r=0.05 với p=r=0.4: suy ra stationary prior, expected ON duration và giải thích vì sao marginal S có thể giống nhau nhưng joint temporal distribution khác.
2. Với B_t độc lập, giải thích tại sao conditioning S_t khác do(S_t=s), và xác định collider A_t -> S_t <- B_t.
3. Thiết kế đánh giá cross-house DG cho predictor dùng cửa sổ thời gian; nêu cách tránh leakage và một giả định không kiểm chứng được trên target chưa quan sát.

## CPU experiment
NumPy seed 42, 10000 steps per environment, initialize Y_0 Bernoulli(0.5), B_t uniform(0,150) independently. Report ON fraction, mean S, lag-1 autocorrelation S, mean completed ON run length; compare to theory and discuss finite sample error. No target tuning. Synthetic only.
## Completion
Derive before using AI; record assumptions, predictions, seed, command and results, distinguish AI assistance. Save journal/2026-12-09.md and experiments/week1_temporal_shift.py if not existing; otherwise use clearly named supplementary files.