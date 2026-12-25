# Quy trình Bổ sung một Thể loại Văn bản Mới (Chuẩn 8 Tầng Tiền-2023)

Dùng khi người dùng muốn skill "học" thêm một thể loại văn bản tiếng Việt chưa có trong `references/genres/` (ví dụ: báo cáo phân tích tài chính/chứng khoán, tóm tắt chính sách – policy brief, bài phát biểu/diễn văn, bản án/luận cứ tranh tụng, báo cáo thường niên doanh nghiệp…).

**Ba nguyên tắc bất di bất dịch:**
1. **Không bịa đặt (Zero Fabrication):** Mọi quy tắc đều phải rút ra từ phân tích định lượng + đọc sâu văn bản thật, kèm trích dẫn nguyên văn có mã ID nguồn.
2. **Mốc thời gian cứng Tiền-2023 (`year <= 2022`):** Xác minh năm công bố ở cả metadata LẪN nội văn PDF/HTML. Loại bỏ tuyệt đối bài năm 2023 trở đi và bài không rõ năm.
3. **Chuẩn "Bài hay" (Exemplary Quality):** Chỉ lấy văn bản nguyên tác tiếng Việt từ nguồn/học giả/tạp chí uy tín; loại bài dịch, bài sinh viên, bài OCR hỏng dấu.

---

## Bước 1 — Xác định Phạm vi & Tiểu thanh ghi

Ghi rõ trước khi thu thập:
- Tên thể loại và slug file: `references/genres/<slug>.md` (không dấu, gạch nối).
- Các tiểu thanh ghi cần phân tách (ví dụ: phân tích vĩ mô vs. phân tích cổ phiếu).
- Danh sách nguồn chính thống uy tín có lưu trữ bài công bố `≤ 2022`.

## Bước 2 — Thu thập & Kiểm định Corpus Tiền-2023

- **Quy mô khuyến nghị:** **100–150 văn bản tinh tuyển** (tối thiểu 40 văn bản nếu nguồn công khai cực hiếm), đa dạng tác giả/tổ chức.
- Lưu toàn văn bản sạch + `manifest.jsonl` (mỗi dòng có `id`, `year <= 2022`, `author`, `venue`, `title`, `url`, `text_file`) và `rejected.jsonl` (ghi lý do loại các bài 2023+, bài dịch, OCR lỗi) trong thư mục tạm ngoài repo.
- Đo đạc định lượng đủ **8 tầng** (cấu trúc vĩ mô, lập luận/Toulmin, độ dài & mô hình đoạn, Đề–Thuyết/Khung đề/liên kết ngầm, trích dẫn/động từ dẫn nguồn/dệt dữ liệu, siêu diễn ngôn/ngôi xưng/rào đón, độ dài câu `CV`/dấu câu/danh hóa, kết hợp từ & đường cơ sở sáo ngữ AI tiền-2023).
- Xuất báo cáo corpus đầy đủ (có bảng danh mục nguồn kiểm kê & tối thiểu 60 trích dẫn nguyên văn gắn `[PREFIX-NNN]`) vào `references/corpus/<slug>-corpus.md`.
- **Bắt buộc chạy kiểm định máy:** kiểm tra `year <= 2022` trên 100% manifest và đối khớp **100% trích dẫn nguyên văn** với file toàn văn đã tải.

## Bước 3 — Đúc kết thành File Thể loại (120–180 dòng)

Tạo `references/genres/<slug>.md` theo đúng khung 8 tầng trong `references/genre-template.md`, tham chiếu tới `references/craft/01–05` cho lý thuyết dùng chung để tránh lặp lại, chỉ giữ lại chỉ số thực nghiệm, nước đi đặc thù, kết hợp từ và ví dụ nguyên văn đã kiểm định của thể loại mới.

## Bước 4 — Đăng ký vào `SKILL.md` & `cross-stream-matrix.md`

- Thêm một dòng vào bảng định tuyến **8+ Thể loại** trong `SKILL.md` (tên, file, dấu hiệu nhận biết, sổ tay `craft/` đọc kèm).
- Cập nhật bảng đối chiếu định lượng tại `references/corpus/cross-stream-matrix.md` và `README.md`.

## Bước 5 — Kiểm thử Thực chiến

Viết thử một đoạn 400–600 chữ (hoặc sửa lại một bản nháp AI) theo thể loại mới, rồi tự kiểm toán theo **4 cấp độ** của `references/anti-ai-patterns.md` (Mở–Kết → Lập luận/Đoạn/Liên kết ngầm → Cú pháp/Dấu câu/`CV` câu → Từ vựng/Số liệu). Nếu vẫn còn cảm giác "văn dịch / văn AI", quay lại corpus đào sâu thêm cơ chế cú pháp và chuyển đoạn bị thiếu.
