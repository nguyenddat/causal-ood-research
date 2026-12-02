---
title: Causal Graphical Model
aliases:
  - Mô hình đồ thị nhân quả
tags:
  - concepts
topic: "[[Causal Learning]]"
---

# Causal Graphical Model

## 1. Đồ thị và phân phối đồng thời

Bài tóm lược mô hình đồ thị nhân quả, được phát triển tiên phong bởi Pearl (2000) và Spirtes et al. (1993). Trong cách trình bày này, mô hình gồm **hai thành phần**:

- **Đồ thị có hướng không chu trình (DAG):** mỗi đỉnh biểu diễn **một biến $X_i$**; mũi tên $X_i\to X_j$ biểu diễn **ảnh hưởng nhân quả trực tiếp** từ $X_i$ đến $X_j$ trong mô hình. Không có đường đi theo chiều mũi tên quay trở lại đỉnh xuất phát.
- **Phân phối xác suất đồng thời $P(X_1,\ldots,X_n)$:** mô tả cách các biến nhận giá trị cùng nhau. Với các biến rời rạc, nó cho biết **xác suất của từng tổ hợp giá trị**; với các biến liên tục, ta thường mô tả bằng mật độ đồng thời.

## 2. Ví dụ phân phối đồng thời

**Ví dụ bổ sung để dễ hiểu:** gọi $R$ là tình trạng mưa và $W$ là tình trạng sân. Giả sử đồ thị là $R\to W$, nghĩa là mưa ảnh hưởng trực tiếp đến tình trạng sân. Phân phối đồng thời $P(R,W)$ có thể được minh họa bằng bảng sau:

|           | Sân ướt | Sân khô |
| --------- | ------- | ------- |
| Có mưa    | 0,27    | 0,03    |
| Không mưa | 0,14    | 0,56    |

Các số chỉ để minh họa, không lấy từ paper; tổng bốn ô bằng 1. Ô đầu nghĩa là **xác suất vừa có mưa vừa có sân ướt là 27%**. “Đồng thời” nghĩa là xét các biến cùng nhau, không bắt buộc chúng xảy ra cùng thời điểm.

Như vậy, **đồ thị mô tả cấu trúc nhân quả**, còn **phân phối đồng thời mô tả các tổ hợp giá trị và xác suất của chúng**. Chỉ biết phân phối đồng thời thì thường chưa xác định được chiều nhân quả: biết mưa và sân ướt hay xuất hiện cùng nhau chưa tự nó xác định được chiều mũi tên.

## 3. Markov và faithfulness

Hai giả định này nối **sự tách biệt trong đồ thị** với **quan hệ độc lập trong phân phối** theo hai chiều:

- **Markov — từ đồ thị đến độc lập thống kê:** nếu cấu trúc đồ thị chỉ ra hai nhóm biến được tách biệt khi biết một nhóm biến điều kiện (gọi là *d-separation*), thì chúng độc lập có điều kiện trong phân phối. Một cách phát biểu tương đương trên DAG: khi đã biết các biến cha của $X_i$, biến đó độc lập với những biến không phải hậu duệ của nó.
- **Faithfulness — từ độc lập thống kê đến ràng buộc lên đồ thị:** mọi quan hệ độc lập có điều kiện trong phân phối đều phải được giải thích bằng sự tách biệt tương ứng trong đồ thị. Giả định này loại trừ những độc lập xuất hiện thêm do các tác động tình cờ triệt tiêu nhau.

Kết hợp lại, **các quan hệ độc lập trong phân phối khớp đúng với các quan hệ tách biệt mà đồ thị quy định**. Đây là hai chiều liên hệ về cấu trúc độc lập, không phải hai phép chuyển đổi toàn bộ đồ thị và phân phối cho nhau.

**Giới hạn:** từ các quan hệ độc lập, ta thường chỉ thu hẹp được tập đồ thị phù hợp. Chẳng hạn, ba đồ thị $A\to B\to C$, $A\leftarrow B\to C$ và $A\leftarrow B\leftarrow C$ có cùng các quan hệ độc lập, nên cách này **chưa phân biệt được chúng**. Với chỉ hai biến có phụ thuộc, nó cũng không phân biệt được $X\to Y$ với $X\leftarrow Y$.

## 4. Mật độ đồng thời và độ đo tích

Với hai biến liên tục có mật độ đồng thời $p(c,e)$ theo độ đo diện tích thông thường, xác suất được tính bằng tích phân trên vùng cần xét:

$$
\Pr(C\in A,\ E\in B)
=\int_A\int_B p(c,e)\,de\,dc.
$$

Ở đây, $A$ và $B$ là các miền giá trị của $C$ và $E$ cần xét. **Mật độ tại một điểm không phải xác suất tại điểm đó**; tích phân mật độ trên một vùng mới cho xác suất. Ký hiệu $p(c,e)$ ở đây chính là mật độ mà paper viết là $P(c,e)$.

**Độ đo tích** kết hợp cách đo trên miền của $C$ và miền của $E$. Với biến rời rạc, có thể dùng độ đo đếm và thay tích phân bằng phép cộng. Khái niệm này **không đòi hỏi hai biến độc lập**; độc lập mới có nghĩa mật độ đồng thời phân tích được thành tích hai mật độ biên:

$$
C\perp E
\quad\Longleftrightarrow\quad
p(c,e)=p_C(c)\,p_E(e)
\quad\text{(gần khắp nơi).}
$$

## 5. Liên hệ với mô hình dạng hàm

[[Notes bout Rs Topics/Causal Learning/Structural Causal Model|SCM]] mô tả cụ thể cách mỗi biến được sinh ra từ các biến cha và nhiễu. Trong thiết lập không chu trình với nhiễu độc lập đang xét, mô hình này sinh ra phân phối thỏa mãn tính chất Markov đối với đồ thị tương ứng.

## 6. Nguồn và liên hệ

**Nguồn đọc:** [[Papers/Library/On Causal and Anticausal Learning|On Causal and Anticausal Learning]], Introduction (mục 1 của nguồn). Nội dung gồm diễn giải và các ví dụ bổ sung đã trao đổi khi đọc bài.

**Note phân tích:** [[Notes bout Rs Topics/Causal Learning/Papers/Causal vs Anticausal - Causal|Causal vs Anticausal - Causal]].
