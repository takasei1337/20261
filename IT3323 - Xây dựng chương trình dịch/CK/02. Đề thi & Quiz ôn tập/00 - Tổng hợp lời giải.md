# Tổng hợp lời giải · Đề thi & Quiz ôn tập (IT3323)

**IT3323 · Xây dựng chương trình dịch**  
**3 bộ đề · 66 câu hỏi** · [Mở tổng hợp câu hỏi](<00 - Tổng hợp câu hỏi.md>)

## Mục lục nguồn lời giải

| STT | Đề / Bộ câu hỏi | Số câu | File lời giải | File gốc |
| :---: | --- | :---: | --- | --- |
| 1 | Đề cuối kì 20221 | 22 | [`01 - Đề cuối kì 20221 - Đáp án.md`](<01 - Đề cuối kì 20221 - Đáp án.md>) | [`01 - Đề cuối kì 20221.pdf`](<01 - Đề cuối kì 20221.pdf>) |
| 2 | Quiz ôn tập (34 trang) | 34 | [`02 - Quiz ôn tập (34 trang) - Đáp án.md`](<02 - Quiz ôn tập (34 trang) - Đáp án.md>) | [`02 - Quiz ôn tập (34 trang).pdf`](<02 - Quiz ôn tập (34 trang).pdf>) |
| 3 | Trắc nghiệm theo tuần (Tuần 1–2) | 10 | [`03 - Trắc nghiệm theo tuần.txt`](<03 - Trắc nghiệm theo tuần.txt>) | [`03 - Trắc nghiệm theo tuần.txt`](<03 - Trắc nghiệm theo tuần.txt>) |

---

## Đề 1 · Đề cuối kì 20221 (22 câu)

> **Trích dẫn nguồn:** File lời giải [`01 - Đề cuối kì 20221 - Đáp án.md`](<01 - Đề cuối kì 20221 - Đáp án.md>) · File câu hỏi [`01 - Đề cuối kì 20221.md`](<01 - Đề cuối kì 20221.md>) · File gốc [`01 - Đề cuối kì 20221.pdf`](<01 - Đề cuối kì 20221.pdf>)

### Tra nhanh

| Câu | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đáp án | C | D | C | D | D | D | D | D | B | B | 1A–2C–3D–4B |

| Câu | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đáp án | D | A | B | A | C | B | A | D | `{$}` | D | B |

> Đây là lời giải tham khảo. Câu **2, 4, 6, 14** có kết quả khác lựa chọn đã tích trong PDF. Câu **18** có thể hiểu theo hai cách.

### Giải thích từng câu

#### Câu 1

**C.** Khi phân tích từ vựng

Bộ phân tích từ vựng đọc từng ký tự, ghép chúng thành từ tố và báo lỗi khi gặp ký tự không hợp lệ.

#### Câu 2

**D.** Ký hiệu không kết thúc

Mỗi nút trong biểu diễn một lần áp dụng sản xuất. Nhãn của nút là ký hiệu không kết thúc ở vế trái. Ký hiệu kết thúc và ε chỉ xuất hiện ở lá.

#### Câu 3

**C.** Phân phối bộ nhớ vật lý

Trình biên dịch có thể tính kích thước và độ dời của biến. Hệ điều hành quản lý việc cấp phát bộ nhớ vật lý khi chạy.

#### Câu 4

**D.** Bộ bốn

Bộ bốn có dạng `(op, arg1, arg2, result)`. Ví dụ, lệnh `t = a + b` được lưu thành `(+, a, b, t)`.

#### Câu 5

**D.** Trong mọi văn phạm đơn nghĩa, suy dẫn trái và suy dẫn phải của một xâu phải giống nhau

Văn phạm đơn nghĩa cho một cây phân tích duy nhất đối với mỗi xâu thuộc ngôn ngữ. Thứ tự mở rộng các nút vẫn có thể khác nhau. Với `S → AB, A → a, B → b`, suy dẫn trái là `S ⇒ AB ⇒ aB ⇒ ab`, còn suy dẫn phải là `S ⇒ AB ⇒ Ab ⇒ ab`.

#### Câu 6

**D.** 8

Đánh số 10 dòng lệnh từ trên xuống, tính cả `goto L2` là dòng 1. Một khối bắt đầu ở lệnh đầu tiên, đích của lệnh nhảy hoặc lệnh ngay sau một lệnh nhảy. Các dòng bắt đầu khối là **1, 2, 3, 4, 6, 7, 8, 9**.

| Khối | Dòng | Nội dung |
| :---: | :---: | --- |
| 1 | 1 | `goto L2` |
| 2 | 2 | `L1: x:=x+1` |
| 3 | 3 | `L2: x:=x+1` |
| 4 | 4–5 | `L3: x:=x+1` rồi kiểm tra `x=1` |
| 5 | 6 | `if x=2 then goto L3` |
| 6 | 7 | `if x=3 then goto L5` |
| 7 | 8 | `L4: x:=x+1` |
| 8 | 9–10 | `L5: x:=x+1` rồi kiểm tra `x=4` |

Lệnh nhảy có điều kiện kết thúc khối hiện tại. Vì vậy dòng 5 và dòng 10 nằm cùng khối với lệnh tăng `x` ngay trước chúng.

#### Câu 7

**D.** Lệnh khai báo

Trong mô hình KPL của đề, khai báo thuần túy cung cấp thông tin về tên, kiểu và vùng lưu trữ. Bản thân khai báo không cần một lệnh thực thi riêng.

#### Câu 8

**D.** Tính giá trị hằng (Constant folding)

Trình biên dịch tính trước phần biểu thức đã biết giá trị. Chẳng hạn, `x := 4 * 5` trở thành `x := 20`.

#### Câu 9

**B.** Bảng ký hiệu

Bảng ký hiệu lưu tên biến cùng các thuộc tính như kiểu, phạm vi và độ dời trong vùng nhớ.

#### Câu 10

**B.** Báo lỗi nếu biến điều khiển lệnh `for` có kiểu mảng

Cần tra kiểu đã khai báo của biến điều khiển để biết biến có kiểu mảng hay không. Đây là kiểm tra ngữ nghĩa. Việc nhận diện từ khóa thuộc phân tích từ vựng, còn dạng điều kiện hợp lệ do văn phạm quy định.

#### Câu 11

**1–A · 2–C · 3–D · 4–B**

| Ghép | Giai đoạn | Công cụ hoặc biểu diễn | Vai trò |
| --- | --- | --- | --- |
| **1–A** | Phân tích cú pháp | Văn phạm phi ngữ cảnh | Mô tả cấu trúc câu |
| **2–C** | Sinh mã trung gian | Mã 3 địa chỉ | Biểu diễn các phép tính đơn giản |
| **3–D** | Tối ưu mã | Đồ thị dòng điều khiển | Xác định đường đi giữa các khối cơ sở |
| **4–B** | Phân tích từ vựng | Ôtômat hữu hạn đơn định | Nhận diện từ tố |

#### Câu 12

**D.** `S → TA, A → +TA, A → ε, T → FB, B → *FB, B → ε, F → (S), F → a`

D là LL(1). Với `A`, đọc `+` thì chọn `+TA`, gặp `)` hoặc `$` thì chọn ε. Với `B`, đọc `*` thì chọn `*FB`, gặp `+`, `)` hoặc `$` thì chọn ε. Hai nhánh của `F` bắt đầu bằng `(` và `a`.

B và C có đệ quy trái. Ở phương án A, khi đã lồng đủ sâu, cả hai lựa chọn của `R` đều có thể cho cùng tiền tố gồm k chữ `a` với mọi k cố định.

#### Câu 13

**A.** `t[i]=1`

Lệnh ghi mảng dùng đúng ba địa chỉ là `t`, `i` và hằng `1`. Các phương án còn lại cần tách thêm thao tác đọc mảng hoặc phép cộng khi chưa tối ưu.

#### Câu 14

**B.** `TK_IDENT`

Trong [token.c](<../../02. Thực hành & Code/KPLC/token.c>), dòng 50–56, `checkKeyword()` trả về mã từ khóa như `KW_BEGIN`, `KW_INTEGER` hoặc `TK_NONE` nếu không khớp. Sau đó [scanner.c](<../../02. Thực hành & Code/KPLC/scanner.c>), dòng 70–73, mới đổi `TK_NONE` thành `TK_IDENT`.

#### Câu 15

**A.** Văn phạm nhập nhằng

Chỉ cần tồn tại một xâu có ít nhất hai cây phân tích cú pháp khác nhau là văn phạm nhập nhằng.

#### Câu 16

**C.** Cây phân tích cú pháp

Cây phân tích cú pháp thể hiện các lần áp dụng sản xuất bằng quan hệ cha – con. Cây cú pháp trừu tượng thường lược bỏ các chi tiết của văn phạm.

#### Câu 17

**B.** Chỉ lỗi cú pháp

KPL nhận diện `return` như một định danh hợp lệ. Theo [parser.c](<../../02. Thực hành & Code/KPLC/parser.c>), hàm `compileStatement()` xử lý câu lệnh bắt đầu bằng định danh như phép gán. Chuỗi `return x*x;` thiếu `:=` sau định danh. KPL trả kết quả bằng cách gán cho tên hàm, nên dòng đúng là `f := x*x;`.

#### Câu 18

**A.** Bộ kiểm tra kiểu

Chọn A nếu đề yêu cầu một bộ phận trực tiếp thực hiện kiểm tra ngữ nghĩa. Bộ kiểm tra kiểu đối chiếu kiểu của các toán hạng, phép gán và tham số. **Câu này có thể hiểu theo hai cách** vì bảng ký hiệu (C) cũng là cấu trúc dữ liệu thiết yếu để tra cứu khai báo và phạm vi. [Bài 10](<../../01. Bài giảng/PDF/Unit10.pdf>), trang 2–3 và 17, trình bày cả hai.

#### Câu 19

**D.** Tốc độ thực hiện chương trình đưa vào chậm

Theo mô hình so sánh trong môn học, chương trình đã biên dịch sang mã máy thường chạy nhanh vì không cần thông dịch từng lệnh khi chạy. Cần phân biệt thời gian biên dịch với thời gian thực thi.

#### Câu 20

`FOLLOW(S) = { $ }`

Vì `S` là ký hiệu bắt đầu nên `$` thuộc `FOLLOW(S)`. Trong `S → T S`, ký hiệu `S` đứng cuối vế phải, nên chỉ nhận lại chính `FOLLOW(S)`. Không có sản xuất nào bổ sung ký hiệu khác.

#### Câu 21

**D.** `{a, ε}`

Hai nhánh `A → a` và `A → ε` cho ngay `a` và ε. Nhánh `A → CDA` chỉ dẫn trở lại A qua `C → A` và `D → AC`. Không có đường suy dẫn từ A đến B, nên `b` không thể thuộc `FIRST(A)`.

#### Câu 22

**B.** Bảng ký hiệu

Câu này trùng câu 9 trong PDF. Trình biên dịch tra bảng ký hiệu để tìm khai báo và thuộc tính của biến.

---

## Đề 2 · Quiz ôn tập (34 trang) (34 câu)

> **Trích dẫn nguồn:** File lời giải [`02 - Quiz ôn tập (34 trang) - Đáp án.md`](<02 - Quiz ôn tập (34 trang) - Đáp án.md>) · File câu hỏi [`02 - Quiz ôn tập (34 trang).md`](<02 - Quiz ôn tập (34 trang).md>) · File gốc [`02 - Quiz ôn tập (34 trang).pdf`](<02 - Quiz ôn tập (34 trang).pdf>)

### Tra nhanh

| Câu | Đáp án theo thứ tự từ trái sang phải |
| --- | --- |
| 1–5 | **1** C · **2** D · **3** D · **4** B · **5** A |
| 6–10 | **6** D · **7** A · **8** C · **9** B · **10** B |
| 11–14 | **11** C · **12** B+D · **13** C+D · **14** `)` |
| 15–19 | **15** A · **16** A · **17** B · **18** B · **19** D |
| 20–24 | **20** C · **21** B · **22** B · **23** C · **24** C |
| 25–29 | **25** C · **26** B · **27** C · **28** B · **29** A |
| 30–34 | **30** D · **31** D · **32** C · **33** B · **34** C |

**Câu 15** dùng kết quả tính theo văn phạm. PDF đánh dấu B. Câu 14 và 30–34 có câu trả lời trong ảnh nhưng không có dấu chấm đúng. Các câu còn lại theo dấu tích xanh.

### Tối ưu mã

#### Câu 1

**C.** Tạo điều kiện để sử dụng bộ tối ưu mã độc lập với máy cho các trình biên dịch khác nhau

Nhiều trình biên dịch có thể dùng chung các phép tối ưu trên cùng một dạng mã trung gian.

#### Câu 2

**D.** Thay `x:=4*5` bởi `x:=20` là ví dụ về chiến lược loại biểu thức con chung

Đây là tính giá trị hằng khi dịch (constant folding). Loại biểu thức con chung cần có phép tính lặp lại.

#### Câu 3

**D.** Thay thế các phép toán có chi phí tính toán cao bằng những phép toán có chi phí thấp hơn

Kỹ thuật strength reduction giữ nguyên kết quả và giảm chi phí phép toán.

#### Câu 4

**B.** Loại bỏ biến không cần sử dụng

B là cách diễn đạt trong quiz. Chính xác hơn, có thể bỏ phép gán nếu giá trị không được dùng và phép gán không có tác dụng phụ.

#### Câu 5

**A.** Constant propagation

Nếu biết chắc `x = 3` tại điểm dùng, có thể thay `x` trong `y = x + 1` bằng `3`.

### Mã trung gian

#### Câu 6

**D.** Tất cả các giai đoạn nói trên

Trong mô hình của quiz, cả ba giai đoạn đều diễn ra trước khi sinh mã cho máy đích cụ thể.

#### Câu 7

**A.** `int X[32][32][8]`

Mỗi phần tử rộng 4 byte. Hai chiều cuối là `32/4 = 8` và `1024/32 = 32` theo thứ tự từ phải sang trái. Chỉ A khớp. Độ dài chiều đầu không suy ra được từ độ dời.

#### Câu 8

**C.** 8

Biểu thức có 8 phép toán hai ngôi. Quiz dùng một biến tạm mới cho mỗi kết quả, kể cả kết quả cuối. Nếu cho phép dùng lại biến tạm thì có thể cần ít hơn.

#### Câu 9

**B.** `t[i]:=y`

B là một lệnh ghi vào mảng. Các phương án khác cần thêm một lệnh để tính chỉ số, tính vế phải hoặc đọc mảng.

#### Câu 10

**B.** Một lệnh được sử dụng tối đa 3 địa chỉ

Dạng `x = y + z` dùng ba địa chỉ, còn `x = -y` chỉ dùng hai.

### Văn phạm KPL

#### Câu 11

**C.** `<Factor>`

Nhiều dạng nhân tử cùng bắt đầu bằng định danh, chẳng hạn truy cập biến và gọi hàm. Cần tách tiền tố chung.

#### Câu 12

**B.** `SB_LPAR`  
**D.** `KW_WHILE`

Sau lời gọi hàm có thể là dấu cộng. Sau lệnh gọi thủ tục có thể là `ELSE`. Dấu mở ngoặc và `WHILE` không đứng ngay sau danh sách đối số.

#### Câu 13

**C.** `TK_IDENT SB_LPAR`  
**D.** `TK_IDENT SB_PLUS`

Sau định danh đầu lệnh gán phải là dấu gán hoặc dấu mở chỉ số mảng.

#### Câu 14

`FOLLOW(<params2>) = { ) }`

Trong `KPLC/parser.c`, hàm `compileParams()` đọc `SB_RPAR` ngay sau phần tham số còn lại. Vì thế tập FOLLOW chỉ chứa dấu ngoặc đóng.

### Phân tích tiên định

#### Câu 15

**A.** Lỗi

**PDF đánh dấu B.** Trong `A → x C B`, ngay sau C là B. Vì `FIRST(B) = {z, x}` và B không sinh ε nên `FOLLOW(C) = {z, x}`. Chỉ hai cột này nhận `C → ε`. Cột `$` để trống, tức là lỗi.

#### Câu 16

**A.** Lỗi

B chỉ bắt đầu bằng `b` hoặc `c` và không sinh ε. Không có sản xuất cho cột `a`.

#### Câu 17

**B.** `S → 1S0, S → ε`

B là LL(1). Gặp `1` thì dùng `S → 1S0`, gặp `0` hoặc `$` thì dùng `S → ε`. Các văn phạm còn lại có đệ quy trái.

#### Câu 18

**B.** `{c, b}`

Hai nhánh của B bắt đầu bằng A hoặc C. Hợp của `FIRST(A) = {c, b}` và `FIRST(C) = {b}` là `{c, b}`.

#### Câu 19

**D.** Mọi ký hiệu của văn phạm

Khi mở rộng một ký hiệu không kết thúc, bộ phân tích đẩy các ký hiệu ở vế phải lên stack theo thứ tự ngược.

### Phân tích trên xuống

#### Câu 20

**C.** Ký hiệu kết thúc ở đỉnh stack D2 không phù hợp với ký hiệu hiện hành

Khi ký hiệu cần khớp khác ký hiệu đầu vào, nhánh đang thử thất bại và bộ phân tích phải quay lui.

#### Câu 21

**B.** Phân tích trái

Bộ phân tích mở rộng ký hiệu không kết thúc ngoài cùng bên trái trước.

#### Câu 22

**B.** Đệ quy trái

Với `A → AA`, bộ phân tích có thể gọi lại A trước khi đọc thêm ký hiệu nào. Văn phạm cũng nhập nhằng, nhưng B là nguyên nhân trực tiếp mà quiz hỏi.

#### Câu 23

**C.** Tập tất cả các ký hiệu của văn phạm

D2 lưu cả ký hiệu kết thúc cần so khớp và ký hiệu không kết thúc cần mở rộng.

#### Câu 24

**C.** Lịch sử gạt - thu gọn

Gạt và thu gọn là hai thao tác của phân tích từ dưới lên.

### Cú pháp KPL

#### Câu 25

**C.** `-5 + a * b`

KPL cho phép dấu âm ở đầu biểu thức. Lời gọi không đối số được viết không có cặp ngoặc rỗng.

#### Câu 26

**B.** Ngôn ngữ cho phép dùng mảng với số chiều bất kỳ

Kiểu phần tử của mảng có thể tiếp tục là một kiểu mảng.

#### Câu 27

**C.** `CONST I=-1; J=I;`

Khai báo dùng dấu bằng, kết thúc từng mục bằng dấu chấm phẩy và có thể tham chiếu hằng đã khai báo. `I+1` là biểu thức ngoài dạng hằng cho phép.

#### Câu 28

**B.** Kiểu của tham số có thể là mảng nếu ta dùng một tên cho nó trong khai báo kiểu

Trong `KPLC/parser.c`, hàm `compileParam()` gọi `compileBasicType()`. Đặt tên cho kiểu mảng không làm nó trở thành kiểu cơ bản.

#### Câu 29

**A.** Chương trình bắt buộc phải có dòng đầu chứa tên chương trình

Phần đầu bắt buộc có dạng `PROGRAM tên;`. “Dòng đầu” ở đây chỉ phần mở đầu về cú pháp.

### Tổng quan về trình dịch

#### Câu 30

**D.** không loại trình dịch nào

Cả hai phép toán đều hợp lệ với hai số. Muốn phát hiện sai ý định cần biết kết quả mong đợi.

#### Câu 31

**D.** linker

Trình liên kết ghép các mô-đun và giải quyết tham chiếu giữa chúng.

#### Câu 32

**C.** Phân tích từ vựng → Phân tích cú pháp → Sinh mã

Bộ phân tích từ vựng tạo từ tố để bộ phân tích cú pháp nhận diện cấu trúc trước khi sinh mã.

#### Câu 33

**B.** Chương trình viết trên ngôn ngữ dùng trình dịch compiler chạy chậm hơn chương trình viết trên ngôn ngữ dùng trình dịch interpreter

Theo mô hình nhập môn, chương trình biên dịch sẵn thường chạy nhanh hơn. Các mô tả còn lại cũng chỉ là khái quát, đặc biệt trình thông dịch có thể thực thi trực tiếp.

#### Câu 34

**C.** PASCAL

Pascal là ví dụ biên dịch truyền thống mà đề hướng tới. Cách thực thi phụ thuộc vào từng bộ công cụ nên câu này không có đáp án duy nhất nếu xét mọi triển khai.

---

## Đề 3 · Trắc nghiệm theo tuần (Tuần 1–2) (10 câu)

> **Trích dẫn nguồn:** File gốc [`03 - Trắc nghiệm theo tuần.txt`](<03 - Trắc nghiệm theo tuần.txt>)

### Tra nhanh

| Tuần | Câu | 1 | 2 | 3 | 4 | 5 |
| --- | --- | :---: | :---: | :---: | :---: | :---: |
| Tuần 1 | Câu 1–5 | C | B | C | D | D |
| Tuần 2 | Câu 6–10 *(Q1–Q5 Tuần 2)* | A | B | C | B | C |

### Tuần 1

#### Câu 1

**C.** PASCAL

Trong bài giảng, Python và Visual Basic được xếp vào nhóm ngôn ngữ kết hợp cả biên dịch và thông dịch (thông dịch mã trung gian), FoxPro là ngôn ngữ thuần thông dịch. Pascal là ngôn ngữ lập trình bậc cao sử dụng trình dịch hoàn toàn là trình biên dịch (compiler) để dịch chương trình nguồn trực tiếp ra mã máy/mã đích.

#### Câu 2

**B.** Chương trình viết trên ngôn ngữ dùng trình dịch compiler chạy chậm hơn chương trình viết trên ngôn ngữ dùng trình dịch interpreter

Khẳng định này sai về mặt thực tế: chương trình biên dịch sang mã máy chạy nhanh hơn nhiều so với chương trình chạy bằng trình thông dịch (vốn phải dịch và thực thi từng câu lệnh).

#### Câu 3

**C.** Phân tích từ vựng ⇒ Phân tích cú pháp ⇒ Sinh mã

Trình biên dịch xử lý mã nguồn tuần tự: Phân tích từ vựng (Scanner) nhóm ký tự thành từ tố (token) → Phân tích cú pháp (Parser) kiểm tra tuân thủ văn phạm → Sinh mã (Code Generator) tạo mã trung gian hoặc mã máy đích.

#### Câu 4

**D.** linker

Linker (trình liên kết) kết hợp các mô-đun đối tượng đã biên dịch riêng lẻ cùng các thư viện thành tệp mã máy khả thi.

#### Câu 5

**D.** không loại trình dịch nào

Viết nhầm phép nhân (`*`) thay vì phép chia (`/`) là lỗi logic thuộc về ý đồ thuật toán. Cả compiler lẫn interpreter chỉ phát hiện lỗi cú pháp hoặc ngữ nghĩa, không phát hiện được lỗi logic này.

### Tuần 2

#### Câu 6 *(Tuần 2 · Câu 1)*

**A.** Chương trình bắt buộc phải có dòng đầu chứa tên chương trình

KPL bắt đầu bằng `PROGRAM TenChuongTrinh;`. Các phần khai báo có thể bỏ qua và thủ tục không bắt buộc đứng trước hàm.

#### Câu 7 *(Tuần 2 · Câu 2)*

**B.** Kiểu của tham số có thể là mảng nếu ta dùng một tên cho nó trong khai báo kiểu

Theo văn phạm KPL trong môn Xây dựng chương trình dịch, tham số hình thức chỉ nhận kiểu cơ bản `INTEGER` hoặc `CHAR`, không nhận kiểu mảng, kể cả qua tên kiểu đã khai báo.

#### Câu 8 *(Tuần 2 · Câu 3)*

**C.** `CONST I=-1; J=I;`

KPL cho phép khai báo hằng âm và gán giá trị hằng từ một hằng đã khai báo trước đó. Biểu thức `I+1` không hợp lệ trong khai báo hằng theo văn phạm này.

#### Câu 9 *(Tuần 2 · Câu 4)*

**B.** Ngôn ngữ cho phép dùng mảng với số chiều bất kỳ

KPL hỗ trợ mảng nhiều chiều bằng cách lồng các kiểu `ARRAY` vào nhau, ví dụ `TYPE Matrix = ARRAY(.3.) OF ARRAY(.4.) OF INTEGER;`.

#### Câu 10 *(Tuần 2 · Câu 5)*

**C.** `-5 + a * b`

`-5 + a * b` hợp lệ vì dấu trừ một ngôi được phép đứng ở đầu biểu thức. Các phương án còn lại vi phạm quy tắc toán tử hoặc cú pháp gọi hàm không tham số của KPL.
