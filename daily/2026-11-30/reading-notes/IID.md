---
title: "i.i.d. — Độc lập và cùng phân phối"
aliases:
  - i.i.d.
  - Independent and identically distributed
  - Độc lập và cùng phân phối
tags:
  - concepts
topic: "[[Distribution Shift]]"
---

# i.i.d. — Độc lập và cùng phân phối
## 1. Định nghĩa
**i.i.d.** viết tắt của *independent and identically distributed*, nghĩa là **độc lập và cùng phân phối**:
- **Độc lập:** giá trị của một mẫu không cung cấp thông tin về giá trị của các mẫu khác.
- **Cùng phân phối:** các mẫu được sinh ra theo cùng một phân phối xác suất.
Trong học có giám sát, mỗi mẫu là một cặp $Z_i=(X_i,Y_i)$. Giả định i.i.d. áp dụng giữa các cặp mẫu $Z_1,\ldots,Z_n$; không có nghĩa đầu vào $X_i$ và đầu ra $Y_i$ trong cùng một mẫu phải độc lập với nhau.

## 2. Liên hệ với Covariate Shift và Concept Drift
Trong thiết lập học máy tiêu chuẩn, ta thường giả định các mẫu huấn luyện và kiểm thử đều được lấy độc lập từ cùng một phân phối $P(X,Y)$. Khi đó, quy luật học từ tập huấn luyện có cơ sở để áp dụng cho tập kiểm thử.

[[Notes bout Rs Topics/Distribution Shift/Covariate Shift|Covariate shift]] và [[Notes bout Rs Topics/Distribution Shift/Concept Drift|concept drift]] nói về những thay đổi khiến giả định cùng phân phối giữa hai tập không còn đúng:

| Trường hợp                                                                                                       | Phân phối đầu vào $P(X)$        | Quan hệ $P(Y\mid X)$ |
| ---------------------------------------------------------------------------------------------------------------- | ------------------------------- | -------------------- |
| Train và test cùng phân phối                                                                                     | Giữ nguyên                      | Giữ nguyên           |
| [[Notes bout Rs Topics/Distribution Shift/Covariate Shift\|Covariate shift]]                                     | Thay đổi                        | Giữ nguyên           |
| [[Notes bout Rs Topics/Distribution Shift/Concept Drift\|Concept drift]] theo cách hiểu thay đổi quan hệ dự đoán | Có thể thay đổi hoặc giữ nguyên | Thay đổi             |

Ta có phân tích:
$$
P(X,Y)=P(X)\,P(Y\mid X).
$$
Covariate shift thay đổi thành phần $P(X)$, còn concept drift theo cách hiểu ở bảng thay đổi thành phần $P(Y\mid X)$. Vì vậy, phân phối đồng thời của dữ liệu huấn luyện và dữ liệu sử dụng khác nhau.

## 3. Có distribution shift thì các mẫu còn độc lập không?
**Có thể vẫn độc lập.** Thay đổi phân phối không tự động làm mất tính độc lập giữa các mẫu.
Ví dụ, ta có thể lấy các mẫu huấn luyện độc lập từ phân phối $P$, rồi lấy các mẫu kiểm thử độc lập từ phân phối $Q$, với $P\neq Q$. Trong trường hợp này:
- Tập huấn luyện có thể gồm các mẫu i.i.d. theo $P$.
- Tập kiểm thử có thể gồm các mẫu i.i.d. theo $Q$.
- Gộp cả hai tập lại thì các mẫu không còn cùng phân phối.
Do đó, khi nói distribution shift vi phạm giả định i.i.d. giữa train và test, cần xác định rõ phần bị vi phạm là **cùng phân phối**. Với dữ liệu theo thời gian, tính độc lập cũng có thể không đúng, nhưng đó là một vấn đề khác cần kiểm tra riêng.

## 4. Ví dụ minh họa
Giả sử ta dự đoán giá nhà $Y$ từ diện tích $X$:
- **Covariate shift:** tập huấn luyện chủ yếu có nhà nhỏ, tập kiểm thử chủ yếu có nhà lớn, nhưng với cùng diện tích thì phân phối giá giữ nguyên.
- **Concept drift:** với cùng diện tích, phân phối giá thay đổi theo thời gian do thị trường thay đổi.
Trong cả hai ví dụ, ta vẫn có thể giả định từng căn nhà được lấy mẫu độc lập. Vấn đề là phân phối dùng để sinh dữ liệu huấn luyện khác phân phối dùng để sinh dữ liệu kiểm thử hoặc sử dụng.

## 5. Liên hệ với On Causal and Anticausal Learning
Trong Introduction, tác giả dùng ví dụ về tương quan giữa mức độ xuất hiện của cò và tỷ lệ sinh để phân biệt **dự đoán từ dữ liệu quan sát** với **dự đoán tác động của can thiệp**.

Giả định i.i.d. tự nó không cung cấp mô hình về cách hệ thống phản ứng khi ta chủ động thay đổi một biến. Vì vậy, dù mô hình dự đoán tỷ lệ sinh từ số lượng cò hoạt động tốt trên dữ liệu quan sát, điều đó chưa cho phép kết luận rằng tăng số lượng cò sẽ làm tăng tỷ lệ sinh.

Can thiệp có thể dẫn đến một phân phối mới, nhưng chỉ biết rằng phân phối thay đổi chưa đủ để xác định tác động nhân quả. Ta cần thêm giả định hoặc kiến thức về cấu trúc nhân quả.

**Nguồn đọc:** [[Papers/Library/On Causal and Anticausal Learning|On Causal and Anticausal Learning]], Introduction (mục 1 của nguồn). Phần giải thích i.i.d., bảng so sánh và ví dụ giá nhà là nội dung bổ sung để làm rõ khái niệm.
**Note đang đọc:** [[Notes bout Rs Topics/Causal Learning/Papers/Causal vs Anticausal - Causal|Causal vs Anticausal - Causal]].
