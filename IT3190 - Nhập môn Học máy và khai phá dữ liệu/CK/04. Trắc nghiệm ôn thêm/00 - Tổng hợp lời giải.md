# Tổng hợp lời giải · Trắc nghiệm ôn thêm · IT3190

**IT3190 · Nhập môn Học máy và khai phá dữ liệu**  
**3 bộ đề · 234 câu hỏi** · [Mở tổng hợp câu hỏi](<00 - Tổng hợp câu hỏi.md>)

## Mục lục nguồn lời giải

| STT | Đề / Bộ câu hỏi | Số câu | File lời giải | File gốc |
| :---: | --- | :---: | --- | --- |
| 1 | Câu hỏi trắc nghiệm ML & Đáp án (1) | 50 | [`Câu hỏi trắc nghiệm ML & Đáp án (1) - Đáp án.md`](<Câu hỏi trắc nghiệm ML & Đáp án (1) - Đáp án.md>) | [`Câu hỏi trắc nghiệm ML & Đáp án (1).pdf`](<Câu hỏi trắc nghiệm ML & Đáp án (1).pdf>) |
| 2 | Câu hỏi trắc nghiệm ML & Đáp án (2) | 70 | [`Câu hỏi trắc nghiệm ML & Đáp án (2) - Đáp án.md`](<Câu hỏi trắc nghiệm ML & Đáp án (2) - Đáp án.md>) | [`Câu hỏi trắc nghiệm ML & Đáp án (2).pdf`](<Câu hỏi trắc nghiệm ML & Đáp án (2).pdf>) |
| 3 | Trắc nghiệm Machine Learning | 114 | [`Trắc nghiệm Machine Learning - Đáp án.md`](<Trắc nghiệm Machine Learning - Đáp án.md>) | [`Trắc nghiệm Machine Learning.pdf`](<Trắc nghiệm Machine Learning.pdf>) |

---

## Đề 1 · Câu hỏi trắc nghiệm ML & Đáp án (1) (50 câu)

> **Trích dẫn nguồn:** File lời giải [`Câu hỏi trắc nghiệm ML & Đáp án (1) - Đáp án.md`](<Câu hỏi trắc nghiệm ML & Đáp án (1) - Đáp án.md>) · File câu hỏi [`Câu hỏi trắc nghiệm ML & Đáp án (1).md`](<Câu hỏi trắc nghiệm ML & Đáp án (1).md>) · File gốc [`Câu hỏi trắc nghiệm ML & Đáp án (1).pdf`](<Câu hỏi trắc nghiệm ML & Đáp án (1).pdf>)

### Tra nhanh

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

### Giải thích từng câu

#### Câu 1
**B.** descriptive model  
Phân rã ma trận (như PCA, SVD, NMF) không dự đoán biến mục tiêu mà tìm cấu trúc ẩn, nhân tử tiềm ẩn trong dữ liệu nên thuộc nhóm mô hình mô tả (*descriptive model*).

#### Câu 2
**C.** feature extraction  
PCA (Principal Component Analysis) tạo ra các đặc trưng mới (các thành phần chính trực giao) bằng tổ hợp tuyến tính của các đặc trưng cũ, do đó thuộc nhóm trích xuất đặc trưng (*feature extraction*), không phải chọn lọc đặc trưng (*feature selection*).

#### Câu 3
**A.** input attribute  
Cả học có giám sát (*supervised learning*) và phân cụm không giám sát (*unsupervised clustering*) đều cần các thuộc tính đầu vào (*input attributes* / đặc trưng $X$) để mô tả đối tượng; chỉ học có giám sát mới cần thêm thuộc tính đầu ra (nhãn $Y$).

#### Câu 4
**D.** All of above  
Theo phân loại kinh điển (giáo trình *Machine Learning* của Peter Flach), học có giám sát bao gồm hồi quy (*regression*), phân lớp (*classification*) và cả phát hiện nhóm con (*subgroup discovery* — bài toán mô tả có sử dụng biến mục tiêu).

#### Câu 5
**A.** ordinal  
Điểm chữ A, B, C, D, E, F là các giá trị phân loại có thứ tự xếp hạng tự nhiên rõ ràng (A > B > ... > F) nhưng không có khoảng cách số học cố định giữa các bậc, nên là biến thứ bậc (*ordinal*).

#### Câu 6
**C.** All of above  
Cả khoảng cách Manhattan ($L_1$) và khoảng cách Euclid ($L_2$) đều là các độ đo khoảng cách phổ biến và hiệu quả được sử dụng trong các mô hình hình học (như k-NN, k-Means, SVM).

#### Câu 7
**B.** machine learning model  
Quá trình huấn luyện (*training*) chạy một thuật toán học máy (*algorithm*) trên tập dữ liệu huấn luyện để tạo ra đầu ra là một mô hình học máy đã được học tham số (*machine learning model*).

#### Câu 8
**C.** All of above  
Một tập kiểm thử (*test dataset*) tốt phải đủ lớn để kết quả đánh giá có ý nghĩa thống kê và đồng thời phải mang tính đại diện cho toàn bộ phân phối của tập dữ liệu gốc.

#### Câu 9
**B.** removing columns which have too many missing value  
Các cột có quá nhiều giá trị khuyết thiếu mang rất ít thông tin hữu ích nên thường được loại bỏ để giảm chiều dữ liệu. Ngược lại, ta loại bỏ các cột có phương sai *thấp* (không phải cao) hoặc có xu hướng *tương đồng/tương quan cao* (không phải khác biệt).

#### Câu 10
**A.** a plane with 1 dimensional fewer than number of input attributes  
Trong không gian $n$ chiều ứng với $n$ thuộc tính đầu vào ($\mathbb{R}^n$), siêu phẳng (*hyperplane*) là không gian con tuyến tính có số chiều là $n - 1$, tức ít hơn 1 chiều so với số thuộc tính đầu vào (ví dụ: đường thẳng 1D trong không gian 2D, mặt phẳng 2D trong không gian 3D). *(PDF gốc ghi đáp án **D** — `a plane with 2 dimensional fewer than number of input attributes`, không chính xác về mặt toán học.)*

#### Câu 11
**C.** supervised learning  
Dữ liệu huấn luyện đã được gán nhãn sẵn (tích cực, tiêu cực, trung tính) và mục tiêu là dự đoán nhãn cho các đánh giá mới, nên đây là bài toán phân lớp thuộc học có giám sát.

#### Câu 12
**B.** exampler  
Theo giáo trình *Data Mining: A Tutorial-Based Primer* (Richard Roiger), có 3 góc nhìn về khái niệm: *classical*, *probabilistic* và *exemplar* (trong đề viết nhầm chính tả thành `exampler`); giống góc nhìn xác suất, góc nhìn mẫu điển hình (*exemplar view*) cho phép gắn xác suất thuộc về lớp cho mỗi lần phân loại. *(PDF gốc ghi đáp án **D** — `inductive`, không đúng với câu trích dẫn gốc.)*

#### Câu 13
**A.** unsupervised learning  
Bài toán khám phá cấu trúc ẩn, cụm hoặc phân bố tiềm ẩn từ dữ liệu không có nhãn là định nghĩa chuẩn của học không giám sát (*unsupervised learning*).

#### Câu 14
**A.** predictive model  
Mô hình học máy có đầu ra liên quan đến việc dự đoán một biến mục tiêu (*target variable*, như nhãn lớp hoặc giá trị số) được gọi là mô hình dự đoán (*predictive model*).

#### Câu 15
**B.** shallow  
Truy vấn cơ sở dữ liệu (như SQL) dùng để trích xuất trực tiếp thông tin đã lưu sẵn gọi là tri thức nông (*shallow knowledge*); trong khi đó tri thức đa chiều (*multidimensional*) được khai thác bằng công cụ OLAP, còn tri thức ẩn (*hidden*) bằng khai phá dữ liệu. *(PDF gốc ghi đáp án **D** — `multidimensional`, nhầm lẫn giữa truy vấn SQL và OLAP.)*

#### Câu 16
**A.** training data  
Tập dữ liệu huấn luyện (*training data*) là phần dữ liệu dùng để xây dựng và học các tham số của mô hình khai phá dữ liệu; *validation data* dùng để tinh chỉnh siêu tham số và *test data* dùng để đánh giá cuối cùng.

#### Câu 17
**C.** data mining  
Việc áp dụng các phương pháp học máy và thống kê trên các cơ sở dữ liệu lớn nhằm phát hiện mẫu và tri thức hữu ích được gọi là khai phá dữ liệu (*data mining*).

#### Câu 18
**B.** unsupervised learning  
Vì không có nhãn hướng dẫn từ bên ngoài, học không giám sát phải tự tổ chức và tự đánh giá (*self-assessment*) dựa trên cấu trúc nội tại của dữ liệu để nhận diện các mẫu.

#### Câu 19
**C.** All of above  
Nói một cách đơn giản, học máy bao gồm cả việc huấn luyện mô hình dựa trên dữ liệu lịch sử (*training based on historical data*) và sử dụng mô hình đó để đưa ra dự đoán trả lời truy vấn mới (*prediction to answer a query*).

#### Câu 20
**B.** given email labeled as spam or not spam, learn a spam filter  
Chỉ phương án B có dữ liệu đầu vào đã được gán nhãn (`spam` / `not spam`), thuộc học có giám sát; các phương án A và C là phân cụm, còn D là khai phá luật kết hợp — đều thuộc học không giám sát.

#### Câu 21
**B.** descriptive model  
Khi đầu ra của mô hình không nhắm tới một biến mục tiêu cụ thể mà nhằm tóm lược, mô tả cấu trúc hoặc quan hệ trong dữ liệu, đó là mô hình mô tả (*descriptive model*).

#### Câu 22
**A.** supervised learning  
Học có giám sát sử dụng tập dữ liệu huấn luyện đã được gán nhãn sẵn (*labelled training data*) gồm các cặp đầu vào – đầu ra $(x_i, y_i)$ để học ánh xạ dự đoán.

#### Câu 23
**C.** outcome  
Trong bài toán dự đoán số trẻ em sinh ra dựa trên quần thể cò, biến cần dự đoán ("number of babies") là biến đầu ra/biến mục tiêu (*outcome*), còn "stork's population" là đặc trưng đầu vào (*feature*).

#### Câu 24
**B & C.** clustering & association rule  
Phân cụm (*clustering*, B) và luật kết hợp (*association rule*, C) đều là các mô hình mô tả (*descriptive models*), trong khi phân lớp (*classification*, A) là mô hình dự đoán (*predictive model*). *(PDF gốc ghi đáp án **D** — `Both 1 and 2`; đây là lỗi in ấn/đảo thứ tự từ `Both 2 and 3` ở nguồn ngân hàng đề gốc, vì phương án 1 là `classification` không phải mô hình mô tả.)*

#### Câu 25
**B.** forward feature selection  
Chọn lọc đặc trưng tiến (*forward feature selection*) bắt đầu từ tập đặc trưng rỗng và lần lượt thêm từng đặc trưng giúp cải thiện hiệu năng mô hình nhiều nhất; ngược lại, *backward* bắt đầu từ toàn bộ tập đặc trưng rồi loại dần.

#### Câu 26
**C.** knowledge engineer  
Trong trí tuệ nhân tạo và hệ chuyên gia, kỹ sư tri thức (*knowledge engineer*) là người được đào tạo để làm việc trực tiếp với chuyên gia miền ứng dụng nhằm thu thập, chuẩn hóa và mã hóa tri thức của họ vào cơ sở tri thức. *(PDF gốc ghi đáp án **D** — `knowledge extractor`, không phải thuật ngữ chuẩn trong giáo trình.)*

#### Câu 27
**D.** there is no prior knowledge  
Đặc trưng của các mẫu không gán nhãn (*unlabeled examples*) là không có tri thức tiên nghiệm (*no prior knowledge*) về nhãn lớp hay giá trị đích của chúng, buộc thuật toán phải tự khai thác cấu trúc từ đặc trưng đầu vào. *(PDF gốc ghi đáp án **A** — `there is plenty of confusing knowledge`, sai hoàn toàn về bản chất.)*

#### Câu 28
**A.** collinearity  
Giảm chiều dữ liệu (đặc biệt là PCA) chiếu các biến có tương quan cao sang các thành phần trực giao độc lập tuyến tính, nhờ đó giảm hiện tượng đa cộng tuyến (*collinearity* / *multicollinearity*).

#### Câu 29
**B.** unsupervised learning  
Phân khúc khách hàng (*customer segmentation*) thành các nhóm riêng biệt mà chưa biết trước nhãn phân nhóm là bài toán phân cụm thuộc học không giám sát.

#### Câu 30
**D.** All of above  
Một phương pháp học máy tốt được đánh giá đồng thời dựa trên độ chính xác (*accuracy*), khả năng mở rộng với dữ liệu lớn (*scalable*) và tốc độ thực thi nhanh (*fast*).

#### Câu 31
**C.** greater than two  
Phân lớp nhị phân (*binary classification*) có đúng 2 lớp, còn phân lớp đa lớp (*multiclass classification*) có số lượng lớp lớn hơn 2 ($K > 2$).

#### Câu 32
**B.** linear hard-margin svm  
SVM lề cứng tuyến tính (*linear hard-margin SVM*) yêu cầu mọi điểm huấn luyện phải nằm đúng phía và ngoài biên lề mà không cho phép vi phạm, nên chỉ tồn tại nghiệm khi dữ liệu huấn luyện tách biệt tuyến tính hoàn toàn (*linearly separable*).

#### Câu 33
**C.** linear hard-margin svm  
Tương tự Câu 32 (khác một phương án nhiễu và đảo thứ tự B–C): chỉ SVM lề cứng tuyến tính mới đòi hỏi bắt buộc dữ liệu huấn luyện phải tách biệt tuyến tính; *soft-margin SVM* và *logistic regression* vẫn hoạt động được khi dữ liệu chồng lấn.

#### Câu 34
**A.** supervised learning  
Bài toán dự đoán trận động đất tiếp theo (thời điểm, cường độ hoặc khả năng xảy ra) dựa trên dữ liệu địa chấn lịch sử có nhãn là bài toán thuộc học có giám sát.

#### Câu 35
**C.** the result of application of specific theory or rule in a specific case  
Dự đoán (*prediction*) là kết quả thu được khi áp dụng một quy luật, lý thuyết hay mô hình đã học vào một trường hợp/dữ liệu cụ thể.

#### Câu 36
**B.** over fitting  
Phương sai cao (*high variance*) cho thấy mô hình quá nhạy với nhiễu trong tập huấn luyện, khớp quá sát dữ liệu huấn luyện nhưng tổng quát hóa kém trên dữ liệu mới — tức hiện tượng quá khớp (*overfitting*).

#### Câu 37
**A.** applying pca to project high dimensional data  
Dùng PCA để chiếu dữ liệu nhiều chiều sang không gian ít chiều hơn là ví dụ kinh điển của trích xuất đặc trưng (*feature extraction*). *(Lưu ý thêm: trong xử lý ngôn ngữ tự nhiên, việc xây dựng Bag-of-Words ở phương án B cũng là một bước trích xuất đặc trưng từ văn bản thô, nhưng trong các bộ đề ML chuẩn, PCA ở A là đáp án chính.)*

#### Câu 38
**D.** All of the above  
Hiệu quả của SVM phụ thuộc đồng thời vào cả ba yếu tố: việc lựa chọn hàm nhân (*selection of kernel* như Linear, RBF, Polynomial), các tham số của hàm nhân (*kernel parameters* như $\gamma$, bậc $d$) và tham số lề mềm $C$ (*soft margin parameter*). *(PDF gốc ghi đáp án **B** — `selection of kernel`, thiếu hai yếu tố còn lại.)*

#### Câu 39
**A.** the svm allows very low error in classification  
Lề cứng (*hard margin*) không cho phép vi phạm lề trên tập huấn luyện (chặt chẽ là lỗi phân lớp bằng 0 trên tập huấn luyện); trong các lựa chọn đã cho, phương án A là mô tả sát nhất.

#### Câu 40
**B.** choose k to be the smallest value so that at least 99% of the variance is retained  
Quy tắc chuẩn khi chọn số thành phần chính $k$ trong PCA là chọn giá trị $k$ nhỏ nhất sao cho tỷ lệ phương sai giữ lại đạt ngưỡng mong muốn (ví dụ $\ge 99\%$ hoặc $95\%$), giúp giảm chiều tối đa mà vẫn bảo toàn thông tin.

#### Câu 41
**A.** variable f1 is an example of ordinal variable  
Tương tự Câu 5, điểm chữ A, B, C, D là các nhãn phân loại có thứ tự xếp hạng rõ ràng nên biến F1 là biến thứ bậc (*ordinal variable*).

#### Câu 42
**C.** To transform the data from nonlinearly separable to linearly separable  
Kỹ thuật nhân (*Kernel Trick*) tính gián tiếp tích vô hướng trong không gian đặc trưng nhiều chiều hơn mà không cần ánh xạ tường minh, giúp dữ liệu không tách biệt tuyến tính ở không gian gốc trở nên tách biệt tuyến tính ở không gian mới.

#### Câu 43
**C.** All of above  
Một đặc trưng (*feature*) vừa có thể đóng vai trò biến dự báo (*predictor*) trong các mô hình hồi quy/phân lớp, vừa có thể dùng làm tiêu chí chia nhánh nhị phân (*binary split*) trong cây quyết định.

#### Câu 44
**A.** high variance  
Trong LOOCV (*Leave-One-Out Cross-Validation*), $n$ tập huấn luyện trùng nhau tới $n - 2$ mẫu khiến các ước lượng lỗi có tương quan dương rất cao, dẫn đến ước lượng lỗi kiểm tra có phương sai lớn (*high variance*); đây là nhược điểm thống kê chính thường được nhấn mạnh bên cạnh chi phí tính toán cao (D).

#### Câu 45
**B.** the trade-off between misclassification and simplicity of the model  
Tham số chi phí/điều chuẩn $C$ trong SVM điều khiển sự đánh đổi giữa việc giảm thiểu lỗi phân loại sai trên tập huấn luyện và việc giữ lề rộng (mô hình đơn giản, tổng quát hơn).

#### Câu 46
**D.** mean-squared-error  
Hồi quy logistic giải quyết bài toán phân lớp nên dùng các độ đo như Accuracy, AUC-ROC hay LogLoss để đánh giá; sai số bình phương trung bình (MSE) là độ đo dùng cho bài toán hồi quy.

#### Câu 47
**C.** feature  
Đặc trưng (*feature*) là một thuộc tính hoặc tham số đo lường được của từng đối tượng trong tập dữ liệu đầu vào.

#### Câu 48
**A.** geometric model  
SVM xây dựng siêu phẳng phân tách tối đa hóa lề hình học (*geometric margin*) giữa các lớp trong không gian đặc trưng nên thuộc nhóm mô hình hình học (*geometric model*).

#### Câu 49
**C.** reinforcement learning  
Em bé tự học cách đi bằng thử – sai, tương tác trực tiếp với môi trường (ngã bị phạt, đứng vững/đi được nhận phần thưởng) để tối ưu chính sách hành động (*policy*) là minh họa kinh điển cho học tăng cường (*reinforcement learning*).

#### Câu 50
**D.** introduction  
Các chiến lược học kinh điển trong AI/ML gồm ghi nhớ (*memorization*), suy diễn (*deduction*), quy nạp (*induction*) và tương tự (*analogy*); `introduction` là từ gây nhiễu (chơi chữ từ *induction*) nên không phải một phương pháp học.

---

## Đề 2 · Câu hỏi trắc nghiệm ML & Đáp án (2) (70 câu)

> **Trích dẫn nguồn:** File lời giải [`Câu hỏi trắc nghiệm ML & Đáp án (2) - Đáp án.md`](<Câu hỏi trắc nghiệm ML & Đáp án (2) - Đáp án.md>) · File câu hỏi [`Câu hỏi trắc nghiệm ML & Đáp án (2).md`](<Câu hỏi trắc nghiệm ML & Đáp án (2).md>) · File gốc [`Câu hỏi trắc nghiệm ML & Đáp án (2).pdf`](<Câu hỏi trắc nghiệm ML & Đáp án (2).pdf>)

### Tra nhanh

| Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án |
| --- | :---: | --- | :---: | --- | :---: | --- | :---: | --- | :---: |
| 1 | **C** | 15 | **A** | 29 | **C** | 43 | **C** | 57 | **A** |
| 2 | **B** | 16 | **B** | 30 | **A**\* | 44 | **C** | 58 | **A** |
| 3 | **D** | 17 | **B** | 31 | **B** | 45 | **A**\* | 59 | **A** |
| 4 | **B** | 18 | **C** | 32 | **A** | 46 | **A** | 60 | **C** |
| 5 | **A** | 19 | **C** | 33 | **A** | 47 | **B** | 61 | **D** |
| 6 | **D** | 20 | **C** | 34 | **D** | 48 | **B** | 62 | **A** |
| 7 | **A** | 21 | **D** | 35 | **C** | 49 | **A** | 63 | **C** |
| 8 | **B** | 22 | **B** | 36 | **D** | 50 | **A** | 64 | **A** |
| 9 | **D** | 23 | **A**\* | 37 | **B** | 51 | **A** | 65 | **B** |
| 10 | **D** | 24 | **D** | 38 | **B** | 52 | **D** | 66 | **C** |
| 11 | **C** | 25 | **C** | 39 | **C** | 53 | **A**\* | 67 | **A** |
| 12 | **A** | 26 | **B**\* | 40 | **C** | 54 | **B** | 68 | **A** |
| 13 | **B** | 27 | **A**\* | 41 | **A** | 55 | **A** | 69 | **C** |
| 14 | **B** | 28 | **B** | 42 | **D** | 56 | **B** | 70 | **A**\* |

> **Lưu ý về sai lệch với đáp án trong PDF gốc (`*`):** Có **7 câu** (Câu 23, 26, 27, 30, 45, 53, 70) mà đáp án đã kiểm chứng về mặt lý thuyết Học máy khác với đáp án tô xanh/in sẵn trong PDF gốc. Chi tiết đối chiếu được ghi rõ trong từng câu bên dưới.

---

### Giải thích từng câu

#### Câu 1

**C.** Both A and B

Học máy vừa được định nghĩa kinh điển là khoa học giúp máy tính hành động mà không cần lập trình tường minh (Arthur Samuel), vừa là một nhánh của AI cho phép hệ thống tự học từ dữ liệu. Cả hai phát biểu A và B đều đúng.

#### Câu 2

**B.** Artificial Intelligence

Học máy (Machine Learning) là một nhánh/ứng dụng con của Trí tuệ nhân tạo (Artificial Intelligence), tập trung vào việc học quy luật từ dữ liệu.

#### Câu 3

**D.** All of the above

Lọc email rác (phân loại), phân tích cảm xúc (NLP) và nhận diện khuôn mặt (thị giác máy tính) đều là các ứng dụng phổ biến của Học máy.

#### Câu 4

**B.** 1959

Thuật ngữ "Machine Learning" được Arthur Samuel đặt ra vào năm 1959 khi nghiên cứu chương trình chơi cờ đam (checkers) tại IBM.

#### Câu 5

**A.** 3

Theo cách phân loại truyền thống, các hướng tiếp cận Học máy được chia thành 3 nhóm chính: học có giám sát, học không giám sát và học tăng cường.

#### Câu 6

**D.** All of the above

Ba nhóm truyền thống của Học máy chính là Supervised learning (học có giám sát), Unsupervised learning (học không giám sát) và Reinforcement learning (học tăng cường).

#### Câu 7

**A.** Regression algorithms

Thuật toán hồi quy (Regression) thuộc nhóm học có giám sát nên sử dụng dữ liệu có nhãn (labeled data). Ngược lại, gom cụm (Clustering) và luật kết hợp (Association) thuộc nhóm học không giám sát.

#### Câu 8

**B.** Clustering algorithms

Thuật toán gom cụm (Clustering) hoạt động trên dữ liệu chưa gán nhãn (unlabeled data) để tự tìm các nhóm tương đồng. Hồi quy và các thuật toán dựa trên thể hiện phổ biến (như k-NN) thường dùng với dữ liệu có nhãn.

#### Câu 9

**D.** All of the above

Trợ lý ảo (digital assistants), chatbot và phát hiện gian lận (fraud detection) đều là những ứng dụng thực tế tiêu biểu của Học máy.

#### Câu 10

**D.** All of the above

Naive Bayes, Support Vector Machines (SVM) và K-Nearest Neighbors (k-NN) đều là các thuật toán phân loại/học máy kinh điển.

#### Câu 11

**C.** Both A and B

Lemmatization (đưa từ về dạng từ điển gốc dựa trên ngữ nghĩa/từ loại) và Stemming (cắt hậu tố về gốc từ) đều là hai kỹ thuật chuẩn hóa từ khóa (keyword normalization) trong xử lý ngôn ngữ tự nhiên.

#### Câu 12

**A.** True

Điền khuyết (imputation) bằng giá trị trung bình (mean), trung vị (median) hoặc yếu vị (mode) là phương pháp phổ biến để xử lý dữ liệu bị thiếu trong tập dữ liệu.

#### Câu 13

**B.** Decision trees are prone to be overfit

Nhược điểm lớn của cây quyết định (Decision Trees) là rất dễ bị quá khớp (overfitting) nếu không cắt tỉa (pruning) hoặc giới hạn độ sâu. Việc ít nhạy cảm với ngoại lai (A) là ưu điểm, không phải nhược điểm.

#### Câu 14

**B.** Deep learning

Học sâu (Deep Learning) là một phần của Học máy sử dụng các mạng nơ-ron nhân tạo nhiều lớp. Trí tuệ nhân tạo (AI) là lĩnh vực bao trùm lớn hơn Học máy, không phải một phần của Học máy.

#### Câu 15

**A.** Yes

Quá khớp (overfitting) là lỗi mô hình hóa xảy ra khi mô hình học thuộc cả nhiễu trong tập huấn luyện, dẫn đến khả năng tổng quát hóa kém và dự đoán sai trên dữ liệu mới trong tương lai.

#### Câu 16

**B.** Feature Vector

Đầu vào trực tiếp của mô hình Học máy cho một mẫu dữ liệu khi huấn luyện và dự đoán là một vector đặc trưng (feature vector — tập hợp có thứ tự các giá trị đặc trưng mô tả đối tượng), còn một feature đơn lẻ chỉ là một thành phần trong vector đó.

#### Câu 17

**B.** Underfitting

Dưới khớp (underfitting) xảy ra khi mô hình quá đơn giản (độ chệch cao) nên không thể nắm bắt được xu hướng/quy luật tiềm ẩn trong dữ liệu đầu vào.

#### Câu 18

**C.** Python

Python là ngôn ngữ phổ biến và được ưa chuộng nhất cho Học máy nhờ cú pháp đơn giản cùng hệ sinh thái thư viện phong phú (NumPy, pandas, scikit-learn, PyTorch, TensorFlow).

#### Câu 19

**C.** Both A and B

Các bài toán học có giám sát được chia thành hai nhóm chính: hồi quy (Regression — đầu ra liên tục) và phân loại (Classification — đầu ra rời rạc/nhãn lớp).

#### Câu 20

**C.** Both A and B

Các bài toán học không giám sát phổ biến bao gồm gom cụm (Clustering) và khai phá luật kết hợp (Association).

#### Câu 21

**D.** All of the above

Hệ thống nhận dạng giọng nói tự động (ASR) được ứng dụng rộng rãi trong y tế (ghi chép bệnh án), robot công nghiệp (điều khiển bằng giọng nói) và quốc phòng/hàng không (buồng lái, ra lệnh).

#### Câu 22

**B.** Arthur Samuel

Arthur Samuel là người đầu tiên đặt ra thuật ngữ "Machine Learning" (1959). James Gosling là cha đẻ của Java, còn Guido van Rossum là cha đẻ của Python.

#### Câu 23

**A.** True *(PDF gốc đánh dấu B)*

Học máy có khả năng tự động hóa nhiều tác vụ nhận thức phức tạp mà trước đây chỉ con người mới làm được nhờ trí thông minh tự nhiên (như nhận diện hình ảnh, giọng nói, dịch ngôn ngữ, ra quyết định từ mẫu phức tạp). Phát biểu này trích từ tài liệu nhập môn ML và là **Đúng**; đáp án **B (False)** tô xanh trong PDF gốc là sai.

#### Câu 24

**D.** All of the above

Tự động hóa quy trình, cải thiện trải nghiệm khách hàng (cá nhân hóa, gợi ý) và hỗ trợ phân tích kinh doanh (business intelligence) đều là các đặc trưng/lợi ích nổi bật của Học máy.

#### Câu 25

**C.** Reinforcement learning

Học tăng cường (Reinforcement Learning) huấn luyện tác tử (agent) thực hiện chuỗi quyết định thông qua tương tác với môi trường dựa trên phần thưởng (rewards) và phản hồi (feedback) để tối đa hóa tổng phần thưởng dài hạn.

#### Câu 26

**B.** False *(PDF gốc đánh dấu A)*

Hồi quy (Regression) chỉ phát hiện mối quan hệ thống kê/tương quan (correlation/association) giữa các biến chứ không chứng minh được quan hệ nhân quả (causation — "correlation does not imply causation"). Để suy luận nhân quả cần thiết kế thực nghiệm (như RCT) hoặc các giả định nhân quả chuyên biệt; đáp án **A (True)** trong PDF gốc là sai.

#### Câu 27

**A.** Ignored *(PDF gốc đánh dấu C)*

Trong bộ phân loại Naive Bayes tiêu chuẩn (như trình bày trong giáo trình Han & Kamber, Witten & Frank/Weka), khi một mẫu bị thiếu giá trị ở thuộc tính nào đó, thuộc tính đó đơn giản bị **bỏ qua (ignored)** trong phép đếm tần suất và tích xác suất có điều kiện $P(x_i \mid C_k)$. Đáp án **C (Treated as unequal compares.)** trong PDF gốc bị sao chép nhầm từ một số ngân hàng đề trực tuyến (Examveda/McqMate).

#### Câu 28

**B.** Structural units

Theo phân loại trong câu hỏi trắc nghiệm NLP/ngôn ngữ học kinh điển, một mô hình ngôn ngữ bao gồm các đơn vị ngôn ngữ (language units), cấu trúc vai trò của các đơn vị (role structure of units) và các ràng buộc hệ thống (system constraints), không tách riêng mục "structural units".

#### Câu 29

**C.** Machine learning model

Đầu ra của quá trình huấn luyện (training process) — khi áp dụng thuật toán học máy lên dữ liệu huấn luyện — là một mô hình học máy (machine learning model) đã học được tham số/quy luật.

#### Câu 30

**A.** Input attribute *(PDF gốc đánh dấu C)*

Cả học có giám sát và gom cụm không giám sát đều bắt buộc phải có ít nhất một thuộc tính đầu vào (input attribute/feature) để mô tả dữ liệu; gom cụm không cần thuộc tính đầu ra (output attribute) và cả hai đều không yêu cầu thuộc tính ẩn (hidden attribute). Chính Câu 69 ở phần sau của cùng tài liệu PDF này cũng xác nhận đáp án là `input attribute`, chứng tỏ đáp án **C** ở đây trong PDF gốc bị tô sai.

#### Câu 31

**B.** Artificial Intelligence

Học máy là một tập con của Trí tuệ nhân tạo (Artificial Intelligence), còn Học sâu (Deep Learning) là một tập con của Học máy.

#### Câu 32

**A.** Poor Data Quality

Chất lượng dữ liệu kém (nhiễu, thiếu dữ liệu, sai nhãn, mất cân bằng — "garbage in, garbage out") là vấn đề phổ biến nhất ảnh hưởng trực tiếp đến hiệu quả của các hệ thống Học máy.

#### Câu 33

**A.** Reinforcement Learning

Ra quyết định thời gian thực, AI chơi game, học kỹ năng và điều hướng robot đều là bài toán ra quyết định tuần tự trong môi trường động — những ứng dụng điển hình của Học tăng cường (Reinforcement Learning).

#### Câu 34

**D.** Answering probabilistic query

Quy tắc Bayes tính xác suất hậu nghiệm $P(H \mid E)$ từ xác suất tiên nghiệm và khả năng (likelihood), do đó được dùng trực tiếp để trả lời các truy vấn xác suất (probabilistic queries) trong suy luận dưới điều kiện không chắc chắn.

#### Câu 35

**C.** Neurostatistics

Lý thuyết thông tin (Information Theory), Tối ưu & Điều khiển (Optimization Control) và Vật lý thống kê (Physics — nguồn gốc của máy Boltzmann, mạng Hopfield) đều là những lĩnh vực nền tảng đóng góp trực tiếp vào Học máy. "Neurostatistics" (thống kê thần kinh học) là chuyên ngành hẹp phân tích dữ liệu sinh học thần kinh chứ không phải một lĩnh vực nền tảng của Học máy.

#### Câu 36

**D.** All of the above

Ba loại hình Học máy chính là học có giám sát (Supervised Learning), học không giám sát (Unsupervised Learning) và học tăng cường (Reinforcement Learning).

#### Câu 37

**B.** Mean squared error

Sai số bình phương trung bình (Mean Squared Error — MSE) được định nghĩa là trung bình của bình phương hiệu giữa giá trị dự đoán và giá trị thực tế: $\text{MSE} = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{y}_i)^2$.

#### Câu 38

**B.** Machine Learning

Các thuật toán Học máy (Machine Learning) cho phép máy tính học từ dữ liệu và tự cải thiện hiệu năng theo kinh nghiệm mà không cần lập trình tường minh từng quy tắc.

#### Câu 39

**C.** Crossover

Trong giải thuật di truyền (Genetic Algorithm), lai ghép (Crossover) được xem là pha quan trọng nhất vì nó kết hợp thông tin di truyền tốt từ các cá thể cha mẹ để tạo thế hệ con mới, thúc đẩy quá trình tìm kiếm và hội tụ lời giải tối ưu.

#### Câu 40

**C.** Performance system

Theo kiến trúc hệ thống học của Tom Mitchell, mô-đun **Performance system** chịu trách nhiệm giải quyết tác vụ thực thi (performance task) dựa trên hàm mục tiêu đã học; còn Critic sinh mẫu huấn luyện và Generalizer tổng quát hóa giả thuyết.

#### Câu 41

**A.** PCA

PCA (Principal Component Analysis — Phân tích thành phần chính) là thuật toán giảm chiều thuộc nhóm học **không giám sát** (không dùng nhãn). Naive Bayes, hồi quy tuyến tính và cây quyết định đều thuộc học có giám sát.

#### Câu 42

**D.** All of the above

Câu hỏi ghép lại định nghĩa kinh điển của Tom Mitchell về Học máy: thuật toán học cải thiện hiệu năng (C) khi thực thi một tác vụ nào đó (A) theo thời gian thông qua kinh nghiệm (B).

#### Câu 43

**C.** Both Platt Calibration & Isotonic Regression

Hiệu chuẩn xác suất (probability calibration) trong học có giám sát sử dụng hai phương pháp chuẩn là **Platt Calibration** (khớp hàm sigmoid có tham số) và **Isotonic Regression** (hồi quy đơn điệu phi tham số).

#### Câu 44

**C.** Decision trees are prone to be overfit

Cây quyết định dễ bị quá khớp (overfit) vào tập huấn luyện khi cây phát triển quá sâu (tương tự Câu 13).

#### Câu 45

**A.** Linear, binary *(PDF gốc đánh dấu C)*

Về mặt toán học/thống kê chính xác, Hồi quy Logistic là một **mô hình tuyến tính tổng quát (Generalized Linear Model)** — tuyến tính theo các tham số với log-odds $\log\frac{p}{1-p} = w^T x + b$ và biên quyết định tuyến tính — dùng để mô hình hóa biến đầu ra **nhị phân (binary)**. Một số tài liệu nhập môn (và PDF gốc chọn **C. Nonlinear, binary**) gọi nó là phi tuyến do hàm liên kết sigmoid biến đổi tổ hợp tuyến tính thành đường cong xác suất hình chữ S.

#### Câu 46

**A.** data mining.

Khai phá dữ liệu (Data Mining) là việc áp dụng các phương pháp Học máy và thống kê trên các cơ sở dữ liệu lớn nhằm phát hiện các mẫu và tri thức hữu ích.

#### Câu 47

**B.** predictive model

Theo phân loại trong giáo trình *Machine Learning* của Peter Flach, mô hình có đầu ra liên quan đến biến mục tiêu (target variable) được gọi là **mô hình dự đoán (predictive model)**, còn mô hình không có biến mục tiêu là mô hình mô tả (descriptive model).

#### Câu 48

**B.** supervised learning

Học có giám sát (supervised learning) sử dụng tập dữ liệu huấn luyện đã được gán nhãn (labelled training data) để học ánh xạ từ đầu vào sang đầu ra.

#### Câu 49

**A.** forward feature selection

Chọn đặc trưng tiến (forward feature selection) bắt đầu từ tập đặc trưng rỗng rồi thêm dần từng đặc trưng giúp cải thiện mô hình nhiều nhất. Ngược lại, chọn lùi (backward elimination) bắt đầu từ toàn bộ tập đặc trưng và loại dần.

#### Câu 50

**A.** true

Về mặt toán học, PCA biến đổi không gian $d$ chiều thành một hệ trục trực giao mới gồm tối đa $d$ thành phần chính (bằng số chiều đầu vào, với giả định số mẫu $n \ge d$). Việc giảm chiều thực hiện ở bước sau bằng cách chỉ giữ lại $k < d$ thành phần chính đầu tiên.

#### Câu 51

**A.** true

PCA thường được dùng để chiếu dữ liệu nhiều chiều xuống không gian 2 chiều hoặc 3 chiều (các thành phần chính có phương sai lớn nhất) nhằm trực quan hóa dữ liệu.

#### Câu 52

**D.** all of the above

Một phương pháp Học máy tốt cần đồng thời đảm bảo khả năng mở rộng trên dữ liệu lớn (scalable), độ chính xác cao (accuracy) và tốc độ tính toán nhanh (fast).

#### Câu 53

**A.** there is no prior knowledge *(PDF gốc đánh dấu D)*

Đặc trưng cốt lõi của các mẫu chưa gán nhãn (unlabeled examples) là **không có tri thức tiên nghiệm** (no prior knowledge) về nhãn hay lớp mục tiêu của chúng, nên thuật toán phải tự khám phá cấu trúc dữ liệu. Đáp án **D** (`there is plenty of confusing knowledge`) trong PDF gốc là sai hoàn toàn về bản chất.

#### Câu 54

**B.** collinerity

Giảm chiều dữ liệu (như PCA tạo các thành phần trực giao hoặc loại bỏ đặc trưng dư thừa) giúp giảm hiện tượng đa cộng tuyến (collinearity/multicollinearity) giữa các biến đầu vào tương quan mạnh với nhau.

#### Câu 55

**A.** training data

Dữ liệu huấn luyện (training data) được dùng để xây dựng/khớp mô hình; dữ liệu kiểm định (validation data) dùng tinh chỉnh siêu tham số và dữ liệu kiểm thử (test data) dùng đánh giá độc lập cuối cùng.

#### Câu 56

**B.** unsupervised learning

Bài toán tìm kiếm cấu trúc ẩn trong dữ liệu không có nhãn (như gom cụm, giảm chiều) chính là học không giám sát (unsupervised learning).

#### Câu 57

**A.** given email labeled as spam or not spam, learn a spam filter

Chỉ phương án A có dữ liệu được gán nhãn ("spam" / "not spam") để huấn luyện bộ lọc thư rác (bài toán phân loại có giám sát). Các phương án B, C (gom cụm) và D (luật kết hợp) đều thuộc học không giám sát.

#### Câu 58

**A.** true

Giảm số chiều đặc trưng giúp giảm khối lượng tính toán và bộ nhớ, từ đó rút ngắn thời gian huấn luyện mô hình.

#### Câu 59

**A.** supervised learning

Vì các đánh giá phim đã được gán nhãn sẵn (positive, negative, neutral), việc huấn luyện mô hình phân loại đánh giá mới là bài toán học có giám sát (phân loại đa lớp).

#### Câu 60

**C.** both a and b

Một tập kiểm thử (test dataset) tốt cần vừa đủ lớn để cho kết quả đánh giá có ý nghĩa thống kê, vừa mang tính đại diện cho phân phối của toàn bộ tập dữ liệu.

#### Câu 61

**D.** all of the above

Theo hệ thống phân loại của Peter Flach, học có giám sát (các bài toán có biến mục tiêu) bao gồm phân loại (classification), hồi quy (regression) và cả khám phá nhóm con (subgroup discovery — tìm các nhóm dữ liệu có phân phối biến mục tiêu khác biệt đáng kể).

#### Câu 62

**A.** descriptive model

Các mô hình phân rã ma trận (matrix decomposition như PCA, SVD, NMF) dùng để khám phá cấu trúc tiềm ẩn của dữ liệu mà không dự đoán biến mục tiêu, nên thuộc nhóm mô hình mô tả (descriptive model).

#### Câu 63

**C.** both a and b??

Các mô hình hình học (Geometric models như k-NN, k-Means) thường sử dụng cả khoảng cách Euclid ($L_2$) và khoảng cách Manhattan ($L_1$) làm độ đo khoảng cách phổ biến.

#### Câu 64

**A.** machine learning model

Kết quả đầu ra của quá trình huấn luyện trong Học máy là mô hình học máy (machine learning model) — trùng nội dung với Câu 29.

#### Câu 65

**B.** ordinal

Điểm chữ A, B, C, D, E, F là các giá trị phân loại nhưng có thứ tự rõ ràng ($A > B > C > D > E > F$), nên thuộc kiểu đặc trưng thứ bậc (**ordinal** — cụ thể hơn nominal/categorical).

#### Câu 66

**C.** feature extraction

PCA tạo ra các đặc trưng mới bằng tổ hợp tuyến tính của các đặc trưng gốc, do đó thuộc nhóm **trích xuất đặc trưng (feature extraction)** chứ không phải chọn tập con đặc trưng gốc (feature selection).

#### Câu 67

**A.** true

Các thuật toán giảm chiều giúp loại bỏ đặc trưng dư thừa và giảm thời gian tính toán cần thiết để xây dựng mô hình (trùng nội dung với Câu 58).

#### Câu 68

**A.** removing columns which have too many missing values

Loại bỏ các cột có quá nhiều giá trị bị thiếu (ít thông tin hữu ích) là kỹ thuật giảm chiều hợp lý. Ngược lại, các cột có phương sai cao (B) hoặc xu hướng khác biệt/độc lập (C) thường chứa nhiều thông tin quan trọng không nên loại bỏ.

#### Câu 69

**C.** input attribute.

Cả học có giám sát và gom cụm không giám sát đều yêu cầu có thuộc tính đầu vào (input attribute) để biểu diễn các mẫu dữ liệu; chỉ học có giám sát mới cần thuộc tính đầu ra (output attribute).

#### Câu 70

**A.** a plane with 1 dimensional fewer than number of input attributes *(PDF gốc đánh dấu B)*

Theo định nghĩa hình học, trong không gian đầu vào $d$ chiều ($\mathbb{R}^d$), một siêu phẳng (hyperplane) là một không gian con affine có số chiều là $d - 1$, tức là **ít hơn 1 chiều** so với số thuộc tính đầu vào (ví dụ: đường thẳng 1D trong không gian 2D, mặt phẳng 2D trong không gian 3D). Đáp án **B** (`2 dimensional fewer`) trong PDF gốc là sai về mặt toán học.

---

## Đề 3 · Trắc nghiệm Machine Learning (114 câu)

> **Trích dẫn nguồn:** File lời giải [`Trắc nghiệm Machine Learning - Đáp án.md`](<Trắc nghiệm Machine Learning - Đáp án.md>) · File câu hỏi [`Trắc nghiệm Machine Learning.md`](<Trắc nghiệm Machine Learning.md>) · File gốc [`Trắc nghiệm Machine Learning.pdf`](<Trắc nghiệm Machine Learning.pdf>)

### Tra nhanh

| Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án | Câu | Đáp án |
| --- | :---: | --- | :---: | --- | :---: | --- | :---: | --- | :---: | --- | :---: |
| 1 | **B** | 21 | **A** | 41 | **C** | 61 | **A** | 81 | **A** | 101 | **B** |
| 2 | **A\*** | 22 | **A** | 42 | **C** | 62 | **C** | 82 | **C** | 102 | **B** |
| 3 | **D** | 23 | **D** | 43 | **A** | 63 | **D** | 83 | **D** | 103 | **B** |
| 4 | **D** | 24 | **A** | 44 | **A** | 64 | **C** | 84 | **B** | 104 | **B** |
| 5 | **A** | 25 | **A** | 45 | **B\*** | 65 | **A** | 85 | **D** | 105 | **B** |
| 6 | **B** | 26 | **D** | 46 | **D** | 66 | **A** | 86 | **D\*** | 106 | **B** |
| 7 | **D** | 27 | **C** | 47 | **D** | 67 | **D** | 87 | **C** | 107 | **B** |
| 8 | **A** | 28 | **D\*** | 48 | **C** | 68 | **B** | 88 | **D** | 108 | **C** |
| 9 | **D** | 29 | **A** | 49 | **D** | 69 | **A** | 89 | **C** | 109 | **D** |
| 10 | **A** | 30 | **C** | 50 | **B** | 70 | **B** | 90 | **A** | 110 | **D** |
| 11 | **C** | 31 | **B** | 51 | **C** | 71 | **D** | 91 | **C** | 111 | **A** |
| 12 | **A** | 32 | **D** | 52 | **D** | 72 | **B** | 92 | **D** | 112 | **D** |
| 13 | **C** | 33 | **B** | 53 | **C\*** | 73 | **D\*** | 93 | **B** | 113 | **C** |
| 14 | **A** | 34 | **A** | 54 | **D** | 74 | **B\*** | 94 | **B** | 114 | **C** |
| 15 | **B** | 35 | **A** | 55 | **C** | 75 | **C** | 95 | **B** | | |
| 16 | **B** | 36 | **D\*** | 56 | **C** | 76 | **A** | 96 | **B** | | |
| 17 | **B** | 37 | **B** | 57 | **C** | 77 | **C** | 97 | **D** | | |
| 18 | **C** | 38 | **B** | 58 | **C** | 78 | **A** | 98 | **C** | | |
| 19 | **D** | 39 | **D** | 59 | **C** | 79 | **C** | 99 | **D** | | |
| 20 | **D** | 40 | **A** | 60 | **C** | 80 | **D** | 100 | **A** | | |

> [!NOTE]
> **Các câu đã hiệu đính so với dấu tích trong PDF gốc (`*`):**
> - **Câu 2:** Đáp án đúng là **A** *(PDF gốc tích chọn D)*.
> - **Câu 28:** Đáp án đúng là **D** *(PDF gốc tích chọn A)*.
> - **Câu 36:** Đáp án đúng là **D** *(PDF gốc tích chọn B)*.
> - **Câu 45:** Đáp án đúng là **B** *(PDF gốc tích chọn D)*.
> - **Câu 53:** Đáp án đúng là **C** *(PDF gốc tích chọn B)*.
> - **Câu 73:** Đáp án đúng là **D** *(PDF gốc tích chọn C)*.
> - **Câu 74:** Đáp án đúng là **B** *(PDF gốc tích chọn D)*.
> - **Câu 86:** Đáp án đúng là **D** *(PDF gốc tích chọn A)*.

---

### Giải thích từng câu

#### Câu 1
**B.** linear regression and scatter plots

Biểu đồ phân tán (scatter plot) kết hợp đường hồi quy tuyến tính (linear regression) là cách trực quan nhất để thể hiện xu hướng liên hệ giữa các biến liên tục như tần suất ghé cửa hàng/kích cỡ bữa ăn và tổng mức chi tiêu.

#### Câu 2
**A.** The product would look for new patterns in spam messages. *(PDF gốc tích chọn D)*

Ưu điểm cốt lõi khi chuyển từ bộ lọc theo danh sách từ khóa cứng sang học máy là mô hình có thể tự học và phát hiện các mẫu (patterns) thư rác mới thay vì phụ thuộc vào quy tắc cố định. Việc "dùng ít từ khóa hơn nhiều" (D) không phải bản chất hay lợi thế chính của học máy trong bài toán lọc spam.

#### Câu 3
**D.** test data

Tập dữ liệu nhỏ được tách ngẫu nhiên ra ngoài tập huấn luyện để đánh giá khả năng tổng quát hóa của mô hình học có giám sát được gọi là tập kiểm thử (test data).

#### Câu 4
**D.** data

Trong lập trình truyền thống, lập trình viên đưa vào các câu lệnh/quy tắc tường minh; còn trong học máy, ta cung cấp dữ liệu (data) để thuật toán tự học ra quy luật từ dữ liệu đó.

#### Câu 5
**A.** It was consistently wrong.

Độ chệch cao (high bias) nghĩa là dự đoán sai lệch hệ thống xa giá trị thật, còn phương sai thấp (low variance) nghĩa là các dự đoán chụm lại ổn định quanh cùng một vùng — tức mô hình dự đoán sai một cách nhất quán.

#### Câu 6
**B.** Use unsupervised learning have the machine look for anomalies in a massive weather database.

Khi cần tìm các mẫu ẩn hoặc bất thường chưa từng biết trước trong kho dữ liệu thời tiết khổng lồ mà con người khó nhận ra, học không giám sát (unsupervised learning) để phát hiện bất thường/cấu trúc ẩn là bước khởi đầu phù hợp nhất.

#### Câu 7
**D.** stacking

Stacking là kỹ thuật học kết hợp (ensemble) trong đó đầu ra dự đoán của một mô hình (Naive Bayes) được dùng làm đầu vào cho mô hình tiếp theo (KNN) nhằm cải thiện độ chính xác.

#### Câu 8
**A.** Regression analysis

Phân tích hồi quy (regression analysis) nghiên cứu mối quan hệ giữa các biến dự báo/độc lập (predictors) và biến kết quả/phụ thuộc (outcome).

#### Câu 9
**D.** a product recommendation system

Hệ thống gợi ý sản phẩm (product recommendation system) sử dụng thuật toán học máy học từ hành vi người dùng để đề xuất sản phẩm phù hợp, trong khi nhập liệu hay kho dữ liệu chỉ là hạ tầng lưu trữ/quản lý dữ liệu.

#### Câu 10
**A.** a decision tree

Hình minh họa ở trang 3 biểu diễn các nút rẽ nhánh theo điều kiện (`SKY` → `SUNNY`/`OVERCAST`/`RAIN` → độ ẩm/gió) dẫn tới kết quả `Yes`/`No`, đây chính là cấu trúc của cây quyết định (decision tree).

#### Câu 11
**C.** The algorithms would help your organization see patterns of the data.

Học máy đặc biệt phù hợp với lượng dữ liệu tiêu thụ điện thời gian thực khổng lồ từ hàng trăm nghìn công tơ vì nó giúp phát hiện các mẫu hình (patterns) tiêu thụ, bất thường hoặc xu hướng phục vụ dự báo và vận hành.

#### Câu 12
**A.** regression

Để dự đoán một giá trị định lượng liên tục (quantity value), ta sử dụng bài toán hồi quy (regression), khác với phân loại (classification) dùng cho nhãn rời rạc.

#### Câu 13
**C.** It naively assumes that the predictors are independent from one another.

Naive Bayes được gọi là "ngây thơ" (naive) vì thuật toán giả định các đặc trưng/biến dự báo độc lập có điều kiện với nhau khi biết lớp đầu ra — một giả định đơn giản hóa mạnh so với thực tế.

#### Câu 14
**A.** It is a linear regression chart.

Biểu đồ ở trang 4 vẽ các điểm dữ liệu giữa nhiệt độ và doanh số kem cùng một đường xu hướng thẳng (trendline) xấp xỉ mối quan hệ tuyến tính giữa hai biến — đây là biểu đồ hồi quy tuyến tính.

#### Câu 15
**B.** Machine learning is a type of artificial intelligence that relies on learning through data.

Học máy (Machine Learning) là một nhánh con của Trí tuệ nhân tạo (Artificial Intelligence), tập trung vào việc cho máy tính học quy luật từ dữ liệu thay vì lập trình cứng.

#### Câu 16
**B.** The algorithms are better at seeing patterns in the data.

Thuật toán học máy đưa ra dự đoán chính xác hơn nhờ khả năng nhận diện và khai thác các mẫu phức tạp trong dữ liệu tốt hơn so với các quy tắc thủ công.

#### Câu 17
**B.** Use machine learning to better predict risk.

Cốt lõi kinh doanh của công ty bảo hiểm là định giá và quản trị rủi ro, nên việc ứng dụng học máy để dự báo rủi ro chính xác hơn sẽ mang lại giá trị lớn nhất.

#### Câu 18
**C.** Supervised Learning

Trong sơ đồ ở trang 5, nhánh chứa `Classification` (Decision Trees, Naive Bayes, KNN) và `Regression` (Linear Regression) đối xứng với `Unsupervised Learning` chính là học có giám sát (`Supervised Learning`).

#### Câu 19
**D.** You will almost certainly overfit the model.

Nếu dùng chung một tập dữ liệu để vừa huấn luyện vừa kiểm thử, mô hình chỉ cần học thuộc dữ liệu huấn luyện là đạt điểm rất cao (overfitting) mà không phát hiện được khả năng tổng quát hóa kém trên dữ liệu mới.

#### Câu 20
**D.** All human-created data is biased, and data scientists need to account for that.

Bản thân toán học của thuật toán không tự sinh thiên kiến, nhưng dữ liệu lịch sử do con người tạo ra luôn tiềm ẩn thiên kiến (bias); nhà khoa học dữ liệu cần chủ động kiểm tra và xử lý thiên kiến này.

#### Câu 21
**A.** The predictions of one model become the inputs another.

Stacking (stacked generalization) là kỹ thuật kết hợp nhiều mô hình bằng cách lấy kết quả dự đoán của các mô hình cấp dưới làm đầu vào cho một mô hình khác (meta-model).

#### Câu 22
**A.** training data

Tập hơn 100.000 ảnh mèo được thu thập để dạy hệ thống học có giám sát nhận diện mèo gọi là dữ liệu huấn luyện (training data).

#### Câu 23
**D.** K-means clustering

Thuật toán phân cụm (clustering) dựa trên các tâm cụm (centroid) để gom nhóm các ảnh chó tương tự nhau chính là K-means clustering.

#### Câu 24
**A.** Include training email data from all employees.

Đưa dữ liệu email của toàn bộ nhân viên vào tập huấn luyện giúp tránh thiên kiến lấy mẫu (sampling bias), đảm bảo mô hình gợi ý văn bản hoạt động tốt cho mọi đối tượng trong công ty.

#### Câu 25
**A.** unsupervised machine learning

Việc tự động gom nhóm (tạo cụm) những người có mối liên hệ nghề nghiệp tương đồng mà không có nhãn lớp định sẵn thuộc về học không giám sát (unsupervised machine learning).

#### Câu 26
**D.** a K-means cluster

Hình ở trang 7 hiển thị các điểm dữ liệu trong không gian 2D được phân về các tâm cụm `C1`, `C2`, `C3` dựa theo khoảng cách — minh họa điển hình của phân cụm K-means.

#### Câu 27
**C.** bagged trees

Random Forest (Rừng ngẫu nhiên) là phiên bản cải tiến của Bagged Trees (Bootstrap Aggregating cây quyết định) bằng cách bổ sung chọn ngẫu nhiên tập con đặc trưng tại mỗi lần chia nút nhằm giảm tương quan giữa các cây.

#### Câu 28
**D.** unsupervised learning *(PDF gốc tích chọn A)*

Bản đồ tự tổ chức (Self-Organizing Maps – SOM, hay mạng Kohonen) là một dạng mạng nơ-ron chuyên biệt cho **học không giám sát** (unsupervised learning), dùng để phân cụm và giảm chiều dữ liệu bảo toàn cấu trúc tô-pô mà không cần nhãn.

#### Câu 29
**A.** In K-means clustering, the initial centroids are sometimes randomly selected.

Trong K-means, các tâm cụm ban đầu thường được khởi tạo ngẫu nhiên (hoặc bằng K-means++). K-means là học không giám sát, số cụm $K$ do người dùng chọn/tinh chỉnh và tâm cụm nằm ở trung tâm các điểm trong cụm.

#### Câu 30
**C.** reinforcement learning

Hệ thống tương tác với môi trường và học cách tối ưu hành động dựa trên phần thưởng (rewards) và sai số/hình phạt là đặc trưng của học tăng cường (reinforcement learning).

#### Câu 31
**B.** logistic regression

Khi suy luận (scoring/deployment) cho một mẫu mới, hồi quy logistic chỉ cần tính một tích vô hướng và hàm sigmoid với độ phức tạp $O(d)$, nhanh hơn rất nhiều so với KNN (phải tính khoảng cách đến toàn bộ tập huấn luyện), Random Forest hay mạng nơ-ron sâu.

#### Câu 32
**D.** Higher K values lower the variance but increase the bias.

Trong KNN, tăng giá trị $K$ (ví dụ $K = 25$) làm biên quyết định mượt hơn và ít nhạy cảm với nhiễu nên giảm phương sai (variance), nhưng đồng thời làm mô hình đơn giản hóa quá mức và tăng độ chệch (bias).

#### Câu 33
**B.** unsupervised learning

Phát hiện cấu trúc ẩn từ dữ liệu không có nhãn (unlabeled data) chính là định nghĩa của học không giám sát (unsupervised learning).

#### Câu 34
**A.** It uses unsupervised learning to cluster together transactions and unsupervised learning to classify the customers.

Hệ thống gom nhóm các giao dịch/mua sắm tương tự bằng học không giám sát (clustering) rồi phân loại khách hàng theo mức độ trung thành. *(Lưu ý: cụm từ `unsupervised learning` thứ hai trong đáp án A là lỗi đánh máy của đề gốc PDF; về mặt học thuật bước phân loại khách hàng theo nhãn có sẵn thuộc về `supervised learning`, tuy nhiên A vẫn là phương án duy nhất phù hợp trong 4 lựa chọn vì B, C, D đều sai rõ ràng.)*

#### Câu 35
**A.** high variance and low bias

Với KNN khi $K = 1$, mô hình bám sát từng điểm huấn luyện (lỗi huấn luyện bằng 0 → độ chệch thấp / low bias) nhưng cực kỳ nhạy với nhiễu và biến động dữ liệu (phương sai cao / high variance, dễ overfitting).

#### Câu 36
**D.** No, data model bias and variance involve supervised learning. *(PDF gốc tích chọn B)*

Khái niệm phân tích độ chệch – phương sai (bias-variance trade-off) được định nghĩa dựa trên sai số giữa giá trị dự đoán và nhãn mục tiêu thực tế $y$, do đó thuộc phạm trù của **học có giám sát** (supervised learning), không phải học không giám sát (vốn không có nhãn đích).

#### Câu 37
**B.** Logistic regression

Hồi quy logistic (Logistic regression) được thiết kế chuyên biệt cho bài toán phân loại nhị phân (binary classification) bằng cách ánh xạ đầu ra thành xác suất thuộc lớp qua hàm sigmoid.

#### Câu 38
**B.** data

Khác với lập trình truyền thống yêu cầu viết lệnh tường minh, trong học máy lập trình viên cung cấp dữ liệu (data) để hệ thống học ra mô hình.

#### Câu 39
**D.** If the data is low quality, you will get inaccurate results.

Theo nguyên lý "garbage in, garbage out", nếu dữ liệu đầu vào có chất lượng kém (nhiễu, sai lệch, thiếu sót), mô hình học máy sẽ cho kết quả dự đoán thiếu chính xác.

#### Câu 40
**A.** share common characteristics

Thuật toán KNN dựa trên giả định rằng các điểm dữ liệu nằm càng gần nhau trong không gian đặc trưng thì càng có nhiều đặc điểm chung (và nhiều khả năng cùng nhãn).

#### Câu 41
**C.** supervised machine learning

Ứng dụng "Not Hot Dog" phân loại ảnh thành hai lớp (hot dog / not hot dog) dựa trên hàng trăm nghìn ảnh có nhãn đã tải lên, đây là bài toán học có giám sát (supervised machine learning).

#### Câu 42
**C.** The algorithms will cluster together drugs that have similar traits.

Học không giám sát giúp tự động phân cụm các hợp chất/loại thuốc có đặc tính tương đồng nhau, hỗ trợ khám phá tri thức mới mà không cần gán nhãn trước.

#### Câu 43
**A.** The system went from supervised learning to reinforcement learning.

Phiên bản đầu (AlphaGo) học bắt chước từ hàng trăm nghìn giờ ván đấu có nhãn nước đi của con người (học có giám sát), còn phiên bản sau tự đấu với chính mình và tối ưu theo phần thưởng thắng/thua (học tăng cường).

#### Câu 44
**A.** It could better protect against undiscovered threats.

So với cơ chế so khớp chữ ký truyền thống chỉ chặn được mối đe dọa đã biết, học máy có thể phát hiện hành vi bất thường và bảo vệ tốt hơn trước các mối đe dọa chưa từng xuất hiện (zero-day / undiscovered threats).

#### Câu 45
**B.** Use unsupervised machine learning to cluster together people based on patterns the machine discovers. *(PDF gốc tích chọn D)*

Dữ liệu thu thập từ đồng hồ thông minh chỉ gồm thân nhiệt chưa được gán nhãn bệnh/không bệnh; việc phân loại đơn thuần theo ngưỡng nhiệt độ không cần tới học có giám sát, trong khi học không giám sát (phân cụm) giúp phát hiện các mẫu hình và cụm lây lan cộng đồng ẩn trong dữ liệu lớn.

#### Câu 46
**D.** algorithms

Nhiều bước tiến đột phá trong học máy bắt nguồn từ sự cải tiến của các thuật toán (algorithms), chẳng hạn như các kiến trúc mạng sâu và phương pháp tối ưu mới.

#### Câu 47
**D.** k-nearest neighbour

Hình ở trang 11 là sơ đồ kinh điển minh họa KNN: tùy theo bán kính lân cận ($K = 3$ trong vòng tròn nét liền hay $K = 5$ trong vòng tròn nét đứt), điểm `?` sẽ được gán nhãn theo đa số các điểm lân cận gần nhất.

#### Câu 48
**C.** independent

Naive Bayes xét từng biến dự báo như một biến độc lập (independent) với các biến khác và tính xác suất điểm dữ liệu thuộc về mỗi lớp theo định lý Bayes.

#### Câu 49
**D.** ensemble modeling

Chạy đồng thời nhiều mô hình khác nhau (Decision Tree, Naive Bayes, KNN) trên cùng tập huấn luyện rồi lấy trung bình/tổng hợp kết quả chính là kỹ thuật học kết hợp (ensemble modeling).

#### Câu 50
**B.** training set

Tập 100.000 tin nhắn đã được gán nhãn spam / không spam dùng để huấn luyện mô hình học có giám sát được gọi là tập huấn luyện (training set).

#### Câu 51
**C.** You are underfitting the model to the data

Mô hình chỉ sử dụng 5 đặc trưng quá thô sơ để nhận diện khuôn mặt nên không đủ năng lực phân biệt, dẫn đến khớp nhầm hàng chục nghìn ảnh không liên quan — đây là hiện tượng dưới khớp (underfitting).

#### Câu 52
**D.** a supervised machine learning system that classifies applicants into existing groups.

Vì các nhóm ứng viên đã được định nghĩa rõ ràng từ trước (well-defined groups), bài toán này phù hợp nhất với hệ thống phân loại học có giám sát.

#### Câu 53
**C.** You split it into a training set and test set. *(PDF gốc tích chọn B)*

Trong quy trình học máy tiêu chuẩn, khi có tập dữ liệu mẫu (dù là 1 TB), bước cơ bản là chia thành tập huấn luyện (training set) và tập kiểm thử (test set) (cùng tập validation nếu cần) để xây dựng và đánh giá mô hình khách quan.

#### Câu 54
**D.** reinforcement learning

Thuật toán xây dựng đối thủ AI trong trò chơi dựa trên cơ chế phần thưởng (rewards) để cải thiện dần chất lượng hành động là học tăng cường (reinforcement learning).

#### Câu 55
**C.** Both A and B

Khi mô hình được huấn luyện trên toàn bộ dữ liệu trong một lần/lô duy nhất (không cập nhật tăng dần trực tuyến), phương pháp này được gọi là học theo lô (Batch learning) hay học ngoại tuyến (Offline learning).

#### Câu 56
**C.** PCA

PCA (Principal Component Analysis) là thuật toán giảm chiều dữ liệu thuộc học không giám sát, còn Decision Tree, Linear Regression và Naive Bayes đều là học có giám sát.

#### Câu 57
**C.** Density-based clustering

Phân cụm dựa trên mật độ (như DBSCAN) có khả năng tìm ra các cụm không gian với hình dạng và kích thước đa dạng bất kỳ, khắc phục hạn chế cụm hình cầu đồng đều của K-means.

#### Câu 58
**C.** The cross-entropy function.

Hàm mất mát cross-entropy (log loss) là hàm lồi đối với hồi quy logistic, tương ứng với ước lượng hợp lý cực đại (MLE) và giúp tối ưu bằng gradient descent hội tụ hiệu quả về cực tiểu toàn cục.

#### Câu 59
**C.** Lower

Ước lượng hậu nghiệm cực đại (MAP) đưa thêm phân phối tiên nghiệm (tương đương chính quy hóa / regularization) giúp ràng buộc tham số, nhờ đó có phương sai (variance) thấp hơn so với ước lượng hợp lý cực đại (MLE).

#### Câu 60
**C.** underfitting

Underfitting (dưới khớp) chỉ tình trạng mô hình quá đơn giản nên vừa không khớp tốt dữ liệu huấn luyện vừa không tổng quát hóa được sang dữ liệu mới.

#### Câu 61
**A.** This is a multiclass classification challenge.

Hình ở trang 14 phân tách dữ liệu đầu vào thành 3 lớp riêng biệt (vuông, tam giác, tròn — nhiều hơn 2 lớp), vì vậy đây là bài toán phân loại đa lớp (multiclass classification).

#### Câu 62
**C.** There is not a lot of variance but there is a high bias.

Mô hình bị underfitting đặc trưng bởi độ chệch cao (high bias — dự đoán kém ngay trên tập huấn luyện) và phương sai thấp (low variance — ít biến động khi đổi tập dữ liệu).

#### Câu 63
**D.** Include Asian faces in your training data and retrain your model.

Mô hình nhận diện kém biểu cảm của người dùng châu Á do thiếu đại diện nhóm này trong tập huấn luyện; giải pháp đúng là bổ sung ảnh khuôn mặt người châu Á vào tập huấn luyện (training data) rồi huấn luyện lại.

#### Câu 64
**C.** You are overfitting the model to the data.

Sử dụng quá nhiều biến dự báo (hơn 500 đặc trưng) khiến mô hình quá phức tạp và áp đặt tiêu chuẩn khớp quá khắt khe (overfitting), dẫn đến rất ít cặp đôi thỏa mãn điều kiện ghép cặp.

#### Câu 65
**A.** What kernels extract

Trong mạng nơ-ron tích chập (CNN), các hình ảnh trực quan hóa bộ lọc (kernel visualizations) thường cho thấy những mẫu/đặc trưng mà bộ lọc đó trích xuất và phản ứng mạnh nhất, thay vì chỉ là ma trận trọng số thô kích thước nhỏ.

#### Câu 66
**A.** 76%

Áp dụng hàm Softmax với đầu vào $(10, 8, 3)$:

$$
\sigma(10) - \sigma(8) = \frac{e^{10} - e^{8}}{e^{10} + e^{8} + e^{3}} \approx \frac{22026.47 - 2980.96}{25027.51} \approx 0.761 \approx 76\%.
$$

#### Câu 67
**D.** Imputation

Imputation (điền khuyết dữ liệu) là kỹ thuật chuyên dụng để xử lý tập dữ liệu có nhiều giá trị bị thiếu (missing values) bằng cách ước lượng và thay thế giá trị thiếu một cách hợp lý thay vì xóa bỏ hàng loạt mẫu.

#### Câu 68
**B.** PCA

PCA (Phân tích thành phần chính) vừa là một kỹ thuật học không giám sát vừa là phương pháp giảm chiều dữ liệu tuyến tính phổ biến nhất (trong khi SVM và LDA là học có giám sát).

#### Câu 69
**A.** Capturing complex non-linear patterns

Lý do cốt lõi cần hàm kích hoạt (activation function) phi tuyến trong mạng nơ-ron nhân tạo là để mô hình học được các mẫu phi tuyến phức tạp; nếu không có hàm kích hoạt phi tuyến, nhiều tầng tuyến tính xếp chồng vẫn chỉ tương đương một phép biến đổi tuyến tính duy nhất.

#### Câu 70
**B.** Binary Crossentropy

Trong các hàm mất mát được liệt kê, Binary Crossentropy phù hợp nhất cho bài toán học có giám sát với biến mục tiêu rời rạc/phân loại (categorical/discrete), còn MSE và L2 loss dùng cho bài toán hồi quy liên tục.

#### Câu 71
**D.** 4

Khi kích thước tập huấn luyện $m$ tăng (hình trang 16): lỗi huấn luyện (`Training error`, đường xanh dương) tăng từ 0 tiệm cận lên mức lỗi tối ưu; lỗi kiểm định (`Validation error`, đường đỏ) giảm dần từ cao xuống gần mức lỗi tối ưu (`Optimal error`, đường nét đứt xanh lá).

#### Câu 72
**B.** predictors

Trong ngữ cảnh bài toán dự đoán việc đi biển (liên hệ Câu 10), các yếu tố thời tiết đầu vào dùng để đưa ra dự đoán được gọi là biến dự báo (`predictors`).

#### Câu 73
**D.** Hire people to manually label the images *(PDF gốc tích chọn C)*

Khi chưa có tập dữ liệu có nhãn để huấn luyện mô hình, không thể tự dùng thuật toán học có giám sát như Naive Bayes để sinh nhãn chính xác cho hàng nghìn ảnh thô; cách làm chuẩn xác và nhanh chóng trong thực tế là thuê đội ngũ/dịch vụ gán nhãn thủ công (crowdsourcing / human annotators).

#### Câu 74
**B.** high bias, low variance *(PDF gốc tích chọn D)*

Quan sát biểu đồ trang 17, dữ liệu thực tế có xu hướng giảm mạnh theo `weight`, nhưng đường hồi quy (fit line) lại chỉ là một đường thẳng nằm ngang cố định ở `mpg ≈ 22.3` (không học được độ dốc). Đây là biểu hiện rõ rệt của underfitting: độ chệch cao (**high bias**) và phương sai thấp (**low variance**).

#### Câu 75
**C.** Tensowflow Lite

TensorFlow Lite (ghi sai chính tả thành `Tensowflow Lite` trong đề gốc) là phiên bản gọn nhẹ của TensorFlow được tối ưu hóa riêng để triển khai mạng nơ-ron trên thiết bị di động và thiết bị nhúng.

#### Câu 76
**A.** a spreadsheet

Bảng tính (spreadsheet) là ví dụ điển hình của dữ liệu có cấu trúc với các cột và tiêu đề/nhãn rõ ràng, trong khi thư thoại, tập ảnh thô hay tệp âm thanh đều là dữ liệu phi cấu trúc chưa gắn nhãn chi tiết.

#### Câu 77
**C.** power

Trong thống kê, lực kiểm định (statistical power, ký hiệu $1 - \beta$) là xác suất một kiểm định giả thuyết phát hiện được hiệu ứng (bác bỏ $H_0$) khi hiệu ứng đó thực sự tồn tại.

#### Câu 78
**A.** naive Bayes classifier

Bộ phân loại tính toán và kết hợp các xác suất có điều kiện của từng từ xuất hiện trong văn bản (như `flour`, `sugar`) để suy ra xác suất bài viết là công thức nấu ăn chính là Naive Bayes classifier.

#### Câu 79
**C.** when the learning happens continuously

Học lười (lazy learning, ví dụ KNN) không nén dữ liệu thành một mô hình tổng quát ngay trong một bước huấn luyện lớn ban đầu (phương án D là eager learning), mà lưu dữ liệu và thực hiện tính toán/học liên tục mỗi khi cần dự đoán mẫu mới.

#### Câu 80
**D.** a type of reinforcement learning that focuses on rewards

Q-learning là thuật toán học tăng cường không mô hình (model-free reinforcement learning) học hàm giá trị hành động $Q(s, a)$ nhằm tối đa hóa tổng phần thưởng (rewards) kỳ vọng theo phương trình Bellman.

#### Câu 81
**A.** They would be grouped tightly together in the predicted outcome.

Độ chệch thấp (low bias) nghĩa là các điểm nằm đúng tâm mục tiêu dự đoán, và phương sai thấp (low variance) nghĩa là các điểm tập trung dày đặc, sát nhau quanh tâm đó.

#### Câu 82
**C.** supervised learning

Sử dụng các ví dụ đã gán nhãn để dự đoán, so sánh kết quả dự đoán với nhãn thực tế rồi hiệu chỉnh mô hình là quy trình cốt lõi của học có giám sát (supervised learning).

#### Câu 83
**D.** reinforcement learning

Máy tính tự học chơi cờ bằng cách tự đấu với chính mình và cải thiện chiến lược qua kết quả thắng/thua (tín hiệu thưởng/phạt) là học tăng cường (reinforcement learning).

#### Câu 84
**B.** naive Bayes

Naive Bayes tính xác suất có điều kiện của từng đặc trưng theo lớp (class predictor probability) để xác định xác suất hậu nghiệm của từng lớp đầu ra.

#### Câu 85
**D.** Add more predictors

Bổ sung thêm các đặc trưng/biến dự báo (predictors) có ý nghĩa giúp tăng độ phức tạp và năng lực biểu diễn của mô hình, là một trong những cách hiệu quả nhất để khắc phục underfitting.

#### Câu 86
**D.** Encourage the team to ask more interesting questions. *(PDF gốc tích chọn A)*

Báo cáo khoa học dữ liệu nhàm chán hoặc quá hiển nhiên thường xuất phát từ việc đặt ra các câu hỏi nghiên cứu đơn điệu, thiếu chiều sâu chứ không phải do mô hình bị underfitting (underfitting gây sai số dự đoán cao). Khuyến khích nhóm đặt những câu hỏi thú vị và sắc bén hơn mới là cách cải thiện đúng trọng tâm.

#### Câu 87
**C.** Structured data has clearly defined data types.

Dữ liệu có cấu trúc (structured data) được tổ chức theo lược đồ chặt chẽ với các kiểu dữ liệu định nghĩa rõ ràng (như bảng cơ sở dữ liệu quan hệ), khác với dữ liệu phi cấu trúc (ảnh, âm thanh, văn bản tự do).

#### Câu 88
**D.** Use supervised machine learning to classify photographs based on a predetermined training set.

Vì mục tiêu là phát hiện người sử dụng các công cụ cụ thể đã xác định trước, bước khởi đầu hợp lý nhất là dùng học có giám sát để phân loại ảnh dựa trên tập dữ liệu huấn luyện đã gắn nhãn sẵn.

#### Câu 89
**C.** bias-variance trade-off

Sự đánh đổi giữa giảm underfitting (độ chệch cao) và tránh overfitting (phương sai cao) để tối ưu hóa lỗi tổng quát hóa gọi là đánh đổi độ chệch – phương sai (bias-variance trade-off).

#### Câu 90
**A.** the probability that doing one thing has an impact on another thing

Xác suất có điều kiện $P(A \mid B)$ đo lường xác suất xảy ra một sự kiện khi biết một sự kiện khác đã xảy ra (mức độ ảnh hưởng/liên hệ của sự kiện này lên xác suất của sự kiện kia).

#### Câu 91
**C.** unsupervised

K-means là thuật toán phân cụm thuộc nhóm học không giám sát (unsupervised learning) vì không sử dụng nhãn đầu ra trong quá trình học.

#### Câu 92
**D.** when you use several ensembles of machine learning algorithms

Mô hình kết hợp (ensemble modeling) là kỹ thuật kết hợp nhiều mô hình/thuật toán học máy lại với nhau để đưa ra dự đoán chính xác và ổn định hơn từng mô hình riêng lẻ.

#### Câu 93
**B.** Bias is the gap between your predicted value and the outcome.

Độ chệch (bias) đo khoảng cách/sai lệch hệ thống giữa giá trị dự đoán trung bình của mô hình và giá trị kết quả thực tế (outcome); còn mức độ phân tán của các dự đoán (A) là phương sai (variance).

#### Câu 94
**B.** predicting a risk score

Dự báo điểm rủi ro (risk score) từ dữ liệu lịch sử có nhãn là bài toán điển hình của học có giám sát; làm sạch dữ liệu, khai thuế hay gộp bảng tính không phải bài toán học có giám sát.

#### Câu 95
**B.** for supervised machine learning binary classification challenges

Trong các lựa chọn, cây quyết định là mô hình học có giám sát thường được dùng cho các bài toán phân loại (như phân loại nhị phân), không dùng để gom cụm không giám sát hay tìm hàm $Q$ trong Q-learning.

#### Câu 96
**B.** it might be unethical for the business to identify people without their consent

Thách thức lớn nhất khi triển khai nhận diện khuôn mặt khách hàng tại trung tâm thương mại là vấn đề đạo đức và quyền riêng tư khi thu thập, định danh con người mà không có sự đồng ý của họ.

#### Câu 97
**D.** K- means

Trong bốn thuật toán, chỉ có K-means là học không giám sát; Random forest, KNN và SVM đều là các thuật toán học có giám sát.

#### Câu 98
**C.** Decrease variance

Lấy trung bình đầu ra của nhiều cây quyết định (như trong Bagging/Random Forest) giúp giảm phương sai (variance) của dự đoán theo công thức $\operatorname{Var}(\bar{X}) = \frac{\operatorname{Var}(X)}{N}$ (khi các cây độc lập), từ đó giảm overfitting.

#### Câu 99
**D.** No, because each update passes through the entire dataset anyway and the order doesn't matter.

Trong Full Batch Gradient Descent, mỗi bước cập nhật tính tổng (trung bình) gradient trên toàn bộ tập huấn luyện; vì phép cộng có tính giao hoán nên thứ tự mẫu dữ liệu không làm thay đổi giá trị gradient và không cần xáo trộn (shuffle).

#### Câu 100
**A.** You should also correct the incorrectly labeled data in the test set, so that the dev and test sets still come from the same distribution.

Theo nguyên tắc thiết kế tập dữ liệu học máy (Andrew Ng), tập dev và tập test bắt buộc phải đến từ cùng một phân phối để kết quả đánh giá trên dev phản ánh đúng hiệu năng trên test; do đó khi sửa nhãn sai ở dev thì cần sửa tương tự ở test (không nhất thiết phải sửa toàn bộ tập train rất lớn).

#### Câu 101
**B.** L = - y log y^ - (1−y) log (1− y^)

Hàm mất mát chuẩn cần cực tiểu hóa cho bài toán phân loại nhị phân là Binary Cross-Entropy (Log Loss): $L = -y\log\hat{y} - (1-y)\log(1-\hat{y})$ (có dấu trừ phía trước để giá trị mất mát dương và giảm về 0 khi dự đoán đúng).

#### Câu 102
**B.** binary classification

Bài toán có thể giải bằng cách dùng phân loại nhị phân (binary classification) để xác định mỗi bức ảnh có phải là ảnh tự chụp chân dung (selfie) hay không, sau đó thống kê ra top 100 người đăng nhiều nhất.

#### Câu 103
**B.** creating new variables by combining and modifying the original variables

Kỹ thuật đặc trưng (feature engineering) là quá trình tạo ra các biến/đặc trưng mới giàu thông tin hơn bằng cách biến đổi, trích xuất hoặc kết hợp các biến gốc trong dữ liệu.

#### Câu 104
**B.** the derivative of f of x

Trong giải tích, ký hiệu $\frac{df}{dx}$ biểu thị đạo hàm của hàm số $f(x)$ theo biến $x$.

#### Câu 105
**B.** one that has a high degree of accuracy and is able to accurately predict results

Một mô hình được thiết kế/khớp tốt (well-fitted) là mô hình cân bằng tốt giữa bias và variance, đạt độ chính xác cao và dự đoán tin cậy trên cả dữ liệu mới chưa gặp.

#### Câu 106
**B.** Item

Lọc cộng tác dựa trên mục hàng (Item-based collaborative filtering) gợi ý cho người dùng những sản phẩm tương đồng với các sản phẩm mà họ đã từng mua hoặc đánh giá cao.

#### Câu 107
**B.** iterative, KNN

Hai kỹ thuật điền khuyết đa biến (multivariate imputation) phổ biến — cũng là hai lớp chuẩn trong `scikit-learn` — là `IterativeImputer` (điền khuyết lặp) và `KNNImputer` (điền khuyết theo láng giềng gần nhất).

#### Câu 108
**C.** fit

Trong thư viện Keras, phương thức `model.fit()` được dùng để huấn luyện mô hình (`compile` cấu hình hàm mất mát/bộ tối ưu, `predict` suy luận, `get_weights` lấy trọng số).

#### Câu 109
**D.** making the decision boundaries more regular

Mục tiêu của chính quy hóa (regularization) trong KNN (thực hiện bằng cách tăng $K$) là làm mượt và đều đặn hóa biên quyết định (decision boundaries), hạn chế bám theo nhiễu và giảm overfitting.

#### Câu 110
**D.** random

Nếu không tồn tại xu hướng hay mối tương quan nào giữa hai biến $x$ và $y$, mối liên hệ giữa chúng được xem là ngẫu nhiên (`random`).

#### Câu 111
**A.** data

Chất lượng dữ liệu là nền tảng quan trọng nhất quyết định thành công của mọi dự án học máy; trước khi chọn thuật toán hay phần cứng, cần đảm bảo có dữ liệu chất lượng tốt.

#### Câu 112
**D.** If the system uses internal data, then it may amplify any existing bias in hiring.

Vì phòng kỹ thuật vốn đã thiếu đa dạng về chủng tộc và giới tính, dữ liệu tuyển dụng nội bộ trong quá khứ chứa sẵn thiên kiến; huấn luyện mô hình trên dữ liệu đó sẽ tái tạo và khuếch đại thiên kiến sẵn có.

#### Câu 113
**C.** reinforcement learning.

Hệ thống DeepMind học chơi game Pong qua chuỗi phần thưởng (được thưởng khi đỡ bóng thành công hoặc đối thủ đánh trượt) là ví dụ kinh điển của học tăng cường (reinforcement learning).

#### Câu 114
**C.** It might be unethical for the business to identify people without their consent.

Tương tự Câu 96, rào cản cốt lõi khi dùng nhận diện khuôn mặt khách hàng tại các trung tâm thương mại là vấn đề đạo đức, quyền riêng tư và sự đồng thuận (consent) của người bị nhận diện.
