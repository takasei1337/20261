# Tổng hợp câu hỏi · Đề thi & Quiz ôn tập (IT3323)

**IT3323 · Xây dựng chương trình dịch**  
**3 bộ đề · 66 câu hỏi** · [Mở tổng hợp lời giải](<00 - Tổng hợp lời giải.md>)

## Mục lục nguồn đề

| STT | Đề / Bộ câu hỏi | Số câu | File câu hỏi | File gốc |
| :---: | --- | :---: | --- | --- |
| 1 | Đề cuối kì 20221 | 22 | [`01 - Đề cuối kì 20221.md`](<01 - Đề cuối kì 20221.md>) | [`01 - Đề cuối kì 20221.pdf`](<01 - Đề cuối kì 20221.pdf>) |
| 2 | Quiz ôn tập (34 trang) | 34 | [`02 - Quiz ôn tập (34 trang).md`](<02 - Quiz ôn tập (34 trang).md>) | [`02 - Quiz ôn tập (34 trang).pdf`](<02 - Quiz ôn tập (34 trang).pdf>) |
| 3 | Trắc nghiệm theo tuần (Tuần 1–2) | 10 | [`03 - Trắc nghiệm theo tuần.txt`](<03 - Trắc nghiệm theo tuần.txt>) | [`03 - Trắc nghiệm theo tuần.txt`](<03 - Trắc nghiệm theo tuần.txt>) |

---

## Đề 1 · Đề cuối kì 20221 (22 câu)

> **Trích dẫn nguồn:** File câu hỏi [`01 - Đề cuối kì 20221.md`](<01 - Đề cuối kì 20221.md>) · File lời giải [`01 - Đề cuối kì 20221 - Đáp án.md`](<01 - Đề cuối kì 20221 - Đáp án.md>) · File gốc [`01 - Đề cuối kì 20221.pdf`](<01 - Đề cuối kì 20221.pdf>)

22 câu · 20 câu trắc nghiệm · 1 câu ghép cặp · 1 câu điền kết quả

[Đề PDF gốc](<01 - Đề cuối kì 20221.pdf>) · Số câu tương ứng với số trang. Câu 22 trùng câu 9 trong đề gốc.

### Câu 1

Khi nào compiler xem xét đến các ký tự được phép sử dụng trong một ngôn ngữ lập trình?

- **A.** Khi sinh mã đích
- **B.** Khi phân tích dòng dữ liệu
- **C.** Khi phân tích từ vựng
- **D.** Khi phân tích cú pháp

### Câu 2

Các nút trong của cây phân tích cú pháp có nhãn là...

- **A.** Ký hiệu kết thúc
- **B.** Ký hiệu kết thúc, ký hiệu không kết thúc hoặc ε
- **C.** Ký hiệu kết thúc hoặc ε
- **D.** Ký hiệu không kết thúc

### Câu 3

Thao tác nào dưới đây **không** có trong giai đoạn biên dịch?

- **A.** Kiểm tra sự tương ứng về kiểu
- **B.** Kiểm tra cú pháp
- **C.** Phân phối bộ nhớ vật lý
- **D.** Quản lý bảng ký hiệu

### Câu 4

Cấu trúc nào cho mã 3 địa chỉ cần dùng 4 trường để lưu trữ?

- **A.** Cây phân tích cú pháp
- **B.** Bộ ba gián tiếp
- **C.** Bộ ba
- **D.** Bộ bốn

### Câu 5

Khẳng định nào dưới đây là **sai**?

- **A.** Một văn phạm nhập nhằng không thể thuộc lớp LR(k)
- **B.** Lớp ngôn ngữ LALR rộng hơn lớp SLR
- **C.** Phương pháp phân tích cho văn phạm LL(1) thuộc loại trên xuống (top down)
- **D.** Trong mọi văn phạm đơn nghĩa, suy dẫn trái và suy dẫn phải của một xâu phải giống nhau

### Câu 6

Đoạn mã sau đây bao gồm bao nhiêu khối cơ sở?

```text
    goto L2
L1: x:=x+1
L2: x:=x+1
L3: x:=x+1
    if x=1 then goto L1
    if x=2 then goto L3
    if x=3 then goto L5
L4: x:=x+1
L5: x:=x+1
    if x=4 then goto L4
```

- **A.** 7
- **B.** 1
- **C.** 9
- **D.** 8

### Câu 7

Loại lệnh nào dưới đây **không** sinh ra mã thực hiện sau khi dịch?

- **A.** Lệnh điều kiện
- **B.** Lệnh vào – ra
- **C.** Lệnh gán
- **D.** Lệnh khai báo

### Câu 8

Việc xác định giá trị các biểu thức và thay thế những tính toán trong thời gian thực hiện bằng những tính toán trong thời gian dịch gọi là

- **A.** Phân tích dòng dữ liệu (Data flow analysis)
- **B.** Tối ưu vòng lặp (Loop optimization)
- **C.** Tối ưu cục bộ (Local optimization)
- **D.** Tính giá trị hằng (Constant folding)

### Câu 9

Trong một compiler, nơi chứa thông tin về các biến và các thuộc tính của chúng là:

- **A.** Bảng phân tích cú pháp
- **B.** Bảng ký hiệu
- **C.** Stack ngữ nghĩa
- **D.** Cây phân tích cú pháp có chú giải

### Câu 10

Hãy cho biết trong các thao tác sau, thao tác nào thuộc phân tích ngữ nghĩa cho ngôn ngữ KPL?

- **A.** Tìm địa chỉ phần tử của mảng trong stack.
- **B.** Báo lỗi nếu biến điều khiển lệnh `for` có kiểu mảng
- **C.** Xác định `array` là từ khóa hay định danh
- **D.** Báo lỗi khi điều kiện trong lệnh `if` chứa toán tử gán

### Câu 11

Ghép nội dung ở cột bên trái với nội dung tương ứng ở cột bên phải.

| Giai đoạn | Ghép với | Lựa chọn |
| --- | :---: | --- |
| 1. Phân tích cú pháp | … | A. Văn phạm phi ngữ cảnh |
| 2. Sinh mã trung gian | … | B. Ôtômat hữu hạn đơn định |
| 3. Tối ưu mã | … | C. Mã 3 địa chỉ |
| 4. Phân tích từ vựng | … | D. Đồ thị dòng điều khiển |

### Câu 12

Trong các văn phạm sau, văn phạm nào là LL(k)? Chú ý rằng các sản xuất được phân cách bằng dấu phẩy.

- **A.** `S → aRa, R → S | ε`
- **B.** `S → SaA, A → AaA, A → a`
- **C.** `A → Ab, A → aB, B → Bd, B → d`
- **D.** `S → TA, A → +TA, A → ε, T → FB, B → *FB, B → ε, F → (S), F → a`

### Câu 13

Trong các lệnh dưới đây, lệnh nào viết bằng mã ba địa chỉ?

- **A.** `t[i]=1`
- **B.** `t[1]=x[2]`
- **C.** `t[i]=1 + 2`
- **D.** `a=t[1]+b`

### Câu 14

Giá trị nào sau đây **không** được hàm `TokenType checkKeyword(char *string)` của bộ phân tích từ vựng (scanner) cho ngôn ngữ KPL trả về?

- **A.** `KW_BEGIN`
- **B.** `TK_IDENT`
- **C.** `KW_INTEGER`
- **D.** `TK_NONE`

### Câu 15

Loại văn phạm phi ngữ cảnh nào cho nhiều cây phân tích cú pháp cho một xâu đưa vào?

- **A.** Văn phạm nhập nhằng
- **B.** Văn phạm tuyến tính trái
- **C.** Văn phạm chính quy
- **D.** Văn phạm đơn nghĩa

### Câu 16

…………… là biểu diễn của suy dẫn dưới dạng đồ thị

- **A.** Cây khung
- **B.** Cây cú pháp
- **C.** Cây phân tích cú pháp
- **D.** Cây nhị phân

### Câu 17

Xét chương trình KPL sau:

```pascal
program a;
function f(x: integer):integer;
begin
  return x*x;
end;
begin
  call WriteI (f(5));
end.
```

Chương trình gặp:

- **A.** Cả lỗi từ vựng và lỗi cú pháp
- **B.** Chỉ lỗi cú pháp
- **C.** Chỉ lỗi từ vựng
- **D.** Không có lỗi

### Câu 18

Đâu là một phần không thể thiếu trong bộ phân tích ngữ nghĩa?

- **A.** Bộ kiểm tra kiểu
- **B.** Yacc
- **C.** Bảng ký hiệu
- **D.** Lex

### Câu 19

Đặc điểm nào dưới đây **không phải** của compiler?

- **A.** Đọc toàn bộ chương trình nguồn và dịch ra ngôn ngữ máy
- **B.** Phát hiện các lỗi cú pháp
- **C.** Gỡ lỗi chậm
- **D.** Tốc độ thực hiện chương trình đưa vào chậm

### Câu 20

Cho văn phạm

```text
S → T S
S → T
T → # T
T → a
```

Hãy viết tập `FOLLOW(S)`. `$` là ký hiệu biểu diễn End Of File.

**Trả lời** …………………………

### Câu 21

Cho văn phạm

```text
S → ABCD
A → CDA | a | ε
B → BC | b
C → A
D → AC
```

Tập `FIRST(A)` là:

- **A.** `{b, ε}`
- **B.** `{a, b, ε}`
- **C.** `{a, b}`
- **D.** `{a, ε}`

### Câu 22

Trong một compiler, nơi chứa thông tin về các biến và các thuộc tính của chúng là:

- **A.** Bảng phân tích cú pháp
- **B.** Bảng ký hiệu
- **C.** Stack ngữ nghĩa
- **D.** Cây phân tích cú pháp có chú giải

---

<details>
<summary>Xem các lựa chọn đã tích trong ảnh gốc</summary>

Các lựa chọn này chưa được kiểm chứng. Dấu — chỉ câu chưa có lựa chọn rõ ràng.

| Câu | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đã tích | C | B | C | A | — | C | D | — | — | B | — |

| Câu | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20 | 21 | 22 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đã tích | — | A | A | A | — | — | A | D | — | — | — |

</details>

---

## Đề 2 · Quiz ôn tập (34 trang) (34 câu)

> **Trích dẫn nguồn:** File câu hỏi [`02 - Quiz ôn tập (34 trang).md`](<02 - Quiz ôn tập (34 trang).md>) · File lời giải [`02 - Quiz ôn tập (34 trang) - Đáp án.md`](<02 - Quiz ôn tập (34 trang) - Đáp án.md>) · File gốc [`02 - Quiz ôn tập (34 trang).pdf`](<02 - Quiz ôn tập (34 trang).pdf>)

**34 câu** · [Mở đáp án](<02 - Quiz ôn tập (34 trang) - Đáp án.md>) · [PDF gốc](<02 - Quiz ôn tập (34 trang).pdf>)

Số câu tương ứng với trang PDF. Chọn một phương án trừ khi có chỉ dẫn khác.

### Tối ưu mã

#### Câu 1

Việc sử dụng mã trung gian nhằm mục đích

- **A.** Giảm nhẹ việc phân tích cú pháp và phân tích ngữ nghĩa
- **B.** Cải thiện việc xử lý lỗi biên dịch
- **C.** Tạo điều kiện để sử dụng bộ tối ưu mã độc lập với máy cho các trình biên dịch khác nhau
- **D.** Tối ưu hóa việc sử dụng thanh ghi

#### Câu 2

Khẳng định nào sau đây là **SAI**?

- **A.** Trong một khối cơ bản, các lệnh được thực hiện tuần tự từ lệnh đầu đến lệnh cuối
- **B.** Khi loại các biểu thức con chung, cần một chương trình phân tích các biểu thức
- **C.** Muốn loại mã chết, cần thực hiện một chương trình tìm ra các biến sống
- **D.** Thay `x:=4*5` bởi `x:=20` là ví dụ về chiến lược loại biểu thức con chung

#### Câu 3

Mô tả nào dưới đây là về chiến lược “Giảm chi phí” trong tối ưu câu hỏi?

- **A.** Thay thế tính toán trong thời gian dịch bằng tính toán trong thời gian dịch
- **B.** Chuyển những tính toán bất biến ra khỏi vòng lặp
- **C.** Loại các biểu thức con chung
- **D.** Thay thế các phép toán có chi phí tính toán cao bằng những phép toán có chi phí thấp hơn

#### Câu 4

Loại mã chết nghĩa là

- **A.** Loại bỏ tất cả các nhãn
- **B.** Loại bỏ biến không cần sử dụng
- **C.** Loại bỏ các hàm không cần đến
- **D.** Loại bỏ các module sau khi sử dụng

#### Câu 5

Việc thay thế biến mà giá trị là một hằng bởi giá trị của nó được thực hiện trong chiến lược

- **A.** Constant propagation
- **B.** Copy propagation
- **C.** Tối ưu dòng điều khiển
- **D.** Giảm chi phí tính toán

### Mã trung gian

#### Câu 6

Giai đoạn nào trong compiler **không** phụ thuộc máy?

- **A.** Phân tích cú pháp
- **B.** Sinh mã trung gian
- **C.** Phân tích ngữ nghĩa
- **D.** Tất cả các giai đoạn nói trên

#### Câu 7

Một chương trình C truy cập đến phần tử mảng `X[i][j][k]`. Đoạn mã trung gian dưới đây được sinh ra cho chương trình

```text
t0 = i * 1024
t1 = j * 32
t2 = k * 4
t3 = t1 + t0
t4 = t3 + t2
t5 = X[t4]
```

Khẳng định nào là đúng cho khai báo mảng, biết rằng số nguyên được lưu trữ với 32 bit, ký tự 8 bit?

- **A.** `int X[32][32][8]`
- **B.** `int X[4][1024][32]`
- **C.** `char X[4][32][8]`
- **D.** `char X[32][16][2]`

#### Câu 8

Số biến trung gian cần dùng để sinh mã trung gian cho biểu thức `q+r/3+s-t*5+u*v/w` ít nhất là

- **A.** 6
- **B.** 7
- **C.** 8
- **D.** 9

#### Câu 9

Các lệnh dưới đây, lệnh nào viết bằng mã ba địa chỉ?

- **A.** `t[i+1]:=x`
- **B.** `t[i]:=y`
- **C.** `t[i]:=1 + i`
- **D.** `a:=t[i]+1`

#### Câu 10

Phát biểu nào sau đây là đúng cho mã 3 địa chỉ?

- **A.** Mỗi lệnh sử dụng đúng 3 địa chỉ
- **B.** Một lệnh được sử dụng tối đa 3 địa chỉ
- **C.** Không cho phép toán tử một ngôi
- **D.** Có thể dùng toán tử một ngôi nếu một trong 2 vế của lệnh gán chứa biến mảng

### Văn phạm KPL

#### Câu 11

Điều kiện LL(1) bị vi phạm ở tập sản xuất cho ký hiệu không kết thúc nào dưới đây của ngôn ngữ KPL?

- **A.** `<Condition2>`
- **B.** `<ÚnignedConstant>`
- **C.** `<Factor>`
- **D.** `<Term>`

#### Câu 12

*Chọn nhiều phương án.*

Từ tố nào dưới đây **không** thuộc `FOLLOW(<Arguments>)`?

- **A.** `SB_PLUS`
- **B.** `SB_LPAR`
- **C.** `KW_ELSE`
- **D.** `KW_WHILE`

#### Câu 13

*Chọn nhiều phương án.*

Cặp từ tố nào dưới đây **không** thuộc tập `FIRST2(<AssignSt>)`?

- **A.** `TK_IDENT SB_ASSIGN`
- **B.** `TK_IDENT SB_LSEL`
- **C.** `TK_IDENT SB_LPAR`
- **D.** `TK_IDENT SB_PLUS`

#### Câu 14

Tính `FOLLOW(<params2>)`

**Trả lời** …………………………

### Phân tích tiên định

#### Câu 15

Cho văn phạm

```text
A → x C B
B → z ∣ A x
C → yBz ∣ ε
```

Trong đó `{A, B, C}` là tập ký hiệu không kết thúc, A là ký hiệu đầu. Giá trị của ô `M[C, $]` trong bảng phân tích tiên định là

- **A.** Lỗi
- **B.** `C → ε`
- **C.** `C → yBz`
- **D.** `B → Ax`

#### Câu 16

Cho văn phạm `S → AB, A → aA ∣ b, B → bB ∣ c`. Ô `M[B,a]` của bảng phân tích tiên định có giá trị là:

- **A.** Lỗi
- **B.** `B → bB`
- **C.** `S → AB`
- **D.** Không lựa chọn nào ở trên

#### Câu 17

Trong các văn phạm sau, văn phạm nào là LL(k)?

- **A.** `S → Aa, A → BD, B → Bb, B → ε, D → d, D → ε`
- **B.** `S → 1S0, S → ε`
- **C.** `S → AaA, A → AaA, A → a`
- **D.** `S → 00S, S → S1, S → 1`

#### Câu 18

Trong các tập dưới đây, tập nào chỉ giá trị `FIRST(B)` của văn phạm với tập sản xuất

```text
A → cBaa
A → bCba
B → Ab
B → Ca
C → b
C → ba
```

- **A.** `{b}`
- **B.** `{c, b}`
- **C.** `{a}`
- **D.** `{a, b, ε}`

#### Câu 19

Trong stack của bộ phân tích cú pháp tiên định có thể chứa

- **A.** Tập ký hiệu kết thúc
- **B.** Tập ký hiệu không kết thúc
- **C.** Tập sản xuất
- **D.** Mọi ký hiệu của văn phạm

### Phân tích trên xuống

#### Câu 20

Bộ phân tích cú pháp trên xuống quay lui đạt đến trạng thái quay lui (b) lần đầu tiên khi nào?

- **A.** Không tìm được lựa chọn nào cho ký hiệu không kết thúc ở đỉnh stack D2
- **B.** Ký hiệu kết thúc ở đỉnh stack phù hợp với ký hiệu đang xét trên xâu vào
- **C.** Ký hiệu kết thúc ở đỉnh stack D2 không phù hợp với ký hiệu hiện hành
- **D.** Không quyết định được hành động là gạt hay thu gọn

#### Câu 21

Kết quả của bộ phân tích cú pháp trên xuống là

- **A.** Phân tích phải
- **B.** Phân tích trái
- **C.** Nghịch đảo của phân tích phải
- **D.** Nghịch đảo của phân tích trái

#### Câu 22

Văn phạm `A → AA ∣ (A) ∣ ε` không thích hợp cho phân tích cú pháp từ trên xuống vì

- **A.** Nhập nhằng
- **B.** Đệ quy trái
- **C.** Đệ quy phải
- **D.** Là văn phạm thứ bậc toán tử

#### Câu 23

Tập ký hiệu nào dưới đây được dùng trong stack D2 của bộ phân tích cú pháp trên xuống?

- **A.** Tập ký hiệu kết thúc của văn phạm
- **B.** Tập ký hiệu không kết thúc của văn phạm
- **C.** Tập tất cả các ký hiệu của văn phạm
- **D.** Tập tất cả các ký hiệu là vế trái sản xuất đệ quy của văn phạm

#### Câu 24

Thành phần nào dưới đây **không** thuộc hình trạng của giải thuật phân tích cú pháp trên xuống quay lui?

- **A.** Trạng thái hiện hành
- **B.** Vị trí ký hiệu đang xét
- **C.** Lịch sử gạt - thu gọn
- **D.** Dạng câu trái

### Cú pháp KPL

#### Câu 25

Biểu thức nào dưới đây là đúng cú pháp của KPL?

- **A.** `a+-b`
- **B.** `a-- - --b`
- **C.** `-5 + a * b`
- **D.** `5 + f(a) - g()`

#### Câu 26

Khẳng định nào dưới đây là đúng về kiểu mảng của KPL?

- **A.** Ngôn ngữ chỉ cho phép dùng mảng 1 chiều
- **B.** Ngôn ngữ cho phép dùng mảng với số chiều bất kỳ
- **C.** Ngôn ngữ cho phép dùng mảng 1 chiều và 2 chiều
- **D.** Phần tử ở dòng 2, cột 3 của ma trận A được viết là `A(.1,3.)`

#### Câu 27

Khai báo hằng nào dưới đây là đúng cú pháp của KPL?

- **A.** `CONST I=1,J=2;`
- **B.** `CONST I:=1; J:= I+2;`
- **C.** `CONST I=-1; J=I;`
- **D.** `CONST I=1; J=I+1;`

#### Câu 28

Khẳng định nào là **sai** về chương trình con trong ngôn ngữ KPL?

- **A.** Kiểu trả về của hàm chỉ có thể là char hoặc integer
- **B.** Kiểu của tham số có thể là mảng nếu ta dùng một tên cho nó trong khai báo kiểu
- **C.** Hàm không tham số khi khai báo không dùng cặp ngoặc đơn
- **D.** Các hàm chuẩn để đọc vào đều không có tham số

#### Câu 29

Khẳng định nào dưới đây là đúng trong ngôn ngữ KPL?

- **A.** Chương trình bắt buộc phải có dòng đầu chứa tên chương trình
- **B.** Sau khi khai báo biến vẫn có thể viết khai báo hằng bắt đầu bằng từ khóa CONST
- **C.** Bắt buộc khai báo thủ tục trước khai báo hàm
- **D.** Chương trình không thể không có phần khai báo (hằng, kiểu, biến, chương trình con)

### Tổng quan về trình dịch

#### Câu 30

Một lập trình viên viết nhầm chương trình thành nhân hai số thay vì chia hai số đó, loại trình dịch nào dưới đây phát hiện được lỗi này?

- **A.** compiler
- **B.** interpreter
- **C.** cả compiler lẫn interpreter
- **D.** không loại trình dịch nào

#### Câu 31

Loại chương trình hệ thống nào dưới đây tích hợp các mô-đun được biên dịch riêng lẻ của chương trình thành một dạng có thể thực thi được?

- **A.** compiler
- **B.** debugger
- **C.** assembler
- **D.** linker

#### Câu 32

Đâu là thứ tự đúng của các quá trình trong compiler?

- **A.** Sinh mã → Phân tích cú pháp → Phân tích từ vựng
- **B.** Phân tích cú pháp → Sinh mã → Phân tích từ vựng
- **C.** Phân tích từ vựng → Phân tích cú pháp → Sinh mã

#### Câu 33

Khẳng định nào dưới đây **không** thể hiện sự khác biệt giữa trình biên dịch (compiler) và trình thông dịch (interpreter)?

- **A.** Đầu vào của compiler là toàn bộ chương trình trong khi đầu vào của interpreter là từng dòng lệnh
- **B.** Chương trình viết trên ngôn ngữ dùng trình dịch compiler chạy chậm hơn chương trình viết trên ngôn ngữ dùng trình dịch interpreter
- **C.** Compiler báo lỗi sau khi phân tích toàn bộ chương trình trong khi interpreter báo lỗi ngay tại dòng lệnh gặp lỗi.
- **D.** Compiler dịch chương trình nguồn ra ngôn ngữ máy, trong khi interpreter dịch ra ngôn ngữ trung gian.

#### Câu 34

Ngôn ngữ nào dưới đây có trình dịch hoàn toàn là compiler?

- **A.** VISUAL BASIC
- **B.** PYTHON
- **C.** PASCAL
- **D.** RUBY

---

## Đề 3 · Trắc nghiệm theo tuần (Tuần 1–2) (10 câu)

> **Trích dẫn nguồn:** File gốc [`03 - Trắc nghiệm theo tuần.txt`](<03 - Trắc nghiệm theo tuần.txt>)

### Tuần 1

#### Câu 1

Ngôn ngữ nào dưới đây có trình dịch hoàn toàn là compiler?

- **A.** VISUAL BASIC
- **B.** PYTHON
- **C.** PASCAL
- **D.** RUBY

#### Câu 2

Khẳng định nào dưới đây **không** thể hiện sự khác biệt giữa trình biên dịch (compiler) và trình thông dịch (interpreter)?

- **A.** Đầu vào của compiler là toàn bộ chương trình trong khi đầu vào của interpreter là từng dòng lệnh
- **B.** Chương trình viết trên ngôn ngữ dùng trình dịch compiler chạy chậm hơn chương trình viết trên ngôn ngữ dùng trình dịch interpreter
- **C.** Compiler báo lỗi sau khi phân tích toàn bộ chương trình trong khi interpreter báo lỗi ngay tại dòng lệnh gặp lỗi
- **D.** Compiler dịch chương trình nguồn ra ngôn ngữ máy, trong khi interpreter dịch ra ngôn ngữ trung gian

#### Câu 3

Đâu là thứ tự đúng của các quá trình trong compiler?

- **A.** Sinh mã ⇒ Phân tích cú pháp ⇒ Phân tích từ vựng
- **B.** Phân tích cú pháp ⇒ Sinh mã ⇒ Phân tích từ vựng
- **C.** Phân tích từ vựng ⇒ Phân tích cú pháp ⇒ Sinh mã

#### Câu 4

Loại chương trình hệ thống nào dưới đây tích hợp các mô-đun được biên dịch riêng lẻ của chương trình thành một dạng có thể thực thi được?

- **A.** compiler
- **B.** debugger
- **C.** assembler
- **D.** linker

#### Câu 5

Một lập trình viên viết nhầm chương trình thành nhân hai số thay vì chia hai số đó, loại trình dịch nào dưới đây phát hiện được lỗi này?

- **A.** compiler
- **B.** interpreter
- **C.** cả compiler lẫn interpreter
- **D.** không loại trình dịch nào

### Tuần 2

#### Câu 6

Khẳng định nào dưới đây là **đúng** trong ngôn ngữ KPL?

- **A.** Chương trình bắt buộc phải có dòng đầu chứa tên chương trình
- **B.** Sau khi khai báo biến vẫn có thể viết khai báo hằng bắt đầu bằng từ khóa `CONST`
- **C.** Bắt buộc khai báo thủ tục trước khai báo hàm
- **D.** Chương trình không thể không có phần khai báo (hằng, kiểu, biến, chương trình con)

#### Câu 7

Khẳng định nào là **sai** về chương trình con trong ngôn ngữ KPL?

- **A.** Kiểu trả về của hàm chỉ có thể là `char` hoặc `integer`
- **B.** Kiểu của tham số có thể là mảng nếu ta dùng một tên cho nó trong khai báo kiểu
- **C.** Hàm không tham số khi khai báo không dùng cặp ngoặc đơn
- **D.** Các hàm chuẩn để đọc vào đều không có tham số

#### Câu 8

Khai báo hằng nào dưới đây là đúng cú pháp của KPL?

- **A.** `CONST I=1,J=2;`
- **B.** `CONST I:=1; J:= I+2;`
- **C.** `CONST I=-1; J=I;`
- **D.** `CONST I=1; J=I+1;`

#### Câu 9

Khẳng định nào dưới đây là **đúng** về kiểu mảng của KPL?

- **A.** Ngôn ngữ chỉ cho phép dùng mảng 1 chiều
- **B.** Ngôn ngữ cho phép dùng mảng với số chiều bất kỳ
- **C.** Ngôn ngữ cho phép dùng mảng 1 chiều và 2 chiều
- **D.** Phần tử ở dòng 2, cột 3 của ma trận `A` được viết là `A(.1,3.)`

#### Câu 10

Biểu thức nào dưới đây là đúng cú pháp của KPL?

- **A.** `a+-b`
- **B.** `a-- - --b`
- **C.** `-5 + a * b`
- **D.** `5 + f(a) - g()`
