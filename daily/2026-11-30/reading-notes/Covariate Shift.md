---
title: Covariate Shift
aliases:
  - Dịch chuyển đồng biến
tags:
  - concepts
topic: "[[Distribution Shift]]"
---

# Covariate Shift
## 1. Định nghĩa
**Covariate shift** là tình huống phân phối đầu vào $X$ thay đổi giữa dữ liệu huấn luyện và dữ liệu kiểm thử hoặc sử dụng, còn phân phối đầu ra khi biết đầu vào $P(Y\mid X)$ giữ nguyên:
$$
P_{\text{train}}(X) \neq P_{\text{test}}(X),
\qquad
P_{\text{train}}(Y\mid X) = P_{\text{test}}(Y\mid X).
$$
Nói cách khác, tần suất gặp các loại đầu vào thay đổi, còn với cùng một đầu vào, phân phối của đầu ra không đổi.

## 2. Ví dụ minh họa
Giả sử mô hình dự đoán **giá nhà $Y$** từ **diện tích $X$**:
- Dữ liệu huấn luyện chủ yếu gồm nhà nhỏ.
- Khi sử dụng, mô hình gặp chủ yếu nhà lớn.
- Giả định rằng với cùng một diện tích, phân phối giá nhà vẫn giống nhau giữa hai tập dữ liệu.
Trong ví dụ này, $P(X)$ thay đổi nhưng $P(Y\mid X)$ giữ nguyên. Điều kiện cuối là giả định của ví dụ; dữ liệu giá nhà thực tế không tự động thỏa mãn điều kiện này.

## 3. Vì sao mô hình vẫn có thể dự đoán kém?
Quan hệ cần học giữ nguyên không có nghĩa mô hình đã học chính xác quan hệ đó ở mọi vùng đầu vào. Mô hình học từ dữ liệu hữu hạn có thể dự đoán tốt ở vùng có nhiều mẫu huấn luyện, nhưng kém ở vùng có ít mẫu.

Trong ví dụ trên, sai số ở nhóm nhà lớn có thể ảnh hưởng nhiều hơn khi nhóm này chiếm tỷ lệ cao trong dữ liệu sử dụng. Vì vậy, covariate shift vẫn có thể khiến mô hình cần được điều chỉnh, dù $P(Y\mid X)$ không đổi.

## 4. Liên hệ với On Causal and Anticausal Learning
Trong trường hợp dự đoán theo chiều nhân quả $X \to Y$, $P(X)$ là phân phối nguyên nhân, còn $P(Y\mid X)$ mô tả cơ chế sinh kết quả. Nếu quá trình sinh nguyên nhân thay đổi trong khi cơ chế này giữ nguyên, ta có covariate shift.

Giả định độc lập giữa phân phối nguyên nhân và cơ chế trong paper giúp giải thích vì sao kiểu thay đổi này hợp lý. Đây là sự độc lập giữa hai thành phần của mô hình, không có nghĩa $X$ và $Y$ độc lập thống kê. Giả định này cũng không bảo đảm rằng mọi thay đổi dữ liệu đều giữ nguyên $P(Y\mid X)$.

**Nguồn đọc:** [[Papers/Library/On Causal and Anticausal Learning|On Causal and Anticausal Learning]], mục 2.1.1 của nguồn. Ví dụ giá nhà ở trên được bổ sung để minh họa, không phải ví dụ lấy từ paper.
**Note phân tích paper:** [[Notes bout Rs Topics/Distribution Shift/Papers/Causal vs Anticausal - Shift|Causal vs Anticausal - Shift]].
