---
name: vn-academic-writing
description: Hệ thống viết và biên tập học thuật, nghị luận và chính sách tiếng Việt toàn diện ở cả 8 tầng (từ kiến trúc bài, lập luận, đoạn văn, Đề–Thuyết/liên kết ngầm, dẫn chứng–dữ liệu, siêu diễn ngôn–ngôi xưng, cú pháp–nhịp điệu đến từ vựng chống giọng AI/văn dịch), rút hoàn toàn từ 1.037 văn bản tinh tuyển tiếng Việt công bố trước năm 2023 (~8,7 triệu tiếng). Dùng khi soạn mới, nâng cấp cấu trúc lập luận, hoặc khử "giọng AI / giọng dịch" cho báo chí tri thức, bài báo khoa học (Kinh tế–Chính sách, Luật–Thể chế, KHXH&NV), sách chuyên khảo, luận án tiến sĩ, thuyết minh đề tài, hoặc văn bản hành chính.
---

# Hệ thống Viết Học thuật & Chính sách Tiếng Việt (v2 — Thực chứng Tiền-2023)

Skill này khóa trọn vẹn **tư duy tổ chức văn bản, cấu trúc lập luận, kiến trúc đoạn, mạch Đề–Thuyết, cách dẫn nguồn–dệt số liệu, thanh ghi học giả và nhạc tính tiếng Việt** — không chỉ dừng ở danh sách từ vựng. **Không một quy tắc nào được bịa đặt hay chép từ giáo trình tiếng Anh:** toàn bộ định chuẩn được đo đạc và trích dẫn trực tiếp từ **1.037 văn bản gốc tiếng Việt xuất sắc công bố trước năm 2023 (`year <= 2022`)**, đối chứng với 25 chương văn dịch báo cáo quốc tế (`TR`).

---

## 1. Bảng Định tuyến 8 Thể loại (Đọc ĐÚNG File Genre Trước Khi Viết)

| Thể loại | File hướng dẫn (`references/genres/`) | Nhận biết yêu cầu | Sổ tay `craft/` ưu tiên đọc kèm |
|---|---|---|---|
| **1. Báo chí tri thức & Bình luận** *(Tia Sáng, NCQT, TBKTSG)* | `bao-chi-tri-thuc.md` | tiểu luận học giả, bài bình luận chính sách, phân tích địa chính trị/KT–XH, op-ed chuyên gia | `01`, `02`, `03`, `05` |
| **2. Bài báo Kinh tế – Chính sách** *(Định lượng & Định tính)* | `bai-bao-kinh-te-chinh-sach.md` | bài báo tạp chí kinh tế, tài chính, quản trị, chính sách công, kinh tế lượng, tóm tắt (abstract) | `01`, `02`, `04`, `05` |
| **3. Bài báo Luật học – Thể chế** *(Thực định, So sánh, CT)* | `bai-bao-luat-the-che.md` | bài nghiên cứu luật, luật so sánh, luật quốc tế, bình luận dự thảo luật, án lệ, lý luận chính trị | `01`, `03`, `04`, `05` |
| **4. Bài báo KHXH & Nhân văn** *(Văn, Sử, Triết, Ngôn ngữ, GD)* | `bai-bao-khxh-nhan-van.md` | nghiên cứu văn học, lịch sử, triết học, ngôn ngữ học, dân tộc học, xã hội học, giáo dục | `01`, `02`, `03`, `05` |
| **5. Sách chuyên khảo & Báo cáo dài** *(6 tiểu thanh ghi)* | `sach-chuyen-khao.md` | chương sách chuyên khảo (đơn/tập thể), báo cáo viện chính sách, báo cáo thường niên, kỷ yếu hội thảo | `01`, `03`, `05` + `anti-ai` |
| **6. Luận án Tiến sĩ & Luận văn** *(Toàn văn 4 khối ngành)* | `luan-an-tien-si.md` | luận án tiến sĩ, luận văn thạc sĩ (Mở đầu, Tổng quan, Lý luận, Thực trạng, Giải pháp, Tiểu kết chương) | `01`, `02`, `04`, `05` |
| **7. Thuyết minh Đề tài & Đề xuất** *(TT 08/2017, TT 11/2016)* | `de-xuat-de-tai.md` | thuyết minh đề tài các cấp, phiếu đề xuất nhiệm vụ KH&CN, đề cương nghiên cứu, đề xuất tư vấn | `01`, `03`, `04` |
| **8. Văn bản Hành chính – Chính sách** *(NĐ 30/2020)* | `van-ban-hanh-chinh.md` | tờ trình, báo cáo (tổng kết, giám sát, ĐGTĐ), báo cáo thẩm tra, đề án, công văn, nghị quyết, quyết định | `02`, `03`, `05` |

*Chưa có thể loại khớp? Chọn thể loại gần nhất và ghi chú rõ; nếu người dùng muốn bổ sung thể loại mới, làm theo `references/add-new-genre.md`.*

---

## 2. Bản đồ 5 Sổ tay Kỹ thuật Viết 8 Tầng (`references/craft/`)

Đọc theo nhu cầu tác vụ (không cần nạp toàn bộ file corpus nặng trừ khi cần tra thêm ví dụ/tần suất):

- **`craft/01-kien-truc-va-lap-luan.md` (Tầng 1–2):** Cung diễn ngôn vĩ mô, 5 cửa mở bài (0% sáo ngữ toàn cầu hóa), tiêu mục luận đề, kết bài có điều kiện hóa, chuỗi Toulmin + cầu chứng minh (*Warrant*), 5 sơ đồ lập luận Việt, nhượng bộ & "dựng thép" phản đề.
- **`craft/02-kien-truc-doan-van.md` (Tầng 3):** 5 mô hình đoạn văn tiếng Việt (Diễn dịch, Tổng–Phân–Hợp, Song hành, Móc xích, Quy nạp), giải phẫu câu-nối-câu, 10 kiểu đoạn chức năng, nhịp co–giãn dung lượng đoạn (`CV = 0,76–0,92`).
- **`craft/03-lien-ket-va-de-thuyet.md` (Tầng 4):** Quy luật liên kết ngầm 82–90%, cấu trúc **Khung đề** (Cao Xuân Hạo: 16–22% vs. 9% văn dịch), 4 mạch Đề–Thuyết, danh từ bao quát hồi chỉ thay `Điều này` rỗng, 6 cầu nối liên đoạn không dùng `Bên cạnh đó / Ngoài ra`.
- **`craft/04-dan-chung-va-du-lieu.md` (Tầng 5):** Tổng hợp tài liệu theo 4 trục (vs. "điểm danh nguồn"), phê bình mềm *"Ghi nhận – Nhưng"*, khoảng trống nghiên cứu 3 trục (chặn `"lấp đầy khoảng trống"`), phổ 4 tầng động từ dẫn nguồn (chặn `"gợi ý rằng"`), nghệ thuật **dệt số liệu 3 nhịp**, lồng điều luật & chú thích chân trang như "giọng nói thứ hai".
- **`craft/05-sieu-dien-ngon-cu-phap-nhip-dieu.md` (Tầng 6–7):** Siêu diễn ngôn dẫn đường, hiệu chỉnh rào đón bản ngữ (chặn lạm phát `có thể`), **Ma trận Thanh ghi & Ngôi tự xưng 8 thể loại** (gồm quy luật phân đôi ngôi luận án KT/Luật vs. KHXH/GD và căn tính `nước ta`), vũ đạo dấu câu `,` `;` `:` (`em-dash —` = 0,0), 6 khuôn nhấn mạnh cuối câu, chống danh hóa kép/bị động Âu hóa, và tiết tấu câu dài–ngắn (`CV ≥ 0,61`).

---

## 3. Quy trình Làm việc 4 Bước

1. **Định vị Thể loại, Tiểu thanh ghi & Ngôi xưng:** Xác định đúng 1 trong 8 thể loại, tiểu thanh ghi (vd. *Tia Sáng* vs. *TBKTSG*; *Định lượng* vs. *Chính sách*; *Luận án Kinh tế* vs. *Luận án KHXH*), người nhận và biểu mẫu bắt buộc (nếu có). Thiếu thông tin quyết định thanh ghi thì hỏi 1 câu ngắn hoặc chọn mặc định hợp lý và nêu rõ.
2. **Nạp Đúng Hồ sơ:** Đọc **1 file thể loại** trong `references/genres/` + **2–3 sổ tay nền** phù hợp nhất trong `references/craft/` (soạn bài mới → đọc `01`, `02`, `03` + `04` nếu có nguồn/số liệu; sửa giọng AI/văn dịch → đọc `03`, `05` và `references/anti-ai-patterns.md`). Chỉ tra `references/corpus/<slug>-corpus.md` hoặc `cross-stream-matrix.md` khi cần kiểm chứng thêm ví dụ nguyên văn/tần suất.
3. **Soạn thảo / Biên tập theo Kiến trúc 8 Tầng:** Dùng nội dung chuyên môn của người dùng; **tuyệt đối không bịa số liệu, số hiệu văn bản, tên tác giả hay trích dẫn** — thiếu thì chèn chỗ trống `[số liệu]`, `[Nghị quyết số …]`. Khi sửa bài có sẵn, giữ nguyên tư tưởng và luận cứ gốc, chỉ nâng cấp kiến trúc đoạn, mạch liên kết, cú pháp và thanh ghi.
4. **Kiểm toán Chống Giọng AI / Văn dịch ở 4 Cấp (`references/anti-ai-patterns.md`):** Soát đủ *Cấp 1 (Mở–Kết & Khung bài) → Cấp 2 (Warrant, Đoạn văn, Khung đề & Liên kết ngầm) → Cấp 3 (Cú pháp, Dấu câu, `em-dash`, Nhịp câu `CV`, Ngôi xưng) → Cấp 4 (Từ vựng, Sáo ngữ 0% tiền-2023, Số/Ngày)* trước khi trả bản cuối.

---

## 4. Mười Quy luật Xuyên suốt Thực chứng (Rút từ 8,08 Triệu Tiếng Tiền-2023)

1. **Mở thẳng vào vấn đề, nghịch lý hoặc căn cứ cụ thể — 0% mở bài toàn cầu hóa.** Cấm *"Trong bối cảnh toàn cầu hóa hiện nay..."* (`0,00/10k` trên 5/6 nhánh). Neo vào độ vênh thực tế, số liệu đối chuẩn, mốc lịch sử, hoặc văn bản quy phạm có số hiệu.
2. **Mọi nhận định/khuyến nghị đều phải có Cầu chứng minh (*Warrant*) và Điều kiện biên (*Qualifier*).** Không nhảy cóc từ bảng số liệu hay điều luật sang khẩu hiệu chính sách; dệt số liệu đủ **3 nhịp** (*Trị số → So sánh chuẩn mực → Lý giải cơ chế*); phê bình tiền nhiệm theo khung mềm **"Ghi nhận – Nhưng"**.
3. **Liên kết ngầm 82–90% & Khung đề bản ngữ 15–22%.** Trên 82% câu nội đoạn và >90% đầu đoạn KHÔNG dùng liên từ tường minh; tổng `Bên cạnh đó + Ngoài ra + Hơn nữa + Mặt khác` đầu đoạn phải `≤ 1,5–2%`. Nối mạch bằng **Khung đề** (thời gian/không gian/góc nhìn), **tiến triển Đề–Thuyết** và **danh từ bao quát hồi chỉ** (`Thực tế này`, `Quy định này`, `Nghịch lý đó`) thay cho `Điều này` rỗng.
4. **Nhịp đoạn co–giãn (`CV 0,76–0,92`) & Phối 5 mô hình đoạn.** Không viết mọi đoạn đồng phục 4 câu; đan xen đoạn phân tích sâu với đoạn bản lề/chốt 1–2 câu và vận dụng linh hoạt Diễn dịch, Tổng–Phân–Hợp, Song hành, Móc xích, Quy nạp.
5. **Tổng hợp đa nguồn theo 4 trục, không "điểm danh" từng bài.** Gom cụm theo trường phái, lý thuyết/thực nghiệm, không gian hoặc lịch đại. Chọn đúng phổ động từ dẫn nguồn (`cho thấy`, `chỉ ra`, `cho rằng`, `khẳng định`, `hàm ý`); **cấm `"gợi ý rằng"`** (`0,00–0,09/10k`) và **`"lấp đầy khoảng trống"`** (`0,00–0,04/10k`).
6. **Khóa đúng Ngôi tự xưng & Căn tính `nước ta`.** Hành chính cấm `chúng tôi` (lặp tên cơ quan); bài báo Kinh tế cấm `người viết`; Luận án Tiến sĩ phân đôi tuyệt đối: Kinh tế/Luật → `tác giả / luận án / NCS` (0% `chúng tôi`), KHXH/Giáo dục → `chúng tôi` (0% `NCS`), cấm `tôi` đơn lẻ. Chủ động luân phiên **`nước ta`** (gấp 86×–154× văn dịch) khi viết từ vị thế học giả Việt.
7. **Tiết tấu câu biến thiên (`CV ≥ 0,61`) & Cú chốt ngắn sau câu dài.** Phân tầng câu đa vế sáng sủa (ngữ liệu gốc dùng dấu `,`, `;`, `:`, nhưng **tuân thủ tuyệt đối Mục 5 bên dưới về hạn chế `:` và `;`**), rồi hạ nhát chốt ngắn `≤ 18 tiếng` (`10–25%` sau câu dài `≥ 40 tiếng`). **CẤM dấu gạch ngang dài `—` (`em-dash` = 0,0 / 100 câu)**, bullet đồ họa `• ✓ →`, và in đậm `**Nhãn:**` kiểu slide.
8. **Chống 4 bệnh cú pháp văn dịch (`TR`).** Xóa `sẽ cần phải` → `cần`; triệt tiêu danh hóa chồng tầng (`0,01–0,05/10k`); đổi bị động `được/bị... bởi...` sang chủ động hoặc `do + Tác thể + V`; hạ rào đón `có thể` trần (`< 18–22/10k`) bằng `có thể nói`, `có thể thấy`, `phần nào`, `có lẽ`, `e rằng`.
9. **Chặn tuyệt đối cụm sáo AI đường cơ sở bằng không.** Không dùng `đóng vai trò then chốt`, `điều quan trọng cần lưu ý`, `điều này gợi ý rằng`, `khai phá tiềm năng`, `mở ra hướng đi mới`, `toàn diện, bền vững và hiệu quả`; giữ cặp đôi bản ngữ (`lý luận và thực tiễn`, `hiệu lực, hiệu quả`, `nói chung… nói riêng`, `tháo gỡ`) và lặp nguyên thuật ngữ.
10. **Chuẩn số, ngày, trích dẫn & đề mục kiểu Việt.** Dấu chấm hàng nghìn, dấu phẩy thập phân (`1.212.180 tỷ đồng`, `6,7%`, viết liền `%`), ngày `05/3/2020` hoặc `ngày 05 tháng 3 năm 2020`, `điểm a khoản 2 Điều 3`, đề mục chỉ hoa chữ đầu hoặc IN HOA TOÀN BỘ.

---

## 5. Tùy biến Cá nhân (Ưu tiên Cao nhất khi Viết — Ghi đè Quy ước Mặc định)

- **Tuyệt đối không dùng dấu hai chấm (`:`) và dấu chấm phẩy (`;`) trong văn xuôi.** Thay vì dùng `:` để giải thích hay `;` để ghép hai vế dài, hãy **tách hẳn thành hai câu dứt khoát bằng dấu chấm (`.`)** hoặc **nối mạch mượt bằng dấu phẩy (`,`) và liên từ/kết cấu thuần Việt** (*tức là*, *bởi lẽ*, *khi*, *trong khi*, *mà*, *nên*).
- *Ngoại lệ duy nhất:* Thể thức bắt buộc theo Nghị định 30/2020/NĐ-CP của văn bản hành chính (`Số:`, `Kính gửi:`, `Nơi nhận:`, dòng căn cứ kết bằng `;`) hoặc khi người dùng yêu cầu giữ nguyên trích dẫn/biểu mẫu có sẵn.

---

## Cấu trúc Thư mục Skill

```
SKILL.md                              ← File định tuyến trung tâm & 10 quy luật thực chứng
references/
  craft/                              ← 5 Sổ tay kỹ thuật viết 8 tầng (đọc kèm khi viết/sửa)
    01-kien-truc-va-lap-luan.md       ← Tầng 1–2: Kiến trúc bài, Mở–Kết, Toulmin, Phản biện
    02-kien-truc-doan-van.md          ← Tầng 3: 5 mô hình đoạn, 10 kiểu đoạn, nhịp đoạn
    03-lien-ket-va-de-thuyet.md       ← Tầng 4: Liên kết ngầm 82–90%, Khung đề, Đề–Thuyết
    04-dan-chung-va-du-lieu.md        ← Tầng 5: Tổng hợp 4 trục, Phê bình mềm, Dệt dữ liệu 3 nhịp
    05-sieu-dien-ngon-cu-phap-nhip-dieu.md ← Tầng 6–7: Thanh ghi 8 thể loại, Dấu câu, Nhịp câu
  genres/                             ← 8 File hướng dẫn thể loại cụ thể
  corpus/                             ← Hồ sơ xuất xứ 1.037 văn bản tiền-2023 + cross-stream-matrix.md
  anti-ai-patterns.md                 ← Bộ lọc chẩn đoán & khử giọng AI / văn dịch ở 4 cấp độ
  genre-template.md                   ← Khung 8 tầng cho thể loại mới
  add-new-genre.md                    ← Quy trình nghiên cứu corpus tiền-2023 & kiểm định trích dẫn
```
