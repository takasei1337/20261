# Roadmap Ôn Thi Cuối Kỳ — IT3323 (Xây dựng chương trình dịch)

## Thông tin kỳ thi
- **Ngày thi:** Thứ Ba, `05/01/2027` — **Kíp 1 (`07:00`)**
- **Phòng thi:** `Phòng máy_TTMT`
- **Mã lớp QT:** `171164` *(BT, LT: `171161`)* · **Mã lớp thi:** `208193`
- **Đặc thù:** Thi đầu tiên trong Tuần 19, thi trên máy tính (trắc nghiệm lý thuyết + bài tập tính tay nhanh).

---

## Tài liệu trong thư mục `CK/`
1. `01. Slide bài giảng (Unit 01-13)/` — 13 bài học chính thức (342 trang PDF gọn).
2. `02. Đề thi & Quiz ôn tập/01 - Đề cuối kì 20221.pdf` — Đề thi thật (22 trang, ưu tiên làm kỹ nhất).
3. `02. Đề thi & Quiz ôn tập/02 - Quiz ôn tập (34 trang).pdf` — Bộ câu hỏi ôn tập theo chương.
4. `02. Đề thi & Quiz ôn tập/03 - Trắc nghiệm theo tuần.txt` — Các câu hỏi trắc nghiệm nhanh theo tuần học.

---

## Lộ trình ôn tập (30/12/2026 – 05/01/2027)

### Ngày 1 — Thứ Tư `30/12` *(Tối · ~2h): Tổng quan & Văn phạm*
- [ ] Đọc `Unit01.pdf` *(25 tr)* — Giới thiệu về chương trình dịch *(phân biệt Compiler vs Interpreter, Linker, Assembler)*.
- [ ] Đọc `Unit02.pdf` *(23 tr)* — Các giai đoạn chính của chương trình dịch *(thứ tự pha, đầu vào/đầu ra từng pha)*.
- [ ] Đọc `Unit03.pdf` *(16 tr)* — Văn phạm sản sinh *(phân loại Chomsky 0–3, dẫn xuất trái/phải, cây cú pháp, nhập nhằng)*.
- [ ] Làm phần Tuần 1–2 trong `03 - Trắc nghiệm theo tuần.txt`.

### Ngày 2 — Thứ Năm `31/12` *(Sáng · ~3h): BNF, Từ vựng & Cú pháp trên xuống*
- [ ] Đọc `Unit04.pdf` *(23 tr)* — BNF và sơ đồ cú pháp *(biến đổi BNF ↔ EBNF ↔ sơ đồ cú pháp)*.
- [ ] Đọc `Unit05.pdf` *(15 tr)* — Bộ phân tích từ vựng *(Token/Lexeme/Pattern, biểu thức chính quy, otomat hữu hạn)*.
- [ ] Đọc `Unit06.pdf` *(31 tr)* — Phân tích cú pháp trên xuống có quay lui *(khử đệ quy trái, rút thừa số trái)*.
- [ ] Đọc `Unit07.pdf` *(16 tr)* — Phân tích cú pháp tiền định.

### Ngày 3 — Thứ Sáu `01/01` *(Sáng · ~3h): LL(k), Đệ quy trên xuống & Ngữ nghĩa*
- [ ] Đọc `Unit08.pdf` *(21 tr)* — Văn phạm `LL(k)` *(tính tập `FIRST`, `FOLLOW`, điều kiện `LL(1)`, lập bảng phân tích)*.
- [ ] Đọc `Unit09.pdf` *(19 tr)* — Phương pháp đệ quy trên xuống *(cấu trúc hàm `compile...`, kiểm tra điều kiện áp dụng)*.
- [ ] Đọc `Unit10.pdf` *(40 tr)* — Phân tích ngữ nghĩa *(bảng ký hiệu, tầm vực/scope, kiểm tra kiểu, văn phạm thuộc tính)*.

### Ngày 4 — Thứ Bảy `02/01` *(Sáng · ~3h): Sinh mã & Tối ưu mã*
- [ ] Đọc `Unit11.pdf` *(47 tr)* — Sinh mã trung gian *(mã 3 địa chỉ, bộ tứ/bộ ba, ký pháp Ba Lan ngược, cây cú pháp trừu tượng)*.
- [ ] Đọc `Unit12.pdf` *(33 tr)* — Sinh mã đích *(cấp phát thanh ghi, ngăn xếp khung kích hoạt / Activation Record, tổ chức bộ nhớ chạy)*.
- [ ] Đọc `Unit13.pdf` *(33 tr)* — Tối ưu mã *(khối cơ bản, đồ thị luồng điều khiển, khử biểu thức con chung, tối ưu vòng lặp, mã chết)*.
- [ ] Bắt đầu làm nửa đầu `02 - Quiz ôn tập (34 trang).pdf`.

### Ngày 5 — Chủ Nhật `03/01` *(Sáng · ~3h30): Luyện đề trọng điểm*
- [ ] Làm trọn `01 - Đề cuối kì 20221.pdf` *(22 trang)* — bấm giờ như thi thật.
- [ ] Hoàn thành nửa sau `02 - Quiz ôn tập (34 trang).pdf` và toàn bộ `03 - Trắc nghiệm theo tuần.txt`.
- [ ] Tổng hợp tất cả các câu sai / câu bẫy ra 1 danh sách riêng.

### Ngày 6 — Thứ Hai `04/01` *(Sáng + Chiều · Tổng ôn chốt hạ)*
- [ ] Làm lại 100% câu từng làm sai trong Đề `20221` và `Quiz ôn tập`.
- [ ] Tự giải nhanh bằng tay 5 dạng bài kinh điển:
  - [ ] Phân loại văn phạm Chomsky & khử đệ quy trái / rút thừa số trái.
  - [ ] Tính `FIRST`, `FOLLOW` và kiểm tra văn phạm có phải `LL(1)` không.
  - [ ] Đọc/kiểm tra tầm vực biến & lỗi ngữ nghĩa (Unit 10).
  - [ ] Chuyển biểu thức sang mã 3 địa chỉ / hậu tố (Unit 11).
  - [ ] Nhận diện các kỹ thuật tối ưu mã cục bộ / vòng lặp (Unit 13).
- [ ] **Ngủ trước 22:30** để sáng hôm sau tỉnh táo thi Kíp 1 (`07:00`).

### Ngày thi — Thứ Ba `05/01`
- [ ] Có mặt tại `Phòng máy_TTMT` trước `06:45`, mang thẻ sinh viên/CCCD.
- [ ] **07:00:** Thi **IT3323** *(Mã lớp thi `208193`)*.
