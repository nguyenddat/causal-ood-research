# Day 01 — SCM, DAG và d-separation

Ngày: 2026-12-01 (Asia/Bangkok). Thời lượng: 120 phút.

## Learning Objective
Hiểu SCM, DAG, causal Markov property, chain/fork/collider, d-separation; phân biệt conditioning và intervention.

## Reading Scope
- [Elements of Causal Inference](https://mitpress.mit.edu/9780262037310/elements-of-causal-inference/): graphical models, DAG, Markov property, structural causal models.
- [Causal Inference in Statistics: A Primer](https://bayes.cs.ucla.edu/PRIMER/): graphical models và d-separation (bổ trợ).
- Chưa cần học estimation và discovery.

## Input
- [Study guide đầy đủ](../../notes/01-causal-foundations/day-01-study-guide.md).
- Python, NumPy; synthetic Gaussian SCM, seed 42, n=10000.
- Kiến thức xác suất có điều kiện.

## Work plan
- 40 phút đọc SCM và DAG.
- 30 phút phân tích d-separation.
- 30 phút thực nghiệm chain/fork/collider.
- 20 phút tự trả lời câu hỏi và viết journal.

## Output
- `notes/01-causal-foundations/day-01.md`: giải thích cá nhân, 3 DAG, trả lời 4 câu hỏi trong guide.
- `experiments/day01_dseparation.py`: code, kết quả marginal/partial correlation, dự đoán trước khi chạy và diễn giải.
- `journal/2026-12-01.md`: vướng mắc, bằng chứng tự đánh giá.

## Acceptance Criteria
- Giải thích đúng chain/fork/collider, active/blocked paths.
- Kiểm chứng bằng thực nghiệm tái lập; nêu giới hạn của correlation và causal identification.
- Phân biệt nội dung tự viết và nội dung AI hỗ trợ; commit và push kết quả.

## Todoist
[Day 01 task](https://app.todoist.com/app/task/6j66WxmQmphRcV7X).
