# Đáp án · Đề thi cuối kì IT3190 (bổ sung)

**IT3190 · Nhập môn Học máy và khai phá dữ liệu**  
[Đề tự luyện](<04 - Đề thi cuối kì IT3190 (bổ sung).md>) · [PDF gốc](<04 - Đề thi cuối kì IT3190 (bổ sung).pdf>)

---

## Tra nhanh

| Câu | Trang PDF (Số câu Moodle) | Đáp án | Chủ đề |
| :-: | :-: | :-: | :--- |
| **1** | Trang 1 (Question 29) | **B, D** | Xử lý quá khớp (Overfitting) |
| **2** | Trang 2 (Question 20) | **C, D** | $k$-NN khi $k$ rất lớn |
| **3** | Trang 3 (Question 1) | **C, E** | Xử lý quá khớp trong Cây quyết định |
| **4** | Trang 4 (Question 41) | **A, D** | Ứng dụng bài toán Phân cụm (Clustering) |
| **5** | Trang 5 (Question 45) | **A, B** | Khái niệm cơ bản về Học máy |

> **Ghi chú đối chiếu với PDF gốc:** Cả 5 trang trong PDF gốc đều là ảnh chụp bài thi Moodle ở trạng thái chưa chọn đáp án (*Not yet answered*), nên không có đáp án khoanh sẵn để xảy ra sai khác. Ngoài ra, ở **Câu 5 – phương án A**, đề gốc có lỗi đánh máy nhỏ: *"từ một vào tới một đầu ra"* (ngụ ý *"từ một đầu vào tới một đầu ra"*).

---

## Giải thích từng câu

### Câu 1

**Đáp án: B, D**

Mô hình đạt độ chính xác rất cao trên tập huấn luyện ($99\%$) nhưng giảm mạnh trên tập kiểm thử Kaggle ($67\%$). Đây là biểu hiện điển hình của **học quá khớp (overfitting / phương sai cao – high variance)**: mô hình khớp quá sát vào tập huấn luyện (kể cả nhiễu) nhưng khái quát hóa kém trên dữ liệu mới.

- **A. Sai:** Bỏ bớt dữ liệu huấn luyện làm tập huấn luyện nhỏ hơn và kém đại diện hơn, khiến hiện tượng quá khớp càng nghiêm trọng.
- **B. Đúng:** Dùng bước tối ưu tham số (sử dụng tập tối ưu *validation set* hoặc *cross-validation* để điều chỉnh các siêu tham số như độ phức tạp mô hình, hệ số hiệu chỉnh $\lambda$, độ sâu cây, $k$, ...) giúp chọn được cấu hình mô hình khái quát hóa tốt nhất trên dữ liệu chưa thấy.
- **C. Sai:** Đặt hệ số hiệu chỉnh (regularization parameter) $\lambda = 0$ đồng nghĩa với việc loại bỏ hoàn toàn cơ chế hiệu chỉnh, làm mô hình tự do khớp nhiễu hơn và tăng quá khớp (để giảm quá khớp cần *tăng* $\lambda$).
- **D. Đúng:** Huấn luyện trên nhiều dữ liệu hơn là một trong những biện pháp hiệu quả nhất để giảm phương sai (variance), giúp mô hình học được quy luật tổng quát thay vì ghi nhớ nhiễu cục bộ.

---

### Câu 2

**Đáp án: C, D**

Trong giải thuật $k$ láng giềng gần nhất ($k$-NN), siêu tham số $k$ kiểm soát trực tiếp sự đánh đổi giữa độ chệch (bias) và phương sai (variance): $k$ quá nhỏ gây quá khớp, còn $k$ rất lớn gây chưa khớp.

- **A. Sai:** Quá khớp (overfitting) xảy ra khi $k$ quá nhỏ (ví dụ $k = 1$), khi biên quyết định phức tạp và rất nhạy cảm với nhiễu. Khi $k$ rất lớn, mô hình không bị quá khớp.
- **B. Sai:** Khi $k$ quá lớn, mô hình làm mượt quá mức và bỏ qua cấu trúc cục bộ của dữ liệu, dẫn đến độ chính xác thường suy giảm.
- **C. Đúng:** Khi $k$ rất lớn (đặc biệt khi $k \to N$, với $N$ là tổng số mẫu huấn luyện), tập láng giềng của mọi điểm truy vấn gần như trùng với toàn bộ tập huấn luyện. Khi đó, mô hình luôn dự đoán lớp chiếm đa số (*majority class* trong phân lớp) hoặc trung bình toàn cục (trong hồi quy) bất kể đầu vào là gì — kết quả dự đoán trở nên hiển nhiên/hằng số (*trivial*).
- **D. Đúng:** Giá trị $k$ rất lớn tạo ra mô hình quá đơn giản, có độ chệch cao (*high bias*), dẫn tới xu hướng học chưa khớp (*underfitting*).

---

### Câu 3

**Đáp án: C, E**

Theo lý thuyết học cây quyết định (giáo trình Tom Mitchell & bài giảng IT3190), có **2 chiến lược kinh điển** để xử lý vấn đề học quá khớp (*overfitting*) trong cây quyết định: (1) **Tiền cắt tỉa / ngừng sớm (*pre-pruning / early stopping*)** và (2) **Hậu cắt tỉa (*post-pruning*)** (gồm cắt tỉa giảm lỗi *reduced-error pruning* và cắt tỉa hậu luật *rule post-pruning*).

- **A. Sai:** Giảm số lượng ví dụ huấn luyện làm tăng nguy cơ cây khớp vào nhiễu, khiến quá khớp nặng hơn.
- **B. Sai:** Chỉ phát triển đầy đủ cây quyết định (cho đến khi phân loại hoàn hảo tập huấn luyện) mà *không* kèm theo bước cắt tỉa sau đó chính là nguyên nhân trực tiếp gây ra quá khớp.
- **C. Đúng:** Ngừng sớm quá trình phát triển cây (*pre-pruning*) trước khi cây phân loại hoàn hảo tập huấn luyện giúp hạn chế độ sâu và độ phức tạp của cây, tránh khớp vào nhiễu.
- **D. Sai:** Không phải là một chiến lược xử lý quá khớp đặc thù của phương pháp học cây quyết định; việc giảm tùy tiện số lượng thuộc tính đầu vào có thể làm mất thông tin phân loại quan trọng và gây học chưa khớp (*underfitting*). *(Lưu ý mở rộng: trong tiền xử lý học máy nói chung, kỹ thuật **chọn lọc đặc trưng** nhằm loại bỏ các thuộc tính nhiễu hoặc không liên quan có thể hỗ trợ giảm quá khớp, nhưng khác với việc đơn thuần giảm số thuộc tính đầu vào trong câu hỏi đặc thù về cây quyết định này.)*
- **E. Đúng:** Đây chính là kỹ thuật **cắt tỉa hậu luật (*rule post-pruning*)** (được dùng trong C4.5): sau khi xây dựng cây đầy đủ, chuyển mỗi đường đi từ gốc đến lá thành một luật `IF-THEN`, sau đó cắt bỏ từng điều kiện tiền đề nếu việc cắt bỏ giúp cải thiện độ chính xác ước lượng trên tập tối ưu.

---

### Câu 4

**Đáp án: A, D**

**Phân cụm (clustering)** thuộc nhóm **học không giám sát (*unsupervised learning*)**, dùng để tự động gom các đối tượng dữ liệu *chưa có nhãn định trước* thành các nhóm (cụm) sao cho các đối tượng trong cùng cụm có độ tương tự cao và khác cụm có độ tương tự thấp.

- **A. Đúng:** Chưa có nhãn phân loại định trước; mục tiêu là phát hiện tự động các nhóm người dùng có hành vi sử dụng web tương đồng — đây là bài toán phân cụm điển hình.
- **B. Sai:** Cần dự đoán nhãn rời rạc đã biết trước (`nắng` / `mưa`) dựa trên dữ liệu lịch sử $\Rightarrow$ bài toán **phân lớp (*classification*)** thuộc học có giám sát.
- **C. Sai:** Cần dự đoán giá trị số liên tục (doanh số bán hàng tương lai) dựa trên dữ liệu bán hàng quá khứ $\Rightarrow$ bài toán **hồi quy (*regression*)** thuộc học có giám sát.
- **D. Đúng:** Tự động phân nhóm khách hàng thành các phân khúc thị trường (*market segmentation*) khi chưa có nhãn lớp định trước là ứng dụng kinh điển của bài toán phân cụm.

---

### Câu 5

**Đáp án: A, B**

- **A. Đúng:** Một trong những nhiệm vụ cốt lõi của mô hình học máy (đặc biệt trong học có giám sát như phân lớp, hồi quy) là học/xấp xỉ một hàm mục tiêu $f: X \to Y$ ánh xạ từ đầu vào $x \in X$ tới đầu ra $y \in Y$. *(Lưu ý: đề gốc in thiếu chữ "đầu" thành "từ một vào tới một đầu ra".)*
- **B. Đúng:** Bản chất của học máy là học quy luật từ một tập dữ liệu huấn luyện cho trước (kinh nghiệm quá khứ) để khái quát hóa và đưa ra dự đoán/phán đoán cho các dữ liệu mới trong tương lai (*unseen data*).
- **C. Sai:** Dữ liệu (hoặc kinh nghiệm $E$) là thành phần bắt buộc để hệ thống học máy thực hiện quá trình học; không thể học nếu không có dữ liệu.
- **D. Sai:** Việc đưa ra phán đoán mà không học từ dữ liệu thuộc về các chương trình lập trình luật cứng truyền thống hoặc đoán ngẫu nhiên, không phải đặc trưng của máy học.
