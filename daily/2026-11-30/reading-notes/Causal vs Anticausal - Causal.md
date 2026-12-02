---
title: "On Causal and Anticausal Learning - Causal Learning"
tags:
  - papers/analysis
paper: "[[Papers/Library/On Causal and Anticausal Learning]]"
topic: "[[Causal Learning]]"
---
# On Causal and Anticausal Learning
**Góc phân tích:** [[Causal Learning]].
[[Papers/Library/On Causal and Anticausal Learning|Index paper và các góc phân tích khác]]

## 1. Tóm tắt nghiên cứu

Chúng tôi nghiên cứu việc học một hàm dự đoán từ dữ liệu, trong trường hợp có thể suy ra mô hình nhân quả đứng sau dữ liệu đó. Học hàm dự đoán nghĩa là dùng các mẫu đầu vào và đầu ra đã có để học cách dự đoán đầu ra cho đầu vào mới. Mô hình nhân quả mô tả biến nào gây ra biến nào và cách kết quả được sinh ra từ nguyên nhân cùng với nhiễu. Chiều dự đoán có thể đi từ nguyên nhân đến kết quả hoặc ngược lại.

Biết mô hình nhân quả này có thể ảnh hưởng đến cách ta hiểu và giải quyết những tình huống học máy thường gặp, gồm dịch chuyển đồng biến ([[Notes bout Rs Topics/Distribution Shift/Covariate Shift|covariate shift]]), trôi dạt khái niệm ([[Notes bout Rs Topics/Distribution Shift/Concept Drift|concept drift]]), học chuyển giao (transfer learning) và học bán giám sát (semi-supervised learning). Chẳng hạn, kiến thức nhân quả có thể giúp lý giải khi nào phân phối đầu vào thay đổi mà cơ chế sinh đầu ra vẫn giữ nguyên, hoặc giúp đánh giá khi nào dữ liệu không có nhãn có thể hỗ trợ việc học dự đoán. Các lập luận này phụ thuộc vào những giả định cụ thể được trình bày trong bài.

Chúng tôi lập luận rằng, với một bài toán nhất định, kiến thức nhân quả có thể giúp một số cách tiếp cận thuận lợi hơn, đồng thời cho thấy những cách tiếp cận khác không phù hợp. Cụ thể, chúng tôi đưa ra một giả thuyết về khi nào học bán giám sát có thể giúp ích, và dùng các kết quả thực nghiệm để củng cố giả thuyết đó.

## 2. Giới thiệu nghiên cứu — Introduction
### 2.1. Câu hỏi nghiên cứu và phạm vi đóng góp

Phần lớn nghiên cứu học máy khai thác **liên hệ hoặc phụ thuộc thống kê để dự đoán**, đặc biệt khi có nhiều dữ liệu huấn luyện nhưng chưa hiểu rõ quá trình sinh dữ liệu. Từ lập luận rằng các liên hệ thống kê bắt nguồn từ cấu trúc nhân quả (Reichenbach, 1956), bài đặt câu hỏi: **Biết cấu trúc nhân quả giúp ích gì cho học máy?**

- **Phạm vi:** xét cấu trúc đơn giản nhất, gồm **một nguyên nhân và một kết quả**, không có biến gây nhiễu không quan sát được.
- **Lập luận chính:** dưới những giả định cụ thể được trình bày sau, phân phối đồng thời có **sự bất đối xứng giữa hai chiều nhân quả**. Bài hệ thống hóa các hệ quả của sự bất đối xứng này đối với học máy thống kê.
	- **Đóng góp khái niệm:** cung cấp hiểu biết và kết nối các khái niệm; **không chứng minh định lý**.
- **Bằng chứng thực nghiệm:** **không thu thập dữ liệu mới**, mà phân tích tổng hợp hiệu năng được báo cáo trong **ba nghiên cứu trước**, tập trung vào một hệ quả của cấu trúc nhân quả đối với **học bán giám sát**.

Tác giả kỳ vọng những liên hệ này sẽ khơi gợi sự quan tâm đến **suy luận nhân quả trong cộng đồng học máy**.

### 2.2. Vì sao dự đoán thống kê và hiểu biết nhân quả khác nhau?

Tác giả dùng **mối tương quan giữa mức độ xuất hiện của cò và tỷ lệ sinh ở người** (Matthews, 2000) để phân biệt hai câu hỏi:

- **Dự đoán từ quan sát:** “Ở nơi có nhiều cò, tỷ lệ sinh thường là bao nhiêu?” Mô hình có thể dự đoán tốt bằng cách sử dụng số lượng cò cùng các đặc trưng khác, dù chưa biết quan hệ nhân quả.
- **Dự đoán tác động của can thiệp:** “Nếu chủ động tăng số lượng cò, tỷ lệ sinh sẽ thay đổi thế nào?” Mối tương quan quan sát được chưa đủ để trả lời câu hỏi này; ta cần thêm kiến thức hoặc giả định nhân quả.

Ý của câu “can thiệp này không nằm trong giả định [[Notes bout Rs Topics/Distribution Shift/IID|i.i.d.]] tiêu chuẩn” là: **giả định các mẫu độc lập và cùng phân phối tự nó không cho phép suy ra tác động của can thiệp**. Câu này không có nghĩa can thiệp luôn làm các mẫu mất tính độc lập.

> [!example] Minh họa bổ sung, không phải giải thích được kiểm chứng trong paper
> Một yếu tố chung có thể ảnh hưởng đến cả số lượng cò và tỷ lệ sinh, tạo ra tương quan giữa chúng. Khi đó, số lượng cò có thể giúp dự đoán tỷ lệ sinh, nhưng tăng số lượng cò chưa chắc làm tỷ lệ sinh tăng.

Trong thực tế, ta còn gặp **can thiệp**, **phân phối thay đổi theo thời gian** và nhu cầu **kết hợp dữ liệu từ những điều kiện hoặc quy luật khác nhau nhưng có liên quan**. Đoạn này tạo động lực để nghiên cứu vai trò của kiến thức nhân quả trong những tình huống đó.

### 2.3. Từ mô hình đồ thị đến mô hình dạng hàm

#### 2.3.1. Mô hình đồ thị và giới hạn của độc lập có điều kiện

Tác giả tóm lược **[[Notes bout Rs Topics/Causal Learning/Causal Graphical Model|mô hình đồ thị nhân quả]]**: DAG mô tả ảnh hưởng nhân quả trực tiếp, đi kèm phân phối đồng thời của các biến. **Markov** nối sự tách biệt trong đồ thị với độc lập trong phân phối; **faithfulness** yêu cầu các độc lập trong phân phối được phản ánh bằng sự tách biệt trong đồ thị.

Hai giả định giúp thu hẹp tập đồ thị phù hợp, nhưng **thường chưa xác định được một đồ thị duy nhất**. Với chỉ hai biến có phụ thuộc, kiểm định độc lập có điều kiện không phân biệt được hai chiều nhân quả.

#### 2.3.2. Mô hình dạng hàm mở ra khả năng đặt thêm giả định

Tác giả chuyển sang **[[Notes bout Rs Topics/Causal Learning/Structural Causal Model|mô hình nhân quả dạng hàm (SCM)]]**, mô tả cách mỗi biến được sinh ra từ các biến cha và nhiễu. Góc nhìn này cho phép mô tả can thiệp và đặt thêm giả định để phân biệt chiều nhân quả trong những trường hợp thích hợp.

**Mạch lập luận:** giới thiệu mô hình đồ thị => chỉ ra giới hạn của độc lập có điều kiện => dùng góc nhìn dạng hàm để đặt thêm ràng buộc. Từ đó, bài xét **chiều dự đoán so với chiều nhân quả ảnh hưởng thế nào đến việc học**.

### 2.4. Ký hiệu và thiết lập hai biến của paper

Chúng tôi xét cấu trúc nhân quả trong Hình 1 với hai biến quan sát được, được mô hình hóa bằng các biến ngẫu nhiên. $C$ biểu diễn nguyên nhân, còn $E$ biểu diễn kết quả:
- Phân phối của chúng được ký hiệu là $P(C)$ và $P(E)$ ($P$ được dùng cho nhiều phân phối). 
- Miền giá trị của chúng được ký hiệu bằng các chữ kiểu thư pháp $\mathcal{C}$ và $\mathcal{E}$.

Biến $X$ luôn là đầu vào, còn $Y$ luôn là đầu ra, tức đại lượng cần dự đoán. Tuy nhiên, đầu vào và đầu ra đều có thể đóng vai trò nguyên nhân hoặc kết quả; điều này sẽ được làm rõ ở các phần sau.

Trong thiết lập của bài, $C=N_C$ và $E=\varphi(C,N_E)$, với $N_C\perp N_E$. **Hình 1 và giải thích chi tiết:** [[Notes bout Rs Topics/Causal Learning/Structural Causal Model#2. Ví dụ hai biến trong paper|Ví dụ SCM hai biến]].

Paper dùng $P(c,e)$, $P(c)$ và $P(e)$ cho mật độ đồng thời và mật độ biên, đồng thời ngầm giả định các mật độ cần dùng tồn tại. **Giải thích công thức mật độ và độ đo tích:** [[Notes bout Rs Topics/Causal Learning/Causal Graphical Model#4. Mật độ đồng thời và độ đo tích|Mật độ đồng thời và độ đo tích]].

Các giả định dưới đây được sử dụng xuyên suốt bài báo.

### 2.5. Giả định về tính đầy đủ nhân quả

**Tính đầy đủ nhân quả (*causal sufficiency*).** Chúng tôi giả định có hai biến nhiễu độc lập $N_C$ và $N_E$, với các phân phối tương ứng $P(N_C)$ và $P(N_E)$.

Hàm $\varphi$ cùng với nhiễu $N_E$ xác định $P(E\mid C)$ thông qua:

$$
E=\varphi(C,N_E).
$$

Chúng tôi xem $P(E\mid C)$ là cơ chế biến nguyên nhân $C$ thành kết quả $E$.[^causal-intro-mechanism]

### 2.6. Giả định độc lập giữa cơ chế và đầu vào

Cuối cùng, chúng tôi giả định cơ chế “độc lập” với phân phối của nguyên nhân, tức độc lập với $P(C)=P(N_C)$ trong Hình 1. Theo nghĩa này, $P(E\mid C)$ không chứa thông tin về $P(C)$, và ngược lại. Cụ thể, nếu $P(E\mid C)$ thay đổi tại một thời điểm nào đó, không có lý do để tin rằng $P(C)$ cũng thay đổi cùng lúc.[^causal-intro-exogeneity]

Giả định này đã được Janzing & Schölkopf (2010) sử dụng, lấy cảm hứng từ Lemeire & Dirkx (2007). Nó hợp lý khi ta xét một cơ chế tự nhiên không phụ thuộc vào việc ta đưa loại đầu vào nào vào cơ chế đó. Chẳng hạn, trong bài toán dự đoán các kiểu cắt nối từ trình tự bộ gen, cơ chế cắt nối cơ bản — được bản gốc mô tả là do ribosome chi phối — có thể được giả định là ổn định qua tiến hóa và do đó không phụ thuộc vào loài (Schweikert et al., 2009), dù các trình tự bộ gen và đặc tính thống kê của chúng khác nhau. Về trực giác, nếu học được một mô hình nhân quả của quá trình cắt nối, ta có thể hy vọng mô hình vững hơn trước những thay đổi về đặc tính thống kê của đầu vào.

Giả định độc lập tạo ra sự bất đối xứng giữa nguyên nhân và kết quả, vì thông thường nó không còn đúng theo chiều ngược lại. Cụ thể, $P(E)$ và $P(C\mid E)$ phụ thuộc vào nhau vì cả hai đều kế thừa những đặc tính từ $P(E\mid C)$ và $P(C)$ (Janzing & Schölkopf, 2010; Daniušis et al., 2010).

> [!info] Giải thích thêm: “độc lập” ở đây nói về điều gì?
> Đây là giả định về sự độc lập giữa **phân phối nguyên nhân** và **cơ chế sinh kết quả**, không phải khẳng định hai biến $C$ và $E$ độc lập thống kê.

### 2.7. Vì sao mô hình dạng hàm vẫn cần thêm ràng buộc?

**SCM tổng quát quá linh hoạt để tự nó xác định chiều nhân quả.** Nhiễu có thể chọn giữa nhiều hàm khác nhau, khiến cơ chế khó xác định từ dữ liệu. Tác giả vì vậy xét thêm các giả định kiểm soát cách nhiễu tác động đến cơ chế, như **nhiễu cộng** ở mục tiếp theo.

**Giải thích chi tiết:** [[Notes bout Rs Topics/Causal Learning/Structural Causal Model#3. Vì sao SCM tổng quát chưa đủ để xác định chiều nhân quả?|Giới hạn của SCM tổng quát]].

### 2.8. Mô hình nhiễu cộng — Additive Noise Model

**[[Notes bout Rs Topics/Causal Learning/Additive Noise Model|ANM]] là trường hợp cụ thể của SCM**, với:

$$
E=\phi(C)+N_E,\qquad N_E\perp C.
$$

Phần phương trình sinh $E$ là phương trình (1) của nguồn. Ràng buộc này có thể giúp phân biệt chiều nhân quả trong trường hợp tổng quát, nhưng **có ngoại lệ**, chẳng hạn hàm tuyến tính với nhiễu Gaussian. ANM không đồng nghĩa với mô hình tuyến tính.

**Vai trò trong paper:** các phần sau giả định đã biết chiều nhân quả và dùng ANM trong một số kịch bản học. Bài còn mở rộng sang nhiều mô hình có **cùng hàm $\phi$**, giúp xét khả năng chuyển kiến thức khi phân phối thay đổi. Chi tiết về khớp mô hình, ngoại lệ và mở rộng hậu phi tuyến nằm trong note ANM.

### 2.9. Liên hệ với nghiên cứu trước và phạm vi mở rộng

Công trình tổng hợp của Storkey (2009) đã mô tả những trường hợp được bàn ở mục 2.1.1 và 3.2.1 của nguồn, nhưng chưa mô tả những trường hợp khác cần thêm giả định. Công trình đó cũng mô tả một số tình huống mà cả $P(C)$ lẫn $P(E\mid C)$ đều thay đổi. Ví dụ, tập dữ liệu được tạo ra bằng cách chọn mẫu theo giá trị của một biến là kết quả chung của $C$ và $E$, hoặc một biến là kết quả của $E$; một trường hợp khác là các tập dữ liệu tương ứng với những giá trị khác nhau của một nguyên nhân chung của $C$ và $E$.

Pearl & Bareinboim (2011) đưa vào một biến $S$ để phân biệt các miền hoặc tập dữ liệu, đồng thời giải thích rằng cách $S$ liên hệ nhân quả với các biến cần quan tâm có ý nghĩa đối với việc chuyển các phát biểu nhân quả hoặc thống kê giữa các miền. Khái niệm *transportability* của họ sử dụng độc lập có điều kiện để biểu diễn tính bất biến của cơ chế. Tuy nhiên, cách biểu diễn này chưa đủ tổng quát để bao quát tất cả những kiểu bất biến mà chúng tôi muốn xét. Chẳng hạn, các hàm biểu diễn một cơ chế nhân quả có thể giữ nguyên, trong khi những thành phần nhiễu không quan sát được khác nhau giữa các tập dữ liệu.

Cuối cùng, một phiên bản trước của công trình này đã được công bố dưới dạng Schölkopf et al. (2011).

[^causal-intro-mechanism]: Chú thích 1 của nguồn: thuật ngữ “cơ chế” được dùng cho cả hàm $\varphi$ và phân phối có điều kiện $P(E\mid C)$, nhưng không dùng cho $P(C\mid E)$.

[^causal-intro-exogeneity]: Chú thích 2 của nguồn: điều kiện “độc lập” này liên hệ chặt chẽ với khái niệm tính ngoại sinh (*exogeneity*) trong kinh tế học (Pearl, 2000). Với hai biến $C$ và $E$, ta gọi $C$ là ngoại sinh nếu $P(E\mid C)$ giữ nguyên trước những thay đổi của quá trình sinh ra $C$.

