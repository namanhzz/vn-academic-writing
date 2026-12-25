# BÁO CÁO NGHIÊN CỨU ĐỊNH LƯỢNG & PHÂN TÍCH DIỄN NGÔN 8 TẦNG: SÁCH CHUYÊN KHẢO, BÁO CÁO THƯỜNG NIÊN, KỶ YẾU KHOA HỌC TIẾNG VIỆT (TIỀN-2023) VÀ ĐỐI CHỨNG VĂN DỊCH QUỐC TẾ

> **Luồng nghiên cứu:** Stream 4 — `sach-chuyen-khao-v2` (Mã `SK-001`..`SK-141`) & Nhóm Đối chứng Văn dịch `translationese_control` (Mã `TR-001`..`TR-025`)  
> **Trọng tâm chuyên sâu:** **Tầng 1** (Kiến trúc vĩ mô dài hơi & liên kết liên chương), **Tầng 6** (Siêu diễn ngôn, lập trường & phân hóa thanh ghi chuyên khảo đơn tác giả vs. thể chế vs. kỷ yếu), **Tầng 8** (Ma trận chẩn đoán 8 tầng tiếng Việt học thuật bản ngữ vs. văn dịch *translationese* & sáo ngữ AI).  
> **Độ tin cậy thực nghiệm:** 100% xuất bản từ 2007 đến 2022 (`year <= 2022`), 100% PDF điện tử nguyên bản (*born-digital*), loại bỏ hoàn toàn bản quét OCR lỗi và bản dịch lẫn tạp khỏi ngữ liệu chuẩn `SK`.

---

## PHẦN 0. PHƯƠNG PHÁP LUẬN, QUY MÔ NGỮ LIỆU & CỔNG KIỂM SOÁT CHẤT LƯỢNG

### 0.1. Quy mô và cấu trúc hai ngữ liệu đối chứng

Nghiên cứu xây dựng và phân tích song song hai kho ngữ liệu độc lập, đều trải qua cùng quy trình bóc tách văn bản chuẩn Unicode NFC, tái tạo ranh giới đoạn văn theo thụt lề/cột thực tế (sử dụng `pdftotext -layout` cho sách một cột và `pdftotext -bbox` tách cột hình học cho ấn phẩm hai cột) và kiểm định bằng công cụ `corpus_analyzer.py` kết hợp phân tầng tiểu thể loại:

| Chỉ số tổng quan | Ngữ liệu Chính `sach-chuyen-khao-v2` (`SK`) | Ngữ liệu Đối chứng Văn dịch `translationese_control` (`TR`) | Tổng hợp toàn luồng |
|---|---:|---:|---:|
| **Số đầu sách / ấn phẩm gốc phân biệt** | **27 ấn phẩm** | **9 báo cáo quốc tế** | **36 ấn phẩm** |
| **Số đơn vị phân tích (chương / bài nghiên cứu)** | **141 đơn vị** (`SK-001`..`SK-141`) | **25 đơn vị** (`TR-001`..`TR-025`) | **166 đơn vị** |
| **Khoảng năm xuất bản (đã xác minh)** | **2009 – 2021** (`<= 2022`: 100%) | **2007 – 2022** (`<= 2022`: 100%) | **2007 – 2022** |
| **Tổng số âm tiết (tiếng)** | **1.390.857 tiếng** | **460.132 tiếng** | **1.850.989 tiếng** |
| **Tổng số đoạn văn chính văn (>=20 tiếng)** | **12.381 đoạn** | **3.699 đoạn** | **16.080 đoạn** |
| **Tổng số câu phân tích** | **36.518 câu** | **12.346 câu** | **48.864 câu** |
| **Độ dài trung bình mỗi đơn vị (tiếng)** | 9.864,2 (trung vị 8.262; P10–P90: 4.131–17.194) | 18.405,3 (trung vị 17.066) | — |

### 0.2. Độ phủ liên ngành và phân tầng 4 tiểu thể loại trong `SK`

Để khắc phục hạn chế thiên lệch kinh tế của các nghiên cứu sơ bộ, `sach-chuyen-khao-v2` được phân tầng cân bằng trên **4 tiểu thể loại** và **8 lĩnh vực học thuật** (Lịch sử kinh tế, Sử học quốc gia, Văn hóa học, Ngôn ngữ học, Triết học – Tư tưởng chính trị, Luật học & Hương ước, Xã hội học nông thôn, Kinh tế học & Chính sách công):

1. **`monograph_single_author` — Chuyên khảo đơn tác giả (38 đơn vị | 326.875 tiếng):**
   - Nhóm Nhân văn – Sử học – Văn hóa – Ngôn ngữ (`SK_SINGLE_HUM`, 30 đơn vị, 248.277 tiếng): GS. Đặng Phong (*"Phá rào" trong kinh tế vào đêm trước Đổi mới*, NXB Tri thức, 2009 — 16 chương), GS.TSKH. Trần Ngọc Thêm (*Cơ sở văn hóa Việt Nam*, NXB Giáo dục, 2016 — 13 bài/chương), GS. Cao Xuân Hạo & Trần Thị Tuyết Mai (*Sổ tay sửa lỗi hành văn*, NXB Trẻ, 2019 — 1 phần lý luận).
   - Nhóm Kinh tế – Thể chế đơn tác giả (`SK_SINGLE_ECON`, 8 đơn vị, 78.598 tiếng): TS. Lê Duy Bình (*Kinh tế tư nhân Việt Nam: Năng suất và Thịnh vượng*, 2018; *Kinh tế số*, 2020; *DNNVV và EVFTA*, 2021), PGS.TS. Lê Xuân Bá (*Thể chế KTTT định hướng XHCN*, CIEM, 2010), GS.TS. Võ Đại Lược (*Hoàn thiện chế độ sở hữu*, 2021).
2. **`monograph_institutional` — Chuyên khảo tập thể & viện nghiên cứu (37 đơn vị | 453.929 tiếng):**
   - Sử học quốc gia (`SK_INST_HIST`, 5 đơn vị, 169.579 tiếng): Viện Sử học Việt Nam — PGS.TS. Đinh Thị Thu Cúc chủ biên (*Lịch sử Việt Nam Tập 10: 1945–1950*, NXB KHXH, 2017).
   - Chuyên khảo chính sách & thể chế (`SK_INST_POLICY`, 32 đơn vị, 284.350 tiếng): CIEM (EVFTA 2017, Tái cơ cấu 2010, Tái cấu trúc ngân hàng 2012, Phục hồi hậu COVID-19 2021), VEPR (Đánh giá tác động VAT 2018, Công bằng thuế 2018, Chi tiêu thuế 2019), VCCI (*Đất lành cho khởi nghiệp* 2017), NEU (Tác động COVID-19 2020), Sáng kiến Việt Nam (Chẩn đoán chiến lược Bình Dương 2021).
3. **`annual_report_chapter` — Chương báo cáo thường niên tiêu chuẩn quốc gia (16 đơn vị | 216.653 tiếng):** VEPR (*Báo cáo Thường niên Kinh tế Việt Nam 2013*, *Chỉ số POBI 2018*), VCCI (*Báo cáo Thường niên Doanh nghiệp Việt Nam 2008 & 2010* — TS. Phạm Thị Thu Hằng chủ biên), Bộ Công Thương (*Báo cáo Xuất nhập khẩu Việt Nam 2020*).
4. **`edited_volume_chapter` — Bài nghiên cứu độc lập trong kỷ yếu & tuyển tập quốc gia (50 đơn vị | 393.400 tiếng):** NEU – Ban Kinh tế TƯ – UBKT Quốc hội (*Kỷ yếu HTKHQG Nhà nước kiến tạo*, 2017 — 20 bài của các học giả đầu ngành: GS.TS. Trần Thọ Đạt, PGS.TS. Tô Trung Thành, GS.TS. Ngô Thắng Lợi, GS.TSKH. Nguyễn Quang Thái, GS.TS. Nguyễn Kế Tuấn, PGS.TS. Vũ Cương, PGS.TS. Hoàng Văn Cường...), VEPR (*Kỷ yếu Những khía cạnh triết học trong nền tảng KTTT*, 2014 — 8 bài triết học, kinh tế chính trị và tư tưởng của GS.TSKH. Nguyễn Văn Trọng, TS. Lê Kim Sa, TS. Phan Thế Công, TS. Đinh Tuấn Minh, Nguyễn Trung Kiên...), và VAAS (*Tuyển tập kết quả nghiên cứu KH&CN phục vụ xây dựng nông thôn mới*, 2021 — 22 công trình cấp quốc gia về thể chế chính trị nông thôn, luật pháp và hương ước làng của PGS.TS. Phạm Hữu Nghị, vốn xã hội của TS. Nguyễn Ánh Tuyết, văn hóa truyền thống, bình đẳng giới và an sinh xã hội).

### 0.3. Cổng loại trừ nghiêm ngặt (22 hạng mục ghi nhận tại `rejected.jsonl`)

Kiểm định trực tiếp trang bản quyền, phông chữ (`pdffonts`), tỉ lệ dấu tiếng Việt và tỷ lệ lỗi OCR đã giúp loại trừ dứt khoát mọi nguồn gây nhiễu trước khi tính toán:
- **Loại trừ bản dịch / đồng tác giả ngoại quốc khỏi `SK` để giữ độ tinh khiết 100% bản ngữ:** Báo cáo ACIAR (2007) ghi rõ *"Phạm Văn Hùng dịch thuật"* đã được chuyển sang nhóm đối chứng `TR`; Báo cáo UNDP (2018) (*Tài chính cho phát triển bền vững*, BRH/UNDP), VASS–UNDP (2016) (*Báo cáo Phát triển con người 2015*, đồng tác giả M. Prokop, R. Marshall), VCCI–USAID (2022) (*PCI 2021*, tác giả chính Edmund Malesky) bị loại khỏi `SK` do mang yếu tố song ngữ/dịch thuật. Bài tiếng Anh của Bùi Ngọc Sơn trong Kỷ yếu VEPR 2014 bị bộ lọc `vn_diacritic < 13.5%` tự động loại (`0,5%`).
- **Loại trừ bản quét OCR lỗi & mã hóa phông cũ (TCVN3/VNI):** Hơn 15 đầu sách quét trên Archive.org và HAUI (có lỗi kiểu `ví đự`, `phán tích diễn ngôn`, `xâm lưực`, `T h ự c hiện`) và 5 bài/phần chứa mã phông cũ TCVN3 trong NEU 2017 & VCCI 2010 bị loại thẳng.
- **Loại trừ bài sinh viên và bài sau 2022:** Loại bài sinh viên vừa tốt nghiệp trong VEPR 2014 và tài liệu có mốc 2024 trên Archive.org.

---

## TẦNG 1. KIẾN TRÚC VĨ MÔ, DÀN Ý CHƯƠNG & LIÊN KẾT LIÊN CHƯƠNG *(TRỌNG TÂM 1)*

Sách chuyên khảo và báo cáo thường niên khác căn bản với bài báo khoa học IMRaD hay bài nghị luận ngắn ở **tính kiến trúc đa chương**: mỗi chương vừa là một đơn vị lập luận trọn vẹn (trung bình 8.262–9.864 tiếng, 70–88 đoạn, 13–23 tiểu mục), vừa là một mắt xích phụ thuộc vào tổng thể cuốn sách.

### 1A. Ba mô hình cấu trúc vĩ mô và định lượng quy chiếu liên chương

Phân tích mật độ quy chiếu liên chương (`l1_cross_chap_ref`: *Chương trước/sau*, *như đã trình bày ở phần trên*, *ở phần mở đầu*, *các chương trước*) và dấu hiệu tiểu kết (`l1_tieu_ket_tom_lai`) cho thấy sự phân hóa chức năng rất rõ giữa sách dài hơi và bài nghiên cứu độc lập:

| Tiểu thể loại | Quy chiếu liên chương (/10k tiếng) | Dấu hiệu Tiểu kết / Tóm lại (/10k tiếng) | Số tiêu đề mục trung vị / đơn vị | Đặc trưng kiến trúc vĩ mô |
|---|---:|---:|---:|---|
| **`SK_INST_POLICY`** (CIEM, VEPR, VCCI, NEU) | **5,45** | 0,25 | 17 | Chuỗi **Bối cảnh → Thực trạng/Định lượng → Hàm ý thể chế → Khuyến nghị** có móc nối liên chương chặt chẽ nhất. |
| **`SK_INST_HIST`** (Viện Sử học VN) | **2,77** | 0,29 | 26 | Chuỗi **Biên niên kết hợp chuyên đề** (Chính trị – Quân sự – Ngoại giao – Kinh tế/Văn hóa). |
| **`SK_SINGLE_HUM`** (Đặng Phong, Trần Ngọc Thêm) | **2,38** | **0,56** | 12 | Chuỗi **Nghiên cứu điển hình quy nạp → Tiểu kết phần** (Đặng Phong) hoặc **Hệ thống khái niệm bậc thang** (Trần Ngọc Thêm). |
| **`SK_ANNUAL`** (VEPR, VCCI, MOIT) | **1,38** | 0,00 | 22 | Chuỗi **Vĩ mô thế giới → Trong nước → Phân ngành → Triển vọng**, ưu tiên tra cứu nhanh, ít tiểu kết triết lý. |
| **`SK_EDITED`** (Bài kỷ yếu độc lập) | **0,46** | 0,20 | 7 | Khép kín trong một bài viết, gần với cấu trúc IMRaD/Báo cáo chính sách thu gọn. |
| **`TR_CONTROL`** (WB, UNDP, ACIAR) | 2,98 | 0,17 | 17 | Chuỗi chuẩn báo cáo tài trợ quốc tế (*Overview → Diagnostics → Policy Matrix*), đóng khung dày đặc bằng *Hộp (Box)*. |

**Quy luật liên kết liên chương (Cross-Chapter Anchoring) đúc kết từ thực tế:** Các tác giả Việt Nam bậc thầy không bao giờ để một chương rơi vào khoảng không; họ vận dụng **kỹ thuật "móc xích hai chiều"** — tóm gọn phát hiện của chương trước trong 1–2 câu mở đầu rồi lập tức mở rộng biên độ sang câu hỏi mới của chương hiện tại:
- "Sau khi đã khái quát lại hệ thống thuế của Việt Nam nói chung và thuế GTGT nói riêng ở Chương 2, Chương 3 sẽ dự báo tác động của việc tăng thuế suất GTGT lên phúc lợi của hộ gia đình sử dụng mô hình Hàm cầu gần lý tưởng và dữ liệu khảo sát Mức sống hộ gia đình" [SK-059]
- "Như đã đề cập trong phần giới thiệu, lợi ích từ FTA là có điều kiện. Tự do hóa thuế quan mang lại cơ hội tăng trưởng lớn cho một số ngành, đồng thời cũng đòi hỏi sự di chuyển của lao động và vốn giữa các ngành, do năng suất của Việt Nam không thể tăng nhanh trong ngắn hạn." [SK-048]
- "Các trường hợp đó đã được nói nhiều trong các chương trước: Dưới đây xin kể thêm về trường hợp Huyện Hải Hậu:" [SK-016]
- "Như đã phân tích ở trên, mối liên thông trong hệ thống ngân hàng là khá chặt chẽ." [SK-055]

Đặc biệt, ở sách chuyên khảo đơn tác giả kiểu Đặng Phong, kiến trúc **4 Phần lớn × 20 Chương điển hình + 4 Tiểu kết Phần** tạo nên một đường cung quy nạp bậc hai: mỗi chương giải phẫu sâu một đơn vị (*Dệt Thành Công*, *Seaprodex*, *Khoán Kim Ngọc*, *Long An bỏ tem phiếu*), còn *Tiểu kết Phần* đóng vai trò "bệ phóng lý luận" nâng những câu chuyện cụ thể thành quy luật chuyển đổi thể chế.

### 1B. Năm kiểu Mở đầu Chương/Nghiên cứu đặc trưng trong chuyên khảo Việt

Phân loại thực nghiệm 141 mở đầu (`doc_openings_pct`: **80,1%** mở trực diện chủ đề/vấn đề, **17,7%** mở bằng khung đề hoàn cảnh/thời gian) kết hợp đọc sâu toàn bộ 27 đầu sách cho thấy 5 mô thức mở đầu chuẩn mực:

1. **Mở đầu bằng giải trừ ngộ nhận học thuật / lịch sử (Misconception-Debunking Lead — đặc sản của đơn tác giả bậc thầy):** Đặt ngay một định kiến phổ biến ở câu đầu và lật ngược ngay ở câu thứ hai để xác lập vị thế tư duy độc lập của tác giả:
   - "Trong nhiều thập kỷ qua, vẫn có sự ngộ nhận rằng mô hình kinh tế xã hội chủ nghĩa của Liên Xô là mô hình của Marx và Lenin. Thật ra, cả Marx và Lenin chưa đưa ra một bản thiết kế cụ thể nào, càng không có những áp đặt cứng nhắc như vậy." [SK-001]
2. **Mở đầu bằng so sánh bắc cầu từ chương trước sang tầm vóc lớn hơn (Escalating Comparative Bridge):** Dùng cấu trúc điều kiện đối xứng *nếu [chương trước]... thì [chương này]...*:
   - "Trong lĩnh vực thủy sản, nếu Xí nghiệp Đánh cá Vũng Tàu - Côn Đảo là tiêu biểu cho sự đột phá ngoạn mục của một đơn vị sản xuất địa phương, từ rệu rã, tiêu điều tới phục hồi, chấn hưng và lớn mạnh, thì Seaprodex (Công ty Xuất khẩu Thủy sản) là một mũi đột phá, lớn hơn, ở tầm quốc gia." [SK-007]
3. **Mở đầu bằng đặt lộ trình khái niệm và câu hỏi trung tâm (Conceptual Roadmap / Research Question Lead — đặc trưng chuyên khảo lý luận & thể chế):**
   - "Trong chương này của cuốn sách, hai câu hỏi được đặt ra. Thứ nhất là thể chế chính trị, xã hội trong thời gian qua được cải thiện như thế nào, và có đảm bảo sự ổn định trong tương lai trước những biến động cả về cơ cấu nội bộ cũng như khả năng du nhập các cú sốc do độ mở của nền kinh tế được nới rộng." [SK-046]
   - "Để có cơ sở xuất phát, trước hết phải nắm được khái niệm văn hóa thông qua những đặc trưng cơ bản cần và đủ để phân biệt nó với các khái niệm khác, đặc biệt là phân biệt văn hóa với văn minh." [SK-017]
4. **Mở đầu bằng bối cảnh lịch sử – thời điểm bản lề (Temporal-Contextual Framing Lead — đặc trưng Sử học & Báo cáo thường niên):**
   - "Với việc ký Hiệp định sơ bộ 6-3-1946, tình hình Việt Nam có những biến chuyển lớn. Cả phía Việt Nam dân chủ cộng hòa lẫn phía Pháp đều tranh thủ thời gian tăng cường thực lực của mình." [SK-040]
   - "Kinh tế toàn cầu năm 2019 tăng trưởng chậm, tổng sản phẩm (GDP) thế giới tăng 2,9%, tốc độ thấp nhất kể từ cuộc khủng hoảng tài chính năm 2008." [SK-056]
5. **Mở đầu bằng dàn dựng cuộc tranh biện tư tưởng (Heteroglossic Debate Lead — đặc trưng Triết học & Kinh tế chính trị):**
   - "Tư tưởng tự do luôn được thể hiện trong các tranh luận đương đại trên cả khía cạnh kinh tế lẫn chính trị." [SK-115]
   - "Chủ nghĩa tự do không phải là một hệ tư tưởng mơ hồ của thời đại mà là một tập hợp các nguyên tắc và sự lựa chọn thể chế được xác nhận bởi các chính trị gia cụ thể và các phong trào dân chủ." [SK-115]

### 1C. Kiến trúc Tiêu đề mục & Bốn mô thức Kết thúc Chương

**Hệ thống tiêu đề (Headings):** Chuyên khảo đơn tác giả nhân văn–lịch sử sử dụng tiêu đề giàu hình ảnh, đối lập hai cực hoặc hàm chứa luận điểm (*Xí nghiệp Dệt Thành Công — Từ "hấp hối" đến lá cờ đầu*; *Nhà máy Dệt lụa Nam Định, "lệ làng" thành "phép vua"*), trong khi chuyên khảo chính sách và báo cáo thường niên chuộng tiêu đề danh ngữ khái quát phân cấp chặt (`2.1.`, `2.2.`, `2.2.1.`) và đôi khi dùng tiêu đề câu hỏi gợi mở (*Nền kinh tế thị trường tự do tuyệt đối: Tại sao không?*, *Việt Nam – Đất lành cho khởi nghiệp: Tại sao không?*).

**Bốn kiểu kết thúc chương (Chapter Closures):** Dữ liệu định lượng cho thấy tỉ lệ đóng đoạn/chương bằng tổng hợp và hệ quả (`pct_close_synth_conseq`) ở `SK` đạt **3,3%** (cao nhất ở `SK_INST_POLICY` **4,1%** và `SK_EDITED` **4,0%**, `SK_SINGLE_HUM` **3,5%**) — **gấp 2,0 lần** so với `TR` (**1,7%**). Đọc sâu xác định 4 kiểu kết thúc tiêu biểu:
1. **Kết thúc quy tụ về động lực bản chất của tiến trình (Causal Convergence Closure — Đặng Phong):**
   - "Tất cả thực trạng đó đã dội vào dạ dày của mỗi người dân đặt lên bàn của các bộ trưởng, các giám đốc xí nghiệp, các chủ tịch tỉnh và day dứt trong đầu những nhà quản lý, những nhà kinh tế. Chính những bức xúc đó là điều kiện trực tiếp của những mũi đột phá." [SK-001]
2. **Kết thúc bằng đúc kết bài học lịch sử – lý luận (Historical-Theoretical Lesson Closure):**
   - "Qua lộ trình gian nan kể trên của khoán, có thể thấy rằng vào thời kỳ trước Đổi mới, còn chưa có được mối quan hệ tối ưu giữa tư duy kinh tế và thực tiễn kinh tế, giữa gốc và ngọn. Bài học lịch sử quý báu này đến Đại hội Đảng lần thứ VI chúng ta đã nhận thức ra và những khuyết điểm cùng sự chậm chạp kể trên đã từng bước được khắc phục." [SK-010]
3. **Kết thúc tổng hợp bản chất kèm diễn giải lại (`Tóm lại... Nói cách khác...` — CIEM / VEPR):**
   - "Tóm lại, mặc dù EVFTA không có nhiều tác động trực tiếp đối với việc sửa đổi và cập nhật khuôn khổ pháp lý cho các DNNN ở Việt Nam, các tác động chính vẫn là ở thực hiện các cam kết, đặc biệt là liên quan đến việc đối xử bình đẳng và áp dụng quy tắc thương mại trong hoạt động của DNNN. Nói cách khác, tác động của Hiệp định không chỉ là sửa đổi khái niệm DNNN trong văn bản pháp luật mà còn là cách thức Chính phủ đối xử với DNNN và các doanh nghiệp khác trên thực tế." [SK-048]
4. **Kết thúc mở bằng câu hỏi tư biện khiêm cung (Reflective Open-Question Closure — Triết học / Nhân văn):**
   - "Tương lai dân tộc ta sẽ như thế nào? Đây là câu hỏi mà tôi cho rằng không ai có thể trả lời quyết đoán được vì chúng ta không phải là Thượng đế toàn thức." [SK-112]

---

## TẦNG 2. KIẾN TRÚC LẬP LUẬN, PHẢN BIỆN & CHUỖI TOULMIN KIỂU VIỆT

### 2A. Chuỗi Toulmin mở rộng trong sách chuyên khảo tiếng Việt

Khác với bài báo ngắn thường ép cả chu trình lập luận vào một đoạn văn, sách chuyên khảo tiếng Việt triển khai chuỗi Toulmin ở quy mô **liên đoạn (3–6 đoạn)** với cấu trúc đặc thù: **Định khung tiền đề → Luận điểm có giới hạn (Qualified Claim) → Dữ liệu lịch sử/định lượng (Grounds) → Bảo chứng cơ chế (Warrant) → Nhượng bộ cục bộ (Concession) → Bác bỏ/Chuyển hóa (Rebuttal)**.

Ví dụ mẫu mực một chuỗi lập luận hoàn chỉnh nén gọn trong một đoạn của GS.TS. Trần Thọ Đạt và cộng sự (`SK-092`):
- **Dữ liệu đối chiếu (Grounds):** "Nếu như năm 2015, lạm phát chỉ còn 0,63%, thấp nhất kể từ khi gia nhập WTO (nguyên nhân chủ yếu là giá dầu và giá lương thực suy giảm mạnh), thì đến năm 2016, lạm phát đã gia tăng lên 4,74%, cao nhất trong vòng 3 năm trở lại đây." [SK-092]
- **Bác bỏ giả thuyết ngoại sinh (Rebuttal):** "Các yếu tố hỗ trợ từ bên ngoài (giá dầu và giá lương thực) không còn khi mức độ giảm giá của hai hàng hóa cơ bản này đã chững lại trong năm 2016; trong khi đó, mức lạm phát cơ bản (1,87%) chỉ tăng nhẹ so với năm 2015 (1,69%)." [SK-092]
- **Kết luận nguyên nhân cốt lõi (Warrant → Claim):** "Vì vậy, nguyên nhân cơ bản của lạm phát gia tăng trong năm 2016 chủ yếu từ việc tăng giá các hàng hóa và dịch vụ mà Nhà nước quản lý, cũng như từ những bất lợi về thời tiết và môi trường." [SK-092]

### 2B. Bốn mô thức lập luận đặc trưng & đối chứng định lượng `SK` vs. `TR`

| Mô thức lập luận & dấu hiệu ngôn ngữ | `SK_ALL` (/10k) | `SK_SINGLE_HUM` (/10k) | `SK_INST_POLICY` (/10k) | `TR_CONTROL` (/10k) | Quy luật thực nghiệm |
|---|---:|---:|---:|---:|---|
| **Nhượng bộ cặp bản ngữ `tuy... nhưng...`** | **1,08** | **2,82** | 0,35 | 0,35 | Bản ngữ cao gấp **3,1×** (`SK_SINGLE_HUM` cao gấp **8,1×**!). |
| **Nhượng bộ đầu câu `mặc dù`** *(dịch "Although")* | 2,85 | — | — | **7,07** | Văn dịch lạm dụng gấp **2,5×** (`DF = 96%` ở `TR` vs `70,9%` ở `SK`). |
| **Chuyển hướng `tuy nhiên`** *(dịch "However")* | 5,80 | **1,93** | 9,99 | **7,78** | Đơn tác giả nhân văn rất tiết chế `tuy nhiên`, chuộng `nhưng`/`song`/`tuy... nhưng...` nội câu! |
| **Đối lập hai chiều `một mặt... mặt khác...`** | **0,12** | **0,28** | 0,00 | 0,02 | Bản ngữ cao gấp **6,0×** (đơn tác giả gấp **14,0×**!). |
| **Bảo chứng nhân quả `sở dĩ... (là vì/nhờ)`** | **0,19** | **0,93** | 0,00 | **0,00** | Chỉ báo thuần Việt: **0 lần** trong 460 nghìn tiếng văn dịch! |
| **Phân biệt khái niệm** (`khác với`, `cần phân biệt`, `về bản chất`) | **0,70** | — | — | 0,30 | `SK` cao gấp **2,3×** (`DF = 36,9%` ở `SK` vs `28,0%` ở `TR`). |
| **Đặt nghịch lý / độ vênh** (`nghịch lý`, `bất cập`, `mâu thuẫn giữa`) | **0,93** | — | — | 0,47 | `SK` cao gấp **2,0×** — trọng tâm chẩn đoán thể chế kiểu Việt! |

**Minh họa nguyên văn 4 mô thức lập luận mẫu mực:**
1. **Phản biện định kiến bằng phân biệt khái niệm sắc sảo (`Có người cho rằng... Thực ra...` / `Song đó chỉ là... Thực ra...`):**
   - "Với NGŨ TẠNG (tạng = tàng chứa), nhiều người thường hiểu: thận = quả cật, tâm = quả tim, can = lá gan, phế: phổi, tì = lá lách. Song đó chỉ là một cách hiểu đơn giản và thô thiển. Thực ra, các tạng, cũng như các hành, là những khái niệm vừa cụ thể, vừa trừu tượng, chúng rất động: đó không phải là những cơ quan cụ thể trong cơ thể con người mà là những nhóm chức năng" [SK-022]
2. **Bảo chứng nguyên nhân bằng kết cấu `Sở dĩ... là nhờ/là vì...` (thuần Việt, vắng bóng trong văn dịch):**
   - "Tuy nhiên sự tình không phải đơn giản như nhà nghiên cứu nói trên nghĩ. Giữa trên trời có mây hay trời có mây với trời có mắt có một sự khác biệt rất rõ ràng: Trong hai câu trước, trời là trạng ngữ, và có là một động từ “tồn tại” vô nhân xưng. Sở dĩ có thể bỏ trên được là nhờ chủ nghĩa không gian của trời." [SK-030]
   - "Dân miền Trung sở dĩ ăn ớt (dương) nhiều là vì thức ăn phổ biến của dải đất" [SK-027]
3. **Đặt nghịch lý thực chứng (Empirical Paradox Framing):**
   - "Đây là một nghịch lý khi Việt Nam là nước xuất khẩu dầu mỏ nhưng giá xăng dầu lại liên tục tăng do bị đội các loại thuế phí. Dù đây là mặt hàng gây tác động xấu tới môi trường, nó lại là hàng tiêu dùng thiết yếu và chưa có hàng hóa thay thế." [SK-058]
   - "Do vậy, mặc dù chiếm tới 30,4% GDP nhưng theo ước tính của Tổng Cục thuế, khu vực này chỉ đóng góp khoảng 1,56% cho thu ngân sách Nhà nước." [SK-034]
4. **Phản bác bằng so sánh đối chứng hiện thực (Counterfactual / Comparative Rebuttal):**
   - "Thế nhưng, đơn vị đó chưa năm nào có lãi, ngược lại, năm nào Nhà nước cũng phải bù lỗ, có những thời kỳ, riêng trọng lượng dầu để đánh bắt ngang với trọng lượng cá khai thác được!" [SK-006]
   - "Thực tiễn xây dựng nông thôn mới ở nước ta chứng tỏ rằng, nếu chỉ coi pháp luật là công cụ duy nhất để điều hành xã hội, để điều chỉnh các quan hệ xã hội thì hiệu quả của công tác quản lý xã hội nói chung và xây dựng nông thôn mới nói riêng không thể đạt kết quả cao. Việc xóa bỏ hương ước, loại nó ra ngoài quá trình quản lý xã hội ở nông thôn đã tạo ra một khoảng trống trong đời sống cộng đồng làng xã." [SK-138]

---

## TẦNG 3. KIẾN TRÚC ĐOẠN VĂN & QUY LUẬT TRIỂN KHAI Ý

### 3A. Quy chuẩn kích thước & nhịp độ đoạn văn theo tiểu thể loại

Đo lường trên **12.381 đoạn văn chính văn của `SK`** so với **3.699 đoạn của `TR`** bác bỏ định kiến rằng sách chuyên khảo phải viết đoạn thật dài kiểu "bức tường chữ":

| Chỉ số cấu trúc đoạn | `SK_ALL` (141 đv) | `SK_SINGLE_HUM` | `SK_SINGLE_ECON` | `SK_INST_HIST` | `SK_INST_POLICY` | `SK_ANNUAL` | `SK_EDITED` | `TR_CONTROL` (25 đv) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Độ dài TB đoạn (tiếng)** | **103,3** | 105,5 | 130,9 | 100,5 | 111,1 | **90,5** | 100,8 | **117,8** |
| **Trung vị đoạn (tiếng)** | **84,0** | — | — | — | — | — | — | **98,0** |
| **Số câu TB / đoạn** | **2,95** | **3,52** | **3,82** | 3,30 | 3,13 | **2,43** | **2,47** | 3,34 |
| **% Đoạn 1 câu (nhấn / chuyển / định nghĩa)** | **32,4%** | 24,1% | 25,5% | 24,7% | 30,3% | 35,7% | **41,7%** | 23,0% |
| **% Đoạn lõi 2–4 câu** | **48,9%** | **51,6%** | 42,4% | **51,8%** | 46,9% | **53,4%** | 45,7% | 52,3% |
| **% Đoạn phân tích sâu >=5 câu** | **18,7%** | 24,3% | **32,1%** | 23,5% | 22,7% | **10,9%** | 12,7% | 24,8% |

**Ba quy luật thiết kế đoạn văn rút ra từ dữ liệu:**
1. **Vùng tối ưu của đoạn văn chuyên khảo Việt là 85–135 tiếng (2–4 câu, chiếm 48,9% tổng số đoạn)** — gọn, dứt khoát và nhẹ hơn văn dịch quốc tế (`TR`: TB 117,8 tiếng, trung vị 98 tiếng, P75 = 160 tiếng).
2. **Đoạn 1 câu không phải là "lỗi thiếu ý" mà là công cụ nhịp điệu hợp pháp** (chiếm 24,1% ở đơn tác giả nhân văn, 30,3% ở chuyên khảo chính sách, 35,7% ở báo cáo thường niên) dùng để chuyển trục chương, nêu định đề gốc, hoặc đánh dấu bước ngoặt trước khi vào phân tích sâu.
3. **Đoạn >=5 câu (18,7%–32,1%) chỉ xuất hiện có chủ đích** khi triển khai một chuỗi dẫn chứng lịch sử liền mạch (Đặng Phong), một hệ thống định nghĩa đối sánh (Trần Ngọc Thêm), hoặc một khối phân tích dữ liệu đa chỉ tiêu (Lê Duy Bình, CIEM, VEPR).

### 3B. Năm mô hình tổ chức nội bộ đoạn văn trong chuyên khảo Việt

Phân tích đọc sâu xác nhận cả 5 mô hình đoạn văn cổ điển của ngữ pháp văn bản Việt Nam (Trần Ngọc Thêm, Diệp Quang Ban) đều hiện diện sống động với phân công chức năng rạch ròi:

1. **Diễn dịch (Deductive — Câu chủ đề mở đầu → dẫn chứng/diễn giải triển khai):** Phổ biến nhất trong chuyên khảo kinh tế – chính sách và báo cáo thường niên:
   - "Cơ cấu lao động cũng đã chuyển biến tích cực. Lao động ngày càng dịch chuyển nhiều sang các ngành có năng suất lao động cao hơn. Trong 9 năm (2000-2008), lao động nông lâm ngư nghiệp đã giảm 12 điểm phần trăm, từ khoảng 65% lực lượng lao động năm 2000 xuống còn khoảng 53% năm 2008; trong đó, riêng lao động nông nghiệp đã giảm 13,6 điểm phần trăm, từ khoảng 62,5% xuống còn 48,9% trong cùng thời kỳ." [SK-052]
2. **Tổng – Phân – Hợp (Synthesis-Closed — Khái quát mở → phân tích chi tiết → tổng kết hàm ý ở câu chốt):** Mô hình đặc trưng cao cấp nhất của học thuật Việt (góp phần đẩy `pct_close_synth_conseq` lên gấp 2 lần `TR`):
   - "Tỷ trọng giá trị tăng thêm trong sản lượng của cả hai nhóm hàng hóa trong gần 10 năm qua liên tục sút giảm. Tỷ trọng giá trị tăng thêm so với sản lượng chỉ chiếm khoảng 30% đối với ngành công nghệ thấp và 23% đối với ngành công nghệ cao cho thấy nền công nghiệp của Việt Nam phụ thuộc lớn vào hàng trung gian ngoại nhập. Ngành công nghệ cao phụ thuộc nhiều hơn so với ngành công nghệ thấp. Những đóng góp của công nghiệp Việt Nam vào chuỗi giá trị sản phẩm chỉ đang ở mức thấp, chưa tiến lên được những bậc thang công nghệ cao hơn, có giá trị tăng thêm lớn hơn." [SK-052]
3. **Song hành đối xứng → Đóng gói tổng hợp (Parallel Contrast → Encapsulation — đặc sản của Trần Ngọc Thêm):** Các câu lặp cấu trúc đối xứng hai cực, rồi câu cuối dùng danh từ vỏ (`Hai trục này`) gom toàn bộ đoạn vào một định đề:
   - "Lễ Tết đóng (giới hạn trong mỗi gia đình), còn lễ hội mở (lôi cuốn mọi người tìm đến). Lễ Tết duy trì quan hệ tôn ti (trên dưới) giữa các thành viên trong gia đình, lễ hội duy trì quan hệ dân chủ (bình đẳng) giữa các thành viên trong làng xã và liên kết các lứa đôi thành những gia đình mới. Lễ Tết phân bố theo thời gian, lễ hội phân bố theo không gian. Hai trục này - một dọc một ngang - kết hợp với nhau làm nên nhịp sống âm dương hài hòa suốt bao đời của người dân đất Việt." [SK-025]
4. **Quy nạp (Inductive — Chuỗi sự kiện/số liệu cụ thể → rút ra nhận định khái quát ở câu cuối):** Thường gặp ở cuối mục phân tích thực chứng (VEPR, CIEM, Sử học):
   - "Thống kê trong tháng 2/2020 đã cho thấy, số người thất nghiệp nộp hồ sơ hưởng BHTN là trên 47.000 người, tăng 60% so với tháng 01/2020 và tăng 70% so với cùng kỳ năm ngoái (gần 28.000 người)." [SK-073]
   - "Thực tế đó cho thấy công nghiệp của Việt Nam vẫn chủ yếu dựa vào các ngành công nghiệp có trình độ công nghệ thấp (chiếm hơn 80% giá trị tăng thêm) và điều này dường như không thay đổi trong 10 năm qua." [SK-052]
5. **Móc xích tiến triển (Chained Linear — Phần Thuyết câu trước biến thành phần Đề câu sau):** Tạo dòng chảy suy luận không cần liên từ cầu kỳ:
   - "Hồn vía chẳng qua chỉ là sản phẩm của trí tuệ bình dân với những con số ước lệ 3-7-9 quen thuộc. Dần dần người sau tìm cách giải thích ý nghĩa của những con số này. Ba hồn, theo một cách giải thích uyên bác, gồm tinh, khí và thân. Vía là khái niệm trung gian giữa xác cụ thể và hồn trừu tượng, là cái làm hoạt động các quan năng - những nơi cơ thể tiếp xúc với môi trường xung quanh." [SK-025]

---

## TẦNG 4. LIÊN KẾT VĂN BẢN, TIẾN TRIỂN ĐỀ–THUYẾT & NHỊP CHUYỂN ĐOẠN

### 4A. Kiểm chứng thực nghiệm Lý thuyết Khung đề (Cao Xuân Hạo): Phân ranh sắc nét giữa Tiếng Việt bản ngữ và Văn dịch

Một trong những phát hiện định lượng quan trọng nhất của toàn nghiên cứu là **vai trò kiến trúc của Khung đề (Framing Adjunct — trạng ngữ định khung thời gian, không gian, phạm vi, góc nhìn đứng đầu câu/đoạn)** đúng như GS. Cao Xuân Hạo đã khẳng định về ngôn ngữ thiên chủ đề (*topic-prominent*):

| Chỉ số Liên kết & Đề–Thuyết | `SK_ALL` (141 đv) | `SK_SINGLE_HUM` | `SK_INST_HIST` | `SK_INST_POLICY` | `SK_ANNUAL` | `SK_EDITED` | `TR_CONTROL` (25 đv) | Chênh lệch `SK` vs `TR` |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **Mở đoạn bằng Khung đề (`khung_de`)** | **17,0%** | **20,9%** | **22,4%** | 12,5% | **17,9%** | 15,9% | **9,0%** | **Gấp 1,9× – 2,5×** |
| **Mở đoạn trực diện Chủ ngữ SVO (`direct`)** | **75,0%** | **69,4%** | **73,6%** | 79,0% | 76,7% | 73,7% | **85,3%** | `TR` cao hơn **+10,3 điểm %** |
| **Cầu nối liên đoạn (`pct_inter_para_bridge`)** | **86,0%** | 81,5% | 80,3% | 86,2% | **88,0%** | **90,9%** | **79,0%** | `SK` cao hơn **+7,0 điểm %** |
| **Tiến triển Tuyến tính Thuyết→Đề (`linear_rt`)** | **43,5%** | 34,4% | 36,8% | **48,4%** | **48,6%** | **50,3%** | **40,3%** | `SK` cao hơn **+3,2 điểm %** |
| **Tiến triển Hằng đề (`const_th`)** | **40,6%** | 28,5% | 34,6% | **46,2%** | **47,1%** | **48,1%** | **35,4%** | `SK` cao hơn **+5,2 điểm %** |
| **Câu phi khởi đầu liên kết ẩn (không liên từ đầu câu)** | **89,8%** | **93,0%** | **94,2%** | 86,0% | 88,5% | 86,7% | 91,6% | ~90% liên kết nội đoạn là ẩn! |

**Đột phá phân tích tiểu loại Khung đề:** Không chỉ khác nhau về *tần suất* (17,0% vs 9,0%), `SK` và `TR` còn khác biệt căn bản về **chức năng ngữ nghĩa của Khung đề**:
- Trong **tiếng Việt bản ngữ (`SK`)**, hai trụ cột lớn nhất của Khung đề là **Khung thời gian (29,8%, vọt lên 45,1% ở Báo cáo thường niên và 30,3% ở Sử học)** và **Khung không gian / phạm vi (24,3%, đạt 29,7% ở Sử học và 27,7% ở Kỷ yếu)**:
  - "Ngay từ đầu, duy trì và phát triển sự sống đã là một nhu cầu thiết yếu nhất của con người. Đối với văn hóa nông nghiệp, hai việc này lại càng bội phần hệ trọng." [SK-025]
  - "Ở trong nước, mô hình tăng trưởng và cơ cấu kinh tế vẫn chưa được cải thiện đáng kể khiến những điểm nghẽn tăng trưởng vẫn chưa được giải quyết triệt để, cũng như tác động của các chính sách nới lỏng đã dần đến hạn." [SK-092]
  - "Trên góc độ thương mại quốc tế, kim ngạch xuất khẩu hàng công nghệ cao vẫn còn thấp, xấp xỉ 13% tổng kim ngạch xuất khẩu toàn ngành công nghiệp." [SK-052]
- Ngược lại, trong **văn dịch (`TR`)**, phần lớn các Khung đề ít ỏi lại rơi vào **mệnh đề điều kiện / mục đích (38,9% so với chỉ 18,9% ở `SK` — gấp 2,1 lần!)** do dịch sát cấu trúc *"To achieve X, Vietnam..."* (`Để đạt được X...`) hay *"Although..."* (`Mặc dù...`), trong khi trạng ngữ thời gian/không gian bị đẩy ra cuối câu theo trật tự SVO tiếng Anh!

### 4B. Liên kết ẩn, Danh từ vỏ hồi chỉ & Phân hóa thanh ghi của Liên từ nối

Kết quả đo đạc khẳng định quy tắc nền tảng của liên kết văn bản tiếng Việt: **89,8% câu không phải câu đầu đoạn trong `SK` (và tới 93,0%–94,2% ở sách đơn tác giả nhân văn & sử học) KHÔNG mở đầu bằng liên từ nối tường minh**, mà nối bằng **lặp từ vựng, chuyển hóa Thuyết→Đề (`43,5%`) và danh từ vỏ hồi chỉ chuyên biệt** (*Cơ chế này*, *Xu hướng này*, *Thực tế đó*, *Nghịch lý này*, *Tình cảnh ấy*):
- "Xu hướng này trước hết thể hiện ở việc dùng những kích cỡ của chính mình để đo đạc tự nhiên và vũ trụ." [SK-022]
- "Xu hướng này cũng diễn ra đối với dòng vốn tư nhân vào các thị trường mới nổi, vốn được coi là nhạy cảm với tín hiệu thị trường nhất." [SK-076]
- "Hoạt động mang tính lịch sử của các giáo hội trong tư cách các hội đoàn có tổ chức, còn bao gồm nhiều hoạt động xã hội khác nữa. Trong tư cách một tổ chức xã hội, giáo hội buộc phải có kỷ luật và phân công trách nhiệm nội bộ; các chức sắc trong giáo hội chịu tác động của các quyền lực nhà nước cũng như các biến cố lịch sử." [SK-112] (câu tiếp nối ngay sau dùng danh từ vỏ hồi chỉ *Tình cảnh ấy* để quy chiếu toàn bộ hai câu trên).

**Phát hiện chẩn đoán quan trọng về các liên từ nối:**
- **Lạm dụng vỏ rỗng `Điều này / Điều đó` và liên từ cộng gộp kiểu Anh ở `TR`:** `Điều này/Điều đó` đạt **7,58/10k** ở `TR` (gấp **2,1×** `SK_ALL` = `3,67` và gấp **4,3×** `SK_SINGLE_HUM` = `1,77` — hệ quả trực tiếp của đại từ *"This..."* không có danh từ đi kèm trong tiếng Anh!). Tương tự, `Hơn nữa` (*Moreover/Furthermore*) ở `TR` đạt **3,00/10k** (gấp **2,75×** `SK_ALL` = `1,09` và gấp **5,8×** `SK_SINGLE_HUM` = `0,52`!).
- **Liên từ kết quả – tiến triển bản ngữ ở `SK`:** Các học giả Việt ưa dùng chuỗi nhân quả động **`Do đó / Vì vậy / Bởi vậy`** (`5,85/10k`, đạt `7,65` ở `SK_SINGLE_HUM` và `7,70` ở `SK_INST_POLICY`, cao hơn `4,19` của `TR`) và đặc biệt là **`Từ đó / Qua đó`** (**2,02/10k**, đạt **3,36** ở `SK_EDITED` — cao gấp **2,7×–4,4×** so với `0,76` ở `TR`!).
- **Sự phân hóa cực mạnh của `Bên cạnh đó` theo thanh ghi:** Trong `SK_SINGLE_HUM` (Đặng Phong, Trần Ngọc Thêm, Cao Xuân Hạo), `Bên cạnh đó` gần như **vắng bóng hoàn toàn (`0,04/10k`)**, ở sử học `SK_INST_HIST` chỉ `0,12/10k`; ngược lại nó tập trung ở báo cáo chính sách (`1,93/10k`) và kỷ yếu (`2,31/10k`). Do đó, trong văn chuyên khảo đơn tác giả bậc thầy, lạm dụng `Bên cạnh đó` đầu đoạn là dấu hiệu yếu tay về mạch liên kết nội tại!

---

## TẦNG 5. LIÊN VĂN BẢN, ĐỘNG TỪ DẪN NGUỒN & NGHỆ THUẬT DỆT SỐ LIỆU

### 5A. Hệ thống trích dẫn phân tầng theo thể loại

Mật độ đoạn chứa trích dẫn (`pct_para_cit`) của `SK` đạt **7,6%** (vọt lên **14,7%** ở `SK_SINGLE_HUM` và **16,1%** ở `SK_SINGLE_ECON`), gấp **2,2 lần** `TR` (**3,4%**), đồng thời tách thành 3 chuẩn mực định dạng rõ rệt theo truyền thống ngành:
1. **Chú thích đánh số (`[N]` hoặc số mũ cuối trang — `cit_bracket_num = 2,60/10k` ở `SK`, `0,00` ở `TR`):** Tiêu chuẩn vàng của Sử học (Viện Sử học VN, Đặng Phong) và Triết học nhân văn (Nguyễn Văn Trọng, Nguyễn Trung Kiên), giúp mạch văn tự sự liền lạc, không bị ngắt nhịp bởi ngoặc đơn dài.
2. **Trích dẫn tác giả – năm `(Tác giả, năm)` (`cit_author_year = 2,26/10k` ở `SK` vs `0,83` ở `TR`):** Chuẩn mực của Kinh tế học, Chính sách công và Xã hội học định lượng (CIEM, VEPR, NEU, Economica, VAAS).
3. **Dẫn nguồn tường minh hòa vào câu `Theo [Tổ chức / Báo cáo / Tác giả]...` (`cit_theo_nguon = 2,47/10k` ở `SK` vs `0,98` ở `TR` — gấp 2,5×!):** Xương sống của báo cáo thường niên và chuyên khảo thực chứng:
   - Dẫn nguồn báo cáo quốc tế vào khung đề câu: "Theo Báo cáo Môi trường kinh doanh 2009 (Doing Business 2009) do Công ty Tài chính quốc tế (IFC) và Ngân hàng Thế giới (WB) công bố vào cuối tháng 9 năm 2008 thì môi trường kinh doanh của Việt Nam hầu như không được cải thiện." [SK-080]
   - Tổng hợp đa nguồn trong một đoạn (Multi-source synthesis): "Nhiều học giả cũng đã nhấn mạnh vào tầm quan trọng của việc phổ biến tri thức nhằm nâng cao năng lực đổi mới sáng tạo (Liebowitz, 2002). Phổ biến tri thức sẽ giúp cho các tổ chức có thể cải thiện được hiệu suất của sự đổi mới sáng tạo cũng như giảm thiểu những nỗ lực học hỏi dư thừa trong tổ chức (Calantone, Cavusgil, & Zhao, 2002)." [SK-110]
   - Dẫn học thuyết triết học đối chiếu có định vị học giả: "Những học giả bi quan về nền kinh tế thị trường tuyệt đối có xu hướng chỉ ra rằng xuất phát từ trạng thái thị trường tuyệt đối để giải quyết các vấn đề kinh tế một cách tối ưu nhất, nhà nước sẽ xuất hiện như là một tất yếu. Nozick được xem như là tác giả đầu tiên, thuyết phục nhất, lý giải sự tồn tại của nhà nước như là một cái gì đó tất yếu." [SK-117]

### 5B. Quang phổ động từ dẫn nguồn nhận thức (Epistemic Reporting Verbs)

Dữ liệu trên 1,39 triệu tiếng `SK` xác lập tần suất thực tế của các nhóm động từ dẫn nguồn (per 10k tiếng):
- **Nhóm trình bày dữ liệu / thực chứng (khách quan cao):** `cho thấy` (**5,44**, DF 81,6% — động từ chủ lực của khoa học Việt), `chỉ ra` (**0,93**, DF 39,0%).
- **Nhóm gán quan điểm có khoảng cách (neutral/distancing):** `cho rằng` (**2,07**, DF 58,2%), `nhận định` (**0,58**, DF 31,2%), `cho là` (**0,31**, DF 19,9%), `lập luận` (**0,31**, DF 9,9%).
- **Nhóm tán đồng / nhấn mạnh lập trường:** `khẳng định` (**1,39**, DF 56,7% — cao gấp **3,0×** so với `0,47` của `TR`!), `nhấn mạnh` (**0,73**, DF 32,6%), `chứng minh` (**0,37**, DF 18,4%).
- **Cảnh báo chống dịch máy:** Động từ `gợi ý` (*suggest* trong *"This suggests that..."*) cực kỳ hiếm trong vai trò động từ dẫn nguồn học thuật tiếng Việt bản ngữ (**0,01/10k**, chỉ 2 lần trong toàn bộ 1,39 triệu tiếng!). Người Việt dùng `cho thấy`, `phản ánh`, `hàm ý`, `cho phép nhận định`, không dịch cơ học *suggest* thành `gợi ý rằng`.

### 5C. Nghệ thuật dệt số liệu vào văn xuôi phân tích (Data-to-Prose Weaving)

Tỉ lệ đoạn có số liệu định lượng đạt **14,7%** trên toàn `SK` và vọt lên **27,1%** ở Báo cáo thường niên (`SK_ANNUAL`) cùng **20,9%** ở Đơn tác giả kinh tế (`SK_SINGLE_ECON`). Điểm khác biệt giữa báo cáo chuyên khảo xuất sắc và bản liệt kê số liệu khô khan là **khuôn mẫu 3 bước: Trích dẫn số liệu chọn lọc → Đặt vào chuẩn so sánh (khu vực/thời gian/kế hoạch) → Chốt bằng câu giải nghĩa kinh tế – thể chế**:
- "Những ngân hàng có quy mô vốn lớn nhất toàn hệ thống như Agribank, Vietcombank hay BIDV cũng chỉ có khoảng trên 800 triệu USD, thấp xa so với những ngân hàng lớn của một số quốc gia trong khu vực" [SK-055]
- "Kết quả cho thấy là Phương án 1 có tác động mạnh hơn lên hộ gia đình so với Phương án 2. Cụ thể Phương án 1 làm chi tiêu bình quân của hộ giảm đi 0,89%, còn Phương án 2 thì làm chi tiêu hộ giảm đi 0,32%. Tỷ lệ nghèo tăng thêm 0,26 điểm phần trăm nếu như thuế GTGT được tăng theo Phương án 1, và tăng thêm 0,22 điểm trăm nếu như thuế GTGT được tăng theo Phương án 2." [SK-059]
- "Ví dụ, GRDP của TPHCM trong giai đoạn 2010-2020 đã tăng tuyệt đối 859 nghìn tỷ đồng, gấp hơn 2 lần GRDP năm 2020 của Bình Dương và gấp khoảng 3 lần mức tăng của Bình Dương trong một thập niên qua (272 tỷ đồng)." [SK-074]
- "Như vậy, theo tính toán của nghiên cứu này, chi tiêu thuế của thuế thu nhập doanh nghiệp do giảm thuế cũng đã bằng con số do Tổng cục thuế đưa ra cho tất cả các loại thuế." [SK-069]

---

## TẦNG 6. SIÊU DIỄN NGÔN, LẬP TRƯỜNG NHẬN THỨC & MA TRẬN THANH GHI *(TRỌNG TÂM 2)*

Đây là tầng tạo nên **"thần thái học giả Việt Nam"** — phân biệt rạch ròi giữa một chuyên khảo đơn tác giả uyên bác, một báo cáo chính sách thể chế đĩnh đạc, một bài kỷ yếu hội thảo học thuật và một bản dịch từ tiếng Anh.

### 6A. Siêu diễn ngôn Tương tác (Interactive Metadiscourse): Diễn giải khái niệm & Đánh dấu khung liệt kê

1. **Diễn giải và định nghĩa lại (`code_gloss`: *tức là, nghĩa là, nói cách khác, chẳng hạn, hiểu theo nghĩa*):**
   - Trong `SK_SINGLE_HUM`, mật độ diễn giải đạt đỉnh **7,05/10k** — gấp **3,2×** Báo cáo thường niên (`2,17`) và **5,7×** Sử học (`1,24`). Các tác giả đơn lẻ luôn giữ ý thức sư phạm và đối thoại sâu với độc giả, giải mã thuật ngữ ngay trong dòng văn:
     - "Trong sự bức bách đó, phương thức khoán đã xuất hiện trở lại.[144]" [SK-010] (câu tiếp theo lập tức diễn giải lại bằng *Nói cách khác* để mở rộng sang phạm trù giải phóng cơ chế); và "Nói cách khác, các cá nhân tự loại mình khỏi các ràng buộc chung là trái với nguyên tắc tự do." [SK-115]
     - "Nói cách khác, về cơ bản, mọi người đều giống nhau là đều có lợi ích và mọi cá nhân bị thúc đẩy bởi lợi ích cá nhân. Do đó, các nhà lập hiến phải thiết kế các thể chế để làm cho lợi ích của nhà lãnh đạo trùng với lợi ích của người dân." [SK-115]
2. **Phân tầng khung liệt kê (`frame_markers`) theo thanh ghi — phát hiện thực nghiệm sắc nét:**
   - **Liệt kê ký hiệu ngoặc đơn `(i), (ii), (iii)` (`l7_enum_i_ii`):** Đạt **8,90/10k** ở Bài kỷ yếu (`SK_EDITED`) và **3,97/10k** ở Chuyên khảo chính sách (`SK_INST_POLICY`), nhưng **bằng 0,00** ở cả Đơn tác giả nhân văn (`SK_SINGLE_HUM`) lẫn Sử học (`SK_INST_HIST`)!
   - **Liệt kê cặp mệnh đề thuần Việt `Một là... Hai là...` (`l7_enum_mot_la`):** Tập trung ở Kỷ yếu (`2,16/10k`) và Chuyên khảo chính sách (`1,48/10k`), cao gấp **2–3 lần** `TR` (`0,74/10k`).
   - **Liệt kê văn xuôi cổ điển `Thứ nhất... Thứ hai...` (`l7_enum_thu_nhat`):** Phủ rộng toàn ngữ liệu (`5,50/10k`, DF 85,1%), đặc biệt mạnh ở `SK_SINGLE_HUM` (`6,40/10k`) và `SK_INST_POLICY` (`7,17/10k`).

### 6B. Hiệu chỉnh Lập trường Nhận thức (Stance Calibration): Rào đón bản ngữ vs. Lạm dụng `có thể` kiểu Anh

So sánh `SK` (141 đơn vị) và `TR` (25 đơn vị) phát hiện một **độ lệch nhận thức hệ thống cực lớn** giữa học giả Việt và văn dịch quốc tế:

| Chỉ số Lập trường & Rào đón (/10k tiếng) | `SK_ALL` | `SK_SINGLE_HUM` | `SK_INST_HIST` | `SK_INST_POLICY` | `SK_ANNUAL` | `SK_EDITED` | `TR_CONTROL` | Tỉ số đối chứng |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| **`có thể` trần** *(dịch `can/may/could`)* | **14,68** | 17,12 | **6,07** | 20,96 | 11,49 | 13,22 | **28,54** | `TR` cao gấp **1,94×** `SK_ALL` (**4,7×** Sử học!) |
| **Rào đón nhận thức bản ngữ `có thể nói`** | **0,55** | **0,93** | **0,65** | 0,14 | 0,60 | 0,64 | **0,09** | `SK` cao gấp **6,1×** (`SK_SINGLE_HUM` gấp **10,3×**!) |
| **Rào đón suy luận bản ngữ `có thể thấy`** | **0,76** | 0,56 | 0,18 | 0,67 | 0,88 | **1,17** | **0,39** | `SK` cao gấp **2,0×** (`SK_EDITED` gấp **3,0×**!) |
| **Rào đón sắc thái mềm** (`ít nhiều, phần nào, dường như, có lẽ, hẳn là`) | **2,96** | **3,38** | 1,71 | 3,48 | 3,97 | 2,67 | 2,87 | Đa dạng sắc thái ở `SK` thay vì lặp `có thể`! |
| **Tăng cường lập trường (`stance_booster`)** | **13,93** | — | — | — | — | — | **18,18** | `TR` cường điệu hơn **+30,5%** so với sự điềm đạm của `SK`! |

**Cơ chế rào đón mẫu mực của học giả Việt:** Thay vì lặp đi lặp lại `có thể` như phản xạ dịch *can/may/could* trong tiếng Anh, học giả Việt phân cấp độ chắc chắn bằng tổ hợp sắc thái tinh tế (`ngày nay ngẫm lại, có thể nói rằng`, `ở đây có lẽ cũng cần phân biệt`, `hẳn là có nhiều nguyên cớ khác nhau`, `phần nào`, `ít nhiều`):
- "Ngày nay ngẫm lại, có thể nói rằng, mô hình cụ thể về nền kinh tế xã hội chủ nghĩa và những sách giáo khoa về mọi lĩnh vực của mô hình đó đều được hình thành sau Marx và Lenin." [SK-001]
- "Ở đây có lẽ cũng cần phân biệt giữa cá nhân con người với chức năng chính thức trong hệ thống bộ máy Nhà nước." [SK-005]
- "Những cố gắng kể trên rất đáng khích lệ, nhưng nó chỉ có thể khắc phục một phần nào sự giảm sút về số lượng, chứ không thể nào khắc phục được sự sa sút về chất lượng" [SK-005]
- "Tuy nhiên, cơ hội lớn có lẽ là áp lực phải cải cách, nâng cao năng suất, hiệu quả của từng doanh nghiệp và toàn bộ nền kinh tế, qua đó, thực sự chuyển dịch cơ cấu kinh tế lên nấc thang phát triển mới với các ngành có giá trị gia tăng nội địa cao hơn." [SK-051]

### 6C. Giọng tác giả, Căn tính Cộng đồng & Ma trận Phân hóa Thanh ghi 6 bậc

Phát hiện mạnh mẽ nhất về căn tính tiếng nói (Voice & Community Identity) nằm ở cặp đối lập **`nước ta`** (góc nhìn nội tại của học giả Việt viết cho cộng đồng quốc gia) và **`Việt Nam`** (góc nhìn ngoại quan của tổ chức quốc tế):

| Chỉ số Giọng điệu & Tương tác (/10k tiếng, riêng `?` là /100 câu) | `SK_SINGLE_HUM` | `SK_INST_HIST` | `SK_SINGLE_ECON` | `SK_INST_POLICY` | `SK_ANNUAL` | `SK_EDITED` | `SK_ALL` | `TR_CONTROL` |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **`nước ta`** *(căn tính nội tại)* | 0,64 | 0,65 | 1,53 | 1,69 | 1,48 | **3,08** | **1,73** | **0,02** |
| **`Việt Nam`** *(quy chiếu danh từ riêng)* | 30,33 | 47,47 | **86,39** | 40,09 | 42,65 | **24,17** | 37,76 | **59,07** |
| **`chúng ta`** *(gắn kết cộng đồng nhận thức)* | **2,54** | **4,25** | 0,64 | 0,74 | 0,37 | **2,39** | **1,89** | **0,74** |
| **`chúng tôi`** *(chủ thể tác giả/nhóm nghiên cứu)* | **3,22** | 2,30 | 0,00 | 1,55 | 0,60 | 1,12 | 1,58 | 1,76 |
| **`người viết`** *(tự xưng học thuật khiêm cung)* | **0,36** | 0,35 | 0,00 | 0,00 | 0,00 | 0,03 | **0,12** | **0,00** |
| **`tôi`** *(ngôi thứ nhất cá nhân / phỏng vấn)* | **15,31** | 5,37 | 0,00 | 2,36 | 0,60 | 3,81 | 5,04 | 4,06 |
| **Câu hỏi tu từ (`?` / 100 câu)** | **1,74** | 0,19 | 0,19 | 0,71 | 0,47 | 0,90 | 0,85 | 0,67 |

**Giải mã Ma trận Thanh ghi 6 bậc rút ra từ bảng trên:**
1. **Đơn tác giả Nhân văn – Lịch sử – Văn hóa (`SK_SINGLE_HUM`):** Giọng văn giàu cá tính trí thức nhất — sử dụng mạnh câu hỏi tu từ làm bản lề lập luận (`1,74/100 câu`, gấp 9× kinh tế đơn tác giả), diễn giải khái niệm dày (`7,05/10k`), đối thoại trực tiếp với độc giả bằng `chúng ta` (`2,54`), `người viết` (`0,36`), `có thể nói` (`0,93`), và tuyệt đối không dùng `(i)/(ii)` hành chính:
   - "Nhưng cấp trên nào? Lộ trình báo cáo như thế nào? Đó là hai bài toán có ý nghĩa quyết định." [SK-014]
   - "Để giúp bạn đọc hình dung về tư tưởng triết học và tầm ảnh hưởng lớn lao của Jan Patočka đối với triết học Tiệp Khắc nói riêng và triết học châu Âu nói chung, cũng như những tương đồng và khác biệt giữa Patočka và Trần Đức Thảo, trước hết, tôi xin được điểm lược một vài nét chính về cuộc đời, sự nghiệp và tư tưởng triết học của Jan Patočka." [SK-119]
2. **Chuyên khảo Sử học Tập thể (`SK_INST_HIST`):** Uy nghiêm, khách quan, rất ít `có thể` (`6,07/10k` — sự kiện lịch sử đã xảy ra không cần rào đón suy đoán!), giàu khung đề thời gian–không gian (`22,4%`), và mang bản sắc cộng đồng mạnh (`chúng ta` = `4,25/10k`).
3. **Đơn tác giả Kinh tế – Chính sách (`SK_SINGLE_ECON` — Lê Duy Bình, Lê Xuân Bá, Võ Đại Lược):** Trung tính hóa ngôi xưng (`tôi = 0,00`, `chúng tôi = 0,00`), mật độ trích dẫn cao nhất (`16,1%` đoạn), giữ mật độ `nước ta` (`1,53`) cân bằng với `Việt Nam`.
4. **Chuyên khảo Viện Nghiên cứu Chính sách (`SK_INST_POLICY` — CIEM, VEPR, VCCI):** Siêu diễn ngôn liên chương mạnh nhất (`5,45/10k`), dùng `nhóm nghiên cứu`/`chúng tôi` (`1,55/10k`), rào đón chính sách cẩn trọng, cấu trúc hóa bằng `thứ nhất/thứ hai` (`7,17/10k`) và `(i)/(ii)` (`3,97/10k`).
5. **Báo cáo Thường niên (`SK_ANNUAL` — VCCI, VEPR, MOIT):** Thanh ghi thực chứng – kỹ trị sắc gọn nhất — đoạn ngắn nhất (`90,5 tiếng`), mật độ dữ liệu cao nhất (`27,1%` đoạn), Khung đề thời gian áp đảo (`45,1%` tổng Khung đề), gần như triệt tiêu ngôi thứ nhất (`chúng ta = 0,37`, `chúng tôi = 0,60`).
6. **Kỷ yếu Hội thảo Quốc gia (`SK_EDITED` — NEU, VEPR Triết học, VAAS):** Pha trộn hai nhánh rõ rệt — nhánh triết học/tư tưởng (Nguyễn Văn Trọng, Lê Kim Sa, Nguyễn Trung Kiên) dùng ngôi `tôi`/`chúng ta` giàu chất suy tư; nhánh kinh tế–xã hội học ứng dụng (NEU, VAAS) đạt đỉnh về `nước ta` (**3,08/10k — gấp 154 lần `TR`!**), `một là/hai là` (`2,16/10k`), `(i)/(ii)` (`8,90/10k`) và `nói chung... nói riêng...` (`1,35/10k`).

---

## TẦNG 7. KIẾN TRÚC CÂU, CÚ PHÁP TIẾNG VIỆT & NHỊP ĐIỆU VĂN XUÔI

### 7A. Nhịp điệu câu dài–ngắn và Độ biến thiên (Burstiness)

Một lầm tưởng phổ biến của văn viết học thuật kiểu dịch hoặc do AI sinh ra là giữ độ dài câu đều đặn 30–40 tiếng từ đầu đến cuối. Thống kê trên **36.518 câu của `SK`** so với **12.346 câu của `TR`** chứng minh ngược lại:

| Chỉ số Kiến trúc & Nhịp điệu Câu | `SK_ALL` | `SK_SINGLE_HUM` | `SK_INST_HIST` | `SK_INST_POLICY` | `SK_ANNUAL` | `SK_EDITED` | `TR_CONTROL` |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Độ dài TB câu (tiếng)** | 35,0 | **29,9** | **30,4** | 35,5 | 37,2 | 40,7 | 35,3 |
| **Trung vị độ dài câu (tiếng)** | 30,0 | **26,0** | **26,0** | 31,0 | 32,0 | 35,0 | 32,0 |
| **Hệ số biến thiên độ dài câu (`CV = std/mean`)** | **0,65** | 0,63 | 0,64 | **0,65** | 0,64 | **0,65** | **0,56** |
| **% Câu ngắn (<= 15 tiếng)** | 13,5% | **20,8%** | **20,5%** | 9,6% | 10,4% | 8,1% | **11,6%** |
| **% Nhịp câu ngắn ngay sau câu dài (`short_after_long`)** | **16,3%** | **25,3%** | **23,9%** | 13,0% | 17,6% | 11,0% | **12,7%** |
| **Dấu phẩy `,` / 100 câu** | **200,2** | 174,8 | **221,3** | 166,7 | **245,8** | **225,8** | **123,0** |
| **Dấu chấm phẩy `;` / 100 câu** | **12,6** | 8,8 | 11,7 | 11,3 | **13,7** | **18,9** | **5,2** |
| **Dấu hai chấm `:` / 100 câu** | **16,6** | **24,5** | 16,2 | 10,0 | 15,4 | 16,8 | **9,3** |

**Ba quy luật nhạc tính và cú pháp tiếng Việt cực kỳ đắt giá:**
1. **Biến thiên nhịp mạnh (`CV = 0,65` ở `SK` vs `0,56` phẳng lặng ở `TR`) & Cú chốt ngắn sau câu dài (`25,3%` ở đơn tác giả nhân văn, `23,9%` ở sử học — gấp 2,0 lần `TR`!):** Các bậc thầy tiếng Việt kéo một câu phân tích dài 45–65 tiếng để xây nền rồi đột ngột chém gọn bằng một câu kết 6–15 tiếng:
   - "Giải thích nào thì giải pháp ấy. Giải pháp được lựa chọn là: Cải tạo khẩn trương và triệt để." [SK-002]
   - "Lối đo đạc của truyền thống nông nghiệp là linh hoạt, chủ quan, tương đối, nhưng không hẳn là sai. Chính vì linh hoạt cho nên nó luôn cho phép đáp ứng mọi nhu cầu của con người: cần du di có thể du di, cần chính xác có thể chính xác." [SK-022]
   - "Cơ cấu kinh tế là vai trò tương đối của các bộ phận,từng ngành trong tổng thể nền kinh tế." [SK-051] (mở đoạn bằng câu định nghĩa 18 tiếng sắc lẹm trước khi mở câu phân tích 48 tiếng!)
2. **Dấu câu tiếng Việt phân tầng mệnh đề bằng `,` (`200,2` vs `123,0` — gấp 1,63×), `;` (`12,6` vs `5,2` — gấp 2,42×) và `:` (`16,6`–`24,5` vs `9,3` — gấp 1,8×–2,6×):** Tiếng Việt là ngôn ngữ phân tích tính, tổ chức câu dài bằng **chuỗi đẳng lập – phân tầng mệnh đề ngăn bằng dấu phẩy, chấm phẩy và dấu hai chấm diễn giải**, thay vì nhồi nhét chuỗi giới từ + danh từ hóa kéo dài không ngắt nhịp như câu dịch từ tiếng Anh!
3. **Cú pháp trọng tâm cuối câu bản ngữ (End-Focus & Native Syntactic Frames):**
   - Khung nhấn mạnh `Không phải ngẫu nhiên mà...` và `Chính ... là ...`:
     - "Vật biểu cho phương chính nam là Chim. Đây là loài vật luôn quy tụ về phương nam ấm nắng." [SK-021] (theo sau ngay bằng khung *Không phải ngẫu nhiên mà người Lạc Việt tự xưng là dòng dõi họ Hồng Bàng...*); và "Chính những bức xúc đó là điều kiện trực tiếp của những mũi đột phá." [SK-001]
     - "Chính những điều này đã gây nên sự không đồng tình của người dân với đề xuất tăng thuế xăng dầu." [SK-058]
   - Khung bao quát – đặc thù thuần Việt `nói chung... nói riêng...` (**0,61/10k** ở `SK`, **1,35** ở `SK_EDITED` vs **0,09** ở `TR` — gấp **6,8×–15,0×**!):
     - "Tuy vậy, cơ hội hay thuận lợi chỉ có thể xuất hiện dựa trên năng lực và kỹ năng hiện có của từng cá nhân, doanh nghiệp nói riêng và quốc gia nói chung." [SK-051]
   - Khung tăng tiến `không chỉ... mà còn...` (`0,95/10k`) và đối lập thay thế `thay vì...` (`0,86/10k`):
     - "Đáng lưu ý là doanh nghiệp không mong muốn được Chính phủ bảo hộ hoặc trợ cấp. Thay vào đó, muốn được hỗ trợ thông tin nhiều hơn và hướng dẫn để giúp họ nâng cao khả năng cạnh tranh khi cạnh tranh trên trường quốc tế." [SK-046]

### 7B. Kiểm soát danh từ hóa (`việc`, `sự`, `tính`) và tránh bẫy cú pháp Âu hóa

GS. Cao Xuân Hạo (`SK-030`) từng cảnh báo gay gắt về thứ văn viết tiếng Việt *"què cụt hay ngô nghê như văn một người ngoại quốc"* khi học sinh và dịch giả biến động từ thành danh từ gượng ép hoặc bê nguyên trạng ngữ giới từ tiếng Anh/Pháp đặt đầu câu:
- "Ở nhà trường, việc giảng dạy tiếng Việt thiên hẳn về lý thuyết, và hầu hết thì giờ dành cho việc tiếp thu những tri thức, ngôn ngữ học không trực tiếp phục vụ cho việc tu luyện cách sử dụng tiếng mẹ đẻ trong văn viết" [SK-030]

Dữ liệu của chúng tôi lượng hóa chính xác hiện tượng **lạm phát danh từ hóa** ở văn dịch (`TR`):
- Tổng mật độ 3 danh từ hóa (`việc` + `sự` + `tính`) ở `TR` vọt lên **115,75/10k** (`việc` = **55,66**, `sự` = **42,57**, `tính` = **17,52**), trong khi `SK_ALL` giữ ở mức **87,52/10k** (`việc` = 37,83, `sự` = 31,74, `tính` = 17,95), và thấp hơn nữa ở đơn tác giả nhân văn (`SK_SINGLE_HUM`: `việc` = **31,26**, `sự` = **31,50**).
- Đặc biệt, **chuỗi danh từ hóa lồng nhau** (`việc/sự ... của việc/sự ...` — mô phỏng *the [N-tion] of [V-ing]*) ở `TR` đạt **2,63/10k** — gấp **2,1×** `SK_ALL` (**1,25/10k**) và gấp **3,2×** Sử học (`0,83/10k`)!

---

## TẦNG 8. MA TRẬN CHẨN ĐOÁN 8 TẦNG: VĂN HỌC THUẬT VIỆT BẢN NGỮ (`SK`) VS. VĂN DỊCH (`TR`) & SÁO NGỮ AI *(TRỌNG TÂM 3)*

### 8A. Bảng Ma trận Định lượng 8 Tầng Toàn diện (`SK` 1,39 triệu tiếng vs. `TR` 460 nghìn tiếng)

Mọi chỉ số trong bảng dưới đây đều được tính trực tiếp từ toàn bộ **141 văn bản `SK`** (2009–2021) và **25 văn bản `TR`** (2007–2022), cho thấy **văn dịch *translationese* không chỉ khác tiếng Việt chuẩn ở vài từ vựng, mà bị biến dạng đồng bộ trên cả 8 tầng diễn ngôn**:

| Tầng | Chỉ báo chẩn đoán | `SK_ALL` (141 đv) | `SK_SINGLE_HUM` (30 đv) | `SK_INST_POLICY` (32 đv) | `TR_CONTROL` (25 đv) | Tỉ số lệch (`TR/SK` hoặc `SK/TR`) | Ngưỡng kiểm định biên tập |
|---|---|---:|---:|---:|---:|---|---|
| **T1** | Tổng kết / hệ quả chốt đoạn (`pct_close_synth_conseq`) | **3,3%** | **3,5%** | **4,1%** | 1,7% | `SK` gấp **1,94×** | Khuyến khích >= 3% ở đoạn chốt tiểu mục |
| **T2** | Nhượng bộ cặp thuần Việt `tuy... nhưng...` (/10k) | **1,08** | **2,82** | 0,35 | 0,35 | `SK` gấp **3,1×** (Đơn TG **8,1×**) | Ưu tiên thay `Mặc dù... tuy nhiên...` |
| **T2** | Nhượng bộ đầu câu `mặc dù` (/10k) | 2,85 | — | — | **7,07** | `TR` gấp **2,48×** | Cảnh báo nếu > 5,0/10k |
| **T2** | Luận giải nguyên nhân `sở dĩ...` (/10k) | **0,19** | **0,93** | 0,00 | **0,00** | Tuyệt đối ở `SK` (`0` ở `TR`) | Dấu ấn lập luận bản ngữ cao cấp |
| **T2** | Phân biệt khái niệm & Đặt nghịch lý (/10k) | **1,63** | — | — | 0,77 | `SK` gấp **2,12×** | Chủ động phân định khái niệm & độ vênh |
| **T3** | Độ dài TB đoạn / Trung vị (tiếng) | **103,3 / 84** | 105,5 | 111,1 | **117,8 / 98** | `TR` nặng hơn **+14%** | Mục tiêu 85–130 tiếng/đoạn |
| **T4** | Mở đoạn bằng **Khung đề** (`khung_de`) | **17,0%** | **20,9%** | 12,5% | **9,0%** | `SK` gấp **1,89×** (Đơn TG **2,32×**) | Bắt buộc đạt **15%–22%** ở văn Việt chuẩn |
| **T4** | Cầu nối liên đoạn (`pct_inter_para_bridge`) | **86,0%** | 81,5% | 86,2% | **79,0%** | `SK` cao hơn **+7,0 điểm %** | Mục tiêu >= 82% có móc nối từ vựng/vỏ |
| **T4** | Lạm dụng `Hơn nữa` (*Moreover/Furthermore*, /10k) | **1,09** | **0,52** | 1,41 | **3,00** | `TR` gấp **2,75×** (Đơn TG **5,8×**) | Cảnh báo dịch máy nếu > 2,0/10k |
| **T4** | Lạm dụng vỏ rỗng `Điều này/Điều đó` (/10k) | **3,67** | **1,77** | 5,80 | **7,58** | `TR` gấp **2,07×** (Đơn TG **4,3×**) | Thay bằng danh từ vỏ cụ thể (`Thực tế này...`) |
| **T4** | Nối tiến triển bản ngữ `Từ đó / Qua đó` (/10k) | **2,02** | 1,77 | 1,76 | **0,76** | `SK` gấp **2,66×** | Khuyến khích dùng để nối nhân quả động |
| **T5** | Dẫn nguồn tường minh `Theo...` (/10k) | **2,47** | — | — | **0,98** | `SK` gấp **2,52×** | Dệt nguồn vào khung đề câu |
| **T6** | Rào đón trần `có thể` (*can/may/could*, /10k) | **14,68** | 17,12 | 20,96 | **28,54** | `TR` gấp **1,94×** | Cảnh báo dịch máy nếu > 22/10k |
| **T6** | Rào đón bản ngữ `có thể nói` + `có thể thấy` (/10k) | **1,31** | **1,49** | 0,81 | **0,48** | `SK` gấp **2,73×** (`có thể nói`: **6,1×**) | Dùng để hiệu chỉnh lập trường bản ngữ |
| **T6** | Căn tính cộng đồng **`nước ta`** (/10k) | **1,73** | 0,64 | 1,69 | **0,02** | `SK` gấp **86,5×** (Kỷ yếu **154×**!) | Chỉ báo phân biệt sâu sắc nhất `SK` vs `TR` |
| **T7** | Độ biến thiên câu `CV` / Nhịp ngắn sau dài | **0,65 / 16,3%** | **0,63 / 25,3%** | 0,65 / 13,0% | **0,56 / 12,7%** | Nhịp ngắn-sau-dài Đơn TG gấp **2,0×** | Giữ `CV >= 0,62`, tránh câu đều tăm tắp |
| **T7** | Dấu câu phân tầng mệnh đề `,` / `;` / `:` (/100 câu) | **200 / 12,6 / 16,6** | 175 / 8,8 / **24,5** | 167 / 11,3 / 10,0 | **123 / 5,2 / 9,3** | `SK` gấp **1,63× / 2,42× / 1,78×** | Phân nhịp rõ mệnh đề bằng dấu câu Việt |
| **T7** | Lạm phát danh từ hóa `việc` + `sự` (/10k) | **69,57** | **62,76** | 64,42 | **98,23** | `TR` cao hơn **+41,2%** | Cảnh báo nếu `việc + sự` > 85/10k |
| **T7** | Chuỗi danh từ hóa kép (`việc/sự... của việc/sự`, /10k) | **1,25** | **1,01** | 1,06 | **2,63** | `TR` gấp **2,10×** (Đơn TG **2,6×**) | Triệt tiêu — chuyển về động từ chủ động |
| **T7** | Chuỗi tương lai-nghĩa vụ `sẽ cần / sẽ phải / sẽ cần phải` (/10k) | **0,49** | **0,12** | 0,91 | **2,15** | `TR` gấp **4,39×** (Đơn TG **17,9×**!) | Xóa `sẽ` dư thừa (*will need to* → `cần`) |
| **T7** | Bị động Âu hóa `được/bị ... bởi ...` (/10k) | **1,86** | **1,16** | 2,53 | **3,15** | `TR` gấp **1,69×** (Đơn TG **2,7×**) | Chuyển sang câu chủ động hoặc lược `bởi` |
| **T7** | Trạng ngữ dịch `-ly`: `một cách + Adj` (/10k) | **3,44** | 5,92 | 3,59 | **5,32** | `TR` gấp **1,55×** | Bỏ `một cách` khi tính từ làm bổ ngữ tự nhiên |
| **T7** | Cú pháp calque `đóng vai trò... trong việc` (/10k) | **0,22** | 0,20 | 0,11 | **0,72** | `TR` gấp **3,27×** | Thay bằng động từ trực tiếp (`góp phần`, `quyết định`) |
| **T7** | Lạm dụng `nhằm` (*in order to / aimed at*, /10k) | **6,76** | **1,85** | 6,65 | **11,13** | `TR` gấp **1,65×** (Đơn TG **6,0×**) | Đa dạng hóa bằng `để`, mệnh đề kết quả |
| **T7** | Cặp bản ngữ `nói chung... nói riêng...` (/10k) | **0,61** | 0,16 | 0,63 | **0,09** | `SK` gấp **6,78×** | Cú pháp quy nạp phạm vi thuần Việt |
| **T8** | Phân cực từ vựng: **`tháo gỡ`** (/10k) | **0,73** | **1,53** | 0,70 | **0,07** | `SK` gấp **10,4×** (Đơn TG **21,9×**) | Từ khóa thể chế đặc sản tiếng Việt |
| **T8** | Phân cực **`kiến nghị` : `khuyến nghị`** | **0,52 : 0,36** | **0,32 : 0,00** | 0,35 : 0,46 | **0,09 : 1,04** | Đảo cực **16,6×** (`SK` chuộng *kiến nghị*) | Đừng biến mọi *kiến nghị* thành *khuyến nghị*! |
| **T8** | Phân cực **`đổi mới` : `cải cách`** | **5,78 : 2,41** | 1,33 : 0,40 | 2,78 : 5,38 | **7,11 : 13,47** | Đảo cực **4,5×** (`TR` chuộng *cải cách*) | Cân bằng theo ngữ cảnh thể chế Việt |
| **T8** | Phân cực **`trong thực tế` : `trên thực tế`** | 0,67 : 0,98 | **2,26 : 0,60** | 0,70 : 1,44 | **0,48 : 1,43** | Đơn TG đảo cực **11,3×** so với `TR`! | Văn đơn tác giả chuộng *trong thực tế* |

### 8B. Đối chiếu nguyên văn mẫu: Dấu vân tay Văn dịch (`TR`) vs. Chuẩn mực Bản ngữ (`SK`)

Đọc trực tiếp 25 chương `TR` phơi bày 5 bệnh kinh điển của văn dịch quốc tế — vốn cũng chính là khuôn mẫu mà LLM hiện đại học theo và tái sản xuất thành "văn AI":

1. **Bệnh chuỗi tương lai – nghĩa vụ (`sẽ cần phải` ← *will need to*):**
   - *Văn dịch (`TR`):* "Trong bối cảnh này trật tự thế giới đang phát triển nhanh chóng, Việt Nam sẽ cần phải tiếp tục xây dựng các liên minh của mình một cách khôn ngoan với tầm nhìn rõ ràng về lợi ích kinh tế và chính trị lâu dài." [TR-001]
   - *Văn dịch (`TR`):* "Các chiến lược này sẽ cần phải đi kèm với các biện pháp giảm thiểu ô nhiễm không khí cục bộ, cải thiện khả năng dịch chuyển lao động và tăng cường khả năng cạnh tranh của Việt Nam trong một thế giới khử carbon." [TR-010]
   - *Đối chiếu Bản ngữ (`SK`):* "Do đó, Chính phủ cần chủ động xây dựng thể chế cho quá trình chuyển đổi từ một hệ thống công đoàn đơn nhất sang hệ thống đa công đoàn cùng bảo vệ quyền lợi người lao động trong điều kiện hội nhập" [SK-049] (trực diện: `cần chủ động`, không hề có `sẽ cần phải`!).

2. **Bệnh bị động Âu hóa (`bị / được ... bởi ...` + danh từ hóa đầu câu):**
   - *Văn dịch (`TR`):* "Sự lựa chọn của sinh viên về việc có nên theo học, học cái gì và học ở đâu, tiếp tục bị cản trở bởi các rào cản khác nhau về hành chính và pháp lý." [TR-003] (vừa mở bằng chuỗi `Sự lựa chọn... về việc...`, vừa kết bằng bị động `bị cản trở bởi các rào cản` — lặp cả gốc từ `cản trở / rào cản`!).
   - *Văn dịch (`TR`):* "Nhìn chung, tình hình hoạt động của các doanh nghiệp nhà nước cho thấy, các doanh nghiệp này vẫn chưa hoàn toàn bị kiểm soát bởi qui luật thị trường" [TR-007]
   - *Đối chiếu Bản ngữ (`SK`):* "Chi phí cho tái cấu trúc cần được hạn chế ở mức thấp nhất, đặc biệt là gánh nặng đối với tài khóa." [SK-054] và "Đánh giá chung, Chính phủ vẫn sẽ gặp nhiều thách thức trong việc tạo ra một MTKD công bằng cho tất cả các loại hình doanh nghiệp đặc biệt là hạn chế sự can thiệp hành chính" [SK-048].

3. **Bệnh dịch sát ẩn dụ và cấu trúc vị từ tiếng Anh (`hành trình`, `ở vị trí phù hợp`, `một cách thận trọng`, `như là một...`):**
   - *Văn dịch (`TR`):* "Hành trình khử carbon nhằm đáp ứng các cam kết quốc tế sẽ đòi hỏi thêm 114 tỷ USD đến năm 2040, bao gồm 81 tỷ USD đầu tư và 33 tỷ USD cho các chương trình xã hội. Những ước tính này là cấp độ đầu tiên và cần được diễn giải một cách thận trọng" [TR-011] (*"decarbonization journey"*, *"first-order estimates and should be interpreted with caution"*!).
   - *Văn dịch (`TR`):* "Hải Phòng ở vị trí phù hợp để hành động sớm nhằm ngăn ngừa tắc nghẽn và tác động về mặt môi trường đã ảnh hưởng đến thành phố Hồ Chí Minh với vai trò là một thành phố cửa ngõ." [TR-004] (*"well positioned to act early..."*, *"as a gateway city"*!).

4. **Bệnh thừa chữ `đóng vai trò quan trọng trong việc` + lặp danh từ trừu tượng:**
   - *Văn dịch (`TR`):* "Các đô thị cũng đóng vai trò quan trọng trong việc kết nối kỹ năng các cơ hội việc làm phù hợp với kỹ năng của người lao động và mật độ kinh tế cho phép hình thành thị trường lao động có chiều sâu và độ kết nối cao." [TR-004]
   - *Văn dịch (`TR`):* "Tuy nhiên, việc áp dụng cách tiếp cận này chưa được áp dụng một cách rộng rãi" [TR-005] (cấu trúc thừa danh từ hóa + bị động lặp: *việc áp dụng... chưa được áp dụng một cách rộng rãi*!).

5. **Bệnh mở đoạn SVO cứng nhắc thiếu Khung đề và thiếu nhịp ngắt phẩy:**
   - *Văn dịch (`TR`):* "Những hậu quả về môi trường là do một số nguyên nhân cơ bản. Những quyết định đầu tư công không được khớp nối tốt với nhau và thường là kém hiệu quả, trong khi đó các cơ quan nhà nước chịu trách nhiệm thực thi các quy định về môi trường lại không có đủ năng lực và nguồn lực cần thiết." [TR-005]
   - *Đối chiếu Bản ngữ (`SK`):* "Trong 30 năm qua, những đổi mới cơ bản của quản lý Nhà nước là một trong những yếu tố cơ bản tạo nên những thành tựu to lớn của công cuộc đổi mới ở nước ta. Tuy nhiên, hoạt động của hệ thống Nhà nước cũng bộc lộ ngày càng rõ những yếu kém, bất cập cản trở xây dựng mô hình Nhà nước kiến tạo phát triển và liêm chính." [SK-099]

### 8C. Chuẩn mực Tiền-2023 cho Bộ lọc Anti-AI & Nghệ thuật Ẩn dụ Học thuật có Kiểm soát

Kiểm đếm các cụm sáo ngữ đặc trưng của văn bản tiếng Việt do AI sinh sau 2023 trên **1.390.857 tiếng tiền-2023 (`SK`)** xác lập đường cơ sở gần như **bằng không**:

| Cụm sáo ngữ AI hậu-2023 | Tần suất / 10k tiếng (`SK`) | Số văn bản xuất hiện (`DF%`, n=141) | Tần suất / 10k tiếng (`TR`, n=25) | Kết luận thực nghiệm |
|---|---:|---:|---:|---|
| `điều này gợi ý rằng` | **0,00** | 0,0% (0/141) | 0,00 | **Tuyệt đối không tồn tại** trong học thuật tiền-2023 |
| `khai phá tiềm năng` | **0,00** | 0,0% (0/141) | 0,00 | **Tuyệt đối không tồn tại** trong học thuật tiền-2023 |
| `toàn diện, bền vững và hiệu quả` | **0,00** | 0,0% (0/141) | 0,00 | **Tuyệt đối không tồn tại** (bệnh ghép 3 tính từ rỗng) |
| `điều quan trọng cần lưu ý là` | **0,01** | 0,7% (1/141) | 0,00 | Cực hiếm — bản ngữ nói thẳng vào vấn đề hoặc dùng `cần lưu ý rằng` |
| `kỷ nguyên mới` / `mở ra hướng đi mới` | **0,01** | 0,7% (1/141) | 0,04 / 0,00 | Cực hiếm — sáo ngữ truyền thông, không dùng trong chuyên khảo |
| `bức tranh toàn cảnh` / `một cách đáng kể` | **0,01** | 1,4% (2/141) | 0,02 / 0,04 | Cực hiếm (bản ngữ dùng `bức tranh tổng thể`, `tăng/giảm mạnh`) |
| `đóng vai trò then chốt` | **0,04** | 2,8% (4/141) | 0,02 | Hiếm — bản ngữ cụ thể hóa cơ chế tác động thay vì dán nhãn `then chốt` |
| `chìa khóa` *(ẩn dụ giải pháp)* | **0,10** | 8,5% (12/141) | **0,17** (24,0% DF!) | Văn dịch lạm dụng gấp **2,8×** tỷ lệ tài liệu so với bản ngữ! |

**Ẩn dụ học thuật có kiểm soát trong `SK` (phân biệt hoàn toàn với ẩn dụ rỗng kiểu AI):** Học giả Việt Nam bậc thầy *không* né tránh hình tượng, nhưng mọi ẩn dụ đều **gắn chặt vào cơ chế thực tiễn** và thường được **đánh dấu rào đón bằng ngoặc kép hoặc cụm `nói một cách hình tượng`** — chứ không phải những ẩn dụ mỹ miều trôi nổi kiểu *chìa khóa vàng*, *hành trình rực rỡ*, *làn sóng chuyển mình*:
- Đặng Phong dùng ẩn dụ sinh học – giao thông để giải thích cơ chế bao cấp: *"bị cai sữa / được tiếp sữa"* (`SK-001`), *"xe cứu hỏa / xe cứu thương để vượt đèn đỏ"* (`SK-012`), *"đổi chiều gió"* (`SK-013`).
- Phạm Hữu Nghị dùng ẩn dụ cấu trúc pháp lý: "Việc xóa bỏ hương ước, loại nó ra ngoài quá trình quản lý xã hội ở nông thôn đã tạo ra một khoảng trống trong đời sống cộng đồng làng xã." [SK-138] và nối tiếp bằng hình ảnh *"cánh tay nối dài"* cho vai trò bổ trợ của lệ làng.
- Nguyễn Quang Thái vận dụng thành ngữ trị quốc cổ điển Việt Nam (*khoan sức dân, nuôi dưỡng nguồn thu*) ngay trong phân tích tài khóa: "Khu vực ngân sách đã phân tích so sánh với các nước để thấy gánh nặng chi tiêu và huy động." [SK-094]

### 8D. Mười Nguyên tắc Thực hành Chuyển hóa cho Kỹ năng `vn-academic-writing` (Kiểm định được bằng máy)

Từ toàn bộ 1,85 triệu tiếng đối chứng thực nghiệm, hệ thống kỹ năng viết học thuật tiếng Việt chuyên khảo & báo cáo dài cần chuẩn hóa theo 10 quy tắc định lượng sau:

1. **Neo vĩ mô liên chương (Tầng 1):** Với tác phẩm nhiều chương, mở chương bằng cầu nối hai chiều từ phát hiện chương trước (mục tiêu `2–5` quy chiếu liên chương / 10k tiếng) và kết tiểu mục/chương bằng tổng hợp hàm ý (`Tóm lại`, `Nói cách khác`, `Qua lộ trình... có thể thấy`).
2. **Mở đầu bằng vấn đề/nghịch lý/bối cảnh thực (Tầng 1–2):** Cấm mở bài bằng sáo ngữ toàn cầu hóa (*"Trong bối cảnh toàn cầu hóa hiện nay..."*: 0,01/10k); ưu tiên giải trừ ngộ nhận, đối lập nghịch lý thực chứng, hoặc đặt mốc thời gian – thể chế cụ thể.
3. **Chuyển từ nhượng bộ dịch sang nhượng bộ bản ngữ (Tầng 2):** Tiết chế `Mặc dù` đầu câu (< 4/10k) và `Tuy nhiên` đầu câu (< 6/10k ở văn đơn tác giả); vận dụng cặp `tuy... nhưng...`, `một mặt... mặt khác...`, `song`, `trái lại` và kết cấu bảo chứng `sở dĩ... là vì/là nhờ...`.
4. **Giữ đoạn văn gọn và có nhịp đóng tổng hợp (Tầng 3):** Độ dài đoạn trung bình **85–130 tiếng (2–4 câu)**; xen kẽ hợp lý 20–30% đoạn 1 câu để tạo điểm nhấn/chuyển trục, và sử dụng khuôn **Tổng–Phân–Hợp** hoặc **Song hành → Đóng gói vỏ** cho các đoạn luận điểm chủ chốt.
5. **Khôi phục Khung đề tiếng Việt (Tầng 4):** Đảm bảo **15%–22%** số đoạn mở bằng Khung đề định vị thời gian, không gian, phạm vi hoặc góc nhìn (*Từ năm...*, *Ở trong nước...*, *Về mặt thể chế...*, *Xét trên phương diện...*) thay vì chuỗi SVO 85%+ kiểu văn dịch.
6. **Liên kết ẩn ~90% & thay `Điều này` bằng danh từ vỏ cụ thể (Tầng 4):** Hạn chế mở câu bằng liên từ cơ học (`Hơn nữa` < 1,5/10k; `Bên cạnh đó` < 0,5/10k ở chuyên khảo đơn tác giả); thay vỏ rỗng `Điều này` (< 4/10k) bằng danh từ vỏ giàu nghĩa (*Thực tế này*, *Nghịch lý này*, *Cơ chế này*, *Xu hướng này*) và giữ cầu nối liên đoạn >= 82%.
7. **Dệt số liệu theo cấu trúc 3 nhịp & chuẩn hóa động từ dẫn nguồn (Tầng 5):** Không liệt kê số liệu trần — luôn ghép *Số liệu → So sánh chuẩn mực → Hàm ý thể chế*; dùng `cho thấy`, `chỉ ra`, `phản ánh`, `khẳng định`, `cho rằng` và loại bỏ tuyệt đối `gợi ý rằng`.
8. **Hiệu chỉnh rào đón bản ngữ & phân biệt rõ 6 thanh ghi (Tầng 6):** Giữ `có thể` trần < 18–20/10k; bổ sung rào đón bản ngữ (`có thể nói`, `có thể thấy`, `phần nào`, `ít nhiều`, `có lẽ`, `về cơ bản`); phân biệt rạch ròi thanh ghi đơn tác giả nhân văn (cho phép câu hỏi tu từ, `code_gloss` dày, cấm `(i)/(ii)`) với thanh ghi báo cáo thể chế/thường niên (trung tính ngôi xưng, số liệu dày, phân cấp đề mục rõ); chủ động dùng `nước ta` khi viết với tư cách học giả trong cộng đồng quốc gia.
9. **Tạo nhạc tính câu dài–ngắn & phân tầng dấu câu Việt (Tầng 7):** Duy trì độ biến thiên độ dài câu `CV >= 0,62`, đan xen **15%–25% câu ngắn chốt ý (<=15 tiếng)** ngay sau các câu phân tích dài (>=40 tiếng); phân nhịp mệnh đề rõ ràng bằng dấu phẩy (~170–220/100 câu), chấm phẩy (~10–15/100 câu) và dấu hai chấm diễn giải (~15–20/100 câu).
10. **Thanh lọc 5 chỉ báo Translationese & 0% sáo ngữ AI (Tầng 7–8):** Giữ tổng danh từ hóa `việc + sự` < 75/10k, triệt tiêu chuỗi danh từ hóa kép (`việc... của sự...`), bỏ `sẽ cần phải` → `cần`, chuyển bị động `được/bị... bởi...` sang chủ động, bỏ `một cách + Adj` dư thừa, chọn từ vựng bản ngữ (`tháo gỡ`, `kiến nghị`, `đổi mới`, `trong thực tế`) và chặn tuyệt đối nhóm sáo ngữ AI tiền-2023 bằng 0 (`điều này gợi ý rằng`, `khai phá tiềm năng`, `toàn diện, bền vững và hiệu quả`).

---

## PHỤ LỤC. BẢNG KIỂM KÊ NGUỒN HỌC LIỆU TIỀN-2023 ĐẦY ĐỦ

### A. Ngữ liệu chính `sach-chuyen-khao-v2` (27 ấn phẩm gốc | 141 đơn vị | 1.390.857 tiếng | 2009–2021)

| STT | Mã ID | Số đv | Tổng tiếng | Năm | Tiểu thể loại | Tác giả / Chủ biên | NXB / Cơ quan | Tên ấn phẩm gốc |
|---:|---|---:|---:|---:|---|---|---|---|
| 1 | `SK-001`..`SK-016` | 16 | 134.539 | 2009 | `monograph_single_author` | GS. Đặng Phong | NXB Tri thức | *"Phá rào" trong kinh tế vào đêm trước Đổi mới* |
| 2 | `SK-017`..`SK-029` | 13 | 105.540 | 2016 | `monograph_single_author` | GS.TSKH. Trần Ngọc Thêm | NXB Giáo dục | *Cơ sở văn hóa Việt Nam* |
| 3 | `SK-030` | 1 | 8.198 | 2019 | `monograph_single_author` | GS. Cao Xuân Hạo & Trần Thị Tuyết Mai | NXB Trẻ | *Sổ tay sửa lỗi hành văn* |
| 4 | `SK-031`..`SK-034` | 4 | 41.823 | 2018 | `monograph_single_author` | TS. Lê Duy Bình | Economica Việt Nam | *Kinh tế tư nhân Việt Nam: Năng suất và Thịnh vượng* |
| 5 | `SK-035` | 1 | 13.908 | 2020 | `monograph_single_author` | TS. Lê Duy Bình & Trần Thị Phương | Economica Việt Nam | *Kinh tế số và chuyển đổi số tại Việt Nam trong bối cảnh EVFTA* |
| 6 | `SK-036` | 1 | 11.440 | 2021 | `monograph_single_author` | TS. Lê Duy Bình & Trần Thị Phương | Economica Việt Nam | *Doanh nghiệp nhỏ và vừa Việt Nam và Hiệp định EVFTA* |
| 7 | `SK-037` | 1 | 6.548 | 2010 | `monograph_single_author` | PGS.TS. Lê Xuân Bá | CIEM | *Thể chế kinh tế thị trường định hướng XHCN ở Việt Nam* |
| 8 | `SK-038` | 1 | 4.879 | 2021 | `monograph_single_author` | GS.TS. Võ Đại Lược | Chuyên khảo (Archive.org) | *Tiếp tục đổi mới, hoàn thiện chế độ sở hữu trong nền KTTT định hướng XHCN* |
| 9 | `SK-039`..`SK-043` | 5 | 169.579 | 2017 | `monograph_institutional` | PGS.TS. Đinh Thị Thu Cúc (cb) — Viện Sử học VN | NXB Khoa học Xã hội | *Lịch sử Việt Nam – Tập 10 (1945–1950)* |
| 10 | `SK-044`..`SK-050` | 7 | 65.326 | 2017 | `monograph_institutional` | TS. Nguyễn Đình Cung & TS. Trần Toàn Thắng (cb) | NXB Thế giới (CIEM) | *Hiệp định Thương mại Tự do Việt Nam – EU: Tác động thể chế và điều chỉnh chính sách* |
| 11 | `SK-051`..`SK-053` | 3 | 30.937 | 2010 | `monograph_institutional` | TS. Nguyễn Đình Cung & TS. Võ Trí Thành (cn) | CIEM | *Định hướng và giải pháp nhằm tái cơ cấu nền kinh tế nước ta* |
| 12 | `SK-054`..`SK-055` | 2 | 24.021 | 2012 | `monograph_institutional` | Viện Nghiên cứu Quản lý Kinh tế TW (CIEM) | CIEM | *Tái cấu trúc hệ thống ngân hàng* |
| 13 | `SK-056`..`SK-057` | 2 | 22.521 | 2021 | `monograph_institutional` | Viện Nghiên cứu Quản lý Kinh tế TW (CIEM) | CIEM – Aus4Reform | *Thúc đẩy phục hồi kinh tế và cải cách thể chế sau đại dịch COVID-19* |
| 14 | `SK-058`..`SK-062` | 5 | 34.894 | 2018 | `monograph_institutional` | Viện Nghiên cứu Kinh tế và Chính sách (VEPR) | NXB Hồng Đức (VEPR) | *Đánh giá tác động của đề xuất tăng thuế Giá trị gia tăng (VAT) ở Việt Nam* |
| 15 | `SK-063`..`SK-067` | 5 | 30.508 | 2018 | `monograph_institutional` | Viện Nghiên cứu Kinh tế và Chính sách (VEPR) | NXB Hồng Đức (VEPR) | *Hướng tới một hệ thống thuế công bằng: Đánh giá cho Việt Nam 2017* |
| 16 | `SK-068`..`SK-070` | 3 | 37.363 | 2019 | `monograph_institutional` | PGS.TS. Phạm Thế Anh & Nhóm NC VEPR | NXB ĐHQGHN (VEPR) | *Chi tiêu thuế ở Việt Nam: Ước tính và phân tích tác động* |
| 17 | `SK-071`..`SK-072` | 2 | 17.383 | 2017 | `monograph_institutional` | VCCI & Economica Việt Nam | VCCI | *Việt Nam – Đất lành cho khởi nghiệp: Tại sao không?* |
| 18 | `SK-073` | 1 | 11.846 | 2020 | `monograph_institutional` | Trường Đại học Kinh tế Quốc dân (NEU) | ĐH Kinh tế Quốc dân | *Đánh giá tác động của dịch COVID-19 đến nền kinh tế Việt Nam và khuyến nghị* |
| 19 | `SK-074`..`SK-075` | 2 | 9.551 | 2021 | `monograph_institutional` | Nhóm nghiên cứu Sáng kiến Việt Nam | Sáng kiến Việt Nam | *Chẩn đoán và gợi ý chiến lược phát triển thời kỳ hậu công nghiệp đối với Bình Dương* |
| 20 | `SK-076`..`SK-077` | 2 | 33.173 | 2013 | `annual_report_chapter` | TS. Lê Kim Sa; TS. Nguyễn Đức Thành et al. | NXB ĐHQGHN (VEPR) | *Báo cáo Thường niên Kinh tế Việt Nam 2013* (Chương 1–2) |
| 21 | `SK-078`..`SK-079` | 2 | 15.539 | 2019 | `annual_report_chapter` | PGS.TS. Nguyễn Đức Thành & Nhóm VEPR–CDI | NXB ĐHQGHN (VEPR) | *Chỉ số Công khai ngân sách tỉnh (POBI) 2018* |
| 22 | `SK-080`..`SK-083` | 4 | 39.714 | 2009 | `annual_report_chapter` | TS. Phạm Thị Thu Hằng (cb) | NXB CTQG – VCCI | *Báo cáo thường niên Doanh nghiệp Việt Nam 2008* |
| 23 | `SK-084`..`SK-086` | 3 | 69.861 | 2011 | `annual_report_chapter` | TS. Phạm Thị Thu Hằng (cb) | VCCI | *Báo cáo thường niên Doanh nghiệp Việt Nam 2010* |
| 24 | `SK-087`..`SK-091` | 5 | 58.366 | 2021 | `annual_report_chapter` | Bộ Công Thương | NXB Công Thương | *Báo cáo Xuất nhập khẩu Việt Nam năm 2020* |
| 25 | `SK-092`..`SK-111` | 20 | 123.466 | 2017 | `edited_volume_chapter` | 20 học giả/nhóm (Trần Thọ Đạt, Tô Trung Thành, Ngô Thắng Lợi, Nguyễn Quang Thái, Nguyễn Kế Tuấn, Vũ Cương...) | NXB ĐH Kinh tế Quốc dân | *Kỷ yếu HTKHQG: Triển vọng phát triển kinh tế VN và vai trò Nhà nước kiến tạo* |
| 26 | `SK-112`..`SK-119` | 8 | 46.073 | 2014 | `edited_volume_chapter` | 8 tác giả (Nguyễn Văn Trọng, Ngô Toàn, Phan Thế Công, Lê Kim Sa, Bạch Huỳnh Duy Linh, Đinh Tuấn Minh, Hoàng Thị Thu Hiền, Nguyễn Trung Kiên) | VEPR – ĐH Kinh tế ĐHQGHN | *Kỷ yếu: Những khía cạnh triết học trong nền tảng kinh tế thị trường tại Việt Nam* |
| 27 | `SK-120`..`SK-141` | 22 | 223.861 | 2021 | `edited_volume_chapter` | 21 chủ nhiệm đề tài cấp quốc gia (Hồ Xuân Hùng, Lê Cao Đoàn, Phạm Hữu Nghị, Nguyễn Ánh Tuyết...) | VAAS (Viện KHNN Việt Nam) | *Tuyển tập kết quả nghiên cứu KH&CN phục vụ xây dựng nông thôn mới (Phần 1)* |

### B. Ngữ liệu Đối chứng Văn dịch `translationese_control` (9 ấn phẩm quốc tế | 25 đơn vị | 460.132 tiếng | 2007–2022)

| STT | Mã ID | Số đv | Tổng tiếng | Năm | Tác giả / Đơn vị dịch | Nhà xuất bản / Tổ chức | Tên báo cáo quốc tế bản dịch |
|---:|---|---:|---:|---:|---|---|---|
| 1 | `TR-001`..`TR-007` | 7 | 228.645 | 2016 | Ngân hàng Thế giới & Bộ KH&ĐT (bản dịch) | World Bank – MPI | *Việt Nam 2035: Hướng tới Thịnh vượng, Sáng tạo, Công bằng và Dân chủ* (Ch. 1–7) |
| 2 | `TR-008`..`TR-011` | 4 | 47.119 | 2022 | Nhóm Ngân hàng Thế giới (bản dịch) | World Bank Group | *Báo cáo quốc gia về Khí hậu và Phát triển cho Việt Nam (CCDR)* (Ch. 1–6) |
| 3 | `TR-012`..`TR-015` | 4 | 64.885 | 2009 | Báo cáo chung các nhà tài trợ / WB (bản dịch) | World Bank – Donors | *Báo cáo Phát triển Việt Nam 2010: Các thể chế hiện đại* (Ch. 2–5) |
| 4 | `TR-016`..`TR-018` | 3 | 28.776 | 2020 | Ngân hàng Thế giới & NHNN (bản dịch) | World Bank – NXB Thông tấn | *Việt Nam – Ngân hàng Thế giới: 25 năm quan hệ đối tác* (Phần 2–5) |
| 5 | `TR-019` | 1 | 12.280 | 2010 | Đinh Tuấn Việt, Martin Rama (Vũ Cương dịch) | World Bank | *Điểm lại: Báo cáo cập nhật tình hình phát triển kinh tế Việt Nam (6/2010)* |
| 6 | `TR-020`..`TR-021` | 2 | 37.605 | 2017 | Ngân hàng Thế giới & Bộ KH&ĐT (bản dịch) | World Bank – MPI | *Vai trò của Nhà nước trong Phát triển Kinh tế Việt Nam* (Phần 1–2) |
| 7 | `TR-022` | 1 | 7.509 | 2015 | Raymond Mallon (bản dịch cho CIEM) | CIEM | *Cải cách các thể chế kinh tế của Việt Nam nhằm thúc đẩy việc chuyển đổi sang nền KTTT* |
| 8 | `TR-023` | 1 | 5.992 | 2022 | Terence Jones (UNDP bản dịch) | UNDP Việt Nam | *Cập nhật những diễn biến mới nhất của kinh tế thế giới và tác động đến Việt Nam 2022* |
| 9 | `TR-024`..`TR-025` | 2 | 27.321 | 2007 | Sally P. Marsh, T. Gordon MacAulay (Phạm Văn Hùng dịch) | ACIAR | *Phát triển nông nghiệp và chính sách đất đai ở Việt Nam* (Ch. 1 & Ch. 12) |

*(Tất cả tập tin văn bản nguồn, bảng kê `manifest.jsonl`, nhật ký loại trừ `rejected.jsonl`, báo cáo định lượng `metrics_report.json` và trích đoạn đối chiếu `samples.md` được lưu đầy đủ tại `corpus_raw/sach-chuyen-khao-v2/` và `corpus_raw/translationese_control/`.)*
