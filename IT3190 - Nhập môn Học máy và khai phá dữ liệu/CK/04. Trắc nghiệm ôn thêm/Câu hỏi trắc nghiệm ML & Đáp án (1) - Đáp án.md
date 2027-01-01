# Đáp án · Câu hỏi trắc nghiệm ML & Đáp án (1)

**IT3190 · Nhập môn Học máy và khai phá dữ liệu**  
[Đề tự luyện](<Câu hỏi trắc nghiệm ML & Đáp án (1).md>) · [PDF gốc](<Câu hỏi trắc nghiệm ML & Đáp án (1).pdf>)

---

## Tra nhanh

| Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | **B** | 11 | **C** | 21 | **B** | 31 | **C** | 41 | **A** |
| 2 | **C** | 12 | **B**\* | 22 | **A** | 32 | **B** | 42 | **C** |
| 3 | **A** | 13 | **A** | 23 | **C** | 33 | **C** | 43 | **C** |
| 4 | **D** | 14 | **A** | 24 | **B & C**\* | 34 | **A** | 44 | **A** |
| 5 | **A** | 15 | **B**\* | 25 | **B** | 35 | **C** | 45 | **B** |
| 6 | **C** | 16 | **A** | 26 | **C**\* | 36 | **B** | 46 | **D** |
| 7 | **B** | 17 | **C** | 27 | **D**\* | 37 | **A** | 47 | **C** |
| 8 | **C** | 18 | **B** | 28 | **A** | 38 | **D**\* | 48 | **A** |
| 9 | **B** | 19 | **C** | 29 | **B** | 39 | **A** | 49 | **C** |
| 10 | **A**\* | 20 | **B** | 30 | **D** | 40 | **B** | 50 | **D** |

> [!WARNING]
> **Các câu đã hiệu đính so với đáp án trong PDF gốc (đánh dấu `*`):**
> - **Câu 10**: Đáp án đúng là **A** (PDF gốc ghi đáp án **D** — sai định nghĩa chiều của siêu phẳng).
> - **Câu 12**: Đáp án đúng là **B** (`exampler` / *exemplar*) (PDF gốc ghi đáp án **D** `inductive`).
> - **Câu 15**: Đáp án đúng là **B** (`shallow`) (PDF gốc ghi đáp án **D** `multidimensional`).
> - **Câu 24**: Đáp án đúng về mặt chuyên môn là **B & C** (`clustering` và `association rule`) (PDF gốc ghi đáp án **D** `Both 1 and 2` do lỗi đề/đảo phương án từ `Both 2 and 3`, vì `classification` là mô hình dự đoán chứ không phải mô hình mô tả).
> - **Câu 26**: Đáp án đúng là **C** (`knowledge engineer`) (PDF gốc ghi đáp án **D** `knowledge extractor`).
> - **Câu 27**: Đáp án đúng là **D** (`there is no prior knowledge`) (PDF gốc ghi đáp án **A** `there is plenty of confusing knowledge`).
> - **Câu 38**: Đáp án đúng là **D** (`All of the above`) (PDF gốc ghi đáp án **B** `selection of kernel`).

---

## Giải thích từng câu

### Câu 1
**B.** descriptive model  
Phân rã ma trận (như PCA, SVD, NMF) không dự đoán biến mục tiêu mà tìm cấu trúc ẩn, nhân tử tiềm ẩn trong dữ liệu nên thuộc nhóm mô hình mô tả (*descriptive model*).

### Câu 2
**C.** feature extraction  
PCA (Principal Component Analysis) tạo ra các đặc trưng mới (các thành phần chính trực giao) bằng tổ hợp tuyến tính của các đặc trưng cũ, do đó thuộc nhóm trích xuất đặc trưng (*feature extraction*), không phải chọn lọc đặc trưng (*feature selection*).

### Câu 3
**A.** input attribute  
Cả học có giám sát (*supervised learning*) và phân cụm không giám sát (*unsupervised clustering*) đều cần các thuộc tính đầu vào (*input attributes* / đặc trưng $X$) để mô tả đối tượng; chỉ học có giám sát mới cần thêm thuộc tính đầu ra (nhãn $Y$).

### Câu 4
**D.** All of above  
Theo phân loại kinh điển (giáo trình *Machine Learning* của Peter Flach), học có giám sát bao gồm hồi quy (*regression*), phân lớp (*classification*) và cả phát hiện nhóm con (*subgroup discovery* — bài toán mô tả có sử dụng biến mục tiêu).

### Câu 5
**A.** ordinal  
Điểm chữ A, B, C, D, E, F là các giá trị phân loại có thứ tự xếp hạng tự nhiên rõ ràng (A > B > ... > F) nhưng không có khoảng cách số học cố định giữa các bậc, nên là biến thứ bậc (*ordinal*).

### Câu 6
**C.** All of above  
Cả khoảng cách Manhattan ($L_1$) và khoảng cách Euclid ($L_2$) đều là các độ đo khoảng cách phổ biến và hiệu quả được sử dụng trong các mô hình hình học (như k-NN, k-Means, SVM).

### Câu 7
**B.** machine learning model  
Quá trình huấn luyện (*training*) chạy một thuật toán học máy (*algorithm*) trên tập dữ liệu huấn luyện để tạo ra đầu ra là một mô hình học máy đã được học tham số (*machine learning model*).

### Câu 8
**C.** All of above  
Một tập kiểm thử (*test dataset*) tốt phải đủ lớn để kết quả đánh giá có ý nghĩa thống kê và đồng thời phải mang tính đại diện cho toàn bộ phân phối của tập dữ liệu gốc.

### Câu 9
**B.** removing columns which have too many missing value  
Các cột có quá nhiều giá trị khuyết thiếu mang rất ít thông tin hữu ích nên thường được loại bỏ để giảm chiều dữ liệu. Ngược lại, ta loại bỏ các cột có phương sai *thấp* (không phải cao) hoặc có xu hướng *tương đồng/tương quan cao* (không phải khác biệt).

### Câu 10
**A.** a plane with 1 dimensional fewer than number of input attributes  
Trong không gian $n$ chiều ứng với $n$ thuộc tính đầu vào ($\mathbb{R}^n$), siêu phẳng (*hyperplane*) là không gian con tuyến tính có số chiều là $n - 1$, tức ít hơn 1 chiều so với số thuộc tính đầu vào (ví dụ: đường thẳng 1D trong không gian 2D, mặt phẳng 2D trong không gian 3D). *(PDF gốc ghi đáp án **D** — `a plane with 2 dimensional fewer than number of input attributes`, không chính xác về mặt toán học.)*

### Câu 11
**C.** supervised learning  
Dữ liệu huấn luyện đã được gán nhãn sẵn (tích cực, tiêu cực, trung tính) và mục tiêu là dự đoán nhãn cho các đánh giá mới, nên đây là bài toán phân lớp thuộc học có giám sát.

### Câu 12
**B.** exampler  
Theo giáo trình *Data Mining: A Tutorial-Based Primer* (Richard Roiger), có 3 góc nhìn về khái niệm: *classical*, *probabilistic* và *exemplar* (trong đề viết nhầm chính tả thành `exampler`); giống góc nhìn xác suất, góc nhìn mẫu điển hình (*exemplar view*) cho phép gắn xác suất thuộc về lớp cho mỗi lần phân loại. *(PDF gốc ghi đáp án **D** — `inductive`, không đúng với câu trích dẫn gốc.)*

### Câu 13
**A.** unsupervised learning  
Bài toán khám phá cấu trúc ẩn, cụm hoặc phân bố tiềm ẩn từ dữ liệu không có nhãn là định nghĩa chuẩn của học không giám sát (*unsupervised learning*).

### Câu 14
**A.** predictive model  
Mô hình học máy có đầu ra liên quan đến việc dự đoán một biến mục tiêu (*target variable*, như nhãn lớp hoặc giá trị số) được gọi là mô hình dự đoán (*predictive model*).

### Câu 15
**B.** shallow  
Truy vấn cơ sở dữ liệu (như SQL) dùng để trích xuất trực tiếp thông tin đã lưu sẵn gọi là tri thức nông (*shallow knowledge*); trong khi đó tri thức đa chiều (*multidimensional*) được khai thác bằng công cụ OLAP, còn tri thức ẩn (*hidden*) bằng khai phá dữ liệu. *(PDF gốc ghi đáp án **D** — `multidimensional`, nhầm lẫn giữa truy vấn SQL và OLAP.)*

### Câu 16
**A.** training data  
Tập dữ liệu huấn luyện (*training data*) là phần dữ liệu dùng để xây dựng và học các tham số của mô hình khai phá dữ liệu; *validation data* dùng để tinh chỉnh siêu tham số và *test data* dùng để đánh giá cuối cùng.

### Câu 17
**C.** data mining  
Việc áp dụng các phương pháp học máy và thống kê trên các cơ sở dữ liệu lớn nhằm phát hiện mẫu và tri thức hữu ích được gọi là khai phá dữ liệu (*data mining*).

### Câu 18
**B.** unsupervised learning  
Vì không có nhãn hướng dẫn từ bên ngoài, học không giám sát phải tự tổ chức và tự đánh giá (*self-assessment*) dựa trên cấu trúc nội tại của dữ liệu để nhận diện các mẫu.

### Câu 19
**C.** All of above  
Nói một cách đơn giản, học máy bao gồm cả việc huấn luyện mô hình dựa trên dữ liệu lịch sử (*training based on historical data*) và sử dụng mô hình đó để đưa ra dự đoán trả lời truy vấn mới (*prediction to answer a query*).

### Câu 20
**B.** given email labeled as spam or not spam, learn a spam filter  
Chỉ phương án B có dữ liệu đầu vào đã được gán nhãn (`spam` / `not spam`), thuộc học có giám sát; các phương án A và C là phân cụm, còn D là khai phá luật kết hợp — đều thuộc học không giám sát.

### Câu 21
**B.** descriptive model  
Khi đầu ra của mô hình không nhắm tới một biến mục tiêu cụ thể mà nhằm tóm lược, mô tả cấu trúc hoặc quan hệ trong dữ liệu, đó là mô hình mô tả (*descriptive model*).

### Câu 22
**A.** supervised learning  
Học có giám sát sử dụng tập dữ liệu huấn luyện đã được gán nhãn sẵn (*labelled training data*) gồm các cặp đầu vào – đầu ra $(x_i, y_i)$ để học ánh xạ dự đoán.

### Câu 23
**C.** outcome  
Trong bài toán dự đoán số trẻ em sinh ra dựa trên quần thể cò, biến cần dự đoán ("number of babies") là biến đầu ra/biến mục tiêu (*outcome*), còn "stork's population" là đặc trưng đầu vào (*feature*).

### Câu 24
**B & C.** clustering & association rule  
Phân cụm (*clustering*, B) và luật kết hợp (*association rule*, C) đều là các mô hình mô tả (*descriptive models*), trong khi phân lớp (*classification*, A) là mô hình dự đoán (*predictive model*). *(PDF gốc ghi đáp án **D** — `Both 1 and 2`; đây là lỗi in ấn/đảo thứ tự từ `Both 2 and 3` ở nguồn ngân hàng đề gốc, vì phương án 1 là `classification` không phải mô hình mô tả.)*

### Câu 25
**B.** forward feature selection  
Chọn lọc đặc trưng tiến (*forward feature selection*) bắt đầu từ tập đặc trưng rỗng và lần lượt thêm từng đặc trưng giúp cải thiện hiệu năng mô hình nhiều nhất; ngược lại, *backward* bắt đầu từ toàn bộ tập đặc trưng rồi loại dần.

### Câu 26
**C.** knowledge engineer  
Trong trí tuệ nhân tạo và hệ chuyên gia, kỹ sư tri thức (*knowledge engineer*) là người được đào tạo để làm việc trực tiếp với chuyên gia miền ứng dụng nhằm thu thập, chuẩn hóa và mã hóa tri thức của họ vào cơ sở tri thức. *(PDF gốc ghi đáp án **D** — `knowledge extractor`, không phải thuật ngữ chuẩn trong giáo trình.)*

### Câu 27
**D.** there is no prior knowledge  
Đặc trưng của các mẫu không gán nhãn (*unlabeled examples*) là không có tri thức tiên nghiệm (*no prior knowledge*) về nhãn lớp hay giá trị đích của chúng, buộc thuật toán phải tự khai thác cấu trúc từ đặc trưng đầu vào. *(PDF gốc ghi đáp án **A** — `there is plenty of confusing knowledge`, sai hoàn toàn về bản chất.)*

### Câu 28
**A.** collinearity  
Giảm chiều dữ liệu (đặc biệt là PCA) chiếu các biến có tương quan cao sang các thành phần trực giao độc lập tuyến tính, nhờ đó giảm hiện tượng đa cộng tuyến (*collinearity* / *multicollinearity*).

### Câu 29
**B.** unsupervised learning  
Phân khúc khách hàng (*customer segmentation*) thành các nhóm riêng biệt mà chưa biết trước nhãn phân nhóm là bài toán phân cụm thuộc học không giám sát.

### Câu 30
**D.** All of above  
Một phương pháp học máy tốt được đánh giá đồng thời dựa trên độ chính xác (*accuracy*), khả năng mở rộng với dữ liệu lớn (*scalable*) và tốc độ thực thi nhanh (*fast*).

### Câu 31
**C.** greater than two  
Phân lớp nhị phân (*binary classification*) có đúng 2 lớp, còn phân lớp đa lớp (*multiclass classification*) có số lượng lớp lớn hơn 2 ($K > 2$).

### Câu 32
**B.** linear hard-margin svm  
SVM lề cứng tuyến tính (*linear hard-margin SVM*) yêu cầu mọi điểm huấn luyện phải nằm đúng phía và ngoài biên lề mà không cho phép vi phạm, nên chỉ tồn tại nghiệm khi dữ liệu huấn luyện tách biệt tuyến tính hoàn toàn (*linearly separable*).

### Câu 33
**C.** linear hard-margin svm  
Tương tự Câu 32 (khác một phương án nhiễu và đảo thứ tự B–C): chỉ SVM lề cứng tuyến tính mới đòi hỏi bắt buộc dữ liệu huấn luyện phải tách biệt tuyến tính; *soft-margin SVM* và *logistic regression* vẫn hoạt động được khi dữ liệu chồng lấn.

### Câu 34
**A.** supervised learning  
Bài toán dự đoán trận động đất tiếp theo (thời điểm, cường độ hoặc khả năng xảy ra) dựa trên dữ liệu địa chấn lịch sử có nhãn là bài toán thuộc học có giám sát.

### Câu 35
**C.** the result of application of specific theory or rule in a specific case  
Dự đoán (*prediction*) là kết quả thu được khi áp dụng một quy luật, lý thuyết hay mô hình đã học vào một trường hợp/dữ liệu cụ thể.

### Câu 36
**B.** over fitting  
Phương sai cao (*high variance*) cho thấy mô hình quá nhạy với nhiễu trong tập huấn luyện, khớp quá sát dữ liệu huấn luyện nhưng tổng quát hóa kém trên dữ liệu mới — tức hiện tượng quá khớp (*overfitting*).

### Câu 37
**A.** applying pca to project high dimensional data  
Dùng PCA để chiếu dữ liệu nhiều chiều sang không gian ít chiều hơn là ví dụ kinh điển của trích xuất đặc trưng (*feature extraction*). *(Lưu ý thêm: trong xử lý ngôn ngữ tự nhiên, việc xây dựng Bag-of-Words ở phương án B cũng là một bước trích xuất đặc trưng từ văn bản thô, nhưng trong các bộ đề ML chuẩn, PCA ở A là đáp án chính.)*

### Câu 38
**D.** All of the above  
Hiệu quả của SVM phụ thuộc đồng thời vào cả ba yếu tố: việc lựa chọn hàm nhân (*selection of kernel* như Linear, RBF, Polynomial), các tham số của hàm nhân (*kernel parameters* như $\gamma$, bậc $d$) và tham số lề mềm $C$ (*soft margin parameter*). *(PDF gốc ghi đáp án **B** — `selection of kernel`, thiếu hai yếu tố còn lại.)*

### Câu 39
**A.** the svm allows very low error in classification  
Lề cứng (*hard margin*) không cho phép vi phạm lề trên tập huấn luyện (chặt chẽ là lỗi phân lớp bằng 0 trên tập huấn luyện); trong các lựa chọn đã cho, phương án A là mô tả sát nhất.

### Câu 40
**B.** choose k to be the smallest value so that at least 99% of the variance is retained  
Quy tắc chuẩn khi chọn số thành phần chính $k$ trong PCA là chọn giá trị $k$ nhỏ nhất sao cho tỷ lệ phương sai giữ lại đạt ngưỡng mong muốn (ví dụ $\ge 99\%$ hoặc $95\%$), giúp giảm chiều tối đa mà vẫn bảo toàn thông tin.

### Câu 41
**A.** variable f1 is an example of ordinal variable  
Tương tự Câu 5, điểm chữ A, B, C, D là các nhãn phân loại có thứ tự xếp hạng rõ ràng nên biến F1 là biến thứ bậc (*ordinal variable*).

### Câu 42
**C.** To transform the data from nonlinearly separable to linearly separable  
Kỹ thuật nhân (*Kernel Trick*) tính gián tiếp tích vô hướng trong không gian đặc trưng nhiều chiều hơn mà không cần ánh xạ tường minh, giúp dữ liệu không tách biệt tuyến tính ở không gian gốc trở nên tách biệt tuyến tính ở không gian mới.

### Câu 43
**C.** All of above  
Một đặc trưng (*feature*) vừa có thể đóng vai trò biến dự báo (*predictor*) trong các mô hình hồi quy/phân lớp, vừa có thể dùng làm tiêu chí chia nhánh nhị phân (*binary split*) trong cây quyết định.

### Câu 44
**A.** high variance  
Trong LOOCV (*Leave-One-Out Cross-Validation*), $n$ tập huấn luyện trùng nhau tới $n - 2$ mẫu khiến các ước lượng lỗi có tương quan dương rất cao, dẫn đến ước lượng lỗi kiểm tra có phương sai lớn (*high variance*); đây là nhược điểm thống kê chính thường được nhấn mạnh bên cạnh chi phí tính toán cao (D).

### Câu 45
**B.** the trade-off between misclassification and simplicity of the model  
Tham số chi phí/điều chuẩn $C$ trong SVM điều khiển sự đánh đổi giữa việc giảm thiểu lỗi phân loại sai trên tập huấn luyện và việc giữ lề rộng (mô hình đơn giản, tổng quát hơn).

### Câu 46
**D.** mean-squared-error  
Hồi quy logistic giải quyết bài toán phân lớp nên dùng các độ đo như Accuracy, AUC-ROC hay LogLoss để đánh giá; sai số bình phương trung bình (MSE) là độ đo dùng cho bài toán hồi quy.

### Câu 47
**C.** feature  
Đặc trưng (*feature*) là một thuộc tính hoặc tham số đo lường được của từng đối tượng trong tập dữ liệu đầu vào.

### Câu 48
**A.** geometric model  
SVM xây dựng siêu phẳng phân tách tối đa hóa lề hình học (*geometric margin*) giữa các lớp trong không gian đặc trưng nên thuộc nhóm mô hình hình học (*geometric model*).

### Câu 49
**C.** reinforcement learning  
Em bé tự học cách đi bằng thử – sai, tương tác trực tiếp với môi trường (ngã bị phạt, đứng vững/đi được nhận phần thưởng) để tối ưu chính sách hành động (*policy*) là minh họa kinh điển cho học tăng cường (*reinforcement learning*).

### Câu 50
**D.** introduction  
Các chiến lược học kinh điển trong AI/ML gồm ghi nhớ (*memorization*), suy diễn (*deduction*), quy nạp (*induction*) và tương tự (*analogy*); `introduction` là từ gây nhiễu (chơi chữ từ *induction*) nên không phải một phương pháp học.
