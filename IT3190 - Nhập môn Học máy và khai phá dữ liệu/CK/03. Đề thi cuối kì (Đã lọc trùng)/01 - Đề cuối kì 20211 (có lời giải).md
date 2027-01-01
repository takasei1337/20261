# Đề cuối kì 20211

**IT3190 · Nhập môn Học máy và khai phá dữ liệu**  
44 câu · [Mở đáp án](<01 - Đề cuối kì 20211 (có lời giải) - Đáp án.md>) · [PDF gốc](<01 - Đề cuối kì 20211 (có lời giải).pdf>)

> *Lưu ý: Bản PDF gốc chụp từ Moodle bắt đầu từ Question 2 đến Question 45 (thiếu Question 1), tổng cộng 44 câu, được đánh số lại tuần tự từ Câu 1 đến Câu 44.*

---

## Câu 1

Cho tập dữ liệu gồm các điểm dữ liệu sau: $A = (0; 2)$, $B = (0; 1)$ và $C = (1; 0)$. Thuật toán K-means (với khoảng cách Euclid) với 2 cụm và tâm cụm được khởi tạo tại $A$ và $B$. Khi hội tụ, tâm cụm sẽ là

- **A.** $A$ và $C$
- **B.** $A$ và trung điểm $BC$
- **C.** $C$ và trung điểm $AB$
- **D.** $A$ và $B$

## Câu 2

Trong mạng nơ-ron, đâu là lợi ích của hàm kích hoạt ReLU so với hàm kích hoạt Sigmoid?

- **A.** ReLUs chấp nhận tính toán lan truyền ngược gradient nhanh hơn
- **B.** ReLUs có thể sử dụng cho tầng đầu ra, trong khi hàm sigmoid thì không thể
- **C.** ReLUs chấp nhận mô hình học một đường quyết định phi tuyến

## Câu 3

Cây quyết định ...

- **A.** không phải là phương pháp học có giám sát và cũng không phải là phương pháp học không giám sát
- **B.** là một phương pháp học có giám sát và cũng là một phương pháp học không giám sát
- **C.** là một phương pháp học có giám sát
- **D.** là một phương pháp học không giám sát

## Câu 4

Một biến quan sát được có thể biểu diễn

- **A.** bất kể thứ gì
- **B.** một sự kiện mà không thể quan sát được
- **C.** một sự kiện mà có thể quan sát được hoặc không
- **D.** một sự kiện mà có thể quan sát được trong thực tế

## Câu 5

Hàm đánh giá nào để chọn thuộc tính kiểm tra là phù hợp nhất đối với các biến (thuộc tính) kiểu định danh có nhiều giá trị?

- **A.** Entropy
- **B.** Gain Ratio
- **C.** Information Gain

## Câu 6

Cho trước tập dữ liệu không có nhãn gồm $N$ điểm dữ liệu: $\lbrace \mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_N \rbrace$. Chúng ta chạy K-means với 50 lần khởi tạo ngẫu nhiên tâm cụm khác nhau (luôn với cùng số lượng tâm cụm $K$) và thu được 50 bộ tâm cụm khác nhau. Đâu là cách được gợi ý cho việc chọn 1 kết quả từ 50 kết quả trên để sử dụng?

- **A.** Chỉ có cách duy nhất để chọn là yêu cầu dữ liệu phải có nhãn $y_i$
- **B.** Chọn kết quả mà $\frac{1}{N} \sum_{i=1}^N \lVert \mathbf{x}_i - \mathbf{m}_{z_i} \rVert^2$ đạt giá trị nhỏ nhất trong 50 lần, với $\mathbf{m}_{z_i}$ là tâm cụm mà $\mathbf{x}_i$ được gán vào.
- **C.** Luôn chọn lần cuối cùng (thứ 50), vì lần này có khả năng đã hội tụ thành một giải pháp tốt

## Câu 7

Hãy chọn phát biểu đúng về Quá khớp (Overfitting)

- **A.** Một hàm được gọi là bị quá khớp so với hàm khác nếu nó xấp xỉ kém chính xác hơn trên tập dữ liệu huấn luyện, nhưng chính xác hơn khi phán đoán các dữ liệu trong tương lai
- **B.** Một hàm được gọi là bị quá khớp so với hàm khác nếu nó xấp xỉ kém chính xác hơn trên tập dữ liệu huấn luyện và phán đoán các dữ liệu trong tương lai kém chính xác hơn
- **C.** Một hàm được gọi là bị quá khớp so với hàm khác nếu nó xấp xỉ chính xác hơn trên tập dữ liệu huấn luyện, nhưng kém chính xác hơn khi phán đoán các dữ liệu trong tương lai
- **D.** Tất cả các lựa chọn khác là sai

## Câu 8

Phương pháp bình phương tối thiểu chỉ có thể áp dụng được khi hàm hồi quy có độ lệch (slope/bias) dương?

- **A.** True
- **B.** False

## Câu 9

Những phát biểu nào sau đây là SAI khi huấn luyện bộ phân loại SVM tuyến tính từ một tập huấn luyện kích thước $m$? *(Chọn một hoặc nhiều đáp án)*

- **A.** Có thể không có vector hỗ trợ
- **B.** Số lượng vector hỗ trợ phụ thuộc vào chọn hằng số phạt $C$
- **C.** Số lượng vector hỗ trợ phụ thuộc vào $m$
- **D.** Bộ phân loại học được có thể đưa ra dự đoán sai cho tất cả tập dữ liệu huấn luyện
- **E.** Số lượng vector hỗ trợ độc lập với $m$

## Câu 10

Với soft-margin SVM, những mẫu nào sẽ có giá trị $\xi_i$ khác 0? *(Chọn một hoặc nhiều đáp án)*

- **A.** Tất cả các mẫu nằm trên siêu phẳng lề
- **B.** Tất cả các mẫu nằm ngoài lề
- **C.** Tất cả các mẫu bị sai lớp
- **D.** Tất cả các mẫu nằm bên trong lề

## Câu 11

Trong hồi quy tuyến tính, ta thường muốn tìm một hàm $f(\mathbf{x}; \mathbf{w}) = w_0 + w_1 x_1 + \dots + w_n x_n$ từ không gian hàm $\mathbf{F}$, trong đó $\mathbf{w} = (w_0, w_1, \dots, w_n)$ thuộc một không gian tham số $\mathbf{W}$. Ta có thể nói gì về $\mathbf{F}$ và $\mathbf{W}$?

- **A.** Chúng có thể giao nhau
- **B.** Chúng không giao nhau
- **C.** Chúng là một
- **D.** Ta không thể nói chúng giao nhau hay không giao nhau

## Câu 12

Mô hình hồi quy sau đây thuộc lớp nào? $f(\mathbf{x}) = w_0 + w_1 x_1 + \dots + w_n x_n$ trong đó $w_0, w_1, \dots, w_n$ là các hệ số hồi quy

- **A.** Mô hình tuyến tính
- **B.** Mô hình phi tuyến
- **C.** Mô hình phi tham số

## Câu 13

Định nghĩa "mode" là gì?

- **A.** giá trị lặp lại nhiều nhất
- **B.** giá trị trung bình
- **C.** giá trị nằm ở giữa
- **D.** độ phân tách dữ liệu

## Câu 14

Minh đang sử dụng một mạng nơ-ron nhiều tầng và nhận thấy rằng lỗi huấn luyện đang giảm và hội tụ tới một cực tiểu cục bộ. Sau đó, khi Minh kiểm tra trên dữ liệu mới, lỗi cao bất thường. Có lẽ những điều gì đang xảy ra và chúng ta khuyên Minh nên làm gì? *(Chọn một hoặc nhiều đáp án)*

- **A.** Sử dụng cùng dữ liệu huấn luyện nhưng thêm nhiều tầng ẩn hơn
- **B.** Kích thước dữ liệu huấn luyện không đủ lớn. Thu thập một dữ liệu lớn hơn và huấn luyện lại nó.
- **C.** Sử dụng cách khởi tạo khác và huấn luyện mạng nhiều lần. Sử dụng kết quả dự đoán trung bình của các mạng đã được huấn luyện để đưa ra dự đoán cho dữ liệu kiểm thử
- **D.** Thử nghiệm với các tốc độ học khác nhau (learning rate) và bổ sung thêm thành phần hiệu chỉnh (regularization) vào hàm mục tiêu

## Câu 15

Hồi quy Ridge sẽ tìm $\mathbf{w}^{\ast} = \arg\min_{\mathbf{w}} \sum_{i=1}^M (y_i - w_0 - w_1 x_{i1} - \dots - w_n x_{in})^2 + \lambda \lVert \mathbf{w} \rVert_2^2$ khi cần học một hàm từ một tập học $\lbrace (\mathbf{x}_1, y_1), \dots, (\mathbf{x}_M, y_M) \rbrace$. Tham số $\lambda$ gợi ý điều gì? *(Chọn một hoặc nhiều đáp án)*

- **A.** Khi $\lambda \to +\infty$, hàm học được sẽ có xu hướng bị underfitting
- **B.** Khi $\lambda \to +\infty$, hàm học được sẽ có xu hướng bị overfitting
- **C.** Khi $\lambda \to 0$, hàm học được sẽ có xu hướng bị underfitting
- **D.** $\lambda$ chẳng liên quan gì đến overfitting hay underfitting
- **E.** Khi $\lambda \to 0$, hàm học được sẽ có xu hướng bị overfitting

## Câu 16

Cái gì là nhược điểm của Hold-out, nhưng lại có thể được giải quyết trong lấy mẫu phân tầng (stratified sampling) khi đánh giá hiệu quả?

- **A.** Ảnh hưởng xấu của sự mất cân bằng giữa các lớp
- **B.** Ảnh hưởng xấu của thời gian đánh giá
- **C.** Ảnh hưởng xấu của tính ngẫu nhiên lên kết quả đánh giá, do cỡ của tập dữ liệu bé

## Câu 17

Xét tập học sau đây, trong đó $x_1$ và $x_2$ là các biến (thuộc tính) đầu vào và $c_1$ và $c_2$ là các nhãn lớp.

| $x_1$ | $x_2$ | Class |
|---:|---:|:---:|
| -1 | 1 | $c_2$ |
| 0 | 1 | $c_1$ |
| 0 | 2 | $c_2$ |
| 1 | -1 | $c_2$ |
| 1 | 0 | $c_1$ |
| 1 | 2 | $c_1$ |
| 2 | 2 | $c_2$ |
| 2 | 3 | $c_1$ |

Áp dụng giải thuật học láng giềng gần nhất và hàm khoảng cách Euclid và sử dụng 7 láng giềng gần nhất, hãy xác định nhãn lớp cho ví dụ $(x_1 = 1, x_2 = 1)$?

- **A.** Không xác định
- **B.** $c_1$
- **C.** $c_2$

## Câu 18

Phát biểu nào sau đây là đúng về giải thuật học láng giềng gần nhất?

- **A.** Khi số lượng các thuộc tính kiểu số là ít, giải thuật học láng giềng gần nhất đạt độ chính xác cao hơn nếu các thuộc tính kiểu số đó có cùng khoảng giá trị.
- **B.** Bất kể số lượng các thuộc tính kiểu số, giải thuật học láng giềng gần nhất đạt độ chính xác cao hơn nếu các thuộc tính kiểu số đó có cùng khoảng giá trị.
- **C.** Khi số lượng các thuộc tính kiểu số là nhiều, giải thuật học láng giềng gần nhất đạt độ chính xác cao hơn nếu các thuộc tính kiểu số đó có cùng khoảng giá trị.

## Câu 19

Phát biểu nào sau đây là SAI về Maximum A Posteriori estimation (MAP)? *(Chọn một hoặc nhiều đáp án)*

- **A.** MAP cần biết vài tri thức về các (siêu) tham số của mô hình
- **B.** MAP có thể được dùng để học một mô hình từ dữ liệu
- **C.** MAP không cần biết bất kỳ tri thức nào về các (siêu) tham số của mô hình
- **D.** MAP có thể ước lượng phân bố hậu nghiệm đầy đủ từ một tập dữ liệu
- **E.** MAP có thể thực hiện suy diễn và phán đoán cho các ví dụ (quan sát) cụ thể

## Câu 20

Đánh giá mô hình là

- **A.** việc đánh giá hiệu quả (chất lượng) của một mô hình hoặc phương pháp phân tích dữ liệu, chỉ bằng cách sử dụng các kịch bản thực tế
- **B.** việc đánh giá hiệu quả (chất lượng) của một mô hình hoặc phương pháp phân tích dữ liệu, bằng cách sử dụng một hoặc nhiều tập dữ liệu
- **C.** việc khám phá của chúng ta về một mô hình đã được học để tìm ra tri thức mới

## Câu 21

Với một tập dữ liệu huấn luyện rất lớn, thuật toán nào có thời gian huấn luyện nhỏ nhất?

- **A.** Random forests
- **B.** K-NN
- **C.** linear SVM
- **D.** Neural nets

## Câu 22

Hãy chọn phát biểu đúng về Kém khớp (Underfitting)

- **A.** Một hàm được gọi là bị kém khớp so với hàm khác nếu nó xấp xỉ chính xác hơn trên tập dữ liệu huấn luyện, nhưng kém chính xác hơn khi phán đoán các dữ liệu trong tương lai
- **B.** Một hàm được gọi là bị kém khớp so với hàm khác nếu nó xấp xỉ kém chính xác hơn trên tập dữ liệu huấn luyện và phán đoán các dữ liệu trong tương lai kém chính xác hơn
- **C.** Tất cả các lựa chọn khác là sai
- **D.** Một hàm được gọi là bị kém khớp so với hàm khác nếu nó xấp xỉ kém chính xác hơn trên tập dữ liệu huấn luyện, nhưng chính xác hơn khi phán đoán các dữ liệu trong tương lai

## Câu 23

Thuật toán Apriori làm những gì? *(Chọn một hoặc nhiều đáp án)*

- **A.** Sinh ra những luật có confidence lớn hơn ngưỡng minconf
- **B.** Sinh ra những luật có confidence nhỏ hơn ngưỡng minconf
- **C.** Cắt đi những luật có support lớn hơn ngưỡng minsup
- **D.** Cắt đi những luật có support nhỏ hơn ngưỡng minsup

## Câu 24

Cực đại hoá khả năng (Maximum Likelihood estimation) có thể được sử dụng để *(Chọn một hoặc nhiều đáp án)*

- **A.** thực hiện suy diễn hoặc phán đoán cho một ví dụ (quan sát)
- **B.** ước lượng khả năng cực đại của một mô hình
- **C.** suy diễn sự chính xác của một mô hình
- **D.** học một mô hình từ một tập huấn luyện
- **E.** khám phá tri thức của một mô hình đã học

## Câu 25

Phát biểu nào sau đây là đúng về hàm khoảng cách Manhattan?

- **A.** Hàm khoảng cách Manhattan được dùng cho các biến kiểu định danh
- **B.** Hàm khoảng cách Manhattan được dùng cho các biến (thuộc tính) kiểu liên tục
- **C.** Hàm khoảng cách Manhattan không dùng được cho các biến kiểu liên tục hoặc kiểu định danh
- **D.** Hàm khoảng cách Manhattan được dùng cho các biến kiểu liên tục hoặc kiểu định danh

## Câu 26

Một cụm là

- **A.** phép toán làm việc trên cơ sở dữ liệu để biến đổi hoặc đơn giản hóa dữ liệu nhằm chuẩn bị cho thuật toán máy học hoặc khai phá dữ liệu
- **B.** là nhóm các đối tượng giống và khác nhau
- **C.** biểu diễn tượng trưng về các sự kiện hoặc ý tưởng mà từ đó thông tin có thể được trích xuất
- **D.** là một nhóm các đối tượng giống nhau và chúng khác biệt lớn với các đối tượng của nhóm khác

## Câu 27

Với một cây quyết định học được, thì nhãn phân loại đối với 1 ví dụ mới được xác định bởi việc duyệt (đi theo) ...

- **A.** một đường đi duy nhất trong cây
- **B.** đường đi có độ sâu lớn nhất trong cây
- **C.** tất cả các đường đi trong cây
- **D.** đường đi có độ sâu nhỏ nhất trong cây

## Câu 28

Giả sử rằng chúng ta có một cơ sở dữ liệu trong đó mỗi giao dịch chứa cả tên và giá của từng item. Thông tin về giá có ảnh hưởng đến chất lượng của thuật toán Apriori không?

- **A.** True
- **B.** False

## Câu 29

Tại sao bước tìm tập mục thường xuyên với kích thước 2 (2-itemsets) thường là khó nhất?

- **A.** Đây luôn là bước bắt buộc để tìm bất kỳ tập mục thường xuyên lớn hơn.
- **B.** Với một xác suất cao, nó yêu cầu bộ nhớ lớn nhất so với các loại tập thường xuyên kích thước khác.
- **C.** Lý do chính là thời gian tính toán lớn

## Câu 30

Hàm đánh giá Information Gain có xu hướng ... *(Chọn một hoặc nhiều đáp án)*

- **A.** đẩy các thuộc tính có độ giảm ít hơn về mức độ hỗn tạp về phía gần hơn các nút lá
- **B.** đẩy các thuộc tính có độ giảm nhiều hơn về mức độ hỗn tạp về phía gần hơn nút gốc
- **C.** đẩy các thuộc tính có độ giảm ít hơn về mức độ hỗn tạp về phía gần hơn nút gốc
- **D.** đẩy các thuộc tính có độ giảm nhiều hơn về mức độ hỗn tạp về phía gần hơn các nút lá

## Câu 31

Rời rạc hoá dữ liệu (Data discretization) là

- **A.** chuyển đổi từ liên tục thành rời rạc
- **B.** tìm ngoại lai (outliers)
- **C.** chuyển đổi dữ liệu từ rời rạc thành liên tục
- **D.** mở rộng dữ liệu (scale up data)

## Câu 32

Cho trước các tập mục kích thước là 2 (2-itemsets) và tổng số hỗ trợ (support count) của chúng như trong bảng sau đây.

| 2-itemset | Count |
|:---:|---:|
| $\lbrace i1, i2 \rbrace$ | 6 |
| $\lbrace i1, i3 \rbrace$ | 7 |
| $\lbrace i1, i4 \rbrace$ | 4 |
| $\lbrace i2, i3 \rbrace$ | 6 |
| $\lbrace i2, i4 \rbrace$ | 9 |
| $\lbrace i3, i4 \rbrace$ | 6 |

Nếu ngưỡng của support count là 6, theo thuật toán Apriori, tập mục 3-itemset nào sau đây không phải là tập mục thường xuyên?

- **A.** $\lbrace i2, i3, i4 \rbrace$
- **B.** $\lbrace i1, i2, i4 \rbrace$
- **C.** tất cả các tập mục kích thước 3 (3-itemsets)
- **D.** $\lbrace i1, i2, i3 \rbrace$

## Câu 33

Phương pháp bình phương tối thiểu học một hàm $f(\mathbf{x}) = w_0 + w_1 x_1 + \dots + w_n x_n$ từ một tập học có cỡ $M$ bằng cách tìm véctơ $\mathbf{w}^{\ast} = (w_0^{\ast}, w_1^{\ast}, \dots, w_n^{\ast})$, trong đó

- **A.** $\mathbf{w}^{\ast} = \arg\min_{\mathbf{w}} \sum_{i=1}^M (y_i - w_0 - w_1 x_{i1} - \dots - w_n x_{in})^2 + \lambda \lVert \mathbf{w} \rVert_2^2$
- **B.** $\mathbf{w}^{\ast} = \arg\min_{\mathbf{w}} \sum_{i=1}^M (y_i - w_0 - w_1 x_{i1} - \dots - w_n x_{in})$
- **C.** $\mathbf{w}^{\ast} = \arg\min_{\mathbf{w}} \sum_{i=1}^M (y_i - w_0 - w_1 x_{i1} - \dots - w_n x_{in})^2$

## Câu 34

Đối với giải thuật học láng giềng gần nhất, điều gì xảy ra nếu sử dụng một số lượng rất lớn các láng giềng gần nhất để đưa ra dự đoán? *(Chọn một hoặc nhiều đáp án)*

- **A.** Kết quả dự đoán sẽ có xu hướng trở nên chính xác hơn
- **B.** Kết quả dự đoán sẽ có xu hướng là hiển nhiên (trivial)
- **C.** Giải thuật học láng giềng gần nhất sẽ có xu hướng học quá khớp (overfitting)
- **D.** Giải thuật học láng giềng gần nhất sẽ có xu hướng học chưa khớp (underfitting)

## Câu 35

Một mạng nơ-ron nhân tạo có thể được coi là một hàm phi tuyến. Hàm phi tuyến đó theo gì?

- **A.** Cả tín hiệu vào $\mathbf{x}$ và bộ trọng số
- **B.** Bộ trọng số
- **C.** Tín hiệu đầu vào $\mathbf{x}$

## Câu 36

Nhắc lại hàm mục tiêu của soft-margin SVM có dạng $\lVert \mathbf{w} \rVert^2 + C\sum_i \xi_i$. Giảm giá trị của $C$ có thể dẫn đến

- **A.** tăng khả năng overfitting
- **B.** giảm khả năng overfitting
- **C.** ít nhạy cảm với ngoại lai (outliers)
- **D.** lề nhỏ hơn

## Câu 37

Thuật toán K-means *(Chọn một hoặc nhiều đáp án)*

- **A.** có thể hội tụ tới các cụm khác nhau, phụ thuộc vào cách khởi tạo tâm cụm
- **B.** luôn hội tụ tới một cách phân cụm duy nhất
- **C.** nhạy cảm với dữ liệu ngoại lai (outliers)

## Câu 38

Tất cả các mạng nơ-ron tính toán các hàm phi tuyến theo bộ tham số của nó?

- **A.** True
- **B.** False

## Câu 39

Giảm chiều dữ liệu có thể được sử dụng như một cách tiền xử lý cho các thuật toán học máy như cây quyết định, K-means, mạng nơ-ron, etc.?

- **A.** True
- **B.** False

## Câu 40

Những phát biểu nào sau đây là đúng về bài toán đối ngẫu và SVM? *(Chọn một hoặc nhiều đáp án)*

- **A.** Chúng ta sử dụng nhân tử Lagrange trong vấn đề tối ưu với ràng buộc bất đẳng thức tuyến tính
- **B.** Khi giải quyết bài toán đối ngẫu của SVM, chúng ta chỉ cần tích vô hướng của $\mathbf{x}_i$ và $\mathbf{x}_j$ cho tất cả $i, j$; và không cần thông tin của $\mathbf{x}_i$.
- **C.** Chúng ta sử dụng nhân tử Lagrange trong vấn đề tối ưu với ràng buộc bất đẳng thức bậc 2

## Câu 41

Phân loại Bayes là

- **A.** Một lớp các thuật toán mà sử dụng tính toán về tần suất xuất hiện của các giá trị thuộc tính trong tập huấn luyện
- **B.** Một lớp các thuật toán mà sử dụng các tính toán về xác suất hậu nghiệm
- **C.** Một lớp các thuật toán mà sử dụng information gain

## Câu 42

Học máy (Machine Learning) cung cấp các phương pháp để phân tích dữ liệu, tạo các phán đoán cho các quan sát trong tương lai

- **A.** Đúng
- **B.** Sai, nó cung cấp các phương pháp tăng tốc tính toán của máy tính
- **C.** Đúng, nó còn cung cấp các phương pháp tăng tốc tính toán của máy tính

## Câu 43

Phát biểu nào sau đây là phù hợp nhất về lựa chọn mô hình (model selection)?

- **A.** Lựa chọn mô hình quan tâm đến việc tìm thiết đặt tốt nhất về bộ (siêu) tham số trong một mô hình khi huấn luyện nó từ một tập dữ liệu. Đôi khi nó cũng nói đến việc lựa chọn một trong số các mô hình đang có.
- **B.** Các phát biểu khác đều sai.
- **C.** Lựa chọn mô hình chỉ quan tâm đến việc lựa chọn một mô hình tốt nhất từ một tập đang có.

## Câu 44

Hãy chọn các phát biểu đúng *(Chọn một hoặc nhiều đáp án)*

- **A.** Đánh giá chéo có thể được dùng để đánh giá hiệu quả và lựa chọn tham số cho một mô hình học máy
- **B.** Đánh giá chéo không tốn kém thời gian
- **C.** Đánh giá chéo có thể tốn thời gian
- **D.** Đánh giá chéo không bị ảnh hưởng xấu từ sự ngẫu nhiên, nghĩa là việc chia tập dữ liệu một cách ngẫu nhiên không làm ảnh hưởng nhiều đến kết quả đánh giá
- **E.** Đánh giá chéo (Cross validation) chỉ được sử dụng để đánh giá hiệu quả của một mô hình học máy
