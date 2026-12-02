---
title: Structural Causal Model
aliases:
  - SCM
  - Functional Causal Model
  - Mô hình nhân quả cấu trúc
  - Mô hình nhân quả dạng hàm
tags:
  - concepts
topic: "[[Causal Learning]]"
---

# Structural Causal Model

## 1. Định nghĩa và phương trình cấu trúc

**Mô hình nhân quả dạng hàm** (*functional causal model*), còn gọi là mô hình nhân quả cấu trúc hoặc mô hình phương trình cấu trúc phi tuyến, mô tả **cách từng biến được sinh ra từ các biến cha và nhiễu riêng**. Các biến nhiễu được giả định độc lập với nhau; khi cố định các biến cha và nhiễu, giá trị đầu ra được xác định.

Các hàm này còn mô tả **cách hệ thống phản ứng trước can thiệp**, giúp tính tác động của việc đặt một số biến về các giá trị cụ thể.

**Hai cách tiếp cận có liên hệ:** mô hình dạng hàm sinh ra một phân phối đồng thời cùng đồ thị thỏa mãn giả định Markov nhân quả (Pearl, 2000). Ngược lại, mỗi mô hình đồ thị nhân quả đều có thể được biểu diễn bằng mô hình dạng hàm.

Góc nhìn dạng hàm cho phép đặt **thêm giả định về hàm và nhiễu** mà cách nhìn thuần xác suất khó gợi ra hơn. Với những giả định thích hợp, ta có thể phân biệt thêm chiều nhân quả; bản thân mô hình dạng hàm tổng quát chưa đủ để làm điều đó.

Phương trình tổng quát cho mỗi biến là:

$$
X_i=f_i(\mathrm{Pa}_i,U_i),
$$

trong đó $\mathrm{Pa}_i$ là các biến cha, $U_i$ là nhiễu riêng và $f_i$ là hàm xác định cách sinh $X_i$. Trong paper này, **SCM và functional causal model được dùng như tên gọi tương đương**.

**Phạm vi giả định:** paper xét nhiễu độc lập và không có biến gây nhiễu ẩn. SCM theo nghĩa rộng có thể cho phép nhiễu phụ thuộc nhau; vì vậy, nhiễu độc lập không phải yêu cầu của mọi SCM.

## 2. Ví dụ hai biến trong paper

![[Papers/Attachments/Causal vs Anticausal/Figure 1 - Functional causal model.png]]

**Hình 1 — Một mô hình nhân quả dạng hàm đơn giản.** $C$ là biến nguyên nhân, $E$ là biến kết quả và $\varphi$ là một cơ chế xác định. $N_C$ là biến nhiễu ảnh hưởng đến $C$; không làm mất tính tổng quát, ta có thể đồng nhất $C$ với $N_C$. $N_E$ ảnh hưởng đến $E$ thông qua $E=\varphi(C,N_E)$. Chúng tôi giả định $N_C$ và $N_E$ độc lập với nhau.

Trong hình, $C=N_C$ và $E=\varphi(C,N_E)$. Ký hiệu $id$ là hàm đồng nhất. **Hàm xác định không có nghĩa đầu ra không ngẫu nhiên**: đầu ra được xác định khi đã cố định cả nguyên nhân và nhiễu, còn nhiễu vẫn là biến ngẫu nhiên.

## 3. Vì sao SCM tổng quát chưa đủ để xác định chiều nhân quả?

**Mức độ phong phú của các mô hình nhân quả dạng hàm.** Lớp mô hình dạng hàm với hai biến quá phong phú, đến mức chỉ dựa vào lớp mô hình này thì không thể suy ra chiều nhân quả. Để thấy điều đó bằng trực giác, xét trường hợp đơn giản khi nhiễu $N_E$ chỉ nhận một số hữu hạn giá trị, chẳng hạn $\{1,\ldots,v\}$.

Nhiễu có thể tác động đến $\varphi$ theo cách sau: có một tập các hàm $\{\varphi_n:n=1,\ldots,v\}$, và tại mỗi lần sinh dữ liệu, nhiễu chọn ngẫu nhiên một hàm trong số đó, tức:

$$
\varphi(c,n)=\varphi_n(c).
$$

Các hàm $\varphi_n$ có thể thể hiện những cơ chế khác nhau tùy ý. Vì vậy, sẽ khó xác định $\varphi$ từ dữ liệu thực nghiệm lấy mẫu từ một mô hình phức tạp như vậy.

Nhìn từ góc độ này, điều đáng ngạc nhiên là chỉ riêng độc lập có điều kiện vẫn cho phép thực hiện suy luận nhân quả có ý nghĩa thực tiễn, như trong các thuật toán PC và FCI (Spirtes et al., 1993; Pearl, 2000). Tuy nhiên, những giả định bổ sung ngăn được cách xây dựng trong đó nhiễu tùy ý chuyển đổi giữa các hàm có thể giúp việc suy ra đồ thị nhân quả dễ hơn đáng kể. Về trực giác, các giả định đó cần kiểm soát mức độ nhạy của cơ chế $\varphi$ trước thay đổi của nhiễu $N_E$, qua đó kiểm soát độ phức tạp của $P(E\mid C)$.

## 4. Liên hệ với Additive Noise Model

[[Notes bout Rs Topics/Causal Learning/Additive Noise Model|ANM]] là một trường hợp cụ thể của SCM, giới hạn phương trình thành $E=\phi(C)+N_E$, với $N_E\perp C$. SCM tổng quát cho phép nguyên nhân và nhiễu tương tác theo nhiều cách hơn. Ví dụ, $E=C(1+N_E)$ là một phương trình SCM nhưng không có dạng nhiễu cộng theo cách biểu diễn này.


## 5. Nguồn và liên hệ

**Nguồn đọc:** [[Papers/Library/On Causal and Anticausal Learning|On Causal and Anticausal Learning]], Introduction (mục 1 của nguồn). Nội dung gồm diễn giải và các ví dụ bổ sung đã trao đổi khi đọc bài.

**Note phân tích:** [[Notes bout Rs Topics/Causal Learning/Papers/Causal vs Anticausal - Causal|Causal vs Anticausal - Causal]].
