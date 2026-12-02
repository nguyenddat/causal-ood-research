---
title: Concept Drift
aliases:
  - Trôi dạt khái niệm
tags:
  - concepts
topic: "[[Distribution Shift]]"
---
# Concept Drift
## 1. Định nghĩa
Trong cách hiểu đang dùng ở đây, **concept drift** là tình huống quan hệ giữa đầu vào $X$ và đầu ra $Y$ thay đổi theo thời gian:
$$
P_{t_1}(Y\mid X) \neq P_{t_2}(Y\mid X).
$$
Nói cách khác, với cùng một đầu vào, phân phối đầu ra có thể khác trước. Vì vậy, quy luật dự đoán đã học có thể không còn phù hợp. Phân phối đầu vào $P(X)$ có thể giữ nguyên hoặc đồng thời thay đổi.

## 2. Ví dụ minh họa
Giả sử mô hình dự đoán **giá nhà $Y$** từ **diện tích $X$**:
- Trước đây, nhà 50 m² thường có giá khoảng 2 tỷ đồng.
- Sau một thời gian, do thị trường thay đổi, nhà cùng diện tích thường có giá khoảng 3 tỷ đồng.
- Trong ví dụ này, giả định phân phối giá khi biết diện tích đã thay đổi, chứ không chỉ có tỷ lệ nhà lớn và nhà nhỏ thay đổi.
Đây là ví dụ minh họa cho sự thay đổi của $P(Y\mid X)$, không phải kết luận rút ra từ dữ liệu thị trường thực tế.

## 3. Vì sao mô hình có thể dự đoán kém?
Mô hình được huấn luyện để phù hợp với quan hệ đầu vào và đầu ra trong dữ liệu cũ. Khi quan hệ này thay đổi, ngay cả những đầu vào quen thuộc cũng có thể cần một dự đoán khác.

Trong ví dụ trên, mô hình vẫn dự đoán giá khoảng 2 tỷ đồng cho nhà 50 m² sẽ có xu hướng dự đoán thấp hơn giá hiện tại. Vì vậy, có thể cần cập nhật mô hình bằng dữ liệu phản ánh quan hệ mới.

## 4. Phân biệt với Covariate Shift

| Khái niệm                                                                    | Điều thay đổi            | Điều giữ nguyên                  |
| ---------------------------------------------------------------------------- | ------------------------ | -------------------------------- |
| [[Notes bout Rs Topics/Distribution Shift/Covariate Shift\|Covariate Shift]] | Phân phối đầu vào $P(X)$ | Quan hệ $P(Y\mid X)$             |
| Concept drift theo cách hiểu ở mục 1                                         | Quan hệ $P(Y\mid X)$     | Không bắt buộc $P(X)$ giữ nguyên |
Trong ví dụ giá nhà, covariate shift có thể là việc gặp nhiều nhà lớn hơn trong khi quan hệ giữa diện tích và giá giữ nguyên. Concept drift có thể là việc cùng một diện tích nhưng phân phối giá đã khác trước.

## 5. Liên hệ với On Causal and Anticausal Learning
Paper xét một trường hợp cụ thể hơn dưới tên **concept drift**: hàm trong mô hình nhân quả thay đổi, còn phân phối các biến nhiễu giữ nguyên. Cần phân biệt thiết lập cụ thể này với định nghĩa theo sự thay đổi của $P(Y\mid X)$ ở mục 1.

Ở mục 2.3.2 của nguồn, tác giả xét dự đoán theo chiều nhân quả $X \to Y$ với mô hình nhiễu cộng:
$$
Y = \varphi(X) + N_Y.
$$
Hàm $\varphi$ thay đổi, còn phân phối của $N_X$ và $N_Y$ giữ nguyên. Trong thiết lập này, phân phối đầu vào $P(X)$ giữ nguyên, còn cơ chế $P(Y\mid X)$ thay đổi. Bài toán là học hàm mới từ các cặp dữ liệu thuộc phân phối mới.

Ở mục 3.3.2 của nguồn, tác giả xét thay đổi hàm nhân quả khi dự đoán theo chiều ngược lại. Khi đọc, cần nhớ rằng $P(Y\mid X)$ luôn là phân phối dùng để dự đoán đầu ra từ đầu vào; nó chỉ trực tiếp mô tả cơ chế nhân quả khi chiều dự đoán trùng với chiều nhân quả. Vì vậy, quan sát $P(Y\mid X)$ thay đổi tự nó chưa đủ để kết luận cơ chế nhân quả thay đổi.

**Nguồn đọc:** [[Papers/Library/On Causal and Anticausal Learning|On Causal and Anticausal Learning]], mục 2.3.2 và 3.3.2 của nguồn. Ví dụ giá nhà được bổ sung để minh họa, không phải ví dụ lấy từ paper.
**Note phân tích paper:** [[Notes bout Rs Topics/Distribution Shift/Papers/Causal vs Anticausal - Shift|Causal vs Anticausal - Shift]].
