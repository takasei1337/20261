# Đáp án quiz ôn tập · IT3323

[Đề tự luyện](<02 - Quiz ôn tập (34 trang).md>) · [PDF gốc](<02 - Quiz ôn tập (34 trang).pdf>)

## Tra nhanh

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

## Tối ưu mã

### Câu 1

**C.** Tạo điều kiện để sử dụng bộ tối ưu mã độc lập với máy cho các trình biên dịch khác nhau

Nhiều trình biên dịch có thể dùng chung các phép tối ưu trên cùng một dạng mã trung gian.

### Câu 2

**D.** Thay `x:=4*5` bởi `x:=20` là ví dụ về chiến lược loại biểu thức con chung

Đây là tính giá trị hằng khi dịch (constant folding). Loại biểu thức con chung cần có phép tính lặp lại.

### Câu 3

**D.** Thay thế các phép toán có chi phí tính toán cao bằng những phép toán có chi phí thấp hơn

Kỹ thuật strength reduction giữ nguyên kết quả và giảm chi phí phép toán.

### Câu 4

**B.** Loại bỏ biến không cần sử dụng

B là cách diễn đạt trong quiz. Chính xác hơn, có thể bỏ phép gán nếu giá trị không được dùng và phép gán không có tác dụng phụ.

### Câu 5

**A.** Constant propagation

Nếu biết chắc `x = 3` tại điểm dùng, có thể thay `x` trong `y = x + 1` bằng `3`.

## Mã trung gian

### Câu 6

**D.** Tất cả các giai đoạn nói trên

Trong mô hình của quiz, cả ba giai đoạn đều diễn ra trước khi sinh mã cho máy đích cụ thể.

### Câu 7

**A.** `int X[32][32][8]`

Mỗi phần tử rộng 4 byte. Hai chiều cuối là `32/4 = 8` và `1024/32 = 32` theo thứ tự từ phải sang trái. Chỉ A khớp. Độ dài chiều đầu không suy ra được từ độ dời.

### Câu 8

**C.** 8

Biểu thức có 8 phép toán hai ngôi. Quiz dùng một biến tạm mới cho mỗi kết quả, kể cả kết quả cuối. Nếu cho phép dùng lại biến tạm thì có thể cần ít hơn.

### Câu 9

**B.** `t[i]:=y`

B là một lệnh ghi vào mảng. Các phương án khác cần thêm một lệnh để tính chỉ số, tính vế phải hoặc đọc mảng.

### Câu 10

**B.** Một lệnh được sử dụng tối đa 3 địa chỉ

Dạng `x = y + z` dùng ba địa chỉ, còn `x = -y` chỉ dùng hai.

## Văn phạm KPL

### Câu 11

**C.** `<Factor>`

Nhiều dạng nhân tử cùng bắt đầu bằng định danh, chẳng hạn truy cập biến và gọi hàm. Cần tách tiền tố chung.

### Câu 12

**B.** `SB_LPAR`  
**D.** `KW_WHILE`

Sau lời gọi hàm có thể là dấu cộng. Sau lệnh gọi thủ tục có thể là `ELSE`. Dấu mở ngoặc và `WHILE` không đứng ngay sau danh sách đối số.

### Câu 13

**C.** `TK_IDENT SB_LPAR`  
**D.** `TK_IDENT SB_PLUS`

Sau định danh đầu lệnh gán phải là dấu gán hoặc dấu mở chỉ số mảng.

### Câu 14

`FOLLOW(<params2>) = { ) }`

Trong `KPLC/parser.c`, hàm `compileParams()` đọc `SB_RPAR` ngay sau phần tham số còn lại. Vì thế tập FOLLOW chỉ chứa dấu ngoặc đóng.

## Phân tích tiên định

### Câu 15

**A.** Lỗi

**PDF đánh dấu B.** Trong `A → x C B`, ngay sau C là B. Vì `FIRST(B) = {z, x}` và B không sinh ε nên `FOLLOW(C) = {z, x}`. Chỉ hai cột này nhận `C → ε`. Cột `$` để trống, tức là lỗi.

### Câu 16

**A.** Lỗi

B chỉ bắt đầu bằng `b` hoặc `c` và không sinh ε. Không có sản xuất cho cột `a`.

### Câu 17

**B.** `S → 1S0, S → ε`

B là LL(1). Gặp `1` thì dùng `S → 1S0`, gặp `0` hoặc `$` thì dùng `S → ε`. Các văn phạm còn lại có đệ quy trái.

### Câu 18

**B.** `{c, b}`

Hai nhánh của B bắt đầu bằng A hoặc C. Hợp của `FIRST(A) = {c, b}` và `FIRST(C) = {b}` là `{c, b}`.

### Câu 19

**D.** Mọi ký hiệu của văn phạm

Khi mở rộng một ký hiệu không kết thúc, bộ phân tích đẩy các ký hiệu ở vế phải lên stack theo thứ tự ngược.

## Phân tích trên xuống

### Câu 20

**C.** Ký hiệu kết thúc ở đỉnh stack D2 không phù hợp với ký hiệu hiện hành

Khi ký hiệu cần khớp khác ký hiệu đầu vào, nhánh đang thử thất bại và bộ phân tích phải quay lui.

### Câu 21

**B.** Phân tích trái

Bộ phân tích mở rộng ký hiệu không kết thúc ngoài cùng bên trái trước.

### Câu 22

**B.** Đệ quy trái

Với `A → AA`, bộ phân tích có thể gọi lại A trước khi đọc thêm ký hiệu nào. Văn phạm cũng nhập nhằng, nhưng B là nguyên nhân trực tiếp mà quiz hỏi.

### Câu 23

**C.** Tập tất cả các ký hiệu của văn phạm

D2 lưu cả ký hiệu kết thúc cần so khớp và ký hiệu không kết thúc cần mở rộng.

### Câu 24

**C.** Lịch sử gạt - thu gọn

Gạt và thu gọn là hai thao tác của phân tích từ dưới lên.

## Cú pháp KPL

### Câu 25

**C.** `-5 + a * b`

KPL cho phép dấu âm ở đầu biểu thức. Lời gọi không đối số được viết không có cặp ngoặc rỗng.

### Câu 26

**B.** Ngôn ngữ cho phép dùng mảng với số chiều bất kỳ

Kiểu phần tử của mảng có thể tiếp tục là một kiểu mảng.

### Câu 27

**C.** `CONST I=-1; J=I;`

Khai báo dùng dấu bằng, kết thúc từng mục bằng dấu chấm phẩy và có thể tham chiếu hằng đã khai báo. `I+1` là biểu thức ngoài dạng hằng cho phép.

### Câu 28

**B.** Kiểu của tham số có thể là mảng nếu ta dùng một tên cho nó trong khai báo kiểu

Trong `KPLC/parser.c`, hàm `compileParam()` gọi `compileBasicType()`. Đặt tên cho kiểu mảng không làm nó trở thành kiểu cơ bản.

### Câu 29

**A.** Chương trình bắt buộc phải có dòng đầu chứa tên chương trình

Phần đầu bắt buộc có dạng `PROGRAM tên;`. “Dòng đầu” ở đây chỉ phần mở đầu về cú pháp.

## Tổng quan về trình dịch

### Câu 30

**D.** không loại trình dịch nào

Cả hai phép toán đều hợp lệ với hai số. Muốn phát hiện sai ý định cần biết kết quả mong đợi.

### Câu 31

**D.** linker

Trình liên kết ghép các mô-đun và giải quyết tham chiếu giữa chúng.

### Câu 32

**C.** Phân tích từ vựng → Phân tích cú pháp → Sinh mã

Bộ phân tích từ vựng tạo từ tố để bộ phân tích cú pháp nhận diện cấu trúc trước khi sinh mã.

### Câu 33

**B.** Chương trình viết trên ngôn ngữ dùng trình dịch compiler chạy chậm hơn chương trình viết trên ngôn ngữ dùng trình dịch interpreter

Theo mô hình nhập môn, chương trình biên dịch sẵn thường chạy nhanh hơn. Các mô tả còn lại cũng chỉ là khái quát, đặc biệt trình thông dịch có thể thực thi trực tiếp.

### Câu 34

**C.** PASCAL

Pascal là ví dụ biên dịch truyền thống mà đề hướng tới. Cách thực thi phụ thuộc vào từng bộ công cụ nên câu này không có đáp án duy nhất nếu xét mọi triển khai.
