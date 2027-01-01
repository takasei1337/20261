# Đáp án · Đề cuối kì 20221

**IT3190 · Nhập môn Học máy và khai phá dữ liệu**  
[Đề tự luyện](<02 - Đề cuối kì 20221 (41 trang - ảnh Moodle).md>) · [PDF gốc](<02 - Đề cuối kì 20221 (41 trang - ảnh Moodle).pdf>)

## Tra nhanh

| Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **1** | **C** | **7** | **C** | **13** | **D** | **19** | **B** | **25** | **B** |
| **2** | **B** | **8** | **C** | **14** | **B** | **20** | **B** | **26** | **C** |
| **3** | **A** | **9** | **C** | **15** | **A, E** | **21** | **A** | **27** | **B** |
| **4** | **C** | **10** | **A** | **16** | **A** | **22** | **B** | **28** | **A / B*** |
| **5** | **A** | **11** | **B** | **17** | **A, B, E** | **23** | **C** | **29** | **B** |
| **6** | **A** | **12** | **D** | **18** | **B** | **24** | **B** | **30** | **A, C** |

> **Lưu ý về sai lệch so với ảnh chụp Moodle gốc:** Các ảnh chụp trong PDF gốc là bài làm sinh viên kèm các dấu tích đen (✓) được chú thích thủ công, trong đó nhiều câu bị chọn/tích sai:
> - **Sai ở dấu tích tay (✓):** Câu 3 (tích B, đúng **A**), Câu 4 (tích B, đúng **C**), Câu 10 (tích C, đúng **A**), Câu 17 (tích B, C, E; đúng **A, B, E**), Câu 18 (tích True, đúng **B · False**), Câu 22 (tích mục 1 & 2, đúng **B · chỉ 1**), Câu 29 (tích C, đúng **B**).
> - **Sai ở nút radio Moodle:** Câu 2 (trang 30–31 chọn phương án "không phải..."), Câu 11 (chọn D, đúng **B**), Câu 14 (chọn A, đúng **B**), Câu 19 (chọn A, đúng **B**), Câu 20 (chọn A, đúng **B**), Câu 23 (chọn D, đúng **C**), Câu 25 (chọn A, đúng **B**), Câu 27 (chọn True, đúng **B · False**).
> - **Chưa đánh dấu trong ảnh:** Câu 15 (đúng **A, E**).
> - **\*Câu 28 (Trang 39):** Đề gốc để dạng `Select one`, nhưng về mặt lý thuyết **cả A và B đều đúng** (dấu tích trong ảnh chọn **B**). Xem giải thích chi tiết bên dưới.

---

## Giải thích từng câu

### Câu 1

**C. Không, nó là một chiến lược để đánh giá một mô hình**

Phương pháp *hold-out* chia tập dữ liệu thành tập huấn luyện (train) và tập kiểm tra (test, hoặc kèm validation) để ước lượng khả năng tổng quát hóa của mô hình. Đây là một chiến lược **đánh giá mô hình**, không phải phương pháp tiền xử lý dữ liệu hay thuật toán huấn luyện.

### Câu 2

**B. là một phương pháp học có giám sát**

Cây quyết định (Decision Tree) sử dụng tập dữ liệu huấn luyện có nhãn đầu ra (nhãn lớp cho phân loại hoặc giá trị thực cho hồi quy) để học các quy tắc phân chia, do đó thuộc nhóm **học có giám sát** (supervised learning). *(Lưu ý: ở các trang trùng 30–31, đáp án này được đảo lên vị trí A.)*

### Câu 3

**A. sinh ứng viên**

Nút thắt cổ chai kinh điển của thuật toán Apriori là bước **sinh tập ứng viên** (*candidate generation*) $C_k$ — số lượng ứng viên tăng bùng nổ theo tổ hợp (ví dụ từ $10^4$ tập 1-mục thường xuyên sẽ sinh gần $5 \times 10^7$ ứng viên 2-mục), kéo theo chi phí bộ nhớ lớn và phải quét cơ sở dữ liệu nhiều lần. Đây chính là động lực ra đời của FP-Growth (không sinh ứng viên). *(Dấu tích tay ở B chỉ là mục tiêu bài toán chứ không phải nút thắt cổ chai.)*

### Câu 4

**C. Một lớp các thuật toán mà sử dụng các tính toán về xác suất hậu nghiệm**

Phân loại Bayes (Bayesian classification — gồm Bayes Optimal Classifier, MAP, Naive Bayes...) dự đoán nhãn lớp bằng cách tính **xác suất hậu nghiệm** $P(y \mid x) = \frac{P(x \mid y)P(y)}{P(x)}$ theo định lý Bayes và chọn lớp có xác suất hậu nghiệm lớn nhất. Đáp án A là của cây quyết định (ID3); đáp án B chỉ là một cách ước lượng tham số cho thuộc tính rời rạc trong Naive Bayes, không bao quát biến liên tục (như Gaussian Naive Bayes).

### Câu 5

**A. ReLUs chấp nhận tính toán lan truyền ngược gradient nhanh hơn**

Hàm $\text{ReLU}(z) = \max(0, z)$ có đạo hàm rất đơn giản ($1$ với $z > 0$ và $0$ với $z < 0$), không cần tính hàm mũ $e^{-z}$ và không bị bão hòa/tiêu biến gradient (vanishing gradient) ở miền dương như Sigmoid $\sigma(z) = \frac{1}{1+e^{-z}}$, nên tính toán lan truyền ngược nhanh và hiệu quả hơn. B sai vì Sigmoid dùng rất phổ biến ở tầng đầu ra (phân loại nhị phân); C không phải lợi thế riêng vì cả Sigmoid và ReLU đều là hàm kích hoạt phi tuyến.

### Câu 6

**A. True**

Hàm mục tiêu của K-means (tổng bình phương khoảng cách từ các điểm đến tâm cụm tương ứng, SSE) bị chặn dưới bởi $0$ và không tăng sau mỗi bước gán cụm và cập nhật tâm cụm. Vì số phân hoạch của tập hữu hạn điểm vào $K$ cụm là hữu hạn, K-means đảm bảo hội tụ sau hữu hạn bước tới một **cực tiểu địa phương hoặc điểm dừng** (tuy không đảm bảo cực tiểu toàn cục).

### Câu 7

**C. tăng theo kích thước của tập mục thường xuyên lớn nhất**

Thuật toán Apriori duyệt theo từng mức độ dài tập mục $k = 1, 2, \dots, k_{\max}$ (trong đó $k_{\max}$ là kích thước của tập mục thường xuyên lớn nhất) và dừng khi không sinh thêm được tập thường xuyên ở mức $k_{\max} + 1$. Do đó số vòng lặp tăng tuyến tính theo kích thước của tập mục thường xuyên lớn nhất.

### Câu 8

**C. Bất kể số lượng các thuộc tính kiểu số, giải thuật học láng giềng gần nhất đạt độ chính xác cao hơn nếu các thuộc tính kiểu số đó có cùng khoảng giá trị.**

Giải thuật k-NN tính khoảng cách (Euclidean, Manhattan...) giữa các điểm dữ liệu. Bất kể có ít hay nhiều thuộc tính số, nếu các thuộc tính có thang đo chênh lệch lớn, thuộc tính có miền giá trị lớn sẽ áp đảo hoàn toàn công thức khoảng cách; do đó chuẩn hóa các thuộc tính về cùng khoảng giá trị giúp độ đo khoảng cách phản ánh công bằng hơn và cải thiện độ chính xác.

### Câu 9

**C. Biến đổi dữ liệu (Data Transformation)**

Biến đổi dữ liệu (chuẩn hóa, rời rạc hóa, tổng hợp...) là một bước thuộc giai đoạn **tiền xử lý dữ liệu** (Data Preprocessing) nhằm chuẩn bị dữ liệu đầu vào, không phải một bài toán/nhiệm vụ cốt lõi của Khai phá dữ liệu (như phân cụm, khám phá dữ liệu, trích rút tri thức).

### Câu 10

**A. Đúng**

Học máy cung cấp các mô hình và thuật toán học từ dữ liệu để phân tích quy luật và đưa ra dự đoán cho các quan sát mới trong tương lai. Nó **không** có vai trò cung cấp các phương pháp tăng tốc tính toán phần cứng/máy tính, nên B và C sai.

### Câu 11

**B. một đường đi duy nhất trong cây**

Khi dự đoán nhãn cho một mẫu mới, ta bắt đầu từ nút gốc, kiểm tra điều kiện thuộc tính tại từng nút trong và rẽ theo đúng một nhánh tương ứng cho đến khi gặp nút lá — tức đi theo **một đường đi duy nhất** từ gốc xuống lá.

### Câu 12

**D. một sự kiện mà có thể quan sát được trong thực tế**

Biến quan sát được (*observed variable*, đối lập với biến ẩn — *latent/hidden variable*) là biến biểu diễn những sự kiện hoặc đại lượng có thể đo đạc, quan sát trực tiếp được trong thực tế.

### Câu 13

**D. trên đường phân tách âm hoặc đường phân tách dương**

Trong hard-margin SVM cho dữ liệu phân tách tuyến tính, mọi điểm thỏa $y_i(w^T x_i + b) \ge 1$. Các vector hỗ trợ (ứng với nhân tử Lagrange $\alpha_i > 0$) thỏa dấu bằng $y_i(w^T x_i + b) = 1$, tức nằm trên siêu phẳng lề dương ($w^T x + b = +1$) hoặc siêu phẳng lề âm ($w^T x + b = -1$).

### Câu 14

**B. Income**

Tập dữ liệu có $N = 10$ mẫu gồm $6$ mẫu `Yes` và $4$ mẫu `No`.

- Entropy của tập gốc $S$:

$$
H(S) = -\frac{6}{10}\log_2\frac{6}{10} - \frac{4}{10}\log_2\frac{4}{10} \approx 0.9710
$$

- Xét thuộc tính **Age**:
  - `Young` ($4$ mẫu: $2$ Yes, $2$ No): $H = 1.0000$
  - `Medium` ($2$ mẫu: $2$ Yes, $0$ No): $H = 0.0000$
  - `Old` ($4$ mẫu: $2$ Yes, $2$ No): $H = 1.0000$

$$
H(S \mid \text{Age}) = \frac{4}{10}\cdot 1 + \frac{2}{10}\cdot 0 + \frac{4}{10}\cdot 1 = 0.8000
$$

$$
\text{IG}(\text{Age}) = H(S) - H(S \mid \text{Age}) \approx 0.9710 - 0.8000 = 0.1710
$$

- Xét thuộc tính **Income**:
  - `High` ($5$ mẫu: $5$ Yes, $0$ No): $H = 0.0000$
  - `Low` ($5$ mẫu: $1$ Yes, $4$ No): $H = -\frac{1}{5}\log_2\frac{1}{5} - \frac{4}{5}\log_2\frac{4}{5} \approx 0.7219$

$$
H(S \mid \text{Income}) = \frac{5}{10}\cdot 0 + \frac{5}{10}\cdot 0.7219 \approx 0.3610
$$

$$
\text{IG}(\text{Income}) = H(S) - H(S \mid \text{Income}) \approx 0.9710 - 0.3610 = 0.6100
$$

Vì $\text{IG}(\text{Income}) \approx 0.6100 > \text{IG}(\text{Age}) \approx 0.1710$, ID3 chọn **Income** làm thuộc tính kiểm tra tại nút gốc.

### Câu 15

**A, E**

Đề hỏi các phát biểu **SAI**:

- **A (SAI):** K-means **có** sử dụng hàm lỗi/mục tiêu là tổng bình phương khoảng cách nội cụm $\sum_{k=1}^K \sum_{x \in C_k} \lVert x - \mu_k \rVert^2$, và vẫn có thể bị quá khớp khi chọn số cụm $K$ quá lớn (chẳng hạn $K = n$ cho lỗi huấn luyện bằng $0$).
- **B (ĐÚNG):** K-means nhạy cảm với khởi tạo tâm cụm ban đầu nên các lần chạy khác nhau có thể hội tụ tới cực tiểu địa phương khác nhau.
- **C (ĐÚNG):** Độ đo khoảng cách ảnh hưởng trực tiếp tới việc gán điểm vào cụm và hình dạng cụm thu được.
- **D (ĐÚNG):** Khi tăng $K$, các tâm cụm chia nhỏ không gian tốt hơn nên lỗi huấn luyện (SSE) giảm dần.
- **E (SAI):** Tăng số lượng cụm $K$ làm tăng độ phức tạp mô hình (dễ dẫn tới **overfitting**, không phải underfitting; underfitting xảy ra khi $K$ quá nhỏ).

### Câu 16

**A. True**

Giảm chiều dữ liệu (PCA, SVD, chọn lọc đặc trưng...) thường được dùng ở bước tiền xử lý nhằm loại bỏ đặc trưng dư thừa/nhiễu, giảm tác động của lời nguyền số chiều và tăng tốc độ huấn luyện cho các thuật toán như cây quyết định, K-means, mạng nơ-ron...

### Câu 17

**A, B, E**

Đề hỏi các phát biểu **SAI** với SVM tuyến tính trên tập huấn luyện kích thước $m$:

- **A (SAI):** Số lượng vector hỗ trợ **không** độc lập với kích thước tập huấn luyện $m$; luôn có $\#\text{SV} \le m$, và đặc biệt trong soft-margin SVM với dữ liệu không phân tách hoàn toàn, số vector hỗ trợ có xu hướng tăng theo $m$ (tỉ lệ với số mẫu nằm trong hoặc vi phạm lề).
- **B (SAI):** Bộ phân loại SVM tối ưu không thể dự đoán sai toàn bộ tập huấn luyện. Nếu $(w, b)$ dự đoán sai mọi mẫu thì $\xi_i > 1$ với mọi $i$, dẫn tới hàm mục tiêu $\lVert w \rVert^2 + C\sum_{i=1}^m \xi_i > Cm$, lớn hơn hẳn nghiệm tầm thường $w = 0, b = 0$ (có giá trị mục tiêu bằng $Cm$), mâu thuẫn tính tối ưu.
- **C (ĐÚNG):** Số lượng vector hỗ trợ phụ thuộc vào $m$ (và phân bố các mẫu gần lề).
- **D (ĐÚNG):** Hằng số phạt $C$ điều chỉnh độ rộng lề và mức độ cho phép vi phạm lề, nên ảnh hưởng trực tiếp đến số lượng vector hỗ trợ.
- **E (SAI):** Nếu không có vector hỗ trợ nào ($\alpha_i = 0, \forall i$) thì $w = \sum_{i=1}^m \alpha_i y_i x_i = 0$; khi đó với tập dữ liệu có đủ 2 lớp và $C > 0$, chắc chắn tồn tại mẫu có $\xi_i > 0$ kéo theo $\alpha_i = C > 0$ (mâu thuẫn). Do đó luôn tồn tại ít nhất 2 vector hỗ trợ.

### Câu 18

**B. False**

Không phải **tất cả** các mạng nơ-ron đều tính hàm phi tuyến theo tham số. Một mạng nơ-ron 1 tầng không dùng hàm kích hoạt phi tuyến (hàm kích hoạt đồng nhất $g(z) = z$, chẳng hạn Adaline / hồi quy tuyến tính biểu diễn dưới dạng 1 nơ-ron) tính $f(x; w, b) = w^T x + b$, là hàm **tuyến tính** theo bộ tham số $(w, b)$.

### Câu 19

**B. có thể dùng cho bài toán phân loại**

Giải thuật ID3 sử dụng Entropy và Information Gain trên các nhãn lớp rời rạc, nên chỉ áp dụng cho **bài toán phân loại** (các bài toán hồi quy cần thuật toán khác như CART dùng phương sai/MSE).

### Câu 20

**B. Sai**

Trong mô hình hồi quy tuyến tính tổng quát $f(x) = w^T \phi(x) = \sum_{j=0}^M w_j \phi_j(x)$, tính "tuyến tính" là **tuyến tính theo bộ tham số (trọng số) $w$**, không nhất thiết phải tuyến tính theo đầu vào $x$. Ví dụ, hồi quy đa thức $f(x) = w_0 + w_1 x + w_2 x^2$ vẫn là một mô hình hồi quy tuyến tính dù $f(x)$ phi tuyến theo $x$.

### Câu 21

**A. chuyển đổi từ liên tục thành rời rạc**

Rời rạc hóa dữ liệu (*Data discretization*) là quá trình chia miền giá trị của thuộc tính số liên tục thành hữu hạn các khoảng hoặc nhãn rời rạc (ví dụ: chia tuổi thành các nhóm `Young`, `Medium`, `Old`).

### Câu 22

**B. 1**

Với thuộc tính kiểu định danh (*nominal/categorical*, không có thứ tự số học), ta không thể thực hiện phép trừ đại số giữa các giá trị nên **Manhattan** (2) và **Euclidean** (3) không áp dụng trực tiếp được (chúng dùng cho biến số liên tục). Chỉ có **khoảng cách Hamming** (1) — đếm số vị trí thuộc tính khác nhau giữa hai mẫu — là phù hợp cho biến định danh.

### Câu 23

**C. nếu dữ liệu phân tách tuyến tính**

Theo Định lý hội tụ Perceptron (Novikoff), thuật toán Perceptron đảm bảo hội tụ sau hữu hạn bước cập nhật **nếu dữ liệu huấn luyện là phân tách tuyến tính** (không phụ thuộc vào việc khởi tạo trọng số bằng 0). Nếu dữ liệu không phân tách tuyến tính, Perceptron sẽ không bao giờ hội tụ.

### Câu 24

**B. là quá trình biến đổi dữ liệu thô tới một dạng thích hợp để cho bước phân tích**

Tiền xử lý dữ liệu (*Data preprocessing*) gồm làm sạch, tích hợp, biến đổi và rút gọn nhằm chuyển dữ liệu thô (nhiễu, thiếu, không đồng nhất) thành dạng phù hợp cho các thuật toán phân tích và khai phá dữ liệu. A mô tả bước thu thập dữ liệu; C mô tả bước khám phá dữ liệu (*Data exploration*).

### Câu 25

**B. Tổng số lượng giao dịch chứa A**

- **Tổng số hỗ trợ (*support count*, $\sigma(A)$):** số lượng giao dịch chứa tập mục $A$.
- **Độ hỗ trợ (*support*, $s(A) = \frac{\sigma(A)}{|D|}$):** tỷ lệ giữa số giao dịch chứa $A$ và tổng số giao dịch (đây là nội dung của đáp án A, dễ gây nhầm lẫn).

### Câu 26

**C. $(6954 + 2588)/10000$**

Từ ma trận nhầm lẫn:
- $TP = 6954$, $FN = 46$ (tổng dòng `yes` $= 7000$)
- $FP = 412$, $TN = 2588$ (tổng dòng `no` $= 3000$)
- Tổng số mẫu: $N = 6954 + 46 + 412 + 2588 = 10000$

Độ chính xác (*Accuracy*) là tỷ lệ số mẫu dự đoán đúng (nằm trên đường chéo chính) trên tổng số mẫu:

$$
\text{Accuracy} = \frac{TP + TN}{N} = \frac{6954 + 2588}{10000} = \frac{9542}{10000} = 0.9542 \text{ (hay } 95.42\%\text{)}
$$

### Câu 27

**B. False**

Thuật toán Apriori kinh điển chỉ xét sự **có mặt hay không** (dạng nhị phân) của từng mục (item) trong mỗi giao dịch để tính độ hỗ trợ và tìm các tập mục thường xuyên; nó không sử dụng thông tin định lượng như giá bán (muốn xét giá trị/lợi nhuận phải dùng các bài toán mở rộng như *High-Utility Itemset Mining*).

### Câu 28

**A. giảm khả năng overfitting** hoặc **B. ít nhạy cảm với ngoại lai (outliers)** *(cả hai đều đúng về mặt lý thuyết; dấu tích tay trong ảnh chọn **B**)*

Trong hàm mục tiêu $\min \lVert w \rVert^2 + C \sum_i \xi_i$, tham số $C$ kiểm soát mức phạt cho các mẫu vi phạm lề:
- Khi **giảm $C$**, mức phạt vi phạm lề giảm xuống, mô hình ưu tiên tối thiểu hóa $\lVert w \rVert^2$ để mở rộng lề (do đó C *"lề nhỏ hơn"* và D *"tăng khả năng overfitting"* đều **sai**).
- Lề rộng hơn và chấp nhận nhiều sai số/vi phạm lề hơn giúp mô hình có độ điều chuẩn mạnh hơn (**giảm khả năng overfitting — A đúng**) đồng thời không bị kéo lệch bởi các điểm nhiễu/ngoại lai (**ít nhạy cảm với ngoại lai — B đúng**).

*(Ghi chú: Đề Moodle gốc để dạng chọn 1 đáp án nhưng đồng thời xuất hiện cả hai hệ quả đúng A và B; nếu đối chiếu theo dấu tích trong ảnh chụp thì chọn B.)*

### Câu 29

**B. Với một xác suất cao, nó yêu cầu bộ nhớ lớn nhất so với các loại tập thường xuyên kích thước khác.**

Trong Apriori (và bài toán khai phá tập mục thường xuyên trên dữ liệu giỏ hàng — xem *Mining of Massive Datasets*, chương 6), bước tìm 2-itemsets thường là nút thắt lớn nhất vì từ $n = |L_1|$ mục thường xuyên kích thước 1, số cặp ứng viên cần đếm là $\binom{n}{2} \approx \frac{n^2}{2}$, **đòi hỏi lượng bộ nhớ chính (RAM) lớn nhất** để lưu bộ đếm cho toàn bộ các cặp ứng viên. Ở các bước $k \ge 3$, số lượng tập ứng viên thường giảm đi rất mạnh sau bước cắt tỉa dựa trên $L_2$.

### Câu 30

**A, C**

Trong soft-margin SVM, mỗi mẫu thỏa ràng buộc $y_i(w^T x_i + b) \ge 1 - \xi_i$ với $\xi_i \ge 0$:
- Mẫu phân loại đúng nằm **ngoài lề** ($y_i(w^T x_i + b) > 1$): $\xi_i = 0$ $\Rightarrow$ **D sai**.
- Mẫu nằm **trên siêu phẳng lề** ($y_i(w^T x_i + b) = 1$): $\xi_i = 0$ $\Rightarrow$ **B sai**.
- Mẫu nằm **bên trong lề** ($0 < y_i(w^T x_i + b) < 1$): $0 < \xi_i < 1$ (khác $0$) $\Rightarrow$ **A đúng**.
- Mẫu **bị phân loại sai lớp** ($y_i(w^T x_i + b) < 0$): $\xi_i > 1$ (khác $0$) $\Rightarrow$ **C đúng**.
