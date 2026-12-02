---
title: Additive Noise Model
aliases:
  - ANM
  - Mô hình nhiễu cộng
tags:
  - concepts
topic: "[[Causal Learning]]"
---

# Additive Noise Model

## 1. Định nghĩa

**Mô hình nhiễu cộng**, viết tắt là **ANM** (*additive noise model*; Hoyer et al., 2009). Mô hình này giả định $\varphi(C,N_E)=\phi(C)+N_E$ với một hàm $\phi$ nào đó:

$$
E=\phi(C)+N_E,\qquad N_E\perp C.
$$

Phần phương trình sinh $E$ tương ứng với phương trình (1) của nguồn; điều kiện độc lập được viết thêm để nhấn mạnh giả định của ANM.

## 2. ANM khác SCM như thế nào?

**ANM là một dạng cụ thể của [[Notes bout Rs Topics/Causal Learning/Structural Causal Model|SCM]].** SCM cho phép $E=\varphi(C,N_E)$, còn ANM yêu cầu nhiễu được cộng riêng vào kết quả của hàm $\phi(C)$.

| Mô hình | Phương trình | Cách nhiễu đi vào |
| --- | --- | --- |
| SCM tổng quát | $E=\varphi(C,N_E)$ | Có thể tương tác với nguyên nhân theo nhiều cách |
| ANM đang xét | $E=\phi(C)+N_E$, $N_E\perp C$ | Cộng vào sau hàm của nguyên nhân |

**Nhiễu cộng không có nghĩa hàm tuyến tính:** $E=C^2+N_E$ vẫn là ANM nếu $N_E\perp C$. Ví dụ này được bổ sung để minh họa.

## 3. Khả năng phân biệt chiều nhân quả và ngoại lệ

Người ta đã chứng minh rằng có thể suy ra $\phi$ và $N_E$ trong trường hợp tổng quát, với điều kiện $N_E$ có kỳ vọng bằng không. Điều này có nghĩa là, ngoài một số ngoại lệ — chẳng hạn $\phi$ tuyến tính và $N_E$ tuân theo phân phối Gaussian — một phân phối đồng thời cho trước của hai biến ngẫu nhiên nhận giá trị thực $X$ và $Y$ có thể được khớp bằng ANM theo nhiều nhất một chiều. Khi đó, ta xem chiều ấy là chiều nhân quả.

## 4. Mở rộng hậu phi tuyến

Một phát biểu tương tự đã được chứng minh cho ANM hậu phi tuyến (Zhang & Hyvärinen, 2009):

$$
E=\psi\bigl(\phi(C)+N_E\bigr),
$$

trong đó $\psi$ là một hàm khả nghịch.

## 5. Cách khớp mô hình và giới hạn

Trong thực hành, ta có thể khớp ANM bằng cách hồi quy kết quả theo nguyên nhân, đồng thời buộc phần nhiễu dư độc lập với nguyên nhân (Mooij et al., 2009). Nếu không thể làm được như vậy thì mô hình không đúng: chẳng hạn, nguyên nhân và kết quả bị đảo chiều, nhiễu không có dạng cộng, hoặc có biến gây nhiễu. Trong hai trường hợp sau, phương pháp không thể tìm ra chiều nhân quả.

## 6. Nguồn và liên hệ

**Nguồn đọc:** [[Papers/Library/On Causal and Anticausal Learning|On Causal and Anticausal Learning]], Introduction (mục 1 của nguồn). Nội dung gồm diễn giải và các ví dụ bổ sung đã trao đổi khi đọc bài.

**Note phân tích:** [[Notes bout Rs Topics/Causal Learning/Papers/Causal vs Anticausal - Causal|Causal vs Anticausal - Causal]].
