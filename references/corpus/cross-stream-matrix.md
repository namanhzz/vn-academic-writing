# Ma trận Thực chứng Liên nhánh Toàn Corpus (Pre-2023 Ground Truth)

> Tài liệu này tổng hợp hồ sơ xuất xứ, quy mô kiểm định và bảng đối chiếu định lượng 8 tầng trên toàn bộ hệ ngữ liệu tiền-2023 làm nền tảng cho `vn-academic-writing` v2: **930 đơn vị văn bản tinh tuyển mới đo máy đầy đủ (8.080.602 tiếng, 60.269 đoạn văn, 196.887 câu)** + **25 đơn vị đối chứng văn dịch (`TR`, 460.132 tiếng)** + **107 văn bản hành chính & đề xuất v1** = **1.037 văn bản gốc tiếng Việt tiền-2023 (~8,7+ triệu tiếng)**.

---

## 1. Hồ sơ Xuất xứ & Kiểm soát Chất lượng Tiền-2023

Mọi văn bản mới trong 6 nhánh v2 đều qua **3 cổng kiểm soát bắt buộc**:
1. **Cổng thời gian cứng (`year <= 2022`):** Xác minh năm xuất bản độc lập từ metadata tạp chí/nhà xuất bản VÀ ngày/năm in nội văn PDF (đã phát hiện và loại bỏ hàng trăm bài 2023+, bao gồm 5 PDF VJOL ghi nhầm chỉ mục năm). **0 vi phạm thời gian trên toàn bộ 955 đơn vị.**
2. **Cổng chất lượng "bài hay" & chính tả:** Chỉ chọn bài từ tạp chí bình duyệt hàng đầu, ấn phẩm chuyên khảo học giả/viện đầu ngành, báo chí trí thức tinh hoa (*Tia Sáng*, *NCQT*, *TBKTSG*) và luận án tiến sĩ đã bảo vệ; loại bài dịch (trừ tập đối chứng `TR`), bài sinh viên, bài OCR/TCVN3 hỏng dấu.
3. **Cổng xác minh trích dẫn nguyên văn bằng máy:** **100% trích dẫn nguyên văn** trong các báo cáo corpus, 5 sổ tay `references/craft/` và các file thể loại đều được đối khớp tự động với file toàn văn gốc đã tải.

| Mã nhánh | Thể loại & Nguồn tiêu biểu | Số đơn vị | Giai đoạn | Tổng tiếng | Số đoạn | Số câu | File Corpus chi tiết |
|---|---|---:|---|---:|---:|---:|---|
| **`BC`** | **Báo chí tri thức & Bình luận:** *Tia Sáng* (93), *NCQT* nguyên tác Việt (32), *TBKTSG* (27) | **152** | 2005–2022 | 372.657 | 3.312 | 10.384 | `bao-chi-tri-thuc-corpus.md` |
| **`KT`** | **Bài báo Kinh tế – Chính sách:** VNU-EAB (44), VNU-PaM (40), JED-NEU (34), JABES-UEH (15), JFM-UFM (15), HUE-ED (7), CTU-ECON (5) | **160** | 2016–2022 | 956.327 | 7.924 | 22.979 | `kinh-te-chinh-sach-corpus.md` |
| **`LH`** | **Bài báo Luật học – Thể chế:** VNU-LS (57), Tạp chí Luật học HLU (32), Dân chủ & Pháp luật (29), Lý luận CT (9), Khoa học CT (6) | **133** | 2018–2022 | 802.106 | 6.048 | 17.902 | `luat-hoc-the-che-corpus.md` |
| **`XH`** | **Bài báo KHXH & Nhân văn:** VNU-SSH (40), HUE-SSH (22), VNU-ER (18), VASS Văn học/Ngôn ngữ/Triết học/TTKHXH/Dân tộc học/KHXH TP.HCM (63), ngonngu.net/ngonnguhoc.org (10) | **153** | 2006–2022 | 863.130 | 6.825 | 22.998 | `khxh-nhan-van-corpus.md` |
| **`SK`** | **Sách chuyên khảo, Báo cáo dài & Kỷ yếu:** 27 ấn phẩm (Đặng Phong, Trần Ngọc Thêm, Cao Xuân Hạo, Viện Sử học, CIEM, VEPR, VCCI, NEU, VAAS, Lê Duy Bình…) | **141** | 2009–2021 | 1.390.857 | 12.381 | 36.518 | `sach-chuyen-khao-corpus.md` |
| **`LA`** | **Luận án Tiến sĩ toàn văn:** 50 luận án (NEU 23, HNUE 19, HLU 6, TMU 1, HUEUNI 1) tách theo 4 nhóm chương | **191** *(50 LA)* | 2020–2022 | 3.695.525 | 23.779 | 86.106 | `luan-an-tien-si-corpus.md` |
| **Tổng v2 bản ngữ** | **6 nhánh học thuật – trí thức (đo máy đồng bộ 8 tầng)** | **930** | **2005–2022** | **8.080.602** | **60.269** | **196.887** | *(6 báo cáo 8 tầng)* |
| **`TR`** *(Đối chứng)* | **Văn dịch báo cáo quốc tế:** 9 báo cáo WB, UNDP, ACIAR dịch từ tiếng Anh | **25** | 2007–2022 | 460.132 | 3.699 | 12.346 | `sach-chuyen-khao-corpus.md` |
| **`HC`** *(v1)* | **Văn bản Hành chính – Chính sách:** Tờ trình, Báo cáo, Đề án, Công văn, Nghị quyết… | **68** | 2012–2022 | *(v1)* | — | — | `van-ban-hanh-chinh-corpus.md` |
| **`DX`** *(v1)* | **Thuyết minh Đề tài & Đề xuất NCKH:** Cấp Nhà nước, Bộ, Cơ sở, Tư vấn | **39** | 2015–2022 | *(v1)* | — | — | `de-xuat-de-tai-corpus.md` |

---

## 2. Bảng Đối chiếu Định lượng 8 Tầng Giữa 6 Nhánh Bản ngữ & Đối chứng Văn dịch (`TR`)

### A. Cấu trúc Văn bản, Đoạn văn, Mạch Liên kết & Nhịp điệu Câu

| Chỉ số thực nghiệm | `BC` | `KT` | `LH` | `XH` | `SK` | `LA` | *Đối chứng `TR`* |
|---|---:|---:|---:|---:|---:|---:|---:|
| Trung vị dung lượng đơn vị (tiếng) | 2.176 | 5.974 | 5.611 | 5.613 | 8.262 | 18.279 | 17.066 |
| Độ dài TB / Trung vị đoạn (tiếng) | 109,8 / 88 | 115,0 / 91 | 128,9 / 103 | 119,2 / 95 | 103,3 / 84 | 151,6 / 114 | 117,8 / 98 |
| Hệ số biến thiên độ dài đoạn (`CV`) | 0,77 | 0,79 | 0,79 | 0,79 | 0,76 | 0,92 | 0,78 |
| Số câu TB / đoạn | 3,1 | 2,9 | 3,0 | 3,4 | 2,9 | 3,6 | 3,3 |
| **% Mở đoạn bằng Khung đề** | **19,8%** | **13,9%** | **17,6%** | **17,5%** | **17,0%** | **16,1%** | ***9,0%*** |
| **% Mở đoạn bằng liên từ tường minh** | 7,8% | 3,7% | 6,4% | 4,7% | 3,4% | 5,5% | 2,9% |
| **% Câu nội đoạn liên kết ngầm (không liên từ đầu câu)** | **89,6%** | **81,9%** | **82,0%** | **87,7%** | **89,8%** | **83,7%** | 91,6% |
| **% Cặp đoạn liên tiếp có cầu nối từ vựng/hồi chỉ** | **84,9%** | **89,1%** | **90,2%** | **82,0%** | **86,0%** | **90,8%** | ***79,0%*** |
| % Tiến triển Đề–Thuyết móc xích (`Rheme → Theme`) | 37,5% | 49,0% | 56,4% | 43,4% | 43,5% | 52,0% | 40,3% |
| Độ dài TB / Trung vị câu (tiếng) | 35,0 / 31 | 39,6 / 34 | 43,5 / 38 | 35,3 / 31 | 35,0 / 30 | 41,8 / 36 | 35,3 / 32 |
| **Hệ số biến thiên độ dài câu (`CV`)** | **0,62** | **0,62** | **0,63** | **0,61** | **0,65** | **0,73** | ***0,56*** |
| **% Nhịp Câu ngắn (≤18t) sau Câu dài (≥40t)** | **13,1%** | **11,1%** | **9,2%** | **14,4%** | **16,3%** | **10,0%** | 12,7% |
| Dấu `,` / `;` / `:` (trên 100 câu) | 168 / 5,2 / 10,4 | 195 / 15,6 / 16,1 | 222 / 15,8 / 16,0 | 212 / 9,5 / 16,7 | 200 / 12,6 / 16,6 | 218 / 18,4 / 22,4 | ***123 / 5,2 / 9,3*** |
| **Dấu gạch ngang dài `—` (trên 100 câu)** | **0,3** | **0,0** | **0,0** | **0,0** | **0,0** | **0,0** | 0,2 |

### B. Mật độ Các Tác tử Lập luận, Siêu diễn ngôn, Cú pháp & Sáo ngữ AI (`/10k tiếng`)

| Nhóm chỉ báo (`/10k tiếng`) | `BC` | `KT` | `LH` | `XH` | `SK` | `LA` | *Đối chứng `TR`* |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Lập luận:** `nhưng` / `tuy nhiên` / `song` | 23,4 / 6,7 / 2,2 | 7,1 / 7,7 / 0,6 | 11,6 / 8,3 / 0,8 | 13,4 / 6,1 / 1,9 | 12,6 / 5,8 / 0,9 | 9,6 / 6,6 / 0,6 | 14,4 / 7,8 / 1,5 |
| **Lập luận:** `mặc dù` / `sở dĩ` | 2,07 / 0,27 | 2,39 / 0,03 | 3,29 / 0,12 | 2,34 / 0,19 | 2,85 / 0,19 | 2,30 / 0,12 | ***7,22*** / ***0,00*** |
| **Liên kết bản ngữ:** `do đó, vì vậy` / `từ đó, qua đó` | 7,46 / 3,09 | 10,56 / 4,19 | 11,15 / 2,56 | 8,78 / 3,01 | 5,85 / 2,20 | 10,24 / 5,02 | ***4,19*** / ***0,83*** |
| **Liên kết dễ lạm dụng:** `hơn nữa` / `hơn thế nữa` / `điều này` | 1,99 / 0,11 / 4,80 | 1,45 / 0,08 / 5,92 | 1,05 / 0,12 / 4,75 | 1,26 / 0,07 / 5,31 | 1,09 / 0,11 / 3,67 | 1,04 / 0,08 / 5,40 | ***3,00*** / 0,11 / ***7,58*** |
| **Dẫn nguồn:** `cho thấy` / `cho rằng` / `khẳng định` / `gợi ý rằng` | 3,92 / 4,05 / 2,07 / **0,00** | 14,11 / 4,31 / 1,71 / **0,09** | 3,39 / 3,59 / 3,90 / **0,00** | 5,85 / 4,48 / 2,78 / **0,05** | 5,44 / 2,07 / 1,39 / **0,01** | 7,89 / 4,25 / 2,87 / **0,07** | 7,76 / 2,17 / ***0,48*** / 0,02 |
| **Lập trường & Căn tính:** `có thể` / `có thể nói` / **`nước ta`** | 24,6 / 0,91 / **2,01** | 19,2 / 0,33 / **0,79** | 22,2 / 0,72 / **1,76** | 22,5 / 1,37 / **1,08** | 14,7 / 0,55 / **1,73** | 21,8 / 0,68 / **0,80** | ***28,5*** / ***0,09*** / ***0,02*** |
| **Cú pháp:** `chính… là…` / `nói chung… nói riêng` / danh hóa kép | 7,35 / 0,35 / 0,05 | 5,28 / 0,92 / 0,05 | 7,78 / 1,31 / 0,01 | 6,58 / 1,14 / 0,02 | 6,26 / 0,61 / 0,03 | 6,64 / 1,76 / 0,04 | 6,74 / ***0,09*** / 0,07 |
| **8 Cụm sáo AI kinh điển** *(bối cảnh toàn cầu hóa, then chốt, quan trọng cần lưu ý, điều này gợi ý rằng, lấp đầy khoảng trống, khai phá tiềm năng, mở ra hướng đi mới, toàn diện bền vững hiệu quả)* | **0,00** *(cả 8 cụm!)* | **0,00–0,05** | **0,00–0,02** | **0,00–0,02** | **0,00–0,04** | **0,00–0,01** | **0,00–0,02** |
