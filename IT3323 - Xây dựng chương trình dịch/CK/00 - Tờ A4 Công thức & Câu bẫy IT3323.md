# Tờ A4 Công thức, Quy trình giải tay & Câu bẫy kinh điển — IT3323

> **Môn:** IT3323 · Xây dựng chương trình dịch (HUST) · **Mục tiêu:** Đọc nhanh 20–30 phút trước giờ thi, phủ trọn 13 Unit & 66 câu đề thi/quiz.

---

## 1. Tổng quan trình dịch & Các giai đoạn (Unit 01–02)

### Chuỗi công cụ & Phân chia Front-end / Back-end

| Thành phần / Giai đoạn | Vai trò cốt lõi | Thuộc phần |
| :--- | :--- | :---: |
| **Phân tích từ vựng (Scanner)** | Đọc ký tự, bỏ khoảng trắng/chú thích, gom thành từ tố (token), báo lỗi **ký tự không hợp lệ**. | Front-end *(độc lập máy)* |
| **Phân tích cú pháp (Parser)** | Kiểm tra cấu trúc theo văn phạm phi ngữ cảnh (CFG), dựng cây phân tích cú pháp. | Front-end *(độc lập máy)* |
| **Phân tích ngữ nghĩa** | Kiểm tra kiểu, phạm vi, khai báo – sử dụng (nhờ Bảng ký hiệu & Bộ kiểm tra kiểu). | Front-end *(độc lập máy)* |
| **Sinh mã trung gian** | Dịch sang biểu diễn độc lập máy (mã 3 địa chỉ, cây cú pháp, hậu tố). | Front-end *(độc lập máy)* |
| **Tối ưu mã** | Cải thiện tốc độ/kích thước trên mã trung gian (độc lập máy) hoặc mã đích (phụ thuộc máy). | Trung gian / Back-end |
| **Sinh mã đích** | Sinh hợp ngữ/mã máy đích (hoặc mã máy ngăn xếp ảo), cấp phát thanh ghi/offset. | Back-end *(phụ thuộc máy)* |
| **Bảng ký hiệu & Quản lý lỗi** | Lưu thuộc tính định danh (tên, kiểu, phạm vi, offset) và xử lý lỗi **xuyên suốt mọi giai đoạn**. | Toàn bộ trình dịch |

- **Chuỗi xây dựng chương trình:** Tiền xử lý $\to$ Trình biên dịch (Compiler) $\to$ Hợp dịch (Assembler) $\to$ **Trình liên kết (Linker)** *(ghép mô-đun đối tượng + thư viện thành file khả thi)* $\to$ Bộ nạp (Loader).
- **Trình biên dịch vs Hệ điều hành:** Trình biên dịch tính kích thước & độ dời (offset), **KHÔNG phân phối bộ nhớ vật lý** (việc này do HĐH làm khi chạy).
- **Compiler vs Interpreter:** Chương trình biên dịch sang mã máy chạy **nhanh hơn** thông dịch (phân biệt thời gian dịch vs thời gian chạy). Phân loại theo bài giảng: **Pascal** = biên dịch thuần; **Python, VB** = kết hợp biên dịch + thông dịch; **FoxPro** = thông dịch thuần.
- **Ghép cặp công cụ kinh điển:** PT từ vựng $\leftrightarrow$ **Ôtômat hữu hạn đơn định (DFA)** · PT cú pháp $\leftrightarrow$ **Văn phạm phi ngữ cảnh (CFG)** · Sinh mã trung gian $\leftrightarrow$ **Mã 3 địa chỉ** · Tối ưu mã $\leftrightarrow$ **Đồ thị dòng điều khiển (CFG)**.

---

## 2. Văn phạm Chomsky, Cây cú pháp & Cú pháp KPL (Unit 03–04)

### Phân cấp Chomsky

| Loại | Lớp ngôn ngữ | Công cụ sản sinh | Công cụ đoán nhận | Ứng dụng trong trình dịch |
| :---: | :--- | :--- | :--- | :--- |
| **0** | Đệ quy kể được | Văn phạm ngữ cấu | Máy Turing | Bài toán tổng quát |
| **1** | Cảm ngữ cảnh | Văn phạm cảm ngữ cảnh | Ôtômat tuyến tính giới nội | Ngôn ngữ tự nhiên |
| **2** | **Phi ngữ cảnh** | **Văn phạm phi ngữ cảnh (CFG)** | **Ôtômat đẩy xuống (PDA)** | **Cú pháp NNLT** |
| **3** | **Chính quy** | **Văn phạm chính quy / Regex** | **Ôtômat hữu hạn (FA/DFA)** | **Từ vựng NNLT** |

### Cây phân tích cú pháp, Suy dẫn & Nhập nhằng

- **Cây phân tích cú pháp (Parse Tree):** Nút gốc = ký hiệu đầu $S$; **nút trong = ký hiệu không kết thúc**; nút lá = ký hiệu kết thúc hoặc $\varepsilon$ (nếu cha chỉ có 1 con duy nhất là $\varepsilon$). *Khác với AST (cây cú pháp trừu tượng) vốn lược bỏ chi tiết sản xuất.*
- **Văn phạm nhập nhằng (Ambiguous):** Chỉ cần tồn tại **ít nhất 1 xâu** có $\ge 2$ cây phân tích cú pháp khác nhau (tương đương $\ge 2$ suy dẫn trái khác nhau). Khử nhập nhằng biểu thức bằng cách tách tầng ưu tiên (`E -> E+T | T`, `T -> T*F | F`).
- **BẪY SUY DẪN TRÁI VS PHẢI:** Văn phạm đơn nghĩa đảm bảo mỗi xâu có **1 cây duy nhất**, nhưng **suy dẫn trái và suy dẫn phải vẫn khác nhau về thứ tự thay thế**!
  - *Phản ví dụ:* $S \to AB, A \to a, B \to b$. Suy dẫn trái: $S \Rightarrow AB \Rightarrow aB \Rightarrow ab$; suy dẫn phải: $S \Rightarrow AB \Rightarrow Ab \Rightarrow ab$.
- **Phân tích trái** = dãy số hiệu sản xuất dùng trong suy dẫn trái. **Phân tích phải** = **nghịch đảo** dãy số hiệu sản xuất trong suy dẫn phải.

### 7 Quy tắc cú pháp KPL hay ra thi

1. **Khung chương trình:** Bắt buộc mở đầu bằng `PROGRAM Ten;` và kết thúc toàn chương trình bằng dấu chấm `.`.
2. **Thứ tự trong `<Block>`:** `[CONST] [TYPE] [VAR] [FUNCTION/PROCEDURE ...]` rồi `BEGIN <Statements> END`. Các phần khai báo đều tùy chọn; `FUNCTION` và `PROCEDURE` khai báo xen kẽ tùy ý.
3. **Khai báo hằng `CONST`:** Dùng `=`, kết thúc từng mục bằng `;`, cho phép hằng âm (`-1`), ký tự (`'a'`) và tham chiếu hằng đã khai báo trước (`CONST I = -1; J = I;`). **KHÔNG cho phép biểu thức** như `I + 1`.
4. **Kiểu mảng `ARRAY`:** Cú pháp `ARRAY(.n.) OF <Type>`. Cho phép **số chiều bất kỳ** bằng cách lồng nhau (VD: `ARRAY(.3.) OF ARRAY(.4.) OF INTEGER`).
5. **Tham số hình thức (`compileParam`):** **CHỈ nhận kiểu cơ bản (`INTEGER` hoặc `CHAR`)** — **KHÔNG nhận kiểu mảng**, kể cả khi đã đặt tên kiểu bằng `TYPE`.
6. **Hàm vs Thủ tục:**
   - KPL **không có từ khóa `return`** — hàm trả kết quả bằng cách **gán cho tên hàm** (`f := x * x;`).
   - Gọi thủ tục phải có từ khóa `CALL` (`CALL P(a);`); gọi hàm nằm trong biểu thức (`x := F(a);`).
   - Hàm/thủ tục **không có tham số thì KHÔNG viết `()`** khi khai báo và khi gọi (VD: `x := F;` chứ không phải `F()`).
7. **Biểu thức:** Được phép có dấu `+` hoặc `-` một ngôi ở đầu (VD: `-5 + a * b` hợp lệ).

---

## 3. Phân tích từ vựng, Regex & Ôtômat (Unit 05)

- **Phân biệt:** **Token** (loại từ tố, VD `TK_IDENT`) · **Lexeme** (chuỗi ký tự cụ thể, VD `count`) · **Pattern** (quy tắc/Regex mô tả tập lexeme).
- **Quy trình chuẩn:** Biểu thức chính quy (Regex) $\xrightarrow{\text{Thompson}}$ NFA $\xrightarrow{\text{Subset Construction}}$ DFA $\to$ Tối thiểu hóa DFA (gộp các trạng thái tương đương).
- **Scanner KPL (`KPLC`):**
  - Chú thích KPL đặt trong `(* ... *)`. Nếu gặp trạng thái kết thúc phải đọc thừa 1 ký tự (trạng thái vàng trên DFA), ký tự hiện hành đã là ký tự đầu của token tiếp theo.
  - **Nhóm token KPLC:** `TK_NONE`, `TK_IDENT`, `TK_NUMBER`, `TK_CHAR`, `TK_EOF`; từ khóa `KW_*` (20 từ khóa); ký hiệu `SB_*` (lưu ý `SB_LSEL` = `(.`, `SB_RSEL` = `.)`, `SB_ASSIGN` = `:=`, `SB_NEQ` = `!=`, `SB_EQ` = `=`).
  - **Cơ chế `checkKeyword()` (hay bẫy):**
    - Trong `KPLC/token.c`: `checkKeyword()` trả về `KW_*` nếu khớp từ khóa, trả về **`TK_NONE`** nếu không khớp; sau đó `scanner.c` đổi `TK_NONE` thành **`TK_IDENT`**.
    - Trong slide Unit 05 trang 11 (mã giả): viết `if (checkKeyword(token) == TK_IDENT)`. Đề 20221 câu 14 hỏi mã trả về khi nhận định danh $\implies$ chọn **`TK_IDENT`**.

---

## 4. Phân tích cú pháp & Quy trình giải tay `FIRST` / `FOLLOW` / `LL(1)` (Unit 06–09)

### Phân tích trên xuống có quay lui (Unit 06)

- Hình trạng: `(s, i, alpha, beta)` với trạng thái `q` (bình thường), `b` (quay lui), `t` (kết thúc); **2 stack**:
  - `D1` ($\alpha$): lưu lịch sử các lựa chọn sản xuất đã thử & ký hiệu vào đã khớp.
  - `D2` ($\beta$): lưu dạng câu trái hiện tại $\implies$ chứa **tập tất cả các ký hiệu của văn phạm** (cả kết thúc & không kết thúc), đáy là `#`.
- **Điều kiện quay lui:** Ký hiệu kết thúc ở đỉnh `D2` **không khớp** ký hiệu hiện hành trên băng vào.
- **Nhược điểm:** Thời gian hàm mũ; rơi vào **lặp vô hạn nếu văn phạm có đệ quy trái** (VD: $A \to AA$). *(Chú ý: "Lịch sử gạt - thu gọn" là của phân tích dưới lên, KHÔNG phải trên xuống).*

### Bước 0: Biến đổi văn phạm trước khi kiểm tra LL(1)

1. **Khử đệ quy trái trực tiếp:**
   $$A \to A\alpha_1 \mid \dots \mid A\alpha_m \mid \beta_1 \mid \dots \mid \beta_n \quad \Longrightarrow \quad \begin{cases} A \to \beta_1 A' \mid \dots \mid \beta_n A' \\ A' \to \alpha_1 A' \mid \dots \mid \alpha_m A' \mid \varepsilon \end{cases}$$
   *(Ví dụ kinh điển: $E \to E+T \mid T \implies E \to TE',\; E' \to +TE' \mid \varepsilon$.)*
2. **Khử đệ quy trái gián tiếp:** Đánh thứ tự $A_1, \dots, A_n$. Với $i = 1 \dots n$: thay mọi $A_i \to A_j \gamma$ ($j < i$) bằng các sản xuất của $A_j$, sau đó khử đệ quy trái trực tiếp cho $A_i$.
3. **Rút thừa số trái (Left Factoring):**
   $$A \to \alpha\beta_1 \mid \alpha\beta_2 \mid \gamma \quad \Longrightarrow \quad A \to \alpha A' \mid \gamma, \quad A' \to \beta_1 \mid \beta_2$$
   *(Trong KPL: `<Factor>` và `<AssignSt>` có tiền tố chung `TK_IDENT` nên vi phạm LL(1), thỏa LL(2), cần rút thừa số trái hoặc xem trước 2 token.)*

### Quy trình 3 bước tính `FIRST` và `FOLLOW`

| Tập cần tính | Quy tắc giải tay (lặp đến khi không thêm được phần tử mới) |
| :--- | :--- |
| **`FIRST(X)`** | **1.** Nếu $X$ là ký hiệu kết thúc $\implies \text{FIRST}(X) = \{X\}$.<br>**2.** Nếu có $X \to \varepsilon \implies$ thêm $\varepsilon$ vào $\text{FIRST}(X)$.<br>**3.** Nếu $X \to Y_1 Y_2 \dots Y_k$: thêm $\text{FIRST}(Y_1) \setminus \{\varepsilon\}$; với $i = 1 \dots k-1$, nếu $\varepsilon \in \text{FIRST}(Y_1), \dots, \text{FIRST}(Y_i)$ thì thêm $\text{FIRST}(Y_{i+1}) \setminus \{\varepsilon\}$; nếu **mọi** $Y_1 \dots Y_k$ đều sinh $\varepsilon$ thì thêm $\varepsilon$. |
| **`FOLLOW(A)`** | **1.** Với ký hiệu bắt đầu $S$: thêm `$` (EOF) vào $\text{FOLLOW}(S)$.<br>**2.** Với mọi sản xuất $B \to \alpha A \beta$: thêm $\text{FIRST}(\beta) \setminus \{\varepsilon\}$ vào $\text{FOLLOW}(A)$.<br>**3.** Với $B \to \alpha A$, **hoặc** $B \to \alpha A \beta$ mà $\varepsilon \in \text{FIRST}(\beta)$: thêm **toàn bộ $\text{FOLLOW}(B)$** vào $\text{FOLLOW}(A)$. |

> **Nhớ nhanh:** $\varepsilon$ **KHÔNG bao giờ** xuất hiện trong `FOLLOW`; ngược lại ký hiệu kết thúc băng `$` chỉ xuất hiện trong `FOLLOW` (không nằm trong `FIRST`).

### Ví dụ mẫu giải tay `FIRST` / `FOLLOW` / Bảng `LL(1)`

Cho văn phạm: $E \to TE'$, $E' \to +TE' \mid \varepsilon$, $T \to FT'$, $T' \to *FT' \mid \varepsilon$, $F \to (E) \mid \text{id}$.

1. **Tính `FIRST`:**
   - $\text{FIRST}(F) = \{ (, \text{id} \}$ $\implies \text{FIRST}(T) = \text{FIRST}(F) = \{ (, \text{id} \}$ $\implies \text{FIRST}(E) = \text{FIRST}(T) = \{ (, \text{id} \}$.
   - $\text{FIRST}(E') = \{ +, \varepsilon \}$; $\text{FIRST}(T') = \{ *, \varepsilon \}$.
2. **Tính `FOLLOW`:**
   - $\text{FOLLOW}(E)$: $E$ là ký hiệu đầu $\to$ thêm `$`; từ $F \to (E)$ $\to$ thêm `)` $\implies \text{FOLLOW}(E) = \{ \$, ) \}$.
   - $\text{FOLLOW}(E')$: từ $E \to TE'$ $\to$ nhận $\text{FOLLOW}(E) = \{ \$, ) \}$.
   - $\text{FOLLOW}(T)$: từ $E \to TE'$ $\to$ nhận $\text{FIRST}(E') \setminus \{\varepsilon\} = \{+\}$; vì $\varepsilon \in \text{FIRST}(E')$ nên nhận thêm $\text{FOLLOW}(E) = \{\$, )\}$ $\implies \text{FOLLOW}(T) = \{ +, ), \$ \}$.
   - $\text{FOLLOW}(T')$: từ $T \to FT'$ $\to$ nhận $\text{FOLLOW}(T) = \{ +, ), \$ \}$.
   - $\text{FOLLOW}(F)$: từ $T \to FT'$ $\to$ nhận $(\text{FIRST}(T') \setminus \{\varepsilon\}) \cup \text{FOLLOW}(T) = \{ *, +, ), \$ \}$.
3. **Điền bảng `M[A, a]`:**
   - Với $A \to \alpha$: điền $A \to \alpha$ vào $M[A, a]$ với mọi $a \in \text{FIRST}(\alpha)$.
   - Nếu $\varepsilon \in \text{FIRST}(\alpha)$: điền $A \to \alpha$ vào $M[A, b]$ với mọi $b \in \text{FOLLOW}(A)$ (kể cả cột `$`).
   - Ô còn lại = **Lỗi**; $M[a, a] =$ **đẩy/khớp**; $M[\#, \$] =$ **nhận**. *(Hoạt động: đẩy vế phải vào stack theo **thứ tự ngược** để ký hiệu trái nhất nằm trên đỉnh stack!)*

| $M[A, a]$ | `id` | `+` | `*` | `(` | `)` | `$` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$E$** | $E \to TE'$ | | | $E \to TE'$ | | |
| **$E'$** | | $E' \to +TE'$ | | | $E' \to \varepsilon$ | $E' \to \varepsilon$ |
| **$T$** | $T \to FT'$ | | | $T \to FT'$ | | |
| **$T'$** | | $T' \to \varepsilon$ | $T' \to *FT'$ | | $T' \to \varepsilon$ | $T' \to \varepsilon$ |
| **$F$** | $F \to \text{id}$ | | | $F \to (E)$ | | |

### Điều kiện `LL(1)` & Hệ cấp phân tích cú pháp

- **Điều kiện cần và đủ `LL(1)`:** Với mọi tập sản xuất $A \to \alpha_1 \mid \alpha_2 \mid \dots \mid \alpha_n$:
  1. $\text{FIRST}(\alpha_i) \cap \text{FIRST}(\alpha_j) = \emptyset \quad (\forall i \neq j)$.
  2. Nếu $\alpha_i \Rightarrow^* \varepsilon$ thì $\text{FIRST}(\alpha_j) \cap \text{FOLLOW}(A) = \emptyset \quad (\forall j \neq i)$ *(và có tối đa 1 nhánh sinh $\varepsilon$)*.
- **Phân cấp:** $\text{LL(1)} \subset \text{LR(1)}$ và $\text{SLR(1)} \subset \text{LALR(1)} \subset \text{LR(1)}$.
  - Mọi văn phạm **có đệ quy trái** hoặc **nhập nhằng** đều **KHÔNG phải LL(k)**.
  - Mọi văn phạm **nhập nhằng** đều **KHÔNG phải LR(k)** (kể cả SLR, LALR).
  - Văn phạm **LALR(1)** rộng hơn **SLR(1)** nhưng số trạng thái bằng SLR(1).

### Đệ quy trên xuống (`compile...` trong KPLC) & Các tập `FOLLOW` hay hỏi

- Nguyên tắc viết hàm: mỗi ký hiệu không kết thúc $\leftrightarrow$ 1 hàm `compileX()`; `eat(tok)` đối chiếu `lookAhead` rồi gọi `scan()`.
- Trong `switch (lookAhead->tokenType)`: các nhánh không rỗng ứng với **`FIRST`**, nhánh rỗng ($\varepsilon$) ứng với **`FOLLOW`** (chỉ `break;` không gọi `eat`), còn lại `default:` báo lỗi.
- **Thuộc lòng các tập KPL hay thi:**
  - `FOLLOW(<Statement>) = { SB_SEMICOLON, KW_END, KW_ELSE }`.
  - `FOLLOW(<params2>) = { ) }` (`SB_RPAR`, vì `compileParams()` gọi `eat(SB_RPAR)` ngay sau).
  - Sau `<Arguments>` của lời gọi hàm/thủ tục: có thể gặp `+`, `ELSE`, `;`, `END`... nhưng **KHÔNG thể gặp `SB_LPAR` (`(`) hoặc `KW_WHILE`**.
  - Sau `TK_IDENT` ở đầu `<AssignSt>`: bắt buộc là `:=` (`SB_ASSIGN`) hoặc `(.` (`SB_LSEL`) $\implies$ `TK_IDENT SB_LPAR` và `TK_IDENT SB_PLUS` đều **sai**.

---

## 5. Phân tích ngữ nghĩa & Bảng ký hiệu (Unit 10)

### Phân biệt 4 loại lỗi kinh điển

| Loại lỗi | Giai đoạn phát hiện | Ví dụ chuẩn đề thi |
| :--- | :--- | :--- |
| **Từ vựng** | Scanner | Ký tự không hợp lệ (`@`, `$`), hằng ký tự không đóng nháy. |
| **Cú pháp** | Parser | Thiếu `;`, sai cấu trúc lệnh. **Bẫy:** `return x*x;` trong KPL là **CHỈ lỗi cú pháp** (`return` là định danh hợp lệ, nhưng sau định danh thiếu `:=`). |
| **Ngữ nghĩa** | Semantic / Type Checker | **Biến điều khiển `for` kiểu mảng**, dùng biến chưa khai báo, sai số/kiểu tham số, gán khác kiểu, chỉ số mảng không phải số nguyên. |
| **Logic / Runtime** | **Không trình dịch nào** | Viết nhầm `*` thành `/` (cả hai đều hợp lệ về cú pháp & kiểu), chia cho 0 khi chạy. |

### Bảng ký hiệu, Phạm vi & Văn phạm thuộc tính

- **Phạm vi tĩnh (Static scoping):** Xác định theo văn bản chương trình theo **luật khối lồng gần nhất** (C, Pascal, KPL). **Phạm vi động (Dynamic scoping):** Tra trên stack các bản hoạt động lúc chạy (Lisp, Snobol).
- **Bảng ký hiệu (`SymTab`, `Scope`, `Object`):** Hoạt động như một **stack các phạm vi**: `enterScope` (vào khối) $\to$ `insert` (không ghi đè khối ngoài) $\to$ `lookup` (tìm từ **trong ra ngoài**) $\to$ `exitScope` (thoát khối, xóa phạm vi gần nhất). Cấu trúc dữ liệu phổ biến nhất: **bảng băm (hash table)**.
- **Lưu ý khai báo:** Trong KPL, lệnh khai báo (`CONST`, `TYPE`, `VAR`) chỉ ghi thông tin vào bảng ký hiệu và tính offset, **không sinh lệnh thực thi riêng**.
- **Định nghĩa tựa cú pháp (SDD) — Phân biệt 2 loại thuộc tính:**
  - **Thuộc tính tổng hợp (Synthesized):** Giá trị tại nút tính từ **các nút con** (đi từ dưới lên). VD: `E.val`, `E.place`, `E.code`.
  - **Thuộc tính kế thừa (Inherited):** Giá trị tại nút tính từ **nút cha và/hoặc nút anh em** (đi từ trên xuống / ngang). VD: `L.in` truyền kiểu xuống danh sách biến `float id1, id2, id3`.

---

## 6. Sinh mã trung gian, Sinh mã đích & Tối ưu mã (Unit 11–13)

### A. Mã trung gian & Mã 3 địa chỉ (Unit 11)

- **Lợi ích cốt lõi:** Tách Front-end khỏi Back-end, cho phép **dùng chung bộ tối ưu mã độc lập với máy** cho nhiều trình biên dịch.
- **Mã 3 địa chỉ (3-Address Code):** Mỗi lệnh dùng **tối đa 3 địa chỉ** (tối đa 1 toán tử vế phải + 1 phép gán).
  - Các dạng chuẩn: `x := y op z`, `x := op y`, `x := y`, `goto L`, `if x relop y goto L`, `param x` / `call p, n`, và lệnh mảng `x := y[i]` hoặc **`t[i] := 1` / `t[i] := y`** (đúng 3 địa chỉ!).
  - **Đếm số biến tạm:** Nếu không tái sử dụng biến tạm, mỗi phép toán sinh 1 biến tạm mới (`newtemp`) $\implies$ biểu thức có $k$ phép toán hai ngôi cần **$k$ biến tạm**.
- **So sánh 3 cấu trúc cài đặt lệnh 3 địa chỉ:**

| Cấu trúc | Số trường | Dạng lưu trữ | Đặc điểm nhớ nhanh |
| :--- | :---: | :--- | :--- |
| **Bộ bốn (Quadruple)** | **4** | `(op, arg1, arg2, result)` | Lưu biến tạm vào bảng ký hiệu; **dễ di chuyển lệnh** khi tối ưu. |
| **Bộ ba (Triple)** | **3** | `(op, arg1, arg2)` | Không tạo tên tạm, tham chiếu bằng chỉ số dòng `(0), (1)`; khó đổi thứ tự lệnh. |
| **Bộ ba gián tiếp** | 3 + mảng trỏ | Danh sách con trỏ trỏ tới bộ ba | Kết hợp ưu điểm: không cần tên tạm & dễ đổi thứ tự khi tối ưu. |

- **Ký pháp hậu tố (RPN):** Toán hạng trước, toán tử sau, không cần ngoặc. VD: `a + b * c` $\to$ `a b c * +`; `(a + b) * c` $\to$ `a b + c *`.
- **Công thức địa chỉ mảng (Row-major — lưu theo dòng):**
  - Mảng 1 chiều (kích thước phần tử $w$ byte): $\text{addr}(A[i]) = \text{base} + (i - \text{low}) \cdot w$.
  - Mảng 2 chiều: $\text{addr}(A[i_1, i_2]) = \text{base} + \big((i_1 - \text{low}_1)\cdot n_2 + (i_2 - \text{low}_2)\big)\cdot w$ với $n_2 = \text{high}_2 - \text{low}_2 + 1$.
  - Mảng 3 chiều C-style `T X[D1][D2][D3]` (chỉ số từ 0):
    $$\text{offset}(X[i][j][k]) = i \cdot (D_2 D_3 w) + j \cdot (D_3 w) + k \cdot w$$
  - **Mẹo giải ngược từ công thức độ dời:** Cho `1024*i + 32*j + 4*k` với `int` ($w = 4$): đọc từ **phải sang trái** $\implies D_3 = 32 / 4 = 8$, $D_2 = 1024 / 32 = 32$, còn $D_1$ tùy ý $\implies$ khớp `int X[32][32][8]`.

### B. Sinh mã đích — Tổ chức bộ nhớ & Máy ngăn xếp KPL (Unit 12)

- **Tổ chức bộ nhớ chạy (tổng quát):** `Code` (mã thực thi) | `Static` (biến tĩnh/toàn cục) | `Stack` (khung kích hoạt) | `Heap` (cấp phát động).
- **Máy ngăn xếp KPL (KPL VM):** 2 vùng nhớ (**Code buffer** & **Stack**) và 3 thanh ghi: **`PC`** (con trỏ lệnh), **`B`** (base của frame hiện tại), **`T`** (đỉnh stack).
- **Cấu trúc Khung kích hoạt (Activation Record / Stack Frame):**

| Offset từ `B` | Trường | Ý nghĩa bắt buộc nhớ |
| :---: | :--- | :--- |
| `+0` | **`RV`** *(Return Value)* | Giá trị trả về của hàm (luôn ở offset `0` của frame). |
| `+1` | **`DL`** *(Dynamic / Control Link)* | Lưu `B` của hàm gọi (**caller**) để khôi phục ngữ cảnh khi thoát. |
| `+2` | **`RA`** *(Return Address)* | Lưu `PC` lệnh kế tiếp của caller để quay về khi kết thúc. |
| `+3` | **`SL`** *(Static / Access Link)* | Lưu `B` của khối bao ngoài theo **phạm vi tĩnh** để truy cập biến phi cục bộ (`base(p)`). |
| `+4 ...` | `Params` $\to$ `Locals` $\to$ `Temps` | Tham số thực tế, biến cục bộ, giá trị trung gian tính toán. |

- **Bộ lệnh KPL VM cốt lõi:**

| Nhóm lệnh | Lệnh & Tác dụng trên Stack (`s`, `t`, `b`, `pc`) |
| :--- | :--- |
| **Nạp / Lưu** | `LA p,q` (`s[++t]:=base(p)+q`) · `LV p,q` (`s[++t]:=s[base(p)+q]`) · `LC q` (`s[++t]:=q`) · `LI` (`s[t]:=s[s[t]]`) · `ST` (`s[s[t-1]]:=s[t]; t-=2`) |
| **Ngăn xếp / Nhảy** | `INT q` (`t+=q`) · `DCT q` (`t-=q`) · `CV` (nhân đôi đỉnh stack) · `J q` (`pc:=q`) · `FJ q` (nếu `s[t]=0` thì `pc:=q`; `t--`) · `HL` (dừng) |
| **Gọi / Thoát CTC** | `CALL p,q` (lưu `DL, RA, SL`, đặt `b:=t+1, pc:=q`) · **`EP`** (thoát thủ tục: `t:=b-1`, xóa sạch frame) · **`EF`** (thoát hàm: `t:=b`, **giữ `RV`**!) |
| **Tính toán / So sánh** | `AD`, `SB`, `ML`, `DV`, `NEG` · `EQ`, `NE`, `GT`, `LT`, `GE`, `LE` (đều thu gọn 2 phần tử đỉnh thành 1 kết quả) |

- **Quy trình gọi hàm/thủ tục có $k$ tham số:** `INT 4` (chừa `RV, DL, RA, SL`) $\to$ sinh mã $k$ đối số $\to$ `DCT (4+k)` $\to$ `CALL p, q`.
- **Tham trị vs Tham biến:** Với tham biến (`VAR`), ô trên frame chứa **địa chỉ** $\implies$ lấy địa chỉ dùng `LV`, lấy giá trị dùng `LV` rồi `LI`.
- **Cấp phát thanh ghi (máy thanh ghi):** Ưu tiên giữ biến dùng nhiều/trong vòng lặp trên thanh ghi; dùng bộ mô tả thanh ghi & địa chỉ (register/address descriptor) hoặc tô màu đồ thị (graph coloring).

### C. Tối ưu mã & Đếm Khối cơ sở (Unit 13)

#### Quy tắc 3 dòng xác định Leader để đếm Khối cơ sở (Basic Blocks)

Một **Khối cơ sở (Basic Block)** là dãy lệnh liên tiếp chỉ vào ở lệnh đầu và ra ở lệnh cuối, không rẽ nhánh giữa chừng. **Số khối cơ sở = Số lệnh đầu (Leader):**

1. **Lệnh đầu tiên** của chương trình là leader.
2. Mọi lệnh là **đích nhảy tới** của lệnh `goto` (có điều kiện hoặc không điều kiện) là leader.
3. Mọi lệnh đứng **ngay sau** một lệnh `goto` (có điều kiện hoặc không điều kiện) là leader.

> **Mẹo chống đếm nhầm:** Lệnh `if ... goto L` **kết thúc** khối hiện tại — nó nằm **chung khối** với các lệnh gán không nhãn ngay trước nó; lệnh đứng ngay **sau** nó mới mở khối mới!

- **Ví dụ chuẩn (Đề 20221 · Câu 6):**
  `(1) goto L2` | `(2) L1: x:=x+1` | `(3) L2: x:=x+1` | `(4) L3: x:=x+1` | `(5) if x=1 goto L1` | `(6) if x=2 goto L3` | `(7) if x=3 goto L5` | `(8) L4: x:=x+1` | `(9) L5: x:=x+1` | `(10) if x=4 goto L4`.
  - Đích nhảy: `L1(2), L2(3), L3(4), L4(8), L5(9)`. Ngay sau nhảy: `2` (sau 1), `6` (sau 5), `7` (sau 6), `8` (sau 7). Lệnh đầu: `1`.
  - Hợp tập Leader = `{1, 2, 3, 4, 6, 7, 8, 9}` $\implies$ **8 khối cơ sở** *(dòng 4–5 gộp 1 khối; dòng 9–10 gộp 1 khối)*.

#### Bảng phân biệt 7 phép tối ưu dễ nhầm nhất

| Phép tối ưu | Bản chất | Ví dụ nhận diện nhanh |
| :--- | :--- | :--- |
| **1. Constant Folding** *(Tính giá trị hằng)* | Tính trước biểu thức chỉ gồm hằng số ngay lúc dịch. | `x := 4 * 5` $\to$ `x := 20` |
| **2. Constant Propagation** *(Truyền hằng)* | Thay biến đã biết chắc bằng giá trị hằng của nó. | `x := 3; y := x + 1` $\to$ `y := 3 + 1` |
| **3. Copy Propagation** *(Truyền bản sao)* | Sau lệnh sao chép `u := v`, thay `u` bằng `v` ở các lệnh sau. | `t2 := t1; t3 := t2 * t1` $\to$ `t3 := t1 * t1` |
| **4. Common Subexpression Elimination** *(Loại biểu thức con chung)* | Tái sử dụng kết quả của biểu thức **lặp lại** khi toán hạng chưa đổi. | `t1 := i+1; b[t1]; t3 := i+1; a[t3]` $\to$ bỏ `t3`, dùng `a[t1]` |
| **5. Dead Code Elimination** *(Loại mã chết)* | Bỏ biến/phép gán không bao giờ dùng (không tác dụng phụ) hoặc mã sau `goto` không tới được. | `goto L2; x := x + 1` $\to$ xóa `x := x + 1` |
| **6. Strength Reduction** *(Giảm chi phí)* | Thay phép toán đắt bằng phép toán rẻ tương đương. | `x * 2` $\to$ `x + x` (hoặc `x << 1`); trong vòng lặp `4*i` $\to$ `t := t + 4` |
| **7. Loop-Invariant Code Motion** *(Đưa mã bất biến ra ngoài vòng lặp)* | Chuyển biểu thức có giá trị không đổi qua các vòng lặp ra trước vòng lặp. | Tính `limit := n - 1` trước `while` thay vì trong thân `while` |

---

## 7. Top 12 Câu bẫy kinh điển từ đề thật IT3323

> Đặc biệt lưu ý các câu đánh dấu **⚠️ Khác dấu tích PDF**: file đề gốc có khoanh sai, phải nhớ đáp án đúng!

1. **⚠️ Nút trong cây PTCP mang nhãn gì? *(Đề 20221 · Câu 2)*:** **Ký hiệu không kết thúc** (lá mới là ký hiệu kết thúc hoặc $\varepsilon$).
2. **⚠️ Bộ 4 vs Bộ 3 lưu mã 3 địa chỉ *(Đề 20221 · Câu 4)*:** `(op, arg1, arg2, result)` là **Bộ bốn (Quadruple)**, không phải bộ ba.
3. **⚠️ Đếm khối cơ sở *(Đề 20221 · Câu 6)*:** Tính đủ 3 quy tắc Leader $\implies$ kết quả chuẩn là **8** (không tách `if ... goto` khỏi lệnh gán liền trước nó).
4. **⚠️ Hàm `checkKeyword()` trả gì khi gặp định danh? *(Đề 20221 · Câu 14)*:** Đáp án **`TK_IDENT`** (theo slide Unit 05; còn trong code `KPLC/token.c` trả `TK_NONE` rồi `scanner.c` đổi thành `TK_IDENT`).
5. **⚠️ Điền ô bảng LL(1) khi $C \to \varepsilon$ *(Quiz · Câu 15)*:** Với $A \to xCB$ và $\text{FIRST}(B) = \{z, x\}$ (không sinh $\varepsilon$), $\text{FOLLOW}(C) = \{z, x\}$ nên **cột `$` phải là Lỗi** (PDF tích nhầm B!).
6. **Suy dẫn trái vs phải trong văn phạm đơn nghĩa *(Đề 20221 · Câu 5)*:** Khẳng định *"suy dẫn trái và phải phải giống nhau"* là **SAI** — chỉ có **cây phân tích** là duy nhất.
7. **`return x*x;` trong KPL là lỗi gì? *(Đề 20221 · Câu 17)*:** **CHỈ lỗi cú pháp** (không phải lỗi từ vựng hay ngữ nghĩa, vì `return` được đọc là `TK_IDENT` hợp lệ, chỉ thiếu `:=`).
8. **Biến điều khiển `for` có kiểu mảng *(Đề 20221 · Câu 10)*:** Là **lỗi ngữ nghĩa** (cần tra bảng ký hiệu để biết kiểu biến).
9. **Phân phối bộ nhớ vật lý *(Đề 20221 · Câu 3)*:** **KHÔNG** phải chức năng của trình biên dịch (do HĐH làm).
10. **`x := 4 * 5` $\to$ `x := 20` *(Đề 20221 · Câu 8 & Quiz · Câu 2)*:** Là **Constant Folding (Tính giá trị hằng)**, **KHÔNG phải** loại biểu thức con chung (vì không có phép tính lặp lại).
11. **Kiểu tham số trong KPL *(Quiz · Câu 28 & Tuần 2 · Câu 2)*:** Khẳng định *"tham số có thể là mảng nếu đặt tên kiểu"* là **SAI** — `compileParam()` chỉ chấp nhận `INTEGER` hoặc `CHAR`.
12. **Lệnh mảng 3 địa chỉ & Câu 18 hai cách hiểu *(Đề 20221 · Câu 13, 18, 21)*:** `t[i]=1` / `t[i]:=y` là **1 lệnh 3 địa chỉ hợp lệ**; khi tính `FIRST(A)` có vòng `A -> CDA` phải cẩn thận xem có đường tới `B` hay không (`{a, ε}` không có `b`); Câu 18: bộ trực tiếp kiểm tra ngữ nghĩa là **Bộ kiểm tra kiểu** (nhưng Bảng ký hiệu cũng là cấu trúc cốt lõi đi kèm).

---

## 8. Checklist 5 phút trước giờ vào phòng thi

- [ ] **Chomsky:** 0-Turing · 1-LBA · 2-CFG/PDA (Cú pháp) · 3-Regex/DFA (Từ vựng).
- [ ] **KPL nhanh:** Mở đầu `PROGRAM ...;` · kết `.` · `CONST` không có `I+1` · tham số chỉ `INTEGER`/`CHAR` · mảng `ARRAY(.n.)` vô hạn chiều · không `return`, không `()` khi 0 tham số.
- [ ] **LL(1) nhanh:** Có đệ quy trái $\implies$ loại ngay! Khi $A \to \varepsilon$, CHỈ điền vào các cột trong `FOLLOW(A)` (nhớ kiểm tra `$` có thật sự thuộc `FOLLOW(A)` không!).
- [ ] **3-địa chỉ & Mảng:** Tối đa 3 địa chỉ; đọc ngược kích thước mảng 3 chiều từ **phải sang trái** chia dần cho $w=4$.
- [ ] **Đếm Basic Block:** Khoanh tròn đủ **3 loại Leader** (dòng 1, đích `goto`, ngay sau `goto`) rồi đếm số khoanh tròn — không bỏ sót, không tách lệnh `if goto` khỏi lệnh liền trước!
- [ ] **Tối ưu mã:** `4*5 -> 20` = Folding · `x=3; y=x+1 -> y=3+1` = Constant Propagation · `u=v` thế `u` = Copy Propagation · lặp lại = CSE · `x*2 -> x+x` = Strength Reduction.
