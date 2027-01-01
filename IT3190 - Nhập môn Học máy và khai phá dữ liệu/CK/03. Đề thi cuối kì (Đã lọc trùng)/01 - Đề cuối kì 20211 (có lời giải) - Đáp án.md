# Đáp án · Đề cuối kì 20211

**IT3190 · Nhập môn Học máy và khai phá dữ liệu**  
[Đề tự luyện](<01 - Đề cuối kì 20211 (có lời giải).md>) · [PDF gốc](<01 - Đề cuối kì 20211 (có lời giải).pdf>)

> *Lưu ý: Bản PDF gốc chụp từ Moodle gồm 44 câu (đánh số Question 2 đến Question 45, thiếu Question 1), được đánh số lại tuần tự từ Câu 1 đến Câu 44.*

---

## Tra nhanh

| Câu | PDF | Đáp án | Câu | PDF | Đáp án | Câu | PDF | Đáp án | Câu | PDF | Đáp án |
|---:|:---:|:---:|---:|:---:|:---:|---:|:---:|:---:|---:|:---:|:---:|
| **1** | Q2 | **B** | **12** | Q13 | **A** | **23** | Q24 | **A, D** | **34** | Q35 | **B, D** |
| **2** | Q3 | **A** | **13** | Q14 | **A** | **24** | Q25 | **D**\* | **35** | Q36 | **A**\* |
| **3** | Q4 | **C** | **14** | Q15 | **B, C, D** | **25** | Q26 | **B**\* | **36** | Q37 | **B**\* |
| **4** | Q5 | **D** | **15** | Q16 | **A, E** | **26** | Q27 | **D** | **37** | Q38 | **A, C** |
| **5** | Q6 | **B** | **16** | Q17 | **A** | **27** | Q28 | **A** | **38** | Q39 | **B** |
| **6** | Q7 | **B** | **17** | Q18 | **C** | **28** | Q29 | **B** | **39** | Q40 | **A**\* |
| **7** | Q8 | **C** | **18** | Q19 | **B** | **29** | Q30 | **B** | **40** | Q41 | **A, B**\* |
| **8** | Q9 | **B** | **19** | Q20 | **C, D**\* | **30** | Q31 | **A, B** | **41** | Q42 | **B** |
| **9** | Q10 | **A, D, E**\* | **20** | Q21 | **B** | **31** | Q32 | **A** | **42** | Q43 | **A**\* |
| **10** | Q11 | **C, D** | **21** | Q22 | **B** | **32** | Q33 | **B** | **43** | Q44 | **A** |
| **11** | Q12 | **B**\* | **22** | Q23 | **B** | **33** | Q34 | **C** | **44** | Q45 | **A, C, D** |

> **Các câu có đáp án khác với đánh dấu viết tay trong PDF (đánh dấu `\*` ở bảng trên):**
> - **Câu 9 (PDF Q10):** PDF khoanh `A, C, D`, nhưng số lượng vector hỗ trợ *phụ thuộc* vào kích thước tập huấn luyện $m$ (nhất là với soft-margin SVM) nên **E** mới là phát biểu sai $\to$ **A, D, E**.
> - **Câu 11 (PDF Q12):** PDF khoanh `D` (kèm dấu `X`), nhưng không gian hàm $\mathbf{F}$ và không gian tham số $\mathbf{W}$ chứa hai loại đối tượng toán học khác nhau (hàm số vs véctơ) nên không giao nhau $\to$ **B**.
> - **Câu 19 (PDF Q20):** PDF khoanh `A, E` (kèm dấu `X`), nhưng MAP *cần* tri thức tiên nghiệm về siêu tham số (A đúng, C sai), là ước lượng điểm chứ không ước lượng toàn bộ phân bố hậu nghiệm (D sai), và có thể dùng cho suy diễn/phán đoán như Naive Bayes (E đúng) $\to$ **C, D**.
> - **Câu 24 (PDF Q25):** PDF khoanh `C, E` (kèm dấu `X`), nhưng MLE được dùng để học tham số mô hình từ tập huấn luyện $\to$ **D**.
> - **Câu 25 (PDF Q26):** PDF khoanh vàng `D` (kèm dấu `?`), nhưng khoảng cách Manhattan chỉ áp dụng cho biến kiểu liên tục/số, không dùng trực tiếp cho biến định danh $\to$ **B**.
> - **Câu 35 (PDF Q36):** PDF khoanh `C` (kèm dấu `?`), nhưng mạng nơ-ron phi tuyến là hàm phi tuyến theo cả tín hiệu đầu vào $\mathbf{x}$ và bộ trọng số $\to$ **A**.
> - **Câu 36 (PDF Q37):** PDF đánh dấu cả `B` và `C` kèm dấu `?` trong câu hỏi chọn 1 đáp án; **B** là đáp án ưu tiên chính (cặp đối lập trực tiếp với A), đồng thời **C** cũng là một hệ quả đúng về mặt toán học (xem giải thích chi tiết).
> - **Câu 39 (PDF Q40):** PDF khoanh `False`, nhưng giảm chiều dữ liệu hoàn toàn có thể dùng làm bước tiền xử lý cho cây quyết định, K-means, mạng nơ-ron,... $\to$ **A (True)**.
> - **Câu 40 (PDF Q41):** PDF chỉ khoanh `A` (kèm `??` ở B và dấu `X`), nhưng bài toán đối ngẫu SVM thực sự chỉ cần các tích vô hướng $\mathbf{x}_i^T \mathbf{x}_j$ $\to$ **A, B**.
> - **Câu 42 (PDF Q43):** PDF khoanh `C` (kèm dấu `?`), nhưng học máy không cung cấp phương pháp tăng tốc tính toán của máy tính $\to$ **A**.

---

## Giải thích từng câu

### Câu 1

**B.** $A$ và trung điểm $BC$

Khởi tạo hai tâm cụm $\mathbf{m}_1^{(0)} = A = (0; 2)$ và $\mathbf{m}_2^{(0)} = B = (0; 1)$.

- **Vòng lặp 1 (gán cụm):**
  - $d(A, \mathbf{m}_1^{(0)}) = 0 < d(A, \mathbf{m}_2^{(0)}) = 1 \implies A \in C_1$.
  - $d(B, \mathbf{m}_1^{(0)}) = 1 > d(B, \mathbf{m}_2^{(0)}) = 0 \implies B \in C_2$.
  - $d(C, \mathbf{m}_1^{(0)}) = \sqrt{(1-0)^2 + (0-2)^2} = \sqrt{5} \approx 2{,}236 > d(C, \mathbf{m}_2^{(0)}) = \sqrt{(1-0)^2 + (0-1)^2} = \sqrt{2} \approx 1{,}414 \implies C \in C_2$.
- **Cập nhật tâm cụm:**
  - $\mathbf{m}_1^{(1)} = A = (0; 2)$.
  - $\mathbf{m}_2^{(1)} = \frac{B + C}{2} = \left(\frac{0+1}{2}; \frac{1+0}{2}\right) = (0{,}5; 0{,}5)$ (trung điểm $BC$).
- **Vòng lặp 2 (kiểm tra hội tụ):**
  - $d(A, \mathbf{m}_1^{(1)}) = 0 < d(A, \mathbf{m}_2^{(1)}) = \sqrt{0{,}5^2 + 1{,}5^2} = \sqrt{2{,}5} \approx 1{,}581 \implies A \in C_1$.
  - $d(B, \mathbf{m}_1^{(1)}) = 1 > d(B, \mathbf{m}_2^{(1)}) = \sqrt{0{,}5^2 + 0{,}5^2} = \sqrt{0{,}5} \approx 0{,}707 \implies B \in C_2$.
  - $d(C, \mathbf{m}_1^{(1)}) = \sqrt{5} > d(C, \mathbf{m}_2^{(1)}) = \sqrt{0{,}5} \implies C \in C_2$.

Phân cụm không đổi nên thuật toán hội tụ tại tâm cụm là **$A$ và trung điểm $BC$**.

### Câu 2

**A.** ReLUs chấp nhận tính toán lan truyền ngược gradient nhanh hơn

Hàm $\text{ReLU}(z) = \max(0, z)$ có đạo hàm rất đơn giản ($1$ nếu $z > 0$, $0$ nếu $z < 0$), không phải tính hàm mũ như Sigmoid ($\sigma'(z) = \sigma(z)(1-\sigma(z))$) và tránh hiện tượng bão hòa/triệt tiêu đạo hàm ở vùng dương, nên lan truyền ngược gradient nhanh và hiệu quả hơn. B sai vì Sigmoid thường dùng cho tầng đầu ra (phân loại nhị phân); C sai vì cả ReLU lẫn Sigmoid đều phi tuyến nên đều giúp học đường quyết định phi tuyến.

### Câu 3

**C.** là một phương pháp học có giám sát

Cây quyết định (Decision Tree) sử dụng dữ liệu có nhãn (phân loại hoặc hồi quy) để chọn thuộc tính phân tách tối ưu tại các nút, do đó là phương pháp học có giám sát.

### Câu 4

**D.** một sự kiện mà có thể quan sát được trong thực tế

Biến quan sát được (observable variable) biểu diễn các thuộc tính, hiện tượng hoặc sự kiện có thể đo lường/quan sát trực tiếp trong thực tế (khác với biến ẩn — latent variable).

### Câu 5

**B.** Gain Ratio

Information Gain có xu hướng thiên vị các thuộc tính định danh có rất nhiều giá trị phân biệt (ví dụ mã định danh, số thứ tự) vì chúng chia dữ liệu thành nhiều nhánh nhỏ có Entropy gần 0. **Gain Ratio** (dùng trong C4.5) chia Information Gain cho Split Information để chuẩn hóa và khắc phục thiên vị này.

### Câu 6

**B.** Chọn kết quả mà $\frac{1}{N} \sum_{i=1}^N \lVert \mathbf{x}_i - \mathbf{m}_{z_i} \rVert^2$ đạt giá trị nhỏ nhất trong 50 lần, với $\mathbf{m}_{z_i}$ là tâm cụm mà $\mathbf{x}_i$ được gán vào.

K-means tối ưu hàm mục tiêu không lồi (độ méo / trung bình bình phương khoảng cách tới tâm cụm $J = \frac{1}{N} \sum_{i=1}^N \lVert \mathbf{x}_i - \mathbf{m}_{z_i} \rVert^2$) nên dễ rơi vào cực tiểu cục bộ tùy thuộc điểm khởi tạo. Khi chạy 50 lần khởi tạo ngẫu nhiên độc lập, ta chọn nghiệm cho giá trị hàm mục tiêu nhỏ nhất.

### Câu 7

**C.** Một hàm được gọi là bị quá khớp so với hàm khác nếu nó xấp xỉ chính xác hơn trên tập dữ liệu huấn luyện, nhưng kém chính xác hơn khi phán đoán các dữ liệu trong tương lai

Theo định nghĩa kinh điển về quá khớp (overfitting): giả thuyết $h$ bị quá khớp so với $h'$ nếu $h$ có sai số nhỏ hơn trên tập huấn luyện nhưng có sai số lớn hơn trên toàn bộ phân bố dữ liệu (dữ liệu mới trong tương lai).

### Câu 8

**B.** False

Phương pháp bình phương tối thiểu (Ordinary Least Squares) tìm véctơ hệ số $\mathbf{w} = (w_0, w_1, \dots, w_n) \in \mathbb{R}^{n+1}$ sao cho tổng bình phương sai số nhỏ nhất; các hệ số góc (slope) hay độ lệch (bias) có thể mang dấu dương, âm hoặc bằng 0 mà không bị ràng buộc phải dương.

### Câu 9

**A, D, E.** Có thể không có vector hỗ trợ; Bộ phân loại học được có thể đưa ra dự đoán sai cho tất cả tập dữ liệu huấn luyện; Số lượng vector hỗ trợ độc lập với $m$

Đề bài yêu cầu chọn các phát biểu **SAI**:

- **A (SAI):** Nếu không có vector hỗ trợ nào thì mọi nhân tử Lagrange $\alpha_i = 0 \implies \mathbf{w} = \sum_i \alpha_i y_i \mathbf{x}_i = \mathbf{0}$, không tạo thành siêu phẳng phân tách hợp lệ (với dữ liệu có cả 2 lớp luôn có ít nhất 2 vector hỗ trợ).
- **B (Đúng):** Trong soft-margin SVM, $C$ điều chỉnh độ rộng lề và mức phạt sai số; giảm $C$ thường làm lề rộng hơn và tăng số vector hỗ trợ.
- **C (Đúng) và E (SAI):** Số lượng vector hỗ trợ $N_{\text{SV}}$ thỏa mãn $2 \le N_{\text{SV}} \le m$ và trong soft-margin SVM mọi điểm nằm trong lề hoặc bị phân loại sai đều là vector hỗ trợ, nên khi kích thước tập học $m$ tăng thì $N_{\text{SV}}$ phụ thuộc vào $m$ (tăng tuyến tính theo $m$ nếu dữ liệu có nhiễu/chồng lấn). Do đó phát biểu **E** ("độc lập với $m$") là **SAI**. *(Lưu ý: PDF khoanh C thay vì E là không chính xác.)*
- **D (SAI):** Giả sử $(\mathbf{w}, b)$ dự đoán sai toàn bộ $m$ mẫu huấn luyện, tức $y_i(\mathbf{w}^T\mathbf{x}_i + b) < 0 \implies \xi_i > 1$ với mọi $i$. Khi đó giá trị hàm mục tiêu $\frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_{i=1}^m \xi_i > Cm$, lớn hơn nghiêm ngặt nghiệm tầm thường $(\mathbf{0}, 0, \mathbf{1})$ có giá trị $Cm$ (và lớn hơn cả nghiệm đảo dấu $(-\mathbf{w}, -b)$). Do đó SVM tối ưu không thể phân loại sai toàn bộ tập huấn luyện.

### Câu 10

**C, D.** Tất cả các mẫu bị sai lớp; Tất cả các mẫu nằm bên trong lề

Với ràng buộc của soft-margin SVM: $y_i(\mathbf{w}^T \mathbf{x}_i + b) \ge 1 - \xi_i,\; \xi_i \ge 0$:

- Mẫu nằm ngoài lề ($y_i(\mathbf{w}^T \mathbf{x}_i + b) > 1$) và mẫu nằm đúng trên siêu phẳng lề ($y_i(\mathbf{w}^T \mathbf{x}_i + b) = 1$) đều có $\xi_i = 0$ $\implies$ A, B sai.
- Mẫu nằm bên trong lề nhưng đúng phía ($0 < y_i(\mathbf{w}^T \mathbf{x}_i + b) < 1$) có $0 < \xi_i < 1$ $\implies$ **D đúng**.
- Mẫu nằm trên siêu phẳng quyết định hoặc bị phân loại sai lớp ($y_i(\mathbf{w}^T \mathbf{x}_i + b) \le 0$) có $\xi_i \ge 1 > 0$ $\implies$ **C đúng**.

### Câu 11

**B.** Chúng không giao nhau

Không gian hàm $\mathbf{F}$ là tập hợp các **hàm số** ánh xạ $f: \mathbb{R}^n \to \mathbb{R}$ có dạng $f(\mathbf{x}) = w_0 + w_1 x_1 + \dots + w_n x_n$, còn không gian tham số $\mathbf{W} \subseteq \mathbb{R}^{n+1}$ là tập hợp các **véctơ số thực** $(w_0, w_1, \dots, w_n)$. Tuy có song ánh giữa hai không gian, về bản chất tập hợp chúng chứa hai loại đối tượng toán học hoàn toàn khác nhau nên $\mathbf{F} \cap \mathbf{W} = \emptyset$. *(Lưu ý: PDF khoanh D kèm dấu `X` là sai.)*

### Câu 12

**A.** Mô hình tuyến tính

Hàm $f(\mathbf{x}) = w_0 + w_1 x_1 + \dots + w_n x_n$ là tổ hợp tuyến tính của các hệ số hồi quy $w_0, w_1, \dots, w_n$ (và tuyến tính theo biến đầu vào $\mathbf{x}$), có số tham số hữu hạn nên là mô hình tuyến tính có tham số.

### Câu 13

**A.** giá trị lặp lại nhiều nhất

Trong thống kê mô tả, **mode** (yếu vị / mốt) là giá trị xuất hiện với tần suất cao nhất trong tập dữ liệu (mean là giá trị trung bình, median là giá trị nằm ở giữa).

### Câu 14

**B, C, D.** Kích thước dữ liệu huấn luyện không đủ lớn...; Sử dụng cách khởi tạo khác và huấn luyện mạng nhiều lần...; Thử nghiệm với các tốc độ học khác nhau và bổ sung regularization...

Lỗi huấn luyện thấp nhưng lỗi kiểm thử trên dữ liệu mới cao bất thường là dấu hiệu điển hình của **quá khớp (overfitting / phương sai cao)**:

- **A sai:** Thêm tầng ẩn trên cùng tập dữ liệu làm tăng độ phức tạp mô hình, khiến overfitting nặng hơn.
- **B đúng:** Thu thập thêm dữ liệu huấn luyện là cách hiệu quả nhất để giảm overfitting.
- **C đúng:** Khởi tạo khác nhau, huấn luyện nhiều mạng và lấy trung bình dự đoán (ensembling) giúp giảm phương sai và tránh ảnh hưởng của cực tiểu cục bộ kém.
- **D đúng:** Bổ sung regularization phạt độ lớn trọng số giúp hạn chế quá khớp, kết hợp tinh chỉnh tốc độ học để hội tụ tới nghiệm tổng quát hóa tốt hơn.

### Câu 15

**A, E.** Khi $\lambda \to +\infty$, hàm học được sẽ có xu hướng bị underfitting; Khi $\lambda \to 0$, hàm học được sẽ có xu hướng bị overfitting

Trong hồi quy Ridge:

- Khi $\lambda \to +\infty$, thành phần phạt $\lambda \lVert \mathbf{w} \rVert_2^2$ chi phối buộc $\mathbf{w}^{\ast} \to \mathbf{0}$, mô hình quá đơn giản nên có xu hướng **underfitting** (**A đúng**).
- Khi $\lambda \to 0$, thành phần điều chuẩn biến mất, mô hình quay về bình phương tối thiểu không điều chuẩn nên dễ bị **overfitting** (**E đúng**).

### Câu 16

**A.** Ảnh hưởng xấu của sự mất cân bằng giữa các lớp

Khi chia Hold-out hoàn toàn ngẫu nhiên trên dữ liệu mất cân bằng lớp, tỷ lệ các lớp trong tập huấn luyện và tập kiểm thử có thể bị lệch mạnh (thậm chí thiếu hẳn lớp thiểu số). Lấy mẫu phân tầng (stratified sampling) bảo toàn tỷ lệ phân bố các lớp giống tập gốc, khắc phục trực tiếp nhược điểm này. *(Nhược điểm ở C do tính ngẫu nhiên khi dữ liệu nhỏ được giải quyết bởi Cross-validation.)*

### Câu 17

**C.** $c_2$

Tính khoảng cách Euclid $d = \sqrt{(x_1 - 1)^2 + (x_2 - 1)^2}$ từ điểm cần dự đoán $(1, 1)$ đến từng điểm trong tập học:

| Điểm $(x_1, x_2)$ | Nhãn | $d^2$ | $d$ | Thuộc 7-NN? |
|:---:|:---:|---:|:---:|:---:|
| $(0, 1)$ | $c_1$ | $1$ | $1$ | Có (hạng 1–3) |
| $(1, 0)$ | $c_1$ | $1$ | $1$ | Có (hạng 1–3) |
| $(1, 2)$ | $c_1$ | $1$ | $1$ | Có (hạng 1–3) |
| $(0, 2)$ | $c_2$ | $2$ | $\sqrt{2} \approx 1{,}414$ | Có (hạng 4–5) |
| $(2, 2)$ | $c_2$ | $2$ | $\sqrt{2} \approx 1{,}414$ | Có (hạng 4–5) |
| $(-1, 1)$ | $c_2$ | $4$ | $2$ | Có (hạng 6–7) |
| $(1, -1)$ | $c_2$ | $4$ | $2$ | Có (hạng 6–7) |
| $(2, 3)$ | $c_1$ | $5$ | $\sqrt{5} \approx 2{,}236$ | Không (hạng 8) |

Trong 7 láng giềng gần nhất có **4 điểm lớp $c_2$** và **3 điểm lớp $c_1$**. Theo biểu quyết đa số, nhãn dự đoán là $\mathbf{c_2}$.

### Câu 18

**B.** Bất kể số lượng các thuộc tính kiểu số, giải thuật học láng giềng gần nhất đạt độ chính xác cao hơn nếu các thuộc tính kiểu số đó có cùng khoảng giá trị.

Vì $k$-NN dựa trực tiếp vào hàm khoảng cách giữa các điểm dữ liệu, nếu một thuộc tính có miền giá trị lớn hơn hẳn các thuộc tính khác (ví dụ $[0, 10^6]$ so với $[0, 1]$) thì nó sẽ chi phối gần như hoàn toàn khoảng cách bất kể số chiều ít hay nhiều. Do đó việc chuẩn hóa về cùng thang đo luôn cần thiết để tăng độ chính xác.

### Câu 19

**C, D.** MAP không cần biết bất kỳ tri thức nào về các (siêu) tham số của mô hình; MAP có thể ước lượng phân bố hậu nghiệm đầy đủ từ một tập dữ liệu

Đề bài yêu cầu chọn các phát biểu **SAI** về MAP ($\hat{\theta}_{\text{MAP}} = \arg\max_\theta P(\theta \mid \mathcal{D}) = \arg\max_\theta P(\mathcal{D} \mid \theta) P(\theta)$):

- **A (Đúng) và C (SAI):** MAP bắt buộc phải có phân bố tiên nghiệm $P(\theta)$ (tức tri thức/giả định về các siêu tham số của phân bố tiên nghiệm), do đó C sai.
- **B (Đúng):** MAP là phương pháp ước lượng tham số phổ biến để học mô hình từ dữ liệu.
- **D (SAI):** MAP chỉ là phương pháp **ước lượng điểm** (point estimation) tìm cực đại (mode) của phân bố hậu nghiệm, chứ không tính/ước lượng toàn bộ phân bố hậu nghiệm đầy đủ $P(\theta \mid \mathcal{D})$ (đó là công việc của suy diễn Bayes đầy đủ).
- **E (Đúng):** Nguyên lý MAP ($\hat{y} = \arg\max_y P(y \mid \mathbf{x})$) còn được dùng trực tiếp để suy diễn và phán đoán nhãn cho từng quan sát cụ thể (như trong bộ phân loại Bayes / Naive Bayes). *(Lưu ý: PDF khoanh A, E kèm dấu `X` là sai.)*

### Câu 20

**B.** việc đánh giá hiệu quả (chất lượng) của một mô hình hoặc phương pháp phân tích dữ liệu, bằng cách sử dụng một hoặc nhiều tập dữ liệu

Đánh giá mô hình (model evaluation) đo lường chất lượng tổng quát hóa của mô hình trên một hoặc nhiều tập dữ liệu kiểm thử/chuẩn (không chỉ giới hạn ở kịch bản thực tế như A; còn C là khám phá tri thức từ mô hình).

### Câu 21

**B.** K-NN

$k$-NN là phương pháp học lười (lazy learning): hầu như không thực hiện tính toán huấn luyện mà chỉ lưu trữ tập dữ liệu huấn luyện (chi phí $O(1)$ hoặc $O(N)$ để lưu), toàn bộ chi phí tính toán được chuyển sang bước dự đoán. Ngược lại, Random Forests, linear SVM và Neural nets đều cần tối ưu/xây dựng mô hình trên tập dữ liệu lớn nên thời gian huấn luyện lớn hơn nhiều.

### Câu 22

**B.** Một hàm được gọi là bị kém khớp so với hàm khác nếu nó xấp xỉ kém chính xác hơn trên tập dữ liệu huấn luyện và phán đoán các dữ liệu trong tương lai kém chính xác hơn

Kém khớp (underfitting / bias cao) xảy ra khi mô hình quá đơn giản không nắm bắt được quy luật của dữ liệu, dẫn đến hiệu quả kém trên cả tập huấn luyện lẫn dữ liệu kiểm thử trong tương lai.

### Câu 23

**A, D.** Sinh ra những luật có confidence lớn hơn ngưỡng minconf; Cắt đi những luật có support nhỏ hơn ngưỡng minsup

Quy trình khai phá luật kết hợp dựa trên thuật toán Apriori gồm hai bước chính: (1) dùng tính chất đóng xuống để cắt tỉa mọi tập mục/luật có support nhỏ hơn ngưỡng `minsup` (**D**), và (2) từ các tập mục thường xuyên, sinh ra các luật kết hợp đạt confidence lớn hơn (hoặc bằng) ngưỡng `minconf` (**A**).

### Câu 24

**D.** học một mô hình từ một tập huấn luyện

Cực đại hóa hàm hợp lý (MLE: $\hat{\theta}_{\text{MLE}} = \arg\max_\theta P(\mathcal{D} \mid \theta)$) là phương pháp ước lượng tham số nhằm **học một mô hình từ một tập huấn luyện** (**D**).

- **A sai:** Suy diễn/phán đoán cho một quan sát là tác vụ áp dụng mô hình đã học (thường dùng hậu nghiệm MAP/Bayes), không phải mục đích của ước lượng MLE.
- **B sai:** Bẫy chơi chữ cụm "khả năng cực đại" ("ước lượng khả năng của một mô hình" vô nghĩa về mặt thuật ngữ).
- **C, E sai:** MLE không dùng để đánh giá độ chính xác hay khám phá tri thức từ mô hình đã học. *(Lưu ý: PDF khoanh C, E kèm dấu `X` là sai.)*

### Câu 25

**B.** Hàm khoảng cách Manhattan được dùng cho các biến (thuộc tính) kiểu liên tục

Khoảng cách Manhattan ($L_1$) giữa hai điểm $\mathbf{x}, \mathbf{y} \in \mathbb{R}^d$ được định nghĩa là $d(\mathbf{x}, \mathbf{y}) = \sum_{j=1}^d |x_j - y_j|$. Phép trừ và trị tuyệt đối chỉ có nghĩa với các biến số/liên tục, không áp dụng trực tiếp được cho biến kiểu định danh (vì các giá trị định danh không có thứ tự hay độ lớn đại số). *(Lưu ý: PDF đánh dấu vàng D kèm `?` là chưa chính xác.)*

### Câu 26

**D.** là một nhóm các đối tượng giống nhau và chúng khác biệt lớn với các đối tượng của nhóm khác

Định nghĩa tiêu chuẩn của một cụm (cluster) trong bài toán phân cụm: các phần tử trong cùng một cụm có độ tương đồng cao và khác biệt đáng kể so với các phần tử thuộc cụm khác. (A là tiền xử lý dữ liệu; C là định nghĩa dữ liệu).

### Câu 27

**A.** một đường đi duy nhất trong cây

Tại mỗi nút trong của cây quyết định, các nhánh phân hoạch tập giá trị của thuộc tính kiểm tra thành các miền rời nhau, nên mỗi ví dụ mới chỉ đi theo đúng **một đường đi duy nhất** từ nút gốc tới một nút lá để gán nhãn.

### Câu 28

**B.** False

Thuật toán Apriori cơ bản làm việc trên cơ sở dữ liệu giao dịch nhị phân (chỉ xét một item *có mặt hay không* trong giao dịch để tính support và confidence), hoàn toàn không sử dụng các thuộc tính định lượng như giá tiền hay số lượng. Do đó thông tin về giá không ảnh hưởng đến chất lượng của thuật toán Apriori chuẩn.

### Câu 29

**B.** Với một xác suất cao, nó yêu cầu bộ nhớ lớn nhất so với các loại tập thường xuyên kích thước khác.

Nếu có $n$ tập mục thường xuyên kích thước 1 ($L_1$), số ứng viên kích thước 2 là $|C_2| = \binom{n}{2} = \frac{n(n-1)}{2}$ và không thể cắt tỉa bằng tính chất Apriori (vì mọi tập con cỡ 1 đều đã thuộc $L_1$). Việc lưu bảng đếm cho $O(n^2)$ cặp ứng viên này thường tiêu tốn bộ nhớ lớn nhất trong toàn bộ các bước của Apriori (từ $k \ge 3$ trở đi, số ứng viên giảm mạnh nhờ cắt tỉa).

### Câu 30

**A, B.** đẩy các thuộc tính có độ giảm ít hơn về mức độ hỗn tạp về phía gần hơn các nút lá; đẩy các thuộc tính có độ giảm nhiều hơn về mức độ hỗn tạp về phía gần hơn nút gốc

Thuật toán xây dựng cây quyết định từ trên xuống (như ID3) chọn thuộc tính có Information Gain (độ giảm Entropy / độ giảm mức độ hỗn tạp) **lớn nhất** tại mỗi nút. Vì vậy các thuộc tính giảm hỗn tạp nhiều nhất được chọn sớm và nằm gần nút gốc (**B**), còn các thuộc tính giảm hỗn tạp ít hơn được dùng ở tầng sâu hơn, gần các nút lá (**A**).

### Câu 31

**A.** chuyển đổi từ liên tục thành rời rạc

Rời rạc hóa dữ liệu (data discretization) là kỹ thuật tiền xử lý chuyển đổi các thuộc tính số liên tục thành các khoảng hoặc giá trị rời rạc (ví dụ chia theo khoảng đều, tần suất đều, hoặc dựa trên entropy).

### Câu 32

**B.** $\lbrace i1, i2, i4 \rbrace$

Với ngưỡng `support count` $= 6$:

- Các 2-itemsets thường xuyên ($L_2$): $\lbrace i1, i2 \rbrace$ (6), $\lbrace i1, i3 \rbrace$ (7), $\lbrace i2, i3 \rbrace$ (6), $\lbrace i2, i4 \rbrace$ (9), $\lbrace i3, i4 \rbrace$ (6).
- 2-itemset **không thường xuyên**: $\lbrace i1, i4 \rbrace$ (count $= 4 < 6$).

Theo tính chất Apriori (anti-monotonicity), mọi tập cha chứa tập không thường xuyên thì chắc chắn không thường xuyên:

- $\lbrace i1, i2, i4 \rbrace$ chứa tập con $\lbrace i1, i4 \rbrace$ không thường xuyên $\implies$ **chắc chắn không phải tập mục thường xuyên** (**B**).
- $\lbrace i2, i3, i4 \rbrace$ có cả 3 tập con cỡ 2 ($\lbrace i2,i3 \rbrace, \lbrace i2,i4 \rbrace, \lbrace i3,i4 \rbrace$) đều $\ge 6$ nên vẫn là ứng viên có thể thường xuyên.
- $\lbrace i1, i2, i3 \rbrace$ có cả 3 tập con cỡ 2 ($\lbrace i1,i2 \rbrace, \lbrace i1,i3 \rbrace, \lbrace i2,i3 \rbrace$) đều $\ge 6$ nên vẫn là ứng viên có thể thường xuyên.

### Câu 33

**C.** $\mathbf{w}^{\ast} = \arg\min_{\mathbf{w}} \sum_{i=1}^M (y_i - w_0 - w_1 x_{i1} - \dots - w_n x_{in})^2$

Phương pháp bình phương tối thiểu (OLS) cực tiểu hóa tổng bình phương sai số giữa giá trị thực $y_i$ và giá trị dự đoán $f(\mathbf{x}_i)$. (A là hồi quy Ridge có thêm điều chuẩn $L_2$; B thiếu bình phương nên sai số âm dương triệt tiêu và hàm không có cực tiểu hữu hạn).

### Câu 34

**B, D.** Kết quả dự đoán sẽ có xu hướng là hiển nhiên (trivial); Giải thuật học láng giềng gần nhất sẽ có xu hướng học chưa khớp (underfitting)

Khi chọn số láng giềng $k$ rất lớn (gần bằng kích thước tập huấn luyện $N$), mô hình mất khả năng phân biệt cấu trúc cục bộ nên có độ chệch (bias) cao — tức **học chưa khớp (underfitting)** (**D**), và với hầu hết mọi đầu vào đều dự đoán nhãn lớp chiếm đa số (hoặc giá trị trung bình toàn cục) — tức dự đoán mang tính **hiển nhiên (trivial)** (**B**).

### Câu 35

**A.** Cả tín hiệu vào $\mathbf{x}$ và bộ trọng số

Xét một mạng nơ-ron nhiều tầng (MLP) có hàm kích hoạt phi tuyến $\sigma$, chẳng hạn $f(\mathbf{x}; \mathbf{W}^{(1)}, \mathbf{W}^{(2)}) = \mathbf{W}^{(2)} \sigma(\mathbf{W}^{(1)}\mathbf{x} + \mathbf{b}^{(1)}) + \mathbf{b}^{(2)}$: hàm $f$ phi tuyến theo **cả** véctơ đầu vào $\mathbf{x}$ lẫn bộ trọng số $(\mathbf{W}^{(1)}, \mathbf{b}^{(1)}, \mathbf{W}^{(2)}, \mathbf{b}^{(2)})$ (đó cũng là lý do bài toán tối ưu huấn luyện mạng nơ-ron không lồi theo trọng số). *(Lưu ý: PDF khoanh C kèm `?` là chưa đầy đủ.)*

### Câu 36

**B.** giảm khả năng overfitting

Trong hàm mục tiêu $\lVert \mathbf{w} \rVert^2 + C\sum_i \xi_i$, tham số $C$ đóng vai trò nghịch đảo của hệ số điều chuẩn ($\lambda \propto 1/C$): giảm $C$ giúp tăng trọng số của thành phần cực đại hóa lề $\lVert \mathbf{w} \rVert^2$ (cho lề **rộng hơn**, nên D sai), tăng mức độ điều chuẩn và do đó **giảm khả năng overfitting** (**B**, đối lập trực tiếp với A).

> *Ghi chú chuyên môn:* Trong đề gốc Moodle, câu này đặt ở dạng chọn 1 đáp án (`Select one`), tuy nhiên về mặt toán học việc giảm $C$ đồng thời làm nghiệm đối ngẫu bị chặn bởi $0 \le \alpha_i \le C$ nên cũng khiến mô hình **ít nhạy cảm hơn với ngoại lai (C)**. Nếu buộc chọn 1 đáp án duy nhất, chọn **B** là đáp án chuẩn trọng tâm (cặp đối lập trực tiếp với A).

### Câu 37

**A, C.** có thể hội tụ tới các cụm khác nhau, phụ thuộc vào cách khởi tạo tâm cụm; nhạy cảm với dữ liệu ngoại lai (outliers)

- **A đúng (B sai):** Hàm mục tiêu của K-means không lồi nên thuật toán chỉ đảm bảo hội tụ tới cực tiểu cục bộ, kết quả phân cụm phụ thuộc vào cách khởi tạo tâm cụm ban đầu.
- **C đúng:** Do tâm cụm được cập nhật bằng trung bình cộng và tối ưu bình phương khoảng cách Euclid, chỉ vài điểm ngoại lai xa cũng có thể kéo lệch mạnh tâm cụm.

### Câu 38

**B.** False

Không phải *tất cả* các mạng nơ-ron đều tính hàm phi tuyến theo bộ tham số của nó: ví dụ một mạng nơ-ron một tầng không có tầng ẩn sử dụng hàm kích hoạt tuyến tính (đồng nhất), $f(\mathbf{x}; \mathbf{w}, b) = \mathbf{w}^T \mathbf{x} + b$, là một hàm **tuyến tính** theo bộ tham số $(\mathbf{w}, b)$.

### Câu 39

**A.** True

Giảm chiều dữ liệu (như chọn đặc trưng, PCA, SVD, LDA) là một kỹ thuật **tiền xử lý dữ liệu** phổ biến, có thể áp dụng trước khi đưa dữ liệu vào các thuật toán học máy như K-means (giảm lời nguyền số chiều), mạng nơ-ron (giảm số tham số, tăng tốc huấn luyện, giảm overfitting), hay cây quyết định (loại bỏ thuộc tính nhiễu/dư thừa, tăng tốc tìm ngưỡng phân chia). *(Lưu ý: PDF khoanh `False` là sai.)*

### Câu 40

**A, B.** Chúng ta sử dụng nhân tử Lagrange trong vấn đề tối ưu với ràng buộc bất đẳng thức tuyến tính; Khi giải quyết bài toán đối ngẫu của SVM, chúng ta chỉ cần tích vô hướng của $\mathbf{x}_i$ và $\mathbf{x}_j$ cho tất cả $i, j$; và không cần thông tin của $\mathbf{x}_i$.

- **A đúng (C sai):** Bài toán gốc của SVM có hàm mục tiêu bậc 2 nhưng các ràng buộc ($y_i(\mathbf{w}^T\mathbf{x}_i + b) \ge 1 - \xi_i,\; \xi_i \ge 0$) đều là các **ràng buộc bất đẳng thức tuyến tính**, và ta sử dụng nhân tử Lagrange (điều kiện KKT) để chuyển sang bài toán đối ngẫu.
- **B đúng:** Hàm mục tiêu của bài toán đối ngẫu là $\max_{\boldsymbol{\alpha}} \sum_i \alpha_i - \frac{1}{2}\sum_{i,j} \alpha_i \alpha_j y_i y_j (\mathbf{x}_i^T \mathbf{x}_j)$ với ràng buộc $\sum_i \alpha_i y_i = 0,\; 0 \le \alpha_i \le C$. Mọi mẫu dữ liệu chỉ xuất hiện thông qua các tích vô hướng $\mathbf{x}_i^T \mathbf{x}_j$ (đây cũng là cơ sở cho kỹ thuật nhân — kernel trick). *(Lưu ý: PDF chỉ khoanh A kèm dấu `X` vì bỏ sót B.)*

### Câu 41

**B.** Một lớp các thuật toán mà sử dụng các tính toán về xác suất hậu nghiệm

Các thuật toán phân loại Bayes (như Naive Bayes, Bayes optimal classifier) áp dụng định lý Bayes để tính xác suất hậu nghiệm $P(C_k \mid \mathbf{x})$ và gán cho đối tượng nhãn lớp có xác suất hậu nghiệm cao nhất.

### Câu 42

**A.** Đúng

Học máy (Machine Learning) cung cấp các mô hình và phương pháp học từ dữ liệu để phân tích dữ liệu và đưa ra dự đoán cho các quan sát mới trong tương lai. Nó **không** phải lĩnh vực cung cấp các phương pháp tăng tốc tính toán phần cứng/máy tính, nên B và C sai. *(Lưu ý: PDF khoanh C kèm `?` là sai.)*

### Câu 43

**A.** Lựa chọn mô hình quan tâm đến việc tìm thiết đặt tốt nhất về bộ (siêu) tham số trong một mô hình khi huấn luyện nó từ một tập dữ liệu. Đôi khi nó cũng nói đến việc lựa chọn một trong số các mô hình đang có.

Lựa chọn mô hình (model selection) bao gồm cả việc tinh chỉnh chọn bộ siêu tham số tối ưu trong một họ mô hình (như chọn $k$ của $k$-NN, $\lambda$ của Ridge, $C$ và kernel của SVM) lẫn việc so sánh, chọn mô hình tốt nhất giữa nhiều họ mô hình khác nhau (nên C sai vì dùng từ "chỉ quan tâm").

### Câu 44

**A, C, D.** Đánh giá chéo có thể được dùng để đánh giá hiệu quả và lựa chọn tham số cho một mô hình học máy; Đánh giá chéo có thể tốn thời gian; Đánh giá chéo không bị ảnh hưởng xấu từ sự ngẫu nhiên...

- **A đúng (E sai):** Cross-validation vừa dùng để đánh giá hiệu quả tổng quát hóa, vừa dùng để lựa chọn siêu tham số/mô hình.
- **C đúng (B sai):** Vì $k$-fold cross-validation phải huấn luyện và kiểm thử mô hình lặp lại $k$ lần (thậm chí $N$ lần với LOOCV), nó có thể tốn nhiều thời gian tính toán.
- **D đúng:** Do mọi mẫu dữ liệu đều được luân phiên nằm trong tập kiểm thử đúng một lần và kết quả được lấy trung bình qua $k$ lần chạy, đánh giá chéo giảm đáng kể phương sai và ít bị ảnh hưởng xấu bởi sự ngẫu nhiên của việc chia dữ liệu (so với Hold-out).
