# Báo cáo Phân tích Ngữ liệu Tiền-2023 — Nhánh 2: Kinh tế & Chính sách công (`kinh-te-chinh-sach`, mã `KT`)

> **Mục tiêu nghiên cứu:** Khai phá thực nghiệm toàn bộ hệ thống quy tắc viết học thuật 8 tầng cho dòng bài báo khoa học bình duyệt ngành **Kinh tế học, Tài chính – Ngân hàng, Thương mại – Hội nhập và Chính sách công – Quản trị nhà nước** tiếng Việt, dựa trên **160 công trình xuất sắc công bố giai đoạn 2016–2022** (**956.327 tiếng**, **7.924 đoạn văn chính văn**, **22.979 câu**), đăng trên **7 tạp chí đại học đầu ngành** trải đều Bắc – Trung – Nam. Toàn bộ chỉ số và quy tắc dưới đây được rút xuất trực tiếp từ văn bản thật đã tải về, không suy đoán và không áp đặt khuôn mẫu tiếng Anh.

---

## 0. Thiết kế Ngữ liệu, Kiểm soát Thời gian Tiền-2023 & Chuẩn "Bài hay"

### 0.1. Quy mô và cấu trúc ngữ liệu đã kiểm chứng (`N = 160`, `2016–2022`)

| Tiêu chí | Kết quả thực nghiệm (Stream `kinh-te-chinh-sach`) |
|---|---|
| **Tổng số bài báo kiểm chứng** | **160 bài** (`KT-001` đến `KT-160`), **0 bài ≥ 2023** (kiểm tra khóa kép: ngày xuất bản OJS `≤ 2022-12-31` **và** tiêu đề PDF `≤ 2022`) |
| **Tổng dung lượng chính văn tiếng Việt** | **956.327 tiếng** (đã bóc tách sạch tiêu đề chạy đầu trang, chân trang, tóm tắt tiếng Anh và mục Tài liệu tham khảo) |
| **Độ dài bài (chính văn)** | Trung bình **5.977,0 tiếng/bài**; Trung vị **5.974,0 tiếng**; P25–P75: **4.802–6.725 tiếng**; P90: **7.913 tiếng** |
| **Tổng đoạn văn & câu phân tích** | **7.924 đoạn chính văn** (trung bình **49,5 đoạn/bài**); **22.979 câu**; **2.368 đề mục đánh số** |
| **Phân bổ phương pháp nghiên cứu** | **85 bài định lượng thực chứng (53,1%)** vs. **75 bài chính sách – thể chế – định tính/lý thuyết (46,9%)** |
| **Phân bổ theo năm công bố** | 2016: 3 bài; 2017: 11 bài; 2019: 10 bài; 2020: 5 bài; 2021: 34 bài; 2022: 97 bài |
| **Nhật ký loại trừ (`rejected.jsonl`)** | Đã loại có ghi vết các bài công bố 2023–2026, bài chỉ viết bằng tiếng Anh, bài khảo sát tiêu dùng/sinh viên đại trà (trà sữa, ví điện tử, giao hàng chặng cuối, hài lòng du khách/nhân viên), PDF scan không có lớp chữ Unicode |

### 0.2. Phân bổ theo 7 tạp chí bình duyệt đầu ngành

| STT | Tạp chí bình duyệt | Số bài | Tỷ trọng | Trọng tâm học thuật đóng góp |
|---|---|---:|---:|---|
| 1 | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh (`VNU-EAB`) | 44 | 27,5% | Kinh tế vĩ mô, FDI, thương mại (RCEP/UKVFTA), tăng trưởng, quản trị nhà nước |
| 2 | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý (`VNU-PaM`) | 40 | 25,0% | Chính sách công, quản trị số, KH&CN – đổi mới sáng tạo, an sinh xã hội, thể chế |
| 3 | Tạp chí Kinh tế và Phát triển — ĐH Kinh tế Quốc dân (`JED-NEU`) | 34 | 21,3% | Kinh tế lượng vĩ mô (GMM/ARDL/FGLS), tài khóa, thuế tài sản, bất bình đẳng, kinh tế tuần hoàn |
| 4 | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á — ĐH Kinh tế TP.HCM (`JABES-UEH`) | 15 | 9,4% | Chính sách tiền tệ, rủi ro hệ thống (VAR/GARCH/QQR), trái phiếu xanh, năng suất DNNVV |
| 5 | Tạp chí Nghiên cứu Tài chính – Marketing — ĐH Tài chính – Marketing (`JFM-UFM`) | 15 | 9,4% | Nợ công ASEAN, rủi ro tài khóa, dự toán ngân sách, TFP nông nghiệp, ngân hàng thương mại |
| 6 | Tạp chí Khoa học ĐH Huế: Kinh tế và Phát triển (`HUE-ED`) | 7 | 4,4% | Dòng vốn ngoại, độ mở thương mại, chuyển đổi số doanh nghiệp địa phương, khu công nghiệp |
| 7 | Tạp chí Khoa học ĐH Cần Thơ — Chuyên mục Kinh tế & Chính sách (`CTU-ECON`) | 5 | 3,1% | Quản trị nhà nước & FDI Đông Nam Á, chuỗi giá trị nông sản xuất khẩu, chi tiêu giáo dục hộ |

---

## Tầng 1: Kiến trúc Vĩ mô & Tiến trình Diễn ngôn (Macro-Structure & Rhetorical Staging)

### 1A. Cung diễn ngôn toàn bài (Empirical Macro-Arc)

Phân tích cấu trúc phân bổ dung lượng chính văn trên 118 bài báo có phân tách rõ các phần tiêu chuẩn cho thấy **tỷ lệ vàng thực nghiệm** của bài báo kinh tế – chính sách tiếng Việt có trọng tâm dồn rất mạnh vào phần **Kết quả & Thảo luận / Phân tích thực trạng (35,6%)** và **Tổng quan – Cơ sở lý thuyết (20,9%)**, trong khi phần **Kết luận & Hàm ý chính sách** được cô đọng sắc gọn dưới 10%:

| Khối cấu trúc (Macro-Section) | Tỷ trọng trung bình (% tiếng) | Trung vị (% tiếng) | Số đoạn phân tích | Độ dài TB đoạn (tiếng) | Số câu TB/đoạn | Vai trò diễn ngôn trong bài hay |
|---|---:|---:|---:|---:|---:|---|
| **1. Đặt vấn đề / Giới thiệu** | **16,5%** | **12,5%** | 1.724 | **141,9** | **3,38** | Khung mở rộng nhất về độ dài đoạn; chốt khoảng trống & câu hỏi nghiên cứu |
| **2. Tổng quan & Cơ sở lý thuyết** | **20,9%** | **20,4%** | 1.245 | **130,6** | **3,26** | Phân cụm trường phái, chỉ ra bất đồng thực nghiệm, xác lập giả thuyết/khung phân tích |
| **3. Phương pháp & Dữ liệu** | **17,8%** | **10,9%** | 1.459 | **91,2** | **2,50** | Đoạn ngắn nhất toàn bài; biện giải chọn mô hình, xử lý nội sinh/tính dừng, định nghĩa biến |
| **4. Kết quả & Thảo luận / Thực trạng** | **35,6%** | **35,0%** | 2.533 | **109,7** | **2,82** | Trọng tâm lớn nhất (>1/3 bài); trình bày ước lượng, kiểm định tính vững & giải thích cơ chế |
| **5. Kết luận & Hàm ý chính sách** | **9,3%** | **8,7%** | 774 | **115,2** | **2,75** | Cô đọng, gắn hàm ý với phát hiện cụ thể, nêu rõ hạn chế & hướng nghiên cứu tiếp theo |

**Sự khác biệt cung diễn ngôn giữa hai nhánh phương pháp:**
- **Bài định lượng thực chứng (`53,1%`):** Tuân thủ chặt khung 5 phần (*Giới thiệu → Tổng quan & Lý thuyết → Dữ liệu & Phương pháp → Kết quả & Thảo luận → Kết luận & Hàm ý*). Ở các bài xuất sắc nhất (`KT-020`, `KT-061`, `KT-097`, `KT-152`, `KT-158`), Phần 4 luôn tích hợp thêm một tiểu mục **Kiểm định tính vững / Phân tích độ nhạy** (*4.4. Phân tích độ nhạy* `[KT-020]`, *4.3. Kiểm định tính vững* `[KT-061]`, *4.5. Kiểm định tính ổn định kết quả* `[KT-158]`) trước khi chốt sang Phần 5.
- **Bài chính sách – thể chế – định tính (`46,9%`):** Thay vì mục "Phương pháp & Dữ liệu" nặng kỹ thuật, cấu trúc chuyển sang **khung 4 nhịp thực chứng – thể chế**: *(1) Đặt vấn đề & Khu biệt khái niệm → (2) Thực trạng / Đối chuẩn quốc tế theo tiêu chí phân nhóm → (3) Chẩn đoán rào cản cấu trúc & nguyên nhân thể chế → (4) Quan điểm & Nhóm giải pháp/bài học chính sách* (`KT-006`, `KT-035`, `KT-068`, `KT-131`, `KT-144`).

### 1B. Kiến trúc Mở bài sắc bén (CARS kiểu Việt)

Kết quả định lượng trên toàn bộ 160 đoạn mở đầu chứng minh **0/160 bài (0,0%)** mở bằng câu sáo *"Trong bối cảnh toàn cầu hóa hiện nay..."*. Thay vào đó, **78,1%** mở trực tiếp vào **chủ đề học thuật/kinh tế cốt lõi (`topical_subject_direct`)**, **19,4%** mở bằng **Khung đề xác định phạm vi thời gian–không gian–chính sách (`khung_de_framing_adjunct`)**, và **2,5%** mở bằng **nguồn dữ liệu/văn bản quy phạm (`citation_or_source_lead`)**. Qua đọc sâu 23 bài tiêu biểu, bốn "nước đi" (moves) mở bài sắc bén nhất của học giả kinh tế – chính sách Việt gồm:

1. **Mở bằng Đối chuẩn Số liệu Quốc tế – Nội địa để làm bật khoảng cách chính sách:**
   > "Thuế tài sản là một sắc thuế được đánh giá cao bởi tính hiệu quả, công bằng và là nguồn thu chính cho ngân sách của các địa phương (Beal-Hodges & cộng sự, 2016; Reschovsky, 2013). Đối với các nước phát triển, thuế tài sản đóng góp từ 2-4% GDP, ví dụ như Mỹ 3%, Hàn Quốc 3,9% và Canada 4,2% (OECD, 2022). Trong khi đó, loại thuế này chỉ chiếm 0,6% và 0,3% đối với các nước có thu nhập trung bình và thu nhập thấp." [KT-068]
   Ngay đoạn tiếp theo, tác giả kéo thẳng về con số Việt Nam (*"chiếm 0,137% tổng thu ngân sách nhà nước và 0,026% GDP"*) và lịch sử hai lần dự thảo luật bất thành (2009, 2018), tạo lực hút trí tuệ tức thì.

2. **Mở bằng Mốc thực tiễn → Chuỗi 3 câu hỏi nghiên cứu tăng tiến → Khắc phục lỗ hổng đo lường:**
   > "Khi đóng góp của khối FDI trong xuất khẩu ngày càng lớn thì vấn đề mà nhiều nhà khoa học và hoạch định chính sách quan tâm là FDI có ảnh hưởng thế nào đến hành vi xuất khẩu của doanh nghiệp Việt Nam? Doanh nghiệp trong nước có học hỏi được kiến thức, kinh nghiệm từ các doanh nghiệp FDI để tăng khả năng gia nhập, mở rộng thị trường xuất khẩu không? Liệu có sự tác động lan tỏa xuất khẩu từ FDI đến doanh nghiệp trong nước hay không?" [KT-020]
   > "Các nghiên cứu hiện nay về lan tỏa hầu như chỉ sử dụng một thang đo đơn lẻ đại diện cho FDI, có thể dẫn đến hiện tượng thổi phồng hay đánh giá thấp tác động lan tỏa từ FDI. Do đó, nghiên cứu này sử dụng hai thang đo hiện diện của FDI (bao gồm tỷ trọng lao động và tỷ trọng tài sản của doanh nghiệp FDI trong ngành) có thể giúp so sánh và đánh giá toàn diện hơn về tác động lan tỏa." [KT-020]

3. **Mở bằng Nghịch lý giữa Mục tiêu Chính sách và Thực thi / Tranh luận Lý thuyết Chưa ngã ngũ:**
   > "Tính đến năm 2015, cả nước có 12,3 triệu lao động thuộc Bảo hiểm xã hội Việt Nam quản lý, chiếm khoảng 23% lực lượng lao động, tốc độ khoảng 7,7%/năm so với 10 năm trước (Castel & Pick, 2018). Đây là mức tăng đáng kể so với 10 năm trước nhưng vẫn còn cách xa so với mục tiêu phủ sóng 50% lực lượng lao động vào năm 2020 của Chính phủ đưa ra trong Nghị quyết 15-NQ/TW đề ra vào năm 2012." [KT-096]
   > "Trong khi đó, các nghiên cứu thực nghiệm cũng đưa ra những kết luận trái chiều về mối quan hệ này. Có thể phân chia thành 3 nhóm nghiên cứu thực nghiệm về mối quan hệ giữa FDI và bất bình đẳng tiền lương bao gồm FDI làm giảm bất bình đẳng tiền lương ở các nước sở tại (Jensen & Rosas, 2007; Bhandari, 2007; Mugeni, 2015); FDI làm sâu sắc thêm bất bình đẳng tiền lương (Reuveny & Li, 2003; Choi, 2006; Jaumotte & cộng sự, 2013; Gopinath & Chen, 2003; Te Velde & Morrissey, 2004; Bogliaccini & Egan, 2017) và FDI có tác động phi tuyến lên bất bình đẳng tiền lương (Aghion & Howitt, 1998; Figini & Gorg, 1999; Taylor & Driffield, 2005)." [KT-092]

4. **Mở bằng Khởi nguồn Lịch sử – Tư tưởng hoặc Mốc Pháp lý có Căn cứ:**
   > "Vào năm 1973, trong tác phẩm Xã hội hậu công nghiệp đang tới (The Coming of Postindustrial Society), Daniel Bell [1] đã dự đoán về một sự trật tự xã hội mới được dẫn dắt bởi công nghệ thông tin, làm thay đổi đáng kể cách thức diễn ra các mối tương tác giữa kinh tế và xã hội..." [KT-035]
   > "Chính phủ (1993) đã ban hành Nghị định số 64/NĐ-CP ngày 27/9/1993 quy định về việc giao đất nông nghiệp cho hộ gia đình, cá nhân sử dụng ổn định lâu dài vào mục đích sản xuất nông nghiệp [1]. Tuy nhiên, thực tế việc chia ruộng đất cho hộ dân - thực hiện theo phương châm công bằng xã hội, ruộng tốt, xấu, vị trí xa, gần… được chia đều tính trên nhân khẩu nông nghiệp đã dẫn đến tình trạng ruộng đất bị phân tán, manh mún,…" [KT-024]

Đáng chú ý, các bài định lượng chuẩn mực thường khép phần Mở bài bằng một **câu/đoạn tự giới hạn phạm vi (scope refusal)** hoặc **lộ trình bài viết (roadmap)**:
> "Bài nghiên cứu này không tham vọng mô tả toàn diện rủi ro tài khóa cùng với nguyên nhân của chúng, mà chỉ nghiên cứu một nội dung hẹp là chênh lệch giữa số ngân sách thực tế so với dự toán với mục tiêu nghiên cứu là xác định quan hệ dài hạn giữa biến động thu ngân sách thực tế so với dự toán và biến động chi ngân sách thực tế so với dự toán." [KT-125]

### 1C. Phân tầng tiêu mục có chức năng tư duy

Kiểm đếm trên toàn bộ **2.368 đề mục đánh số** trong 160 bài báo (trung bình **11,9 đề mục/bài**, trung vị **10,0**) cho thấy sự phân công chức năng rõ rệt giữa hai cấp tiêu mục:
- **Tiêu mục cấp 1 (Functional IMRaD — 615 đề mục, 26,0%):** Định vị chức năng khoa học chuẩn mực (*1. Giới thiệu*, *2. Tổng quan nghiên cứu*, *3. Phương pháp nghiên cứu*, *4. Kết quả nghiên cứu và thảo luận*, *5. Kết luận và hàm ý chính sách*).
- **Tiêu mục cấp 2 & cấp 3 (Thematic / Claim-Driven — 1.753 đề mục, 74,0%):** Dẫn dắt trực tiếp trục tranh luận, biến số chủ chốt hoặc luận điểm kinh tế. Ví dụ xuất sắc trong ngữ liệu:
  - Phân tách trục lý thuyết tranh luận: *2.1. Quan điểm cho rằng CSTT mở rộng làm tăng RRHT* vs. *2.2. Quan điểm cho rằng CSTT thắt chặt làm tăng RRHT* (`KT-152`); *2.1. FDI có mối quan hệ phi tuyến với bất bình đẳng tiền lương* / *2.2. FDI có tác động làm tăng bất bình đẳng tiền lương* / *2.3. FDI có tác động làm giảm bất bình đẳng tiền lương* (`KT-092`).
  - Phân tách trục biến thể chế & kiểm định độ bền: *4.2.2. Vai trò của chất lượng dịch vụ công (hiệu quả của chính phủ)* / *4.2.3. Vai trò của kiểm soát tham nhũng* / *4.3.1. Thay đổi thước đo chất lượng thể chế* / *4.3.2. Thay đổi phương pháp ước lượng, SGMM* (`KT-061`).

### 1D. Kiến trúc Kết bài vượt lên tóm tắt lặp lại

Các bài báo xuất sắc trong ngữ liệu không bao giờ khép lại bằng một đoạn hô khẩu hiệu chung chung, mà triển khai theo **cấu trúc 3 bước**: *(i) Đúc kết phát hiện lõi kèm điều kiện kiểm định tính vững → (ii) Chốt nhóm hàm ý chính sách phân theo chủ thể thực thi cụ thể → (iii) Thẳng thắn chỉ ra hạn chế dữ liệu/mô hình và đặt câu hỏi mở cho nghiên cứu kế tiếp*.
- **Bước (ii) Chốt quan điểm kiến tạo chính sách vượt lên tóm tắt (`KT-006`, `KT-030`):**
  > "Già hóa dân số cần được nhận thức như là một xu hướng tự nhiên, và cũng là thành quả của phát triển kinh tế - xã hội nhằm đưa ra những giải pháp thích ứng phù hợp. Trong đó, một số giải pháp sắp tới cần tập trung trước hết vào việc đảm bảo thu nhập cho người già để họ có cuộc sống ổn định; đồng thời thiết kế khung chính sách toàn diện về kinh tế - xã hội và tăng cường phổ biến tri thức để tạo sự đồng thuận xã hội về già hóa dân số tại Việt Nam." [KT-006]
- **Bước (iii) Tự giới hạn khoa học & đặt câu hỏi mở (`KT-152`, `KT-028`, `KT-061`, `KT-097`):**
  > "Nghiên cứu này có một số hạn chế: Thứ nhất, nghiên cứu này nghiên cứu về tác động của CSTT đối với RRHT, trong khi đi kèm với CSTT, chính phủ thực hiện một loạt chính sách tài khóa trong từng giai đoạn của nền kinh tế. Các nghiên cứu trong tương lai có thể kết hợp tác động của CSTT và chính sách tài khóa đối với RRHT của các TCTC tại Việt Nam..." [KT-152]
  > "Các nghiên cứu tiếp theo về chủ đề này có thể mở rộng phạm vi dữ liệu hoặc sử dụng các phương pháp ước lượng khác có tính đến yếu tố nội sinh trong mô hình bảng động để khắc phục những nhược điểm của mô hình SGMM với mẫu N nhỏ và T lớn." [KT-061]

---

## Tầng 2 (Trọng tâm Đặc biệt): Kiến trúc Lập luận, Cầu Chứng minh (Warrant) & Tu từ Học thuật

### 2A. Cầu chứng minh (Warrant) từ kết quả thực chứng sang thảo luận nguyên nhân & hàm ý chính sách không nhảy cóc

Đây là **trục phân định đẳng cấp quan trọng nhất** giữa bài báo kinh tế – chính sách xuất sắc với bài viết rập khuôn hoặc bài AI. Đo lường toàn ngữ liệu (`N = 160`, `956.327` tiếng) ghi nhận mật độ thực nghiệm của các cơ chế bắc cầu lập luận Toulmin như sau:

| Chỉ báo Cầu Chứng minh (Warrant & Qualifier) | Số bài (DF) | Tỷ lệ bài (DF%) | Tổng lần (TF) | Mật độ (/10.000 tiếng) | Chức năng lập luận |
|---|---:|---:|---:|---:|---|
| **Điều kiện hóa phạm vi (`dieu_kien_hoa_qualifier`)** | 150 | **93,8%** | 672 | **7,03** | Khóa biên độ hiệu lực (*trong điều kiện, chỉ khi, phụ thuộc vào, với mức ý nghĩa*) |
| **Gắn mức ý nghĩa thống kê nội tuyến (`stat_sig_inline`)** | 69 | **43,1%** | 496 | **5,19** | Neo Grounds định lượng (*mức ý nghĩa 1%/5%, p < 0,05, có/không có ý nghĩa thống kê*) |
| **Chuỗi cơ chế truyền dẫn (`causal_mechanism_chain`)** | 54 | **33,8%** | 223 | **2,33** | Bắc cầu Warrant (*kênh truyền dẫn, tác động gián tiếp, biến trung gian, hiệu ứng lan tỏa/lấn át*) |
| **Khóa suy luận chuyển lớp (`dieu_nay_cho_thay_ham_y`)** | 52 | **32,5%** | 126 | **1,32** | Dịch kết quả số sang mệnh đề kinh tế (*điều này cho thấy/hàm ý/chứng tỏ/phản ánh*) |
| **Đối chiếu xác chứng/tương phản (`tuong_dong_ket_qua_truoc`)** | 38 | **23,8%** | 87 | **0,91** | Tạo Backing liên văn bản (*kết quả này phù hợp/tương đồng/trái ngược với...*) |
| **Lý giải cơ chế nhân quả (`ly_giai_nguyen_nhan`)** | 47 | **29,4%** | 66 | **0,69** | Mở Warrant giải thích *tại sao* (*điều này có thể được lý giải, nguyên nhân là do*) |
| **Tự thú nhận giới hạn (`limitation_caveat`)** | 44 | **27,5%** | 61 | **0,64** | Xác lập Rebuttal/Qualifier (*hạn chế của nghiên cứu, nghiên cứu vẫn còn...*) |
| **Neo hàm ý vào kết quả (`tu_ket_qua_sang_chinh_sach`)** | 42 | **26,2%** | 56 | **0,59** | Cấm nhảy cóc sang chính sách (*từ kết quả ước lượng, dựa trên kết quả nghiên cứu*) |

**Phát hiện chẩn đoán cực kỳ quan trọng về "lỗ hổng nhảy cóc chính sách":** Trên tổng số **774 đoạn thuộc phần Kết luận & Hàm ý chính sách** của 160 bài, chỉ có **23,0%** đoạn nêu rõ mối neo ngược về kết quả ước lượng/phân tích cụ thể, và chỉ **32,9%** gọi đích danh chủ thể thể chế thực thi (*Chính phủ, Ngân hàng Nhà nước, Bộ Tài chính, UBND, NHTM, doanh nghiệp*). Điều này chứng tỏ ngay cả trong tạp chí bình duyệt, năng lực **giữ chặt cầu Warrant từ hệ số ước lượng → cơ chế kinh tế → chính sách gắn chủ thể** là dấu hiệu nhận diện nhóm **top 20% công trình mẫu mực nhất**.

Qua giải phẫu các bài đỉnh cao (`KT-020`, `KT-061`, `KT-092`, `KT-096`, `KT-097`, `KT-108`, `KT-125`, `KT-139`, `KT-152`), **cơ chế bắc cầu 4 mắt xích không nhảy cóc** vận hành chặt chẽ như sau:

- **Mắt xích 1 (Grounds — Kết quả ước lượng/kiểm định) → Mắt xích 2 (Economic Translation — Ý nghĩa kinh tế) → Mắt xích 3 (Mechanism Warrant — Cơ chế lý giải tại sao) → Mắt xích 4 (Qualified Policy Claim — Hàm ý có chủ thể & điều kiện biên):**
  1. *Minh họa cầu Warrant từ hệ số tương tác sang hàm ý kiểm soát tham nhũng (`KT-061`):*
     > "Mức nợ tăng lên hạn chế phạm vi đầu tư công vì buộc cắt giảm chi tiêu vốn. Việc cắt giảm chi tiêu vốn như vậy có xu hướng tác động tiêu cực đến nền kinh tế. Mặt khác, việc thiết lập các biện pháp kiểm soát tham nhũng sẽ giải phóng nguồn lực cho đầu tư sản xuất và nâng cao hiệu quả đầu tư công. Hơn nữa, bằng cách giảm thời gian và chi phí chính của hoạt động kinh doanh, các biện pháp như vậy cũng có thể thu hút đầu tư tư nhân từ cả các nguồn trong và ngoài nước. Do đó, các biện pháp kiểm soát tham nhũng sẽ làm giảm tác động tiêu cực của nợ đối với tăng trưởng, như được chỉ ra bởi hệ số của biến tương tác, phù hợp với phát hiện của Kim & cộng sự (2017)." [KT-061]
  2. *Minh họa cầu Warrant trực tiếp từ biến hồi quy sang từng hàm ý chính sách (`KT-020`):*
     > "Thứ nhất, kết quả từ mô hình kinh tế lượng cho thấy khu vực doanh nghiệp tư nhân có khả năng tốt hơn trong việc hấp thụ lan tỏa xuất khẩu từ FDI, do vậy cần tích cực thúc đẩy liên kết giữa khối doanh nghiệp này với khối doanh nghiệp FDI. Các bộ ngành liên quan cần tích cực tổ chức các diễn đàn, hội chợ về xuất khẩu, khuyến khích sự tham gia của hai nhóm doanh nghiệp. Tăng cường các hỗ trợ về tiếp cận nguồn vốn vay đối với các doanh nghiệp tư nhân vì đây là một trong những rào cản chính hiện nay." [KT-020]
     > "Thứ ba, nghiên cứu cũng cho thấy doanh nghiệp trong nước ở khu vực phía Bắc và miền Trung được hưởng lợi nhiều hơn từ lan tỏa xuất khẩu của FDI để gia nhập thị trường xuất khẩu. Vì thế, các chính sách nhằm tăng cường thu hút hút FDI vào khu vực phía Bắc và miền Trung có thể giúp khuếch đại lan tỏa xuất khẩu." [KT-020]
  3. *Minh họa cầu Warrant từ hàm phản ứng xung (IRF) sang khuyến nghị khung chi tiêu trung hạn (`KT-125`):*
     > "Kết quả định lượng với mẫu thu, chi ngân sách Nhà nước giai đoạn 2003-2020 cho thấy, biến động tăng thu ngân sách sẽ phát ra tín hiệu kích thích tăng chi ngân sách ở hai năm sau đó liền kề. Điều này càng củng cố tính khoa học của chính sách xây dựng kế hoạch tài chính – ngân sách Nhà nước 3 năm và nhất là khung chi trung hạn (Medium-Term Expenditure Framework, MTEF) cấp quốc gia tại Việt Nam." [KT-125]

**Đặc sản của học giả Việt tinh hoa — 3 cơ chế lập luận bảo vệ tính trung thực nhận thức (Warrant Discipline):**
1. **Rào chắn chống suy diễn quá đà (Epistemic Guardrail — chặn độc giả hiểu nhầm hệ quả của dấu hệ số):**
   > "Điều này không phải hàm ý rằng... FDI tốt hay không tốt cho tăng trưởng và giảm nghèo tại Việt Nam, mà nó hàm ý rằng hầu hết các lợi ích thu được từ FDI có lợi cho người lao động có trình độ." [KT-092]
   > "Còn bố trí thêm bao nhiêu phần trăm (%) chi ngân sách sẽ phụ thuộc vào nghiên cứu khác ngoài nghiên cứu này. Kết quả phân tích đồng liên kết và phản ứng xung không khẳng định rủi ro tác động đến thu ngân sách Nhà nước đồng thời cũng là rủi ro tác động đến chi ngân sách." [KT-125]
2. **Giải mã kết quả ngược chiều kỳ vọng (Counter-Intuitive Finding Warrant) bằng kinh tế học thể chế / thông tin bất đối xứng thay vì bỏ qua:**
   - Trong `KT-096`, khi BHYT và BHTN lại tác động *âm* lên năng suất lao động DNNVV (*"khác với kỳ vọng về giả thuyết và kết quả của các nghiên cứu trước đây"*), nhóm tác giả lập tức kích hoạt cơ chế **lựa chọn bất lợi (adverse selection)** và **thông tin bất đối xứng về cơ chế thụ hưởng**:
     > "Việc cung cấp các chính sách BHYT và BHTN cũng có thể là nguyên nhân làm cho doanh nghiệp thu hút những người lao động mà có sức khỏe không tốt hoặc trình độ chuyên môn thấp dễ mất việc làm nhằm đảm bảo cho họ sự an toàn trong công việc. Những người này có năng suất lao động thấp hơn những người lao động khác, và do đó, góp phần làm sụt giảm năng suất lao động của các doanh nghiệp cung cấp các chính sách này." [KT-096]
   - Trong `KT-108`, khi *hiệu quả chính quyền* và *quyền phát ngôn – trách nhiệm giải trình* lại tác động *âm* lên dòng vốn FDI vào Đông Nam Á, tác giả lý giải sắc bén bằng cơ chế **chi phí tuân thủ cao & sàng lọc chất lượng FDI**:
     > "Tuy nhiên, khi quyền phát ngôn của người dân và trách nhiệm giải trình của chính quyền được nâng lên, người dân ở quốc gia nhận đầu tư sẽ có nhiều cơ hội thể hiện quan điểm không chấp nhận dòng vốn FDI kém chất lượng và Chính phủ phải có trách nhiệm nâng cao chất lượng thu thú FDI, nên đã làm hạn chế các dòng vốn FDI truyền thống đầu tư vào khu vực Đông Nam Á." [KT-108]
3. **Giải mã bằng phê phán cấu tạo thước đo (Measurement-Critique Warrant):**
   > "Việc giải thích kết quả tác động âm của biến CPIA_Tinhminhbach tới tăng trưởng GDP khó khăn hơn rất nhiều khi biến này, như đã nói ở trên, bao gồm ba yếu tố thành phần với trọng số như nhau và được đánh giá theo điểm trung bình của ba yếu tố đó. Kết quả là tác động của biến này mang tính tương đối và chưa được tách bạch rõ ràng giữa các thành phần." [KT-139]

### 2B. Năm sơ đồ lập luận đặc trưng trong kinh tế học & chính sách công Việt Nam

1. **Sơ đồ Độ vênh / Nghịch lý (`arg_paradox_gap`: 27,5% bài, 80 lượt) — Đối lập chủ trương/chỉ số bề mặt với thực chất vận hành:**
   > "Các khoản thu ngân sách còn thiếu bền vững, việc đưa khoản thu từ dầu thô, thu từ bán nhà thuộc sở hữu Nhà nước và chuyển quyền sử dụng đất vào tính toán cán cân ngân sách chỉ làm giảm mức độ nghiêm trọng của tình trạng bội chi từ những con số báo cáo, nhưng về bản chất thì đây là việc bán tài sản quốc gia đi để chi tiêu." [KT-125]
   > "Theo quy định mức trích tối đa là 10% nên nhiều doanh nghiệp có thể trích 0% mà vẫn không vi phạm. Trong thời hạn 5 năm kể từ khi trích lập, nếu quỹ phát triển KH&CN không được sử dụng hoặc sử dụng không đúng mục đích thì doanh nghiệp phải nộp NSNN phần thuế thu nhập doanh nghiệp tính trên khoản thu nhập đã trích lập quỹ và phần lãi phát sinh từ số thuế thu nhập của doanh nghiệp đó. Lo ngại phải đứng trước nguy cơ bị truy thu thuế sau khi trích lập quỹ, các doanh nghiệp đã chọn giải pháp an toàn là không trích lập quỹ phát triển KH&CN." [KT-144]

2. **Sơ đồ Nhân – quả đa tầng (`arg_warrant_he_qua`: 75,0% bài, 372 lượt) — Tách biểu hiện bề mặt → động lực kinh tế trực tiếp → căn nguyên thể chế:**
   > "Các chỉ số CPIA trong nhóm D có mối quan hệ với tăng trưởng kinh tế một cách gián tiếp thông qua tác động đến các yếu tố quyết định tăng trưởng kinh tế." [KT-139]
   > "Nghiên cứu của Ngân hàng Thế giới và Bộ Kế hoạch và Đầu tư (2016) đã chỉ ra ba nguyên nhân cơ bản gây ra những hạn chế trong quản lý nhà nước ở Việt Nam như sau: (i) Tình trạng nhà nước can thiệp quá nhiều vào kinh tế; (ii) Tình trạng quyền lực nhà nước bị cát cứ, manh mún và thiếu cơ chế kiểm soát quyền lực hữu hiệu; và (iii) Sự hạn chế của tiếng nói cũng như sự tham gia của người dân trong hoạch định và phát triển thực thi chính sách [7]." [KT-131]

3. **Sơ đồ Đối chuẩn Quốc tế có Điều kiện hóa (`arg_intl_benchmark`: 26,2% bài, 72 lượt) — Phân tầng mẫu so sánh theo trình độ phát triển & thể chế:**
   Thay vì bê nguyên mô hình nước ngoài áp cho Việt Nam, bài chính sách xuất sắc chủ động biện minh tiêu chí chọn hai nhóm đối chuẩn (nhóm dẫn đầu để học mũi nhọn, nhóm tương đồng để rút lộ trình khả thi):
   > "Dưới đây, tác giả xin chọn lọc đại diện tiêu biểu tại Châu Á trong các nhóm: i) Các quốc gia đã phát triển, có thứ hạng chuyển đổi số cao (tuy có khác biệt về xuất phát điểm, về thể chế chính sách, nhưng cũng có những kinh nghiệm quý giá riêng, tùy theo lĩnh vực phù hợp, Việt Nam có thể học hỏi để đẩy nhanh quá trình chuyển đổi số); và ii) Các quốc gia có sự tương đồng về thứ hạng các chỉ số phát triển trong lĩnh vực công nghệ thông tin và truyền thông với Việt Nam." [KT-035]

4. **Sơ đồ Khu biệt Khái niệm & Định khung (`arg_conceptual_distinction`: 23,1% bài, 55 lượt) — Tách rạch ròi khái niệm hay bị đánh đồng:**
   > "Cần phải phân biệt giữa thuế suất theo luật và thuế suất thực tế. Thuế suất thực tế được tính bằng tỉ lệ giữa số thuế phải nộp và giá trị thị trường của tài sản. Thuế suất thực tế quyết định doanh thu thuế của chính phủ cũng như tính hiệu quả và tính công bằng của sắc thuế (Kelly & cộng sự, 2020)." [KT-068]
   > "Mở rộng cơ sở thuế (expanding the tax base) không đồng nghĩa với việc gia tăng thuế suất (increasing tax rate) trên mỗi cá thể mà là mở rộng phạm vi đánh thuế, mở rộng diện chịu thuế hay đối tượng chịu thuế song song với thu hẹp các chi phí được trừ hay các khoản miễn trừ nhằm phân bổ công bằng hơn nghĩa vụ thuế cho mọi tổ chức, cá nhân." [KT-125]
   > "Việc thay đổi từ quản lý nhà nước sang quản trị nhà nước không chỉ đơn thuần là sự thay đổi về thuật ngữ mà còn hàm chứa những bước tiến về tư duy trong lý thuyết quản lý công." [KT-131] *(nguyên văn có dấu ngoặc kép bao hai thuật ngữ; xem trích đoạn đầy đủ tại Tầng 3C mục 6)*.

5. **Sơ đồ Tương thích Thể chế – Quy luật Thị trường (Institutional Compatibility Argument):**
   > "Chúng ta không thể và cũng không nên đòi hỏi ngành ngân hàng phải thực hiện chế độ tín dụng dài hạn, lãi suất thấp cho hoạt động ĐMCN. Đòi hỏi như thế là không hiểu biết về bản chất của hoạt động ngân hàng trong nền kinh tế thị trường." [KT-144]

### 2C. Phản biện, nhượng bộ và đối thoại trái chiều (Concession & Rebuttal)

Dữ liệu toàn ngữ liệu cho thấy thanh ghi tạp chí kinh tế – chính sách sử dụng hệ thống tín hiệu nhượng bộ – phản biện rất điềm đạm, kỷ luật và chuẩn mực:
- **`tuy nhiên`**: **91,9% bài** (736 lượt, 7,70/10k tiếng) — tác tử xoay trục phản đề/ngoại lệ chủ lực.
- **`nhưng`**: **90,0% bài** (675 lượt, 7,06/10k) — xoay trục nội câu.
- **`mặc dù / dù rằng / tuy rằng`**: **65,6% bài** (229 lượt, 2,39/10k) — khung nhượng bộ hai vế (*Mặc dù... nhưng / tuy nhiên...*).
- **`ngược lại / trái lại`**: **45,0% bài** (141 lượt, 1,47/10k) — đối lập chiều tác động/nhóm mẫu.
- **`song`**: **16,2% bài** (55 lượt, 0,58/10k) — thanh ghi trang trọng, tinh tế, hay xuất hiện ở các học giả giàu bút lực (`KT-020`, `KT-046`, `KT-061`, `KT-144`).
- **`thế nhưng`**: **0,0% bài (0 lượt)** — hoàn toàn vắng bóng trong văn phong tạp chí kinh tế – chính sách (khác hẳn văn báo chí/tiểu luận!).

**Mô thức nhượng bộ có kiểm soát rồi thu hẹp/lật sắc bén:**
> "Việc đạt thứ hạng 55 trong bảng NLCT toàn cầu năm 2017 là một chỉ dấu đáng khích lệ cho nền kinh tế Việt Nam. Tuy nhiên, nếu xét riêng theo từng nhóm yếu tố thành phần cấu thành chỉ số NLCT tổng hợp thì Việt Nam chỉ đứng trên Campuchia và Lào trong số các nước kể ở trên." [KT-144]
> "Tuy nhiên, nếu chỉ kéo dài việc trợ cấp mà không có chính sách hỗ trợ khác thì sẽ gây khó khăn cho ngân sách, thậm chí kéo theo tình trạng lệ thuộc của một bộ phận người dân, dẫn đến tình trạng khuyến khích ngược." [KT-085]

---

## Tầng 3 (Trọng tâm Đặc biệt): Kiến trúc Đoạn văn & Giải phẫu Vi mô 10 Kiểu Đoạn Chức năng

### 3A. Phân bố thực nghiệm 5 mô hình tổ chức đoạn & dung lượng đoạn

Đo lường trên **7.924 đoạn chính văn** của 160 bài báo (độ dài trung bình **115,0 tiếng/đoạn**, trung vị **91,0 tiếng**, P25–P75: **47–155 tiếng**, P90: **232 tiếng**; số câu trung bình **2,9 câu/đoạn**, P75: **4 câu**, P90: **6 câu**) cho thấy hai quy luật lớn:

1. **Tỷ lệ 5 mô hình tổ chức đoạn trên 3.223 đoạn phân tích hoàn chỉnh (3–8 câu, ≥ 60 tiếng):**
   - **Diễn dịch (`70,6%`, 2.276 đoạn):** Xương sống tuyệt đối của văn xuôi kinh tế học thuật — câu đầu neo luận điểm/kết quả chính, các câu sau bung số liệu, bằng chứng, cơ chế.
   - **Tổng – Phân – Hợp (`12,7%`, 408 đoạn):** Tập trung dày đặc ở đoạn tổng quan phê bình tài liệu, đoạn thảo luận đối chiếu và đoạn đánh giá vĩ mô (mở khái quát → phân tích chứng cứ/so sánh → chốt bằng câu tiểu kết *Như vậy / Do đó / Tóm lại / Điều này cho thấy*).
   - **Móc xích tuyến tính (`12,4%`, 399 đoạn):** Đặc trưng của các đoạn giải thích **cơ chế truyền dẫn kinh tế** (A tăng → kéo theo B → dẫn tới C → hệ quả D).
   - **Song hành (`3,7%`, 118 đoạn):** Dùng cho phân loại học thuyết, nhóm tiêu chí hoặc các trụ cột chính sách ngang hàng (*Thứ nhất..., Thứ hai...*; *(i)..., (ii)...*).
   - **Quy nạp (`0,7%`, 22 đoạn):** Rất hiếm trong bài báo kinh tế – chính sách; chỉ xuất hiện khi tác giả xếp liên tiếp số liệu/trường hợp thực tế rồi mới khái quát quy luật ở câu cuối.

2. **Nhịp độ phân tầng độ dài đoạn (Tầng 3D):**
   - **Đoạn ngắn 1–2 câu (`54,6%`):** Giữ chức năng *định nghĩa biến/chỉ số*, *dẫn nhập bảng/hình*, *đoạn bản lề chuyển ý*, hoặc *câu chốt giả thuyết/khuyến nghị đanh gọn*.
   - **Đoạn phân tích chuẩn 3–5 câu (`33,2%`, 100–210 tiếng):** Đơn vị triển khai lập luận tiêu chuẩn.
   - **Đoạn chiều sâu 6+ câu (`12,2%`, 210–350 tiếng):** Dành riêng cho tổng hợp trường phái đa nguồn hoặc giải phẫu cơ chế kinh tế đa tầng.

### 3B & 3C. Giải phẫu vi mô 4 loại đoạn trụ cột + 6 loại đoạn chức năng (Đủ 10 kiểu đoạn)

#### 1. [TRỤ CỘT 1] Đoạn Tổng quan Phê bình Tài liệu (Critical Synthesis Literature Review)
- **Giải phẫu 4 nhịp vi mô (Move-by-Move):**
  1. *Câu 1 (Khung phân cụm theo trục tranh luận/kết quả):* Đặt nhãn nhóm nghiên cứu hoặc trường phái thay vì gọi tên từng tác giả rời rạc.
  2. *Câu 2–3 (Tích hợp nhiều nguồn theo cơ chế chung):* Gom nhóm trích dẫn song song `(A, năm; B, năm; C, năm)` kèm cơ chế giải thích cốt lõi.
  3. *Câu 4 (Cận cảnh 1–2 nghiên cứu tiêu biểu minh họa độ lệch bối cảnh/phương pháp):* Nêu mẫu nước/giai đoạn/mô hình đặc trưng.
  4. *Câu 5 (Đoạn xoay khoảng trống — Gap Pivot):* Chốt giới hạn chung hoặc lý do không thể khái quát trực tiếp sang Việt Nam (*Tuy nhiên... Hạn chế của... Do đó...*).
- **Ví dụ nguyên văn (Kiểu Tổng–Phân–Hợp phê bình tổng hợp, `KT-092`):**
  > "Khái quát lại, cho tới nay, đã có rất nhiều nghiên cứu về tác động của FDI lên bất bình đẳng tiền lương trên những bộ dữ liệu rộng lớn ở nhiều quốc gia hay trên một quốc gia duy nhất. Tuy nhiên, các kết luận không đồng nhất bởi vì FDI tác động lên các vùng, lãnh thổ theo các cơ chế và đặc điểm khác nhau. Sự khác biệt trong kết quả nghiên cứu tùy thuộc vào sự khác nhau trong khả năng hấp thụ vốn và chiến lược phát triển của mỗi quốc gia tiếp nhận vốn đầu tư nước ngoài. Việc lựa chọn biến đại diện của bất bình đẳng tiền lương được sử dụng, mô hình ước lượng và các biến phụ thuộc, các biến kiểm soát được đưa vào mô hình, kỹ thuật ước lượng được sử dụng khác nhau cũng ảnh hưởng đến kết quả nghiên cứu. Do đó mối quan hệ giữa FDI và bất bình đẳng tiền lương không thể được khái quát trên tất cả các quốc gia/khu vực và cần có nghiên cứu riêng về mối quan hệ này trong bối cảnh Việt Nam." [KT-092]

#### 2. [TRỤ CỘT 2] Đoạn Trình bày Kết quả Thực chứng / Định lượng (Empirical Results Presentation)
- **Giải phẫu 4 nhịp vi mô:**
  1. *Câu 1 (Neo bảng/mô hình + chiều tác động chính):* Chỉ rõ bảng/mô hình ước lượng và hướng tác động tổng quát.
  2. *Câu 2 (Trình bày tham số + kiểm định thống kê + mức ý nghĩa):* Đưa chính xác dấu, độ lớn hệ số, thống kê Wald/t/F và `p-value` (1%, 5%, 10%).
  3. *Câu 3 (Đối chiếu phân nhánh / mô hình song song):* Tách rõ biến nào có ý nghĩa, biến nào không có ý nghĩa để tránh đánh đồng.
  4. *Câu 4 (Dịch sang mệnh đề kinh tế rõ ràng — Hyper-New):* Diễn đạt lại kết quả bằng ngôn ngữ kinh tế tường minh.
- **Ví dụ nguyên văn (`KT-020`):**
  > "Kết quả ước lượng trong Mô hình 1 cho thấy sự tồn tại của tác động lan tỏa từ FDI đến quyết định tham gia xuất khẩu của doanh nghiệp trong nước. Ước lượng tham số fdie mang giá trị dương (1,776) và có ý nghĩa mức 1%; kết quả kiểm định Wald cho mức ý nghĩa đồng thời của biến đại diện fdie và các biến tương tác là 130,46 với mức ý nghĩa 1% (P-value = 0,000). Với Mô hình 2 về tỷ lệ xuất khẩu thì dù tham số ước lượng biến fdie mang giá trị âm (-0,403) và có ý nghĩa ở mức 5% nhưng kết quả kiểm định Wald cho mức ý nghĩa đồng thời của biến FDI và các biến tương tác là 13,26 (P-value = 0,103). Kết quả kiểm định này cho thấy sự hiện diện của các doanh nghiệp FDI có ảnh hưởng tích cực đến quyết định tham gia xuất khẩu của doanh nghiệp Việt Nam, giúp thúc đẩy khả năng tham gia thị trường xuất khẩu. Tuy nhiên, FDI không có ảnh hưởng đến quyết định tỷ lệ xuất khẩu của các doanh nghiệp trong nước." [KT-020]

#### 3. [TRỤ CỘT 3] Đoạn Thảo luận Cơ chế & Đối chiếu Liên văn bản (Discussion & Mechanism Explanation)
- **Giải phẫu 4 nhịp vi mô:**
  1. *Câu 1 (Khẳng định phát hiện + gắn mức ý nghĩa hoặc so sánh kỳ vọng):* Đánh dấu kết quả thuận hay nghịch với giả thuyết ban đầu.
  2. *Câu 2 (Đối chiếu đồng thuận/khác biệt với nghiên cứu quốc tế/trong nước):* Đặt phát hiện vào bản đồ tri thức hiện có.
  3. *Câu 3–4 (Giải phẫu cơ chế kinh tế/thể chế đặc thù Việt Nam — Móc xích):* Lý giải *vì sao* kết quả xảy ra thông qua hành vi chủ thể, cấu trúc chi phí hoặc đặc thù địa phương.
  4. *Câu 5 (Chốt ý nghĩa nhận thức / biến điều tiết mới phát hiện):* Rút ra bài học phân tích cao hơn.
- **Ví dụ nguyên văn (`KT-097`):**
  > "Như vậy, các làn sóng dịch đều làm gia tăng rủi ro trên thị trường chứng khoán, ngoại trừ làn sóng thứ ba." [KT-097] *(tiếp nối ngay trong cùng đoạn)*: "Lý do của việc gia tăng rủi ro không có ý nghĩa thống kê ở mức ý nghĩa 5% trong đợt dịch thứ ba có thể lý giải là do đợt phùng phát dịch thứ ba diễn ra chủ yếu ở Hải Dương (chiếm 80% tổng số ca bệnh tại Việt Nam trong đợt dịch này). Do đó, đợt dịch này ít ảnh hưởng đến biến động trên Sở Giao dịch Chứng khoán TP.HCM. Như vậy, có thể thấy địa điểm bùng phát số ca nhiễm cũng có thể là yếu tố điều tiết ảnh hưởng của đại dịch đển rủi ro trên sàn chứng khoán HOSE." [KT-097]

#### 4. [TRỤ CỘT 4] Đoạn Hàm ý Chính sách có Luận cứ (Grounded Policy Implication)
- **Giải phẫu 4 nhịp vi mô:**
  1. *Câu 1 (Móc neo trực tiếp vào phát hiện thực chứng + định hướng trục chính sách):* *"Thứ nhất, kết quả ước lượng chỉ ra... / Liên quan đến giải quyết cú sốc..."*
  2. *Câu 2 (Gọi đích danh chủ thể hành động & công cụ chính sách cụ thể):* Chỉ rõ Chính phủ / NHNN / Bộ Tài chính / chính quyền địa phương / doanh nghiệp cần làm gì.
  3. *Câu 3 (Cảnh báo điều kiện thực thi hoặc tác dụng phụ cần tránh):* Chống hô hào một chiều (*"Tuy nhiên, nếu chỉ... thì sẽ..."*).
  4. *Câu 4 (Chốt hiệu quả kỳ vọng có điều kiện hóa):* Nêu cơ chế tác động trở lại mục tiêu kinh tế – xã hội.
- **Ví dụ nguyên văn (`KT-068`):**
  > "Để hạn chế đầu cơ và đảm bảo công bằng, khi thiết kế chính sách thuế, nên chọn ngưỡng đánh thuế theo giá trị. Không đánh thuế với nhà đất có giá trị thấp sẽ ít tạo ra gánh nặng đối với người nghèo. Xem xét áp dụng mức thuế suất cao hơn đối với nhà thứ hai trở lên và nhà đất có thời gian giữa hai lần chuyển nhượng ngắn, ví dụ dưới 3 tháng. Bên cạnh đó, cần áp dụng thuế suất cao đối với nhà đất bỏ hoang hoặc hoặc nhà đất chậm đưa vào sử dụng để hạn chế lãng phí và nạn đầu cơ nhà đất." [KT-068]

#### 5–10. Sáu kiểu đoạn chức năng bổ trợ trong hệ thống 10 kiểu đoạn

| Kiểu đoạn chức năng | Công thức thực nghiệm rút từ ngữ liệu | Minh họa nguyên văn kiểm chứng |
|---|---|---|
| **(5) Đoạn đặt vấn đề / nghịch lý** | Khẳng định xu hướng/mục tiêu chung → Đối lập thực tế nghịch lý bằng dữ kiện định lượng → Xác lập câu hỏi nghiên cứu | "Trong suốt hơn 30 năm qua kể từ sau khi thi hành chính sách đổi mới vào năm 1986, khu vực kinh tế có vốn đầu tư nước ngoài đã không ngừng phát triển, trở thành một bộ phận cấu thành quan trọng của nền kinh tế Việt Nam. Tuy nhiên trên thực tế, FDI không phải lúc nào cũng tạo ra tác động tích cực đến nước nhận đầu tư. Một trong những tác động tiêu cực là các doanh nghiệp trong nước có thể bị lấn át trong nền kinh tế nội địa do không cạnh tranh được với các nhà đầu tư nước ngoài." [KT-028] |
| **(6) Đoạn định nghĩa & khu biệt khái niệm** | Trích nguồn định nghĩa chuẩn → Tách lớp nghĩa rộng/hẹp hoặc đối lập A vs. B (*Nếu A là... thì B là...*) → Chốt nội hàm tác giả sử dụng | "Nếu quản lý nhà nước được hiểu là sự quản lý của nhà nước đối với xã hội mà trong đó nhà nước đóng vai trò chủ thể quản lý, thì với thuật ngữ quản trị nhà nước, nhà nước xuất hiện với hai tư cách trong hoạt động quản trị: Nhà nước vừa là chủ thể quản trị xã hội, vừa là đối tượng được quản trị bởi công dân và các thiết chế xã hội khác." [KT-131] *(nguyên văn có ngoặc kép bao quanh hai thuật ngữ)*; đối chiếu thêm định nghĩa phân tách *startup* vs. *DN khởi nghiệp* trong `[KT-059]` và *nghĩa rộng/hẹp của xã hội số* trong `[KT-053]`: "Xét theo nghĩa rộng, là bao trùm lên mọi hoạt động của con người... Xét theo nghĩa hẹp, gồm công dân số và văn hóa số." [KT-053] |
| **(7) Đoạn phân tích nguyên nhân / cơ chế (Móc xích)** | Nêu biến động đầu vào (A) → Chuỗi truyền dẫn nhân quả (→ B → C) → Chốt kết quả vĩ mô (D) | "Lãi suất cao làm tăng khả năng ngân hàng cho vay gặp rủi ro tín dụng, nên cắt giảm số lượng các khoản vay, điều này làm cho nguồn cung tín dụng giảm. Vì vậy, ngay khi nhu cầu vay quá lớn, lãi suất cao hơn sẽ không thể cân bằng thị trường bởi vì tăng lãi suất sẽ chỉ làm giảm cung cho vay, dẫn đến sự suy giảm đáng kể trong hoạt động đầu tư và kinh tế." [KT-152] |
| **(8) Đoạn so sánh – đối chiếu** | Đặt tiêu chí so sánh (Khung đề) → Cặp dữ liệu tương phản (*Trong khi đó / Ngược lại*) → Rút nhận định về bản chất khác biệt | "So với các doanh nghiệp non trẻ vừa thành lập thì các doanh nghiệp thành lập lâu năm thường tạo dựng được một vị thế và thị phần trong nước vững chắc hơn, do đó có động lực cũng như tiềm lực mạnh hơn để thúc đẩy hoạt động thâm nhập, tìm kiếm thị trường xuất khẩu thông qua nhiều kênh khác nhau, bao gồm kênh lan tỏa từ FDI." [KT-020] |
| **(9) Đoạn phản biện – nhượng bộ** | Nhượng bộ điểm hợp lý (*Mặc dù... / Đương nhiên...*) → Xoay trục giới hạn bản chất (*Tuy nhiên / nhưng...*) → Khẳng định lập trường chặt chẽ | "Mặc dù ảnh hưởng tiêu cực của COVID-19 bao trùm lên toàn bộ nền kinh tế, vẫn có một số tập đoàn KTTN đã tận dụng được những cơ hội để thay đổi, phát triển theo xu hướng mới và vượt qua cơn khủng hoảng một cách ngoạn mục." [KT-003] |
| **(10) Đoạn bắc cầu chuyển ý & tiểu kết** | Đoạn ngắn 1–3 câu chốt kết quả/bước vừa xong bằng hồi chỉ (*Từ kết quả trên / Để làm rõ hơn...*) → Mở thẳng bước kiểm định/mục kế tiếp | "Để làm rõ mức độ tác động, nghiên cứu tiếp tục phân tích hàm phản ứng xung của các biến lỗ hổng sản lượng, lạm phát và CSTT đến RRHT trong 10 kỳ tiếp theo. Các phản ứng xung của RRHT đối với các biến được thể hiện trong Hình 2 (giai đoạn 2010–2012) và Hình 3 (giai đoạn 2013–2020)." [KT-152] |

---

## Tầng 4: Mạch lạc, Liên kết & Tiến triển Đề–Thuyết (Cohesion, Coherence & Information Flow)

### 4A. Tiến triển Đề–Thuyết kiểu Việt (Theme–Rheme Progression)

Đo lường trên **22.979 câu** trong 160 bài báo xác nhận cấu trúc thông tin tiếng Việt vận hành theo **hai động cơ song hành gần như cân bằng hoàn hảo**:
- **Tiến triển Đề móc xích tuyến tính (`Linear Rheme → Theme`):** **49,0%** cặp câu liền kề lấy phần thông tin mới (Thuyết) ở nửa sau câu $n$ làm xuất phát điểm (Đề) ở câu $n+1$.
- **Tiến triển Đề duy trì (`Constant Theme`):** **48,1%** cặp câu liền kề giữ nguyên chủ đề trung tâm để đào sâu đa chiều cùng một biến số hay đối tượng chính sách.
- **Khung đề định vị phạm vi (`Khung đề` — Cao Xuân Hạo):** Mở đầu **13,9%** tổng số đoạn chính văn và **19,4%** đoạn mở đầu bài. Top Khung đề tần suất cao nhất trên 7.735 đoạn gồm: *Đối với* (74 đoạn), *Dựa trên* (29), *Tại Việt Nam* (26), *Trong bối cảnh* (23), *Nhìn chung* (18), *Sau khi* (18), *Ở Việt Nam* (17), *Trong những năm* (14), *Trong thời gian* (13), *Theo kết quả* (12), *Trong giai đoạn* (9), *Từ kết quả* (9).

**Ví dụ nguyên văn cho Tiến triển Đề móc xích tuyến tính chuẩn mực (`KT-006`):**
> "Khi dân số càng trở nên già hơn theo thời gian, lãi suất sẽ có xu hướng giảm xuống. Sự suy giảm của lãi suất, xuất phát từ già hóa dân số, thậm chí có thể dẫn đến đình trệ kinh tế khi mà chỉ khi lãi suất thực bị âm mới có thể cân bằng tiết kiệm và đầu tư tại mức toàn dụng nhân công [12]." [KT-006]
*(Nhìn rõ mạch Đề–Thuyết: Thuyết câu 1: "lãi suất sẽ có xu hướng giảm xuống" → lập tức trở thành Đề câu 2: "Sự suy giảm của lãi suất, xuất phát từ già hóa dân số" → dẫn sang Thuyết mới: "thậm chí có thể dẫn đến đình trệ kinh tế").*

### 4B. Liên kết ngầm áp đảo Liên kết tường minh & Hệ thống Danh từ Bao quát Hồi chỉ (Shell Nouns)

Một trong những phát hiện định lượng mạnh mẽ nhất của nhánh Kinh tế – Chính sách là **tính tiết chế cực cao của liên từ tường minh**:
- **81,9%** câu không đứng đầu đoạn bắt đầu **KHÔNG có liên từ tường minh** — mạch chảy vẫn chặt chẽ nhờ chuỗi trường nghĩa từ vựng, tiến triển Đề–Thuyết và danh từ bao quát hồi chỉ. Chỉ **18,1%** câu nội đoạn dùng liên từ tường minh.
- Khi cần gom gói toàn bộ mệnh đề/bằng chứng trước đó làm chủ đề cho bước suy luận tiếp theo, học giả Việt dùng **Phép thế chỉ từ + Danh từ bao quát (Anaphoric Shell Encapsulation)** cực kỳ sắc sảo:

| Danh từ bao quát hồi chỉ (`Shell Noun`) | Số bài (DF) | Tỷ lệ bài (DF%) | Tổng lần (TF) | Mật độ (/10k tiếng) | Chức năng liên kết điển hình |
|---|---:|---:|---:|---:|---|
| **`điều này`** | 122 | **76,2%** | 508 | **5,31** | Đóng gói kết quả/hiện tượng vừa nêu để kéo sang ý nghĩa (*Điều này cho thấy/hàm ý/phản ánh...*) |
| **`kết quả này`** | 65 | **40,6%** | 146 | **1,53** | Đóng gói tham số ước lượng để đối chiếu tài liệu (*Kết quả này phù hợp/tương đồng với...*) |
| **`mô hình này`** | 32 | **20,0%** | 65 | **0,68** | Quy chiếu mô hình kinh tế lượng vừa giới thiệu để biện giải ưu/nhược điểm |
| **`điều đó`** | 36 | **22,5%** | 58 | **0,61** | Gom chuỗi phân tích dài để rút hệ quả (*Điều đó có nghĩa là...*) |
| **`chính sách này`** | 25 | **15,6%** | 57 | **0,60** | Neo trở lại công cụ chính sách vừa đề cập để phân tích hai mặt tác động |
| **`vấn đề này`** | 32 | **20,0%** | 51 | **0,53** | Thu gọn hiện tượng phức tạp thành chủ thể phân tích mới |
| **`giai đoạn này`** | 26 | **16,2%** | 45 | **0,47** | Khóa mốc thời kỳ lịch sử – kinh tế vừa phân kỳ |
| **`cách tiếp cận này`** | 16 | **10,0%** | 28 | **0,29** | Đánh giá ưu/nhược của phương pháp luận vừa trình bày |
| **`xu hướng này` / `quá trình này`** | 12–13 | **7,5–8,1%** | 17–18 | **0,18–0,19** | Duy trì mạch tiến trình dài hạn giữa hai đoạn liền kề |

### 4C. Cầu nối liên đoạn (Inter-Paragraph Bridging)

Trên toàn bộ 7.924 đoạn văn, **89,1% ranh giới liên đoạn có cầu nối mạch lạc** (lặp từ khóa/trường nghĩa hoặc hồi chỉ), trong khi **chỉ 3,7% đoạn văn mở đầu bằng liên từ tường minh**! Đáng kinh ngạc hơn, tổng cộng cả bốn từ nối mà văn AI lạm dụng dày đặc ở đầu đoạn chỉ chiếm **1,31%** tổng số đoạn trong ngữ liệu tiền-2023 thật:
- `Ngoài ra`: **0,69%** (53/7.735 đoạn)
- `Bên cạnh đó`: **0,49%** (38/7.735 đoạn)
- `Hơn nữa`: **0,12%** (9/7.735 đoạn)
- `Hơn thế nữa`: **0,01%** (1/7.735 đoạn)

**Ví dụ nguyên văn cầu nối liên đoạn tinh tế bằng hồi chỉ + đối chiếu (`KT-097`, `KT-098`, `KT-010`):**
- *Cuối đoạn A → Đầu đoạn B bằng `Điều này` + đồng thuận quốc tế (`KT-097`):*
  > "...các kết quả kinh doanh của doanh nghiệp có thể có những biến động khó dự đoán hơn, vì vậy, làm gia tăng rủi ro trong hoạt động kinh doanh của doanh nghiệp." [KT-097] → "Điều này cũng đã được khẳng định trong nghiên cứu của Zaremba và cộng sự (2021), trong đó kết quả nghiên cứu đã cung cấp bằng chứng cho thấy các quốc gia mà chính phủ áp dụng các biện pháp nghiêm khắc để hạn chế sự lây lan của COVID-19 sẽ có sự gia tăng độ biến động trên thị trường chứng khoán." [KT-097]
- *Cuối đoạn A → Đầu đoạn B bằng `Thực tế này` mở rộng chuỗi tác động (`KT-010`):*
  > "Thực tế này góp phần thêm vào tình trạng tắc nghẽn hàng hóa khi mà nhiều nhà nhập khẩu không nhận container tại các cảng gây tắc nghẽn cảng, đồng thời tình trạng thiếu nguyên vật liệu, thiết bị trung gian làm chậm chuỗi cung ứng trên diện rộng hơn." [KT-010]
- *Cuối đoạn A → Đầu đoạn B bằng `Kết quả này` đối chuẩn khu vực (`KT-098`):*
  > "Kết quả này tương tự kết quả của Thanh và cộng sự (2018) nghiên cứu ở 8 nước ASEAN giai đoạn 1986–2014." [KT-098]

---

## Tầng 5 (Trọng tâm Đặc biệt): Tổng hợp Liên văn bản, Phổ Động từ Dẫn nguồn & Nghệ thuật Dệt Dữ liệu 3 Nhịp

### 5A. Tổng hợp Tổng quan Tài liệu (Synthesis) vs. Điểm danh Từng Nguồn

Phân tích toàn bộ **1.245 đoạn thuộc mục Tổng quan & Cơ sở lý thuyết** và **3.839 trích dẫn tác giả–năm** trong 160 bài báo phát hiện ba đặc trưng cực kỳ quan trọng của học thuật kinh tế – chính sách Việt Nam:

1. **Khác biệt bản địa so với giáo trình tiếng Anh — Tỷ lệ Trích dẫn Lồng ghép (Integral) vs. Ngoài câu (Non-integral):**
   - Trong ngữ liệu kinh tế Việt tiền-2023 dùng chuẩn tác giả–năm, **trích dẫn lồng ghép (`Author (2020) cho rằng...`) chiếm tới 63,5% (2.438 lượt)**, còn **trích dẫn ngoài câu (`... (Author, 2020)`) chiếm 36,5% (1.401 lượt)** — gần như đảo ngược so với quy ước bài báo kinh tế Anh–Mỹ nơi non-integral áp đảo.
   - Tuy nhiên, khi đi sâu vào chất lượng lập luận, **sự khác biệt giữa bài tổng quan "điểm danh" và bài tổng quan "tổng hợp phê bình"** nằm chính ở năng lực **chuyển sang trích dẫn gom cụm đa nguồn trong cùng một câu/đoạn** (`35,3%` đoạn tổng quan có ≥2 nguồn, nhưng chỉ **`22,5%` đoạn đạt tổng hợp chủ đề đa nguồn ngay trong một câu** và chỉ **`13,6%` đoạn tạo được bước ngoặt chỉ ra khoảng trống/bất đồng**).

2. **Bốn trục tổ chức tổng hợp (Synthesis Axes) của các bài báo đỉnh cao:**
   - **Trục 1 — Phân cực theo chiều tác động / trường phái lý thuyết đối lập:** Gom toàn bộ tài liệu thành 2–3 phe lý thuyết – thực nghiệm (*Tác động tích cực* vs. *Tác động tiêu cực* vs. *Tác động phi tuyến*, `KT-061`, `KT-092`, `KT-124`, `KT-152`), hoặc phân 3 nhánh chủ đề (*phản ứng suất sinh lợi*, *ảnh hưởng truyền thông*, *tài sản trú ẩn an toàn*, `KT-097`).
     > "Theo Gherghina và cộng sự (2021), các nghiên cứu về ảnh hưởng của COVID-19 lên thị trường chứng khoán được chia thành ba nhóm chính:" [KT-097]
     > "Mặc dù các nghiên cứu thực nghiệm không ủng hộ một lý thuyết kinh tế duy nhất nào về nguồn gốc của các biến động kinh tế, nhưng có sự đồng thuận rằng cú sốc cung có ảnh hưởng vĩnh viễn đến thu nhập quốc dân về lâu dài; còn trong ngắn hạn thì cả cú sốc cung và cầu có tác động đáng kể đến nền kinh tế (Bjornland, 2009; Shapiro & Watson, 1988)." [KT-085]
   - **Trục 2 — Diễn tiến lịch đại tư tưởng (Diachronic Intellectual Evolution):** Tổng kết nửa thế kỷ tiến hóa lý thuyết kinh tế chỉ trong một đoạn cô đọng:
     > "Nghiên cứu về các yếu tố quyết định đến tăng trưởng đã trải qua sự phát triển trong hơn 50 năm. Trong những năm 1950-1960, các nghiên cứu tranh luận về việc hoạt động kinh tế trong dài hạn phụ thuộc vào nguồn vốn đầu tư và nâng cao tỷ lệ tiết kiệm thông qua một cú hích... Những năm 1980, các nghiên cứu bắt đầu nhấn mạnh đến tầm quan trọng của một môi trường chính sách kinh tế tốt [31], được đặc trưng bởi mức thuế giảm, tỷ giá hối đoái thích hợp và lạm phát thấp. Sau đó, vào những năm 1990, các nghiên cứu nhấn mạnh những chính sách này sẽ chỉ có những tác động hạn chế trong sự thiếu vắng các cải cách thể chế cơ bản." [KT-139] *(nguyên văn có dấu ngoặc kép cho "cú hích" và "cất cánh")*.
   - **Trục 3 — Phễu địa lý & trình độ phát triển (Global/Developed → Emerging/ASEAN → Vietnam Gap):**
     > "Tuy nhiên, có thể dễ dàng nhận thấy các nghiên cứu này chủ yếu được thực hiện tại các quốc gia phát triển như Mỹ, Anh, Nhật và một số nước phát triển khác, trong khi đó lại thiếu vắng nghiên cứu tại các nước đang phát triển." [KT-085]
     > "Tại Việt Nam, gần đây đã có một số nghiên cứu liên quan đến RRHT: Hạ Thị Thiều Dao và cộng sự (2019), Nguyen và cộng sự (2019), Vu và Tran (2019). Tuy nhiên, các nghiên cứu này tiếp cận RRHT đối với hệ thống ngân hàng hoặc với các doanh nghiệp niêm yết, nhưng chưa có nghiên cứu nào tiếp cận RRHT dưới góc độ RRHT của các TCTC..." [KT-152]
   - **Trục 4 — Phê bình chuỗi giới hạn phương pháp luận & thang đo (Methodological Gap Escalation):**
     > "Hạn chế của hai nghiên cứu là chỉ dừng lại ở việc kiểm định lan tỏa đến quyết định có tham gia xuất khẩu hay không của doanh nghiệp trong nước và chỉ sử dụng một thang đo đại diện cho FDI khiến kết quả nghiên cứu có thể bị thiên lệch." [KT-020] *(cắt ngoặc kép trong)*.
     > "Hạn chế của nghiên cứu này là cỡ mẫu khá nhỏ và chỉ sử dụng một thang đo đơn lẻ đại diện cho FDI." [KT-020]

### 5B. Phổ Động từ & Cấu trúc Dẫn nguồn theo Lập trường Nhận thức (Epistemic Reporting Verbs Spectrum)

Bảng phổ thực nghiệm dưới đây tổng hợp **34 động từ và cấu trúc dẫn nguồn/đối thoại học thuật** đo trực tiếp trên toàn bộ **956.327 tiếng** của 160 bài báo, phân thành **4 tầng lập trường nhận thức** để người viết lựa chọn chính xác sắc thái cam kết khoa học:

| Tầng Lập trường Nhận thức | Động từ / Cấu trúc dẫn nguồn | DF (bài) | DF% | TF (lượt) | Mật độ (/10k tiếng) | Ngữ cảnh dùng chuẩn trong tiếng Việt |
|---|---|---:|---:|---:|---:|---|
| **Tầng 1: Thực chứng / Phát hiện (Factive Empirical)** | **`cho thấy`** | 147 | **91,9%** | 1.349 | **14,11** | Động từ "vua" khi báo cáo kết quả mô hình, số liệu thống kê, bằng chứng thực nghiệm |
| | **`chỉ ra`** | 114 | **71,2%** | 362 | **3,79** | Xác định phát hiện cụ thể có chứng cứ (*kết quả kiểm định chỉ ra rằng...*) |
| | **`phản ánh`** | 82 | **51,2%** | 210 | **2,20** | Diễn giải ý nghĩa kinh tế ẩn sau chỉ số/biến đại diện |
| | **`phát hiện`** | 53 | **33,1%** | 122 | **1,28** | Nêu kết quả mới tìm thấy từ ước lượng (*SVAR phát hiện cú sốc cầu...*) |
| | **`tìm thấy`** | 43 | **26,9%** | 118 | **1,23** | Báo cáo sự tồn tại/không tồn tại của bằng chứng thực nghiệm (*không tìm thấy bằng chứng...*) |
| | **`ghi nhận`** | 42 | **26,2%** | 112 | **1,17** | Ghi nhận dữ kiện điều tra, báo cáo tổ chức quốc tế (*WB ghi nhận...*) |
| | **`chứng minh`** | 46 | **28,8%** | 96 | **1,00** | Khẳng định kết quả đã qua kiểm định chặt (mô hình cấu trúc/toán kinh tế) |
| | **`chứng tỏ`** | 22 | **13,8%** | 51 | **0,53** | Rút kết luận logic trực tiếp từ chỉ số/kiểm định (*VIF < 5 chứng tỏ không có đa cộng tuyến*) |
| | **`xác nhận` / `kiểm chứng`** | 18–23 | 11–14% | 30–38 | 0,31–0,40 | Xác thực lại giả thuyết hoặc kiểm định chéo bằng thước đo/mẫu khác |
| **Tầng 2: Trung tính / Mô tả (Neutral Attribution)** | **`đánh giá` / `phân tích`** | 142–144 | 89–90% | 1.073–1.197 | 11,22–12,52 | Mô tả hành động nghiên cứu của tác giả trước mà chưa phán xét đúng/sai |
| | **`cho rằng`** | 102 | **63,8%** | 412 | **4,31** | Động từ dẫn quan điểm trung tính phổ biến nhất (*A (năm) cho rằng...*) |
| | **`xem xét`** | 111 | **69,4%** | 362 | **3,79** | Tường thuật phạm vi biến số/mối quan hệ mà nghiên cứu trước tiếp cận |
| | **`đề xuất`** | 122 | **76,2%** | 413 | **4,32** | Dẫn mô hình, lý thuyết hoặc khuyến nghị do tác giả trước khởi xướng |
| | **`đề cập` / `mô tả` / `định nghĩa`** | 66–91 | 41–57% | 134–203 | 1,40–2,12 | Trích lược nội hàm khái niệm, khung phân loại hoặc phạm vi bàn luận |
| | **`hàm ý`** | 67 | **41,9%** | 159 | **1,66** | Chuyển nghĩa từ kết quả kỹ thuật sang thông điệp kinh tế – chính sách |
| | **`nhận định`** | 41 | **25,6%** | 62 | **0,65** | Dẫn phán đoán tổng hợp của chuyên gia hoặc tổ chức uy tín |
| **Tầng 3: Xác chứng / Tán đồng / Tăng cường (Endorsing & Boosting)** | **`phù hợp với`** | 130 | **81,2%** | 361 | **3,77** | Neo kết quả bản thân khớp với lý thuyết nền hoặc công trình đi trước |
| | **`khẳng định`** | 75 | **46,9%** | 164 | **1,71** | Tăng cường độ tin cậy của kết luận đã được kiểm định vững |
| | **`nhấn mạnh`** | 58 | **36,2%** | 120 | **1,25** | Làm nổi bật luận điểm cốt lõi từ văn kiện, học giả hoặc phát hiện chính |
| | **`thống nhất` / `ủng hộ` / `đồng thuận`** | 26–47 | 16–29% | 64–93 | 0,67–0,97 | Đánh dấu mức độ đồng thuận của cộng đồng học thuật hay việc kết quả ủng hộ giả thuyết |
| | **`tương đồng với`** | 30 | **18,8%** | 58 | **0,61** | Đối chiếu sự trùng khớp chiều tác động với nghiên cứu ở nước/giai đoạn khác |
| **Tầng 4: Lập luận / Giữ khoảng cách / Phản biện (Distancing & Contrasting)** | **`giả định`** | 31 | **19,4%** | 55 | **0,58** | Chỉ rõ điều kiện tiên đề của mô hình lý thuyết (tạo khoảng cách có thể kiểm định/phản biện) |
| | **`lập luận`** | 25 | **15,6%** | 47 | **0,49** | Trình bày chuỗi lý lẽ của một trường phái có thể đối thoại hoặc phản đề |
| | **`cho là`** | 21 | **13,1%** | 34 | **0,36** | Giữ khoảng cách nhẹ hơn `cho rằng` (*được cho là...*) |
| | **`khác với` / `trái ngược với` / `mâu thuẫn với`** | 5–26 | 3–16% | 6–32 | 0,06–0,33 | Đánh dấu trực diện sự phân kỳ kết quả hoặc đối lập trường phái |
| | **`quan niệm` / `cảnh báo`** | 8–12 | 5–7,5% | 14–16 | 0,15–0,17 | Dẫn cách hiểu có tính trường phái hoặc cảnh báo rủi ro vĩ mô |
| | *(Cảnh báo văn dịch)* **`gợi ý rằng`** | **6** | **3,8%** | **9** | **0,09** | **Cực hiếm trong ngữ liệu tiền-2023!** Người Việt ưu tiên **`cho thấy` (14,11)** và **`hàm ý` (1,66)** thay cho dịch sát *"suggests that"* |

**Minh họa nghệ thuật phối hợp đa tầng động từ dẫn nguồn trong cùng một đoạn tổng quan (`KT-085`, `KT-152`):**
> "Cụ thể, Brinca & cộng sự (2021) sử dụng mô hình cấu trúc tự hồi quy (SVAR) để chứng minh cú sốc cung và cầu lao động làm giảm số giờ làm việc và tiền lương thực tế của người lao động tại Mỹ trong ngắn hạn. Cũng dùng SVAR, Ezeaku & cộng sự (2021) phát hiện cú sốc cầu gây ra ảnh hưởng tiêu cực lên giá cả các mặt hàng nông nghiệp và sắt thép trên thị trường quốc tế. Trong khi Pichler & cộng sự (2021) chỉ ra rằng việc đóng và mở cửa nền kinh tế do ảnh hưởng của Covid-19 ảnh hưởng tiêu cực tới tổng thu nhập nội địa (GDP) nước Anh thông qua mô hình Đầu vào - Đầu ra (Input-Output model). Tương tự, bằng mô hình Môi trường tích cực - tiêu cực (Bad Environment - Good Environment model), Bekaert & cộng sự (2021) cho thấy cú sốc cung và cầu do đại dịch Covid 19 gây ra làm giảm tốc độ tăng trưởng kinh tế và gia tăng lạm phát tại Mỹ." [KT-085]
*(Quan sát: 4 câu liên tiếp xoay vòng 4 động từ thực chứng khác nhau — `chứng minh` → `phát hiện` → `chỉ ra rằng` → `cho thấy` — gắn chặt từng phát hiện với tên mô hình kinh tế lượng tương ứng!)*

### 5C. Nghệ thuật Dệt Dữ liệu Định lượng & Bảng biểu vào Văn xuôi 3 Nhịp (3-Beat Data-to-Prose Weaving)

Phân tích toàn bộ **2.533 đoạn Kết quả & Thảo luận** trong 160 bài báo cho thấy tỷ lệ hiện diện từng nhịp:
- **Nhịp 1 — Đọc số liệu / hệ số / mức ý nghĩa thống kê:** có mặt ở **36,7%** đoạn kết quả.
- **Nhịp 2 — Đối chiếu giả thuyết / nghiên cứu tiền nhiệm / mốc so sánh:** có mặt ở **20,7%** đoạn kết quả.
- **Nhịp 3 — Lý giải cơ chế kinh tế / bối cảnh thể chế Việt Nam:** có mặt ở **16,3%** đoạn kết quả.
- **Chuẩn Vàng Tích hợp Cả 3 Nhịp trong một đoạn hoàn chỉnh (`Full 3-Beat Integrated`):** chỉ đạt ở **3,0%** tổng số đoạn kết quả (~76 đoạn tinh hoa trên toàn ngữ liệu)! Đây chính là kỹ thuật **phân biệt tuyệt đối giữa việc "chép lại bảng hồi quy thành chữ" và nghệ thuật bình giải dữ liệu học thuật đỉnh cao**.

**Giải phẫu 3 ví dụ nguyên văn đạt chuẩn 3 Nhịp hoàn chỉnh:**

1. **Dệt hệ số hồi quy GLS (Tác động nợ công ASEAN, `KT-124`):**
   - *Nhịp 1 (Đọc tham số + ý nghĩa):* "Tác động của hai biến tốc độ gia tăng chi tiêu của Chính phủ cho tiêu dùng (PbCEg) và tốc độ gia tăng chi tiêu dùng của cá nhân (PCEg) đối với tăng trưởng kinh tế là tích cực với hệ số hồi quy trong mô hình lần lượt là 0,043 và 0,376 với mức ý nghĩa 1%." [KT-124]
   - *Nhịp 2 (Dịch nghĩa kinh tế + đối chiếu tài liệu):* "Điều này có ý nghĩa sự gia tăng chi tiêu của Chính phủ chi cho tiêu dùng và sự gia tăng chi tiêu dùng của cá nhân, hộ gia đình sẽ thúc đẩy phát triển kinh tế. Kết quả này tương đồng với kết quả nghiên cứu của Freeman và Webber (2009), Syafri và cộng sự (2018)." [KT-124]
   - *Nhịp 3 (Lý giải cơ chế truyền dẫn):* "Khi Chính phủ gia tăng chi tiêu cho hàng hóa và dịch vụ công sẽ tác động tích cực đến nền kinh tế, Freeman và Webber (2009) cho rằng, việc Chính phủ đầu tư cho giáo dục, nâng cao trình độ của người dân, chăm sóc sức khỏe, đầu tư cho y tế sẽ góp phần vào tăng năng suất lao động, từ đó góp phần thúc đẩy tăng trưởng kinh tế." [KT-124]

2. **Dệt hàm phản ứng xung VAR-IRF (Chính sách tiền tệ & Rủi ro hệ thống, `KT-152`):**
   > "Giai đoạn 2010–2012: Khi có cú sốc tăng lãi suất CSTT, phản ứng tức thời của RRHT là dương sau cú sốc, nghĩa là lãi suất CSTT tăng lên một độ lệch chuẩn, RRHT sẽ tăng 33,6%, nhưng sẽ giảm liên tục ở các kỳ tiếp theo, tác động giảm mạnh nhất ở kỳ thứ 2 sau cú sốc (RRHT giảm 38,2%); từ kỳ thứ 3, xu hướng giảm dần về 0, có nghĩa là CSTT thắt chặt bằng việc tăng lãi suất làm tăng RRHT, tuy nhiên, sau đó giúp hạn chế RRHT của hệ thống tài chính, kết quả này phù hợp với hầu hết các kết quả của các nghiên cứu trước đây (Sabri và cộng sự, 2019; Zhang và cộng sự, 2020…)." [KT-152]

3. **Dệt số liệu vĩ mô mô tả kèm điểm chuẩn lịch sử & tương quan so sánh (Thương mại & Dân số, `KT-006`, `KT-016`):**
   - Nguyên tắc bất di bất dịch trong bài hay: **không bao giờ ném một con số trơ trụi**, mà luôn **ghép đôi với tỷ lệ so sánh, tốc độ biến động qua hai mốc, hoặc vị trí tương đối so với nhóm chuẩn**:
   > "Việt Nam có thể chỉ có khoảng 17-22 năm để dân số trở nên già, trong khi Thụy Điển mất tới 85 năm, Nhật Bản có 26 năm và Thái Lan có 22 năm [21]." [KT-006]
   > "Năm 2020, tuy chịu nhiều ảnh hưởng tiêu cực của COVID-19, tổng kim ngạch xuất nhập khẩu giữa hai nước vẫn đạt khoảng 5,637 tỷ USD (giảm xấp xỉ 14,8%). Trong đó, xuất khẩu đạt 4,95 tỷ USD và nhập khẩu đạt 687 triệu USD, lần lượt giảm 14% và gần 20% so với năm 2019. Như vậy, mặc dù năm 2020, thương mại toàn cầu bị ảnh hưởng nặng nề bởi COVID-19, nhưng thặng dư thương mại của hai nước vẫn đạt khoảng 4,21 tỷ USD (Hình 1)." [KT-016]

### 5D. Trích dẫn văn bản pháp quy, trích dẫn nguyên văn và chú thích chân trang

- **Tính liên văn bản pháp lý – chính sách đậm đặc:** **143/160 bài (89,4%)** dẫn chiếu trực tiếp văn bản pháp luật/chính sách (*Luật, Nghị quyết, Nghị định, Quyết định, Thông tư* — 1.136 lượt, 11,88/10k tiếng). Ngay cả các bài kinh tế lượng thuần túy (`KT-096` dẫn *Khoản 4 Điều 3 Luật Bảo hiểm xã hội 2014* để biện minh lý do **không thể hồi quy đồng thời** BHXH, BHYT, BHTN vì đa cộng tuyến thể chế!) cũng sử dụng văn bản luật làm cơ sở thiết kế mô hình kinh tế lượng.
- **Trích dẫn nguyên văn (`“...”`):** Xuất hiện ở **95/160 bài (59,4%, 580 lượt)**, chủ yếu để trích định nghĩa kinh điển quốc tế, điều khoản luật/nghị quyết, hoặc khái niệm định khung có chủ đích, lồng mượt vào cú pháp câu Việt qua *theo đó*, *đã xác định*, *khẳng định*:
  > "Vì đặc điểm chính sách phúc lợi ở Việt Nam được thực hiện theo quy định tại Khoản 4 Điều 3 Luật Bảo hiểm xã hội năm 2014 2. Trong đó, Chính phủ yêu cầu tất cả các doanh nghiệp thuộc khu vực chính thức bắt buộc phải thực hiện đối với người lao động của mình ba chính sách gồm: (1) Bảo hiểm xã hội (BHXH), (2) bảo hiểm y tế (BHYT), và (3) bảo hiểm thất nghiệp (BHTN)." [KT-096]
- **Chú thích chân trang (Footnotes as secondary voice):** Trong ngữ liệu kinh tế – chính sách (đặc biệt `VNU-EAB`, `JED-NEU`, `JABES-UEH`), chú thích chân trang thực hiện 3 chức năng kỹ thuật tinh gọn giúp giữ mạch chính văn không bị đứt gãy: *(i) giải thích quy ước phân loại dữ liệu/ngưỡng tính toán* (`KT-061` chú thích 1: *"Cách tiếp cận liên quan đến việc lấy đạo hàm của phương trình tăng trưởng đối với nợ và đặt nó bằng 0"*); *(ii) định nghĩa thuật ngữ kỹ thuật phụ hoặc nhóm nước* (`KT-097`: giải thích *G8*, *Wavelet*); *(iii) ghi rõ nguồn truy cập cơ sở dữ liệu thứ cấp và văn bản luật* (`KT-096`, `KT-152`, `KT-158`).

---

## Tầng 6: Siêu diễn ngôn, Lập trường & Ma trận Thanh ghi (Metadiscourse, Stance & Register)

### 6A. Siêu diễn ngôn dẫn đường (Interactive Metadiscourse)

- **Dấu hiệu giải thích / thu hẹp mã nghĩa (`meta_code_gloss`: 80,0% bài, 373 lượt, 3,90/10k):** Dùng dày đặc `tức là`, `nghĩa là`, `nói cách khác`, `hay nói cách khác`, `chẳng hạn`, `hiểu theo nghĩa` để dịch các khái niệm/tham số kinh tế sang nghĩa vận hành trong sáng.
  > "Nói ngắn gọn, biến động thu ngân sách và biến động chi ngân sách có quan hệ với nhau trong dài hạn, chứ không độc lập nhau." [KT-125]
- **Dấu hiệu đánh dấu khung lập luận (`frame markers`):** Hệ đánh số **`Thứ nhất, Thứ hai, Thứ ba`** áp đảo (**67,5% bài**, 492 lượt, 5,14/10k), gấp **6 lần** hệ **`Một là, Hai là, Ba là`** (**20,6% bài**, 81 lượt, 0,85/10k — hệ này thiên về bài lý luận chính sách/quản trị công như `KT-131`).
- **Quy chiếu nội bộ (`meta_endophoric`: 32,5% bài, 85 lượt):** Dùng vừa đủ (`như đã phân tích`, `ở phần trên`, `dưới đây`, `sau đây`), cộng thêm đoạn lộ trình cuối Mở bài ở bài định lượng:
  > "Ngoài phần giới thiệu đã chỉ rõ bối cảnh và tổng quan nghiên cứu, Phần 2 mô tả phương pháp tiếp cận; Phần 3 trình bày các kết quả nghiên cứu; Phần cuối cùng trình bày một số hàm ý chính sách và kết luận." [KT-085]

### 6B. Thang độ lập trường: Rào đón (Hedges) vs. Khẳng định (Boosters)

Ngữ liệu tiền-2023 cho thấy sự cân bằng kinh điển giữa **thận trọng khoa học** và **độ sắc khẳng định** (tỷ lệ Hedges tổng hợp / Boosters xấp xỉ **2,2 : 1**):
- **Rào đón (`Hedges`):** `có thể` đạt độ phủ gần tuyệt đối (**98,8% bài**, 1.836 lượt, **19,20/10k tiếng**); các rào đón mềm (`dường như`, `có lẽ`, `phần nào`, `tương đối`, `bước đầu`, `ít nhiều`, `nhất định`, `chừng mực`, `cơ bản`) xuất hiện ở **89,4% bài** (645 lượt, **6,74/10k**); `có thể thấy` đạt **35,6% bài** (1,23/10k), còn `có thể nói` chỉ **15,0% bài** (0,33/10k).
- **Khẳng định (`Boosters`):** `rõ ràng`, `thực sự`, `hết sức`, `tất yếu`, `hiển nhiên`, `chắc chắn`, `đặc biệt là`, `cốt lõi`, `quyết định` xuất hiện ở **97,5% bài** (1.196 lượt, **12,51/10k**). Điểm tinh tế của học giả Việt là **chỉ dùng booster sau khi đã có kiểm định vững hoặc dữ liệu áp đảo**, còn khi giải thích nguyên nhân chưa quan sát trực tiếp thì lập tức hạ thang sang rào đón (*"Điều này có thể được lý giải..."*, *"Điều này có thể xuất phát từ..."*).

### 6C. Ngôi tự xưng & Chiến lược tương tác người đọc

Khác biệt cực lớn với báo chí tri thức và tiểu luận, văn phong tạp chí kinh tế – chính sách **ưu tiên tuyệt đối tính phi nhân xưng / ngôi thứ ba khách quan**:
- **`bài viết / nghiên cứu này / bài nghiên cứu`:** **88,1% bài** (687 lượt, **7,18/10k**)
- **`tác giả / nhóm tác giả`:** **69,4% bài** (699 lượt, **7,31/10k**)
- **`chúng ta`:** **22,5% bài** (95 lượt, 0,99/10k — chủ yếu dùng trong phần dẫn phương trình toán kinh tế *"ta có / chúng ta có"* hoặc bài bình luận chính sách)
- **`nước ta`:** **21,9% bài** (76 lượt, 0,79/10k — thiên về bài chính sách công)
- **`chúng tôi`:** **18,1% bài** (134 lượt, 1,40/10k)
- **`người viết`:** **0,0% bài (0 lượt!)** — hoàn toàn không dùng trong tạp chí kinh tế – chính sách.
- **Câu hỏi tu từ / dẫn dắt tương tác:** Chỉ **0,6 câu hỏi / 100 câu**; chủ yếu dùng làm **câu hỏi nghiên cứu** ở Mở bài (`KT-020`, `KT-085`, `KT-125`, `KT-152`) hoặc **câu hỏi phản tư cuối phần Hạn chế** (`KT-152`), rất hiếm dùng làm câu hỏi tu từ báo chí trừ một số bài chính sách mang sắc thái phản biện mạnh (`KT-144`: *"Hãy thử tưởng tượng sẽ là như thế nào nếu cách đây gần 30 năm..."*).

### 6D. Ma trận Dịch chuyển Thanh ghi Nội ngành: Định lượng Thực chứng vs. Chính sách – Định tính

So sánh trực tiếp **85 bài kinh tế lượng thực chứng** với **75 bài chính sách công – thể chế – định tính** trong cùng tập ngữ liệu cho thấy **hai cực thanh ghi khác biệt sắc nét về mặt thống kê**:

| Chỉ số phong cách (đo trên 160 bài) | Nhánh Định lượng Thực chứng (85 bài) | Nhánh Chính sách – Định tính (75 bài) | Tỷ lệ chênh lệch & Hàm ý biên tập |
|---|---:|---:|---|
| **Độ dài câu trung bình (tiếng)** | **38,17** | **43,07** | Câu định lượng ngắn, gãy gọn hơn **~5 tiếng** so với câu nghị luận thể chế |
| **Mật độ `cho thấy` (/10k tiếng)** | **20,07** | **8,21** | Định lượng cao gấp **2,44×** (động từ báo cáo bằng chứng ước lượng) |
| **Mật độ `tác giả / nghiên cứu này / bài viết` (/10k)** | **20,10** | **6,67** | Định lượng cao gấp **3,01×** (quy chiếu quy trình mô hình – kiểm định chặt) |
| **Mật độ trích dẫn học thuật (/10k)** | **77,09** | **33,77** | Định lượng cao gấp **2,28×** (đối chiếu biến số, mô hình & kết quả quốc tế) |
| **Mật độ `chúng ta / nước ta` (/10k)** | **1,15** | **2,54** | Chính sách công cao gấp **2,21×** (thanh ghi đồng hành quốc gia – cộng đồng) |
| **Mật độ `có thể` (/10k)** | **20,01** | **18,38** | Rào đón khoa học tương đồng ở cả hai nhánh |
| **Mật độ `tuy nhiên` (/10k)** | **8,05** | **7,11** | Cả hai nhánh đều giữ kỷ luật xoay trục phản đề mạnh |

---

## Tầng 7: Kiến trúc Câu, Cú pháp Tiếng Việt & Nhịp điệu Văn xuôi (Sentence Architecture, Syntax & Rhythm)

### 7A. Kiến trúc câu đa vế & Phân tầng dấu câu

Trên **22.979 câu** toàn ngữ liệu, mật độ dấu câu trên 100 câu phản ánh rõ nhịp thở học thuật tiếng Việt chuẩn mực:
- **Dấu phẩy (`,`):** **194,9 / 100 câu** (~2 dấu phẩy/câu) — phân tách Khung đề, vế nhượng bộ và liệt kê.
- **Dấu ngoặc đơn (`(`):** **50,3 / 100 câu** — chức năng kép rất đặc thù ngành kinh tế: *(a) trích dẫn học thuật*, *(b) đối chiếu thuật ngữ tiếng Anh chuyên ngành lần đầu xuất hiện*, *(c) chèn trực tiếp chỉ số/tỷ trọng/giá trị p-value* mà không làm gãy nhịp câu.
- **Dấu hai chấm (`:`):** **16,1 / 100 câu** — dẫn liệt kê có đánh số `(i), (ii), (iii)` hoặc diễn giải cụ thể sau mệnh đề khái quát.
- **Dấu chấm phẩy (`;`):** **15,6 / 100 câu** — tách các cụm liệt kê đa vế hoặc ghép hai vế tương phản đẳng lập trong câu dài trên 45 tiếng mà không bị "chạy câu".
- **Dấu gạch ngang dài em-dash (`—`):** **0,0 / 100 câu (gần như tuyệt đối không tồn tại!)** — học giả Việt dùng dấu gạch nối ngắn (`-` hoặc `–`, 3,3/100 câu) hoặc cặp ngoặc đơn `(...)`, **KHÔNG** dùng cặp em-dash kiểu văn AI dịch từ tiếng Anh!
- **Dấu chấm than (`!`):** **0,4 / 100 câu** (chỉ xuất hiện rải rác trong ký hiệu toán học hoặc lỗi OCR nhẹ; văn học thuật kinh tế **không dùng** dấu chấm than tu từ).

### 7B. Trọng tâm thông tin cuối câu (End-Focus) & Cấu trúc nhấn mạnh thuần Việt

Học giả Việt dồn thông tin đắt giá nhất vào vế Thuyết cuối câu thông qua 5 khuôn cú pháp thuần Việt có tần suất rất cao trong ngữ liệu:
- **`chính ... là ...`** (**80,6% bài**, 505 lượt, 5,28/10k)
- **`không chỉ ... mà còn ...`** (**38,8% bài**, 102 lượt, 1,07/10k)
- **`nói chung ... nói riêng ...`** (**38,1% bài**, 88 lượt, 0,92/10k)
- **`càng ... càng ...`** (**30,0% bài**, 86 lượt, 0,90/10k — cực đắt khi diễn đạt quan hệ đồng biến/nghịch biến kinh tế!)
- **`thay vì ...`** (**26,2% bài**, 60 lượt, 0,63/10k — cực đắt khi phản biện định hướng chính sách hoặc chỉ ra đổi mới phương pháp!)

> "Doanh nghiệp có quy mô lao động càng lớn, càng làm cho doanh nghiệp gánh chịu khoản chi phí cho việc cung cấp các chính sách phúc lợi càng lớn, do đó ảnh hưởng tiêu cực đến sự tác động của chính sách phúc lợi đến năng suất lao động của doanh nghiệp." [KT-096]
> "Cũng từ đó, nhóm dân số già cần được nhìn nhận như các chủ thể đóng góp quan trọng vào tiến trình phát triển kinh tế - xã hội, thay vì như các đối tượng hưởng trợ cấp của xã hội." [KT-006]

### 7C. Quản trị Danh hóa & Tránh Âu hóa Cú pháp (Nominalization & Anti-Translationese)

- **Ngưỡng danh hóa thực nghiệm chuẩn:** Trong văn kinh tế – chính sách học thuật (vốn cần trừu tượng hóa biến số và quá trình thể chế), danh hóa tồn tại ở ngưỡng ổn định: **`sự`** (`57,47 / 10k tiếng`), **`việc`** (`49,48 / 10k`), **`tính`** (`20,77 / 10k`), **`công tác`** (`2,78 / 10k`, tập trung ở bài chính sách công).
- **Ranh giới chống danh hóa cồng kềnh:** Danh hóa chồng tầng (*"việc thực hiện việc..."*, *"sự ... của sự ..."*) chỉ xuất hiện **5 lần trên gần 1 triệu tiếng (0,05 / 10k, 3,1% bài)** — chứng minh văn bản hay **tuyệt đối tránh danh hóa lồng ghép nhiều tầng**.
- **Ranh giới chống bị động Âu hóa:** Cấu trúc bị động dịch sát tiếng Anh **`được ... bởi ...`** (`2,99 / 10k`) và **`bị ... bởi ...`** (`1,31 / 10k`) được giữ ở mức tiết chế thấp; phần lớn câu kinh tế Việt ưu tiên chủ động hóa tác nhân (*"mô hình chỉ ra"*, *"biến FDI tác động"*, *"Chính phủ ban hành"*) hoặc lược bỏ tác nhân sau `được` (*"dữ liệu được thu thập từ WDI"*).

### 7D. Tiết tấu độ dài câu (Sentence Length Burstiness & Cadence)

Phân bố thực nghiệm độ dài câu trên **22.979 câu**:
- **Trung bình:** **39,6 tiếng** | **Trung vị:** **34 tiếng** | **Độ lệch chuẩn:** **24,8 tiếng** | **Hệ số biến thiên (`CV`):** **0,62** (dao động nhịp rất sống động, khác hẳn nhịp đều tăm tắp 28–38 tiếng của văn AI!).
- **Phân tầng độ dài (Buckets):**
  - Câu rất ngắn (`≤ 15 tiếng`): **8,3%**
  - Câu ngắn–vừa (`16–30 tiếng`): **32,3%**
  - Câu chuẩn phân tích (`31–50 tiếng`): **36,9%**
  - Câu dài đa vế (`51–75 tiếng`): **15,7%**
  - Câu rất dài (`> 75 tiếng`, thường chứa liệt kê hoặc giải thích đa biến): **6,8%**
- **Kỹ thuật luân phiên câu dài phân tích → câu ngắn chốt đanh (`short-after-long cadence`):** Sau các câu dài `≥ 40 tiếng`, có **11,1%** chuyển thẳng sang câu chốt rất ngắn `≤ 18 tiếng` để tạo điểm nhấn tư duy sắc lạnh!
  > "Ở nước ta, thuế trực thu chiếm 8,11 % GDP năm 2010, giảm xuống 5,72% năm 2016 và còn 4,71% năm 2020 (Nguyễn Minh Phong, 2021). Tỷ lệ này ở các nước công nghiệp là 22% (Auriol & Warlters, 2005). Thuế gián thu ở cả hai nhóm nước đều vào khoảng 10% GDP, riêng Việt Nam từ dao động xấp xỉ 16,3%. Mấu chốt của sự khác biệt nằm ở thuế trực thu." [KT-125]
  > "Ngoài ra, theo số liệu về tỷ lệ nghèo đa chiều năm 2018, vùng TDMNBB có tỷ lệ nghèo đạt 18,4%, cao nhất so với các vùng khác, và cao gấp 3 lần so với mức trung bình cả nước (6,8%). Tóm lại, vùng TDMNBB vẫn đang là vùng nghèo nhất của cả nước." [KT-030]

---

## Tầng 8: Tầng Từ vựng, Kết hợp từ & Chẩn đoán Chống giọng AI / Văn dịch (Lexis, Collocations & Anti-AI Calibration)

### 8A. Bộ Kết hợp từ Chuẩn mực Ngành Kinh tế – Chính sách (Empirical Collocation Bank)

Rút trực tiếp từ tần suất xuất hiện trên 160 bài báo (956.327 tiếng):

| Miền chuyên môn | Kết hợp từ chuẩn mực thực nghiệm (DF% / mật độ /10k tiếng) |
|---|---|
| **Kinh tế lượng & Kiểm định** | `tác động tích cực` (33,8% / 2,41), `có ý nghĩa thống kê` (31,9% / 2,20), `mức ý nghĩa` (28,8% / 1,64), `tác động tiêu cực` (25,0% / 1,54), `mô hình hồi quy` (24,4% / 1,46), `đa cộng tuyến` (18,8% / 0,92), `tự tương quan` (18,1% / 0,72), `dữ liệu bảng` (16,9% / 0,83), `biến kiểm soát` (16,9% / 0,92), `không có ý nghĩa thống kê` (15,0% / 0,45), `phương pháp ước lượng` (13,8% / 0,68), `tác động ngược chiều` (12,5% / 0,64), `tác động cùng chiều` (12,5% / 0,52), `bằng chứng thực nghiệm` (11,9% / 0,37), `phương sai thay đổi` (10,6% / 0,51), `quan hệ nhân quả` (7,5% / 0,54), `đồng liên kết` (5,0% / 0,42) |
| **Vĩ mô – Tài khóa – Tiền tệ** | `chính sách tài khóa`, `kỷ luật tài khóa`, `dư địa tài khóa`, `khoảng trống tài khóa`, `rủi ro tài khóa`, `thâm hụt ngân sách`, `bội chi ngân sách`, `chính sách tiền tệ`, `rủi ro hệ thống`, `kênh truyền dẫn`, `kênh chấp nhận rủi ro`, `ổn định kinh tế vĩ mô`, `tỷ lệ lợi suất kinh tế tiềm năng`, `cú sốc cung - cầu`, `chính sách tài khóa nghịch chu kỳ` |
| **Thương mại – FDI – Năng suất** | `năng suất lao động` (19,4% / 1,61), `năng lực cạnh tranh` (19,4% / 0,48), `chuỗi giá trị` (13,1% / 2,05), `doanh nghiệp nhỏ và vừa` (9,4% / 1,00), `đầu tư trực tiếp nước ngoài` (8,8% / 0,36), `cơ cấu kinh tế` (8,8% / 0,28), `lợi thế so sánh` (1,9% / 0,27), `hiệu ứng lan tỏa`, `hiệu ứng lấn át`, `mất trắng xã hội`, `thông tin bất đối xứng`, `lựa chọn bất lợi` |
| **Chính sách công – Thể chế – Xã hội** | `chuyển đổi số` (16,9% / 7,04), `đổi mới sáng tạo` (15,6% / 2,11), `hàm ý chính sách` (19,4% / 0,65), `an sinh xã hội` (11,9% / 0,43), `vốn con người` (8,8% / 0,54), `trách nhiệm giải trình` (5,6% / 0,67), `vốn xã hội` (5,0% / 0,42), `hiệu quả quản trị` (3,1% / 0,50), `chất lượng thể chế` (2,5% / 0,28), `hành lang pháp lý`, `quản trị nhà nước tốt`, `cát cứ, manh mún quyền lực` |

### 8B. Ẩn dụ học thuật được kiểm soát (Controlled Scholarly Metaphors)

Khác hoàn toàn với ẩn dụ trang trí sáo rỗng kiểu AI (*"bức tranh toàn cảnh"*, *"kỷ nguyên mới"*, *"khai phá tiềm năng"* — đều **0,0%** trong 160 bài!), học giả kinh tế – chính sách Việt **chỉ dùng ẩn dụ khi nó mang chức năng định danh khái niệm phân tích và đi kèm ngay lời giải nghĩa hoặc giới hạn biên độ**:
- **Định nghĩa ngay sau ẩn dụ (`KT-006`):**
  > "...thậm chí còn tồn tại tỷ lệ 50% dân số cao tuổi đang rơi vào nhóm giữa mất tích, là nhóm không giàu, không nghèo và không được hưởng bất kỳ khoản hưu trí hay trợ cấp nào." [KT-006] *(nguyên văn đặt trong ngoặc kép)*.
- **Vạch ranh giới nơi ẩn dụ kết thúc (`KT-144`):**
  > "Về bản chất, họ mang ý thức của kẻ đánh bạc, nhưng điểm khác là họ phải xem xét khả năng thành công của những công nghệ mới sẽ được áp dụng. Đây là điểm khác biệt cơ bản giữa ĐTMH và đánh bạc và đây cũng chính là lý do để các quỹ ĐTMH chứng minh được lẽ tồn tại của mình trong kinh tế thị trường." [KT-144] *(nguyên văn đặt "kẻ đánh bạc" trong ngoặc kép)*.
- **Ẩn dụ kinh tế học chuẩn quốc tế được Việt hóa chuẩn xác:** *"sự kiện Thiên nga đen (Black Swan)"* (`KT-097`), *"chưa giàu đã già"* gắn định nghĩa ngưỡng 12.000 USD của WB (`KT-006`), *"bẫy thu nhập trung bình"* (`KT-006`, `KT-103`), *"tháp ngà"* trong R&D (`KT-033`), *"cú hích"* / *"cất cánh"* của Rostow (`KT-139`).

### 8C. Bộ Chỉ dấu Chẩn đoán Chống "Giọng AI / Văn dịch" ở 4 Cấp độ (Empirical Pre-2023 Baseline)

Bảng chuẩn đối chứng dưới đây chứng minh thực nghiệm trên **160 bài báo tiền-2023 (956.327 tiếng)** rằng các dấu vết "giọng AI" không chỉ nằm ở từ vựng mà phơi bày rõ ở cả **cấp đoạn, cấp lập luận và cấp cú pháp**:

| Cấp độ chẩn đoán | Dấu vết AI / Văn dịch cần chặn | Tần suất thực tế Tiền-2023 (N = 160) | Chuẩn thay thế đích thực từ ngữ liệu Việt |
|---|---|---:|---|
| **1. Cấp Từ vựng (Zero-Baseline Clichés)** | `"trong bối cảnh toàn cầu hóa hiện nay"` | **0 / 160 (0,0%)** | Mở trực tiếp vào chủ thể kinh tế, đối chuẩn số liệu hoặc mốc pháp lý (`KT-020`, `KT-068`) |
| | `"bức tranh toàn cảnh"`, `"khai phá tiềm năng"`, `"kỷ nguyên mới"`, `"mở ra hướng đi mới"`, `"điều này gợi ý rằng"`, `"điều quan trọng cần lưu ý"`, `"toàn diện, bền vững và hiệu quả"` | **0 / 160 (0,0%)** | Dùng `"điều này cho thấy / hàm ý"`, `"tổng quan thực nghiệm"`, `"khuyến nghị chính sách cụ thể"` |
| | `"một cách đáng kể"` (`0,02/10k`), `"lấp đầy khoảng trống"` (`0,04/10k`), `"đóng vai trò then chốt"` (`0,05/10k`), `"gợi ý rằng"` (`0,09/10k`), `"điều đáng chú ý là"` (`0,10/10k`) | **1,2% – 5,0% bài** | Dùng `"có tác động rõ rệt / ở mức ý nghĩa 1%"`, `"bổ sung bằng chứng thực nghiệm"`, `"cho thấy / hàm ý"` |
| **2. Cấp Đoạn & Liên kết (Paragraph Openers)** | Mở hàng loạt đoạn liên tiếp bằng `"Bên cạnh đó,"`, `"Ngoài ra,"`, `"Hơn nữa,"`, `"Hơn thế nữa,"` | Tổng 4 cụm chỉ **1,31%** tổng số đoạn (`101/7.735`)! | **81,9%** câu nội đoạn & **96,3%** đoạn mở KHÔNG dùng liên từ tường minh; chuyển sang **Khung đề** (`Đối với`, `Xét về`, `Tại Việt Nam`) và **Shell noun** (`Điều này`, `Kết quả này`) |
| **3. Cấp Lập luận (Warrant & Policy Leap)** | Nhảy cóc từ bảng hồi quy thẳng sang khẩu hiệu (*"Chính phủ cần hoàn thiện thể chế đồng bộ..."*) mà không dẫn biến số hay cơ chế | Top 20% bài chuẩn neo chặt `Grounds → Warrant → Policy` (`KT-020`, `KT-061`, `KT-096`, `KT-125`) | Bắt buộc giữ **3 Nhịp dệt dữ liệu** ở Phần 4 và **móc neo ngược biến số + gọi tên chủ thể** ở từng khuyến nghị Phần 5; bổ sung **Epistemic Guardrail** chặn suy diễn quá đà |
| **4. Cấp Cú pháp & Nhịp điệu (Syntax & Punctuation)** | Dùng dày đặc dấu gạch ngang dài **em-dash (`—`)**, câu dài đều tăm tắp thiếu biến thiên (`CV < 0,35`), hoặc dịch bị động `"được ... bởi ..."` liên tục, danh hóa chồng tầng | Em-dash **`0,0 / 100 câu`**; câu `CV = 0,62` (`short-after-long` `11,1%`); danh hóa kép **`0,05/10k`** | Dùng cặp ngoặc đơn `(...)`, dấu chấm phẩy `;` đúng nhịp; chủ động hóa chủ thể; luân phiên câu phân tích dài (`40–65 tiếng`) với câu chốt ngắn đanh (`≤ 18 tiếng`) |

---

## Phụ lục A: Tuyển tập Trích dẫn Nguyên văn Mẫu mực Bổ sung theo 8 Tầng (Trải đều đủ 7 Tạp chí)

Để bảo đảm độ phủ định tính công bằng trên cả 7 tạp chí bình duyệt (bổ sung đại diện từ `HUE-ED`, `CTU-ECON`, `JABES-UEH`, `JFM-UFM`, `VNU-EAB`, `VNU-PaM`, `JED-NEU`), bảng dưới đây lưu giữ 16 trích dẫn nguyên văn điển hình cho các kỹ thuật tinh túy ở từng tầng:

- **Tầng 1B — Mở bài nêu mục tiêu + khung định lượng cô đọng (`JFM-UFM`):**
  > "Nghiên cứu này nhằm phân tích sự đóng góp của năng suất các yếu tố tổng hợp (TFP) vào hiệu quả kỹ thuật đối với tăng trưởng của một số ngành hàng nông nghiệp chủ lực trên địa bàn tỉnh Đồng Tháp." [KT-121]
- **Tầng 1B — Mở bài đặt lợi thế so sánh giữa hai kênh huy động vốn (`JABES-UEH`):**
  > "Trái phiếu xanh là một nguồn tài trợ quan trọng của tín dụng xanh. So với vay nợ ngân hàng thì việc huy động vốn bằng hình thức phát hành trái phiếu có thể được ưa thích hơn do có nhiều bên tham gia vào thị trường chứng khoán." [KT-095]
- **Tầng 1D — Kết bài thẳng thắn giữ kỷ luật không vội đưa khuyến nghị khi dữ liệu còn giới hạn (`VNU-PaM`):**
  > "Những kết quả của nghiên cứu này còn hạn chế, do mới có điều kiện tập trung ở các định hướng chính sách của nhà nước và giới hạn thời gian nghiên cứu đến hết tháng 8/2021. Do những hạn chế này, trong bài viết này chúng tôi không đề xuất các khuyến nghị chính sách cụ thể mà đề xuất hướng nghiên cứu để có thể đề xuất những chính sách xã hội có tính định hướng..." [KT-049]
- **Tầng 1D — Kết bài liệt kê rạch ròi 2 giới hạn mẫu và phạm vi biến (`VNU-EAB`):**
  > "Những phân tích trên cũng cho thấy nghiên cứu còn một số hạn chế nhất định. Thứ nhất, dữ liệu còn bị hạn chế trong bối cảnh các DNNY trên HNX; do đó, kết quả nghiên cứu có thể chưa khái quát cho tất cả các DNNY trên thị trường chứng khoán Việt Nam." [KT-019]
- **Tầng 2A — Cầu Warrant từ thực trạng tiếp cận chính sách sang yêu cầu kiến tạo thể chế (`HUE-ED`):**
  > "Điều này đòi hỏi trong thời gian tới Chính phủ cũng như các địa phương phải xây dựng nhiều chương trình hỗ trợ doanh nghiệp, đặc biệt là doanh nghiệp nhỏ và vừa thực hiện chuyển đổi số, tạo cơ sở pháp lý thu hút các doanh nghiệp nền tảng số và các giải pháp hỗ trợ, thúc đẩy hoạt động chuyển đổi số trong doanh nghiệp..." [KT-104]
- **Tầng 2A — Giải mã kết quả không có ý nghĩa thống kê bằng đối chiếu đồng nhất vùng (`CTU-ECON`):**
  > "Kết quả này chưa tương đồng với kết quả nghiên cứu của Kok and Ersoy (2009), Mengistu and Adhikary (2011), Shah (2014). Quốc gia có cơ sở hạ tầng phát triển sẽ giúp giảm thiểu chi phí hoạt động cho các công ty đa quốc gia do đó các công ty có xu hướng đầu tư nhiều ở những quốc gia có cơ sở hạ tầng phát triển..." [KT-108]
- **Tầng 2C — Nhượng bộ đa số nghiên cứu rồi mở trục phản đề theo biến thành phần (`CTU-ECON`):**
  > "Mặc dù đa số các nghiên cứu thực nghiệm đều cho thấy hiệu quả quản trị nhà nước đều có tác động tích cực đến thu hút FDI. Tuy nhiên, bên cạnh một số yếu tố cấu thành nên hiệu quả quản trị nhà nước có tác động dương, vẫn có một số yếu tố tác động âm, hoặc không có tác động đến thu hút FDI." [KT-108]
- **Tầng 3C — Đoạn tiểu kết sau cụm tổng quan liên quốc gia (`VNU-PaM`):**
  > "Như vậy, qua các nghiên cứu đã có thể thấy lao động di cư xuyên biên giới, dù là di cư hợp pháp hay bất hợp pháp và nơi đến là quốc gia phát triển hay ít phát triển thì việc tiếp cận với hệ thống ASXH, nơi mà họ có đóng góp thường phải đối mặt với nhiều khó khăn trở ngại và chịu thua thiệt rất nhiều so với lao động của nước sở tại." [KT-046]
- **Tầng 4A — Khung đề định vị phương diện phân tích cực gọn (`VNU-EAB`):**
  > "Trên phương diện xuất khẩu, có thể nhận thấy tính bổ sung cao hơn giữa xuất khẩu của Việt Nam với nhập khẩu của các nước thu nhập cao trong RCEP như Nhật Bản, Australia và New Zealand." [KT-140]
- **Tầng 5A — Tổng hợp chéo nhiều khảo sát độc lập trong cùng đoạn để gia cố bằng chứng (`VNU-PaM`):**
  > "Khảo sát của World Bank và VCCI (2020) [10] cho thấy có 89% doanh nghiệp tư nhân và 92% doanh nghiệp FDI mới đi vào hoạt động dưới 3 năm chịu ảnh hưởng ở mức phần lớn hoặc hoàn toàn tiêu cực bởi đại dịch COVID-19. Tương tự như vậy, khảo sát của Trường Đại học Kinh tế Quốc dân cũng chỉ ra có 93,9% các doanh nghiệp được hỏi đánh giá đại dịch COVID-19 tác động tiêu cực tới hoạt động sản xuất, kinh doanh của họ [11]." [KT-049]
- **Tầng 5C — Dệt dữ liệu chuỗi thời gian 2 mốc đối sánh gấp bội (`VNU-EAB`):**
  > "Xuất khẩu sang các nước RCEP đã tăng 4,4 lần, từ 13,1 tỷ đôla năm 2004 lên 58,1 tỷ đôla năm 2013. Nhập khẩu từ các nước RCEP cũng tăng 4,7 lần, từ 20,4 tỷ đôla lên 95,3 tỷ đôla trong cùng thời kỳ. Năm 2013, khoảng 72,2% nhập khẩu của Việt Nam là từ các nước RCEP, tăng so với mức 63,9% năm 2004." [KT-140]
- **Tầng 5C — Dệt tỷ lệ thành công sáng chế gắn chẩn đoán nguyên nhân lãng phí R&D (`VNU-PaM`):**
  > "Nhìn vào số liệu thống kê cho thấy tỷ lệ thành công patent/đơn sáng chế đối với cá nhân/tổ chức Việt Nam là 16,17%, đối với cá nhân/tổ chức nước ngoài là 36,08%. Lý do từ chối cấp patent: phần lớn các sáng chế bị mất tính mới (sau đó là không đạt trình độ sáng tạo và khả năng áp dụng công nghiệp), như vậy nhà nghiên cứu đã bỏ phí trí tuệ, thời gian, tài chính… để lặp lại các nghiên cứu đã được công bố." [KT-034]
- **Tầng 6A — Khung biện minh ưu việt phương pháp mới so với cách tiếp cận truyền thống (`JABES-UEH`):**
  > "Không giống như các cách tiếp cận truyền thống, phương pháp QQR và kiểm định nhân quả Granger trên các phân vị được sử dụng để ước tính các phân vị của các biến độc lập ảnh hưởng đến các phân vị của biến phụ thuộc, cho phép mô tả đầy đủ về cấu trúc phụ thuộc tổng thể giữa tăng trưởng kinh tế và các biến kinh tế..." [KT-158]
- **Tầng 6B — Khẳng định có căn cứ bằng mô hình MGARCH (`JABES-UEH`):**
  > "Bài viết này đã tìm thấy một số đặc tính nổi trội của trái phiếu xanh trên khía cạnh mối quan hệ của nó với thị trường cổ phiếu toàn cầu. Với dữ liệu tỷ suất sinh lời của S&P Global 100 và S&P Green Bond Index trong giai đoạn 2012–2022, các mô hình MGARCH với cơ chế tương quan có điều kiện đã ước lượng những kết quả có ý nghĩa thống kê..." [KT-095]
- **Tầng 7B — Cú pháp đối xứng `Dù là... hay...` mở đoạn giàu nhịp điệu học thuật (`VNU-PaM`):**
  > "Dù là di cư quốc tế hay trong phạm vụ quốc gia thì mỗi người lao động đến vùng đất mới đều với hy vọng tìm kiếm và cải thiện sinh kế cho bản thân và gia đình, mà cụ thể là kiếm được việc làm có thu nhập cao hơn nơi mà họ ra đi, có cuộc sống ổn định, hòa nhập, an sinh được đảm bảo,…" [KT-046]
- **Tầng 2B — Phản biện định nghĩa phổ biến bằng phân tích bản chất khái niệm (`VNU-PaM`):**
  > "Chính vì vậy, chúng tôi nhận thấy cách tiếp cận phổ biến ở nước ta không phản ánh được vị trí và mối liên hệ giữa đào tạo và PTNNL, do vậy, có thể không còn phù hợp trong thời kỳ Cách mạng Công nghiệp 4.0 nữa." [KT-039]

---

## Phụ lục B: Bảng Kiểm kê Toàn bộ 160 Công trình Ngữ liệu Tiền-2023 (Source Inventory Table)

*(Toàn bộ 160 bài báo đều đã qua xác minh ngày công bố ≤ 2022 từ dữ liệu OJS và tiêu đề PDF, trích xuất sạch chính văn tiếng Việt vào thư mục `corpus_raw/kinh-te-chinh-sach/texts/KT-001.txt`..`KT-160.txt`.)*

| Mã | Năm | Tác giả | Nhan đề | Tạp chí | Phân nhánh | Tiếng |
|---|---:|---|---|---|---|---:|
| `KT-001` | 2022 | Nguyen Dac Thanh, Nguyen Thi Sam, Tran Thi Minh Phương, Nguyen Thi Cam Nhung, Chu Duc Chi | [Effects of an Inclusive Leadership Style on Team Performance: The Significance of Promoting Team Innovation Culture in Hanoi-based Software Outsourcing Firms](https://js.vnu.edu.vn/EAB/article/view/4717) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,169 |
| `KT-002` | 2022 | Nguyen Dang Minh, Nguyen Tien Thanh, Nguyen Thuy Dung, Nguyen Thi Thanh Thuy | [The “Open + Liquid + Flexible” Public Hospital Management Model Made in Vietnam: Lessons Learnt for Adapting to the COVID-19 Pandemic in Vietnam](https://js.vnu.edu.vn/EAB/article/view/4747) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,480 |
| `KT-003` | 2022 | Do Vu Phuong Anh, Do Minh Duc, To The Nguyen | [The State’s Role in Recovering and Developing the Private Sector in Vietnam in the COVID-19 Pandemic](https://js.vnu.edu.vn/EAB/article/view/4798) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 5,293 |
| `KT-004` | 2022 | Le Thi Thoan, Vo Thi Ngoc Thuy, Tran Thanh Long | [Impact of Competitive Strategy on Corporate Governance in Companies Listed on Vietnam’s Stock Market](https://js.vnu.edu.vn/EAB/article/view/4725) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `chinh-sach-cong-quan-tri` | 4,310 |
| `KT-005` | 2022 | Nguyen Van Chien | [The Impact of the COVID-19 Pandemic and the Cryptocurrency Price on the Stock Exchange Index – Evidence from Shanghai Stock Exchange](https://js.vnu.edu.vn/EAB/article/view/4649) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `tai-chinh-ngan-hang` | 4,494 |
| `KT-006` | 2022 | Ly Dai Hung | [The Aging Population in Vietnam: Trend and Policy](https://js.vnu.edu.vn/EAB/article/view/4501) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,998 |
| `KT-007` | 2022 | Do Huy Thuong, Nguyen Van Tam | [Investigating the Factors Influencing Hanoians’ Intention of Using Solar Energy Household Appliances](https://js.vnu.edu.vn/EAB/article/view/4683) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 5,225 |
| `KT-008` | 2022 | Tran Thi Nhung | [Impacts of the Covid-19 on Some Models of the Sharing Economy in Vietnam](https://js.vnu.edu.vn/EAB/article/view/4692) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 3,994 |
| `KT-009` | 2022 | Hoang Xuan Vinh, Nguyen Tung Linh | [Digital Ecosystem and Digital Transformation in the Vietnam Electricity Corporation](https://js.vnu.edu.vn/EAB/article/view/4741) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,587 |
| `KT-010` | 2022 | Pham Thu Phuong | [Disruption of the Global Supply Chain as a Result of the COVID-19 Pandemic, and the Response of Supply Chain Companies](https://js.vnu.edu.vn/EAB/article/view/4686) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,455 |
| `KT-011` | 2022 | Tran Thi Hong Lien | [Impacts of the National Innovation System on the Star-Up Ecosystem: The Case of the Southern Key Economic Region](https://js.vnu.edu.vn/EAB/article/view/4603) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,733 |
| `KT-012` | 2021 | Le Xuan Cu | [Information Value in Social Media: An Integrated Approach to Preventive Behaviors under COVID-19](https://js.vnu.edu.vn/EAB/article/view/4636) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,840 |
| `KT-013` | 2021 | Nguyen Anh Tuan, Tran Duc Hiep, Nguyen Thi Nguyet Hang, Nguyen Minh Ngoc, Pham Thi Lien | [Effects of Urbanization on Solid Waste Pollution in the Current Urban Suburbs of Ha Noi: The Case of Hoai Duc District](https://js.vnu.edu.vn/EAB/article/view/4570) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,373 |
| `KT-014` | 2021 | Nguyen Danh Nam, Uong Thi Ngoc Lan | [Factors Affecting the Quality of Fishery Public Services in Vietnam’s Coastal Areas and Islands](https://js.vnu.edu.vn/EAB/article/view/4531) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,801 |
| `KT-015` | 2021 | Do Vu Phuong Anh | [The Employer Brand in the Digital Transformation Context: Case Study at Tienphong Commercial Joint Stock Bank](https://js.vnu.edu.vn/EAB/article/view/4581) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `tai-chinh-ngan-hang` | 4,863 |
| `KT-016` | 2021 | Ha Van Hoi | [Opportunities and Challenges for Vietnam’s Merchandise Exporting Following Vietnam-UK Free Trade Agreement](https://js.vnu.edu.vn/EAB/article/view/4486) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `thuong-mai-fdi-hoi-nhap` | 6,036 |
| `KT-017` | 2021 | Pham Tien Dzung, Nguyen Dang Minh | [Vietnam Business Associations' Strategy in Supporting Member Businesses for Post-Covid-19 Development](https://js.vnu.edu.vn/EAB/article/view/4517) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,946 |
| `KT-018` | 2021 | Nguyen Thi Hai Ha | [The Perception of Determinants Affecting the Effectiveness of Internal Audits in Vietnam Commercial Banks](https://js.vnu.edu.vn/EAB/article/view/4587) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,701 |
| `KT-019` | 2021 | Vo Van Dut, Tran Que Anh | [Do Board Size and Board Members Matter to the Internationalization of Listed Firms on the Hanoi Stock Market?](https://js.vnu.edu.vn/EAB/article/view/4495) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `tai-chinh-ngan-hang` | 4,462 |
| `KT-020` | 2021 | Pham The Anh | [Foreign Direct Investment and Export Decisions of Vietnamese Enterprises](https://js.vnu.edu.vn/EAB/article/view/4471) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `thuong-mai-fdi-hoi-nhap` | 5,483 |
| `KT-021` | 2021 | Vu Thi Minh Hien, Hoang Van Hai, Tran Kim Loan | [Training for the Management of Vietnamese Enterprises in the Industrial Revolution 4.0](https://js.vnu.edu.vn/EAB/article/view/4435) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 3,142 |
| `KT-022` | 2021 | Nguyen Hung Cuong, Do Thi Dung, Do Khanh Duy, Do Thi Huong | [Orientation to Sustainable and Climate Adapted Agriculture with Advanced Technology in Industry 4.0 in Vietnam](https://js.vnu.edu.vn/EAB/article/view/4431) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `phat-trien-ben-vung-vung` | 4,407 |
| `KT-023` | 2021 | Nguyen Thi Vinh Ha | [Application of the Structure Equation Model: Impacts of Socio-economic Changes on Poverty Reduction in Vietnam's Ethnic Minority Region](https://js.vnu.edu.vn/EAB/article/view/4418) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-lao-dong-xa-hoi` | 4,874 |
| `KT-024` | 2021 | Hoang Thi Huong, Nguyen Thi Lan Huong | [Efficiency of Agricultural Production Land Use after the Land Consolidation in Cam Khe District, Phu Tho Provinc](https://js.vnu.edu.vn/EAB/article/view/4487) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 4,730 |
| `KT-025` | 2021 | Nguyen Huu Xuan, Nguyen An Thinh | [Regional Linkages of Agroforestry Production Value Chain (Case Study in Kon and Ba River Basin)](https://js.vnu.edu.vn/EAB/article/view/4421) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 6,841 |
| `KT-026` | 2020 | Pham Thu Thuy, Nguyen Dinh Tien, Nguyen Thuy Anh, Nguyen Van Anh, Dao Thi Linh Chi, Hoang Tuan Long | [Opportunities and Challenges for Innovative Financing Mechanisms for Climate Change Adaptation and Mitigation, 2021-2050](https://js.vnu.edu.vn/EAB/article/view/4447) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `phat-trien-ben-vung-vung` | 4,770 |
| `KT-027` | 2020 | Nguyen Van Hien, Tran Ngoc My Hoa, Doan Huong Mai | [The Importance of Developing Clean Agricultural Model for Sustainable Development in Hanoi Rural Area](https://js.vnu.edu.vn/EAB/article/view/4423) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `phat-trien-ben-vung-vung` | 4,079 |
| `KT-028` | 2020 | Nguyen Thi Thanh Mai, Do Quynh Anh | [FDI’s Crowding out Effect on the Exit of Domestic Firms in the Textile and Garment Industry](https://js.vnu.edu.vn/EAB/article/view/4433) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `thuong-mai-fdi-hoi-nhap` | 4,819 |
| `KT-029` | 2020 | Do Minh Hue, Tran Phuong Thao, Le Dinh Hai, Pham Thi Hue Quyen | [The Impact of the Vietnam Bank for Social Policy Loans on the Ability to Escape Poverty in Poor Households in Trang Bom District, Dong Nai Province](https://js.vnu.edu.vn/EAB/article/view/4441) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-lao-dong-xa-hoi` | 3,018 |
| `KT-030` | 2020 | Ly Dai Hung | [The Northen Midland and Mountainous Area with Sustainable Development in Vietnam](https://js.vnu.edu.vn/EAB/article/view/4434) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `phat-trien-ben-vung-vung` | 4,605 |
| `KT-031` | 2022 | Dao Thanh Truong, Tran Tien Anh, Nguyen Thanh Tuan | [The Current Situation of Digital Transformation's Impact on Workers' Employment Issues](https://js.vnu.edu.vn/PaM/article/view/4413) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,576 |
| `KT-032` | 2022 | Nguyen Manh Dung, Nguyen Sinh Hung, Do Thi Thu Ha | [Social Development Management in the Period of Vietnam's Digital Transformation - Some Theoretical Issues](https://js.vnu.edu.vn/PaM/article/view/4406) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 4,686 |
| `KT-033` | 2022 | Dang Thi Phuong Ha, Mai Thanh Dung, Hoang Thanh Huong | [Some Theoretical Issues on Building Strategic Development Orientations on Science, Technology and Innovation in Resources and Environment Sector of Vietnam](https://js.vnu.edu.vn/PaM/article/view/4401) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 8,077 |
| `KT-034` | 2022 | Tran Van Hai | [Applying Digital Competence Framework in Exploiting Information for Commercialisation of Intellectual Property Rights Purposes](https://js.vnu.edu.vn/PaM/article/view/4409) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,512 |
| `KT-035` | 2022 | Vu Thi Cam Thanh | [Developing Digital Government in Some Asian Countries and Lessons for Vietnam](https://js.vnu.edu.vn/PaM/article/view/4119) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 6,143 |
| `KT-036` | 2022 | Nguyen Manh Quan, Nguyen Thi Kim Chi, Pham Hoang Giang | [Sustainable Development under the Impacts of the Fourth Industrial Revolution and the Role of Corporate Culture Renovation](https://js.vnu.edu.vn/PaM/article/view/4412) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,971 |
| `KT-037` | 2022 | Nguyen Van Chieu, Hoang Thanh Lich, Nguyen Tich Nghi | [Policies for Promoting the Digital Transformation in Education in Ethnic Minority and Mountainous Areas](https://js.vnu.edu.vn/PaM/article/view/4408) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,483 |
| `KT-038` | 2022 | Le Tung Son | [Perspectives in Formulating Policies to Promote Lifelong Learning in the System of Cultural Institutions Towards Building A Learning Society to Meet the Requirements of Digital Transformation in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4405) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 8,188 |
| `KT-039` | 2022 | Nguyen Anh Thu, Bui Trang Huong | [Recommendations to Develop Lecturers’ Digital Competence Framework in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4407) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 6,992 |
| `KT-040` | 2022 | Tran Thi Bich Phuong, Vu Hai Trang | [The Impact of COVID-19 on the Lives and Jobs of Workers in Vietnam's Industrial Zones](https://js.vnu.edu.vn/PaM/article/view/4390) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,700 |
| `KT-041` | 2022 | Nguyen Trung Thang, Nguyen Thi Ngoc Anh, Tran Quy Trung, Dao Canh Tung | [Overview of Methods for Assessing Loss and Damage Associated with Climate Change](https://js.vnu.edu.vn/PaM/article/view/4378) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 9,372 |
| `KT-042` | 2022 | Ninh Khac Thanh Nam | [The Current Situation and Solutions to Improve the Management of Science and Technology Activities at Public Non-business Units under Vietnam Academy of Science and Technology](https://js.vnu.edu.vn/PaM/article/view/4397) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 3,405 |
| `KT-043` | 2022 | Tran Tien Anh | [Promoting Scientific Research Activities in Universities in Vietnam in the Fourth Industrial Revolution](https://js.vnu.edu.vn/PaM/article/view/4380) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,512 |
| `KT-044` | 2022 | Dang Thi Viet Duc | [Digital Economy Model in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4345) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 6,719 |
| `KT-045` | 2022 | Pham Hong Long, Ngo Viet Anh | [COVID-19: Context, Impact, Lessons Learned, Tourism Trends and Policy for Tourism-industry Recovery](https://js.vnu.edu.vn/PaM/article/view/4396) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 9,972 |
| `KT-046` | 2022 | Pham Van Quyet, Pham Van Hue | [Approaching to Social Security of Immigrant Workers Through Research in Vietnam and Other Countries](https://js.vnu.edu.vn/PaM/article/view/4382) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 7,913 |
| `KT-047` | 2022 | Nghiem Xuan Huy, Tran Thi Hoai, Bui Vu Anh, Ngo Tien Nhat, Phung Xuan Du, Dao Van Huy, Nguyen Thai Ba, Vu Van Tich, Nguyen Loc, Pham Thi Thanh Hai, Nguyen Thi Thu Ha | [Current Status and Policy Solutions to Promote the Integration of Science and Technology Activities with Training Activities at Universities in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4368) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 8,902 |
| `KT-048` | 2021 | Nguyen Thi Lan | [Proposed Solutions to Enhance Lecturers’s Adaptation to E-learning in the Context of COVID-19 Pandemic (A Case Study at the VNU University of Social Sciences and Humanities – Vietnam National University, Hanoi)](https://js.vnu.edu.vn/PaM/article/view/4352) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 6,040 |
| `KT-049` | 2021 | Dao Thanh Truong, Hoang Thu Huong, Nguyen Thi Kim Nhung | [An Overview of Social Policies to Cope with the COVID-19 Pandemic in the World and in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4367) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 7,551 |
| `KT-050` | 2022 | Dang Thi Thanh | [The Solution for Overcoming Conflicts in the Protection of Applied art works and Industrial designs](https://js.vnu.edu.vn/PaM/article/view/4309) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,876 |
| `KT-051` | 2021 | Le Thi Thanh Ngan | [Policies to Support Small and Medium Enterprises in Participating in International Trade: Experiences of Southeast Asian Countries and Lessons for Vietnam](https://js.vnu.edu.vn/PaM/article/view/4325) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 7,198 |
| `KT-052` | 2021 | Nguyen Thi Doan Trang | [Current Situation and Impact of the Pink Tax to Female Consumers - Some Policy Implications](https://js.vnu.edu.vn/PaM/article/view/4314) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 6,126 |
| `KT-053` | 2021 | Nguyen Huu Hoang | [Management of Vietnam’s Social Development in the Digital Social Context and Super Smart Society](https://js.vnu.edu.vn/PaM/article/view/4296) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 10,020 |
| `KT-054` | 2021 | Nguyen Thi Thuy Hang | [Enhancing Capacity of Teachers of Foreign Languages in Public Higher Education Institutions through E-learning](https://js.vnu.edu.vn/PaM/article/view/4339) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 4,324 |
| `KT-055` | 2021 | Dang Thi Anh Tuyet, Nguyen Trung Hieu | [Trends in Population Aging and Social Policy for Elderly People in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4304) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,676 |
| `KT-056` | 2021 | Luu Thi Tuyet | [Land Policies and Law for Indigenous Ethnic Minorities in Philippines and Cambodia: Situation and Recommendation for Viet Nam](https://js.vnu.edu.vn/PaM/article/view/4329) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,780 |
| `KT-057` | 2021 | Tran Minh Tam, Tran Van Hong | [Information Technology Application Policies in the Development of Science and Technology Information Products and Services in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4289) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 11,757 |
| `KT-058` | 2021 | Pham Hung Hiep, Le Trong Nghia | [Developing Indicators to Assess Financial Income Sustainability of Higher Education Institutions in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4297) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 4,572 |
| `KT-059` | 2022 | Nguyen Thi Hoang Hanh, Le Thi Thu Ha, Nguyen Quang Linh | [Analysis on Intellectual Property Management Policies for Vietnam Start-up Businesses](https://js.vnu.edu.vn/PaM/article/view/4394) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 6,946 |
| `KT-060` | 2022 | Nguyen Danh Nam, Uong Thi Ngoc Lan | [The Relationship of Workplace Turnover of Officers with Organizational Commitment and Job Satisfaction at the Hanoi City Public Administration Centre](https://js.vnu.edu.vn/PaM/article/view/4363) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 3,796 |
| `KT-061` | 2022 | Hồ Thủy Tiên | [Nợ công và tăng trưởng kinh tế: Vai trò của thể chế](https://js.ktpt.edu.vn/index.php/jed/article/view/947) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `chinh-sach-cong-quan-tri` | 5,729 |
| `KT-062` | 2022 | Nguyễn Phượng Lê, Nguyễn Viết Đăng, Nguyễn Xuân Định | [Đào tạo nghề cho phát triển nông nghiệp công nghệ cao](https://js.ktpt.edu.vn/index.php/jed/article/view/806) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `phat-trien-ben-vung-vung` | 6,032 |
| `KT-063` | 2022 | Nguyễn Minh Thành, Vũ Thị Thúy Nga | [Tác động của hỗ trợ của chính phủ đến trách nhiệm xã hội của doanh nghiệp vừa và nhỏ tại Việt Nam: Vai trò trung gian của môi trường kinh doanh](https://js.ktpt.edu.vn/index.php/jed/article/view/1032) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `phat-trien-ben-vung-vung` | 4,428 |
| `KT-064` | 2022 | Nguyễn Thị Phương Linh | [Tiêu dùng bền vững trong bối cảnh Covid-19: Nghiên cứu thực nghiệm với lý thuyết hành vi có kế hoạch](https://js.ktpt.edu.vn/index.php/jed/article/view/790) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `phat-trien-ben-vung-vung` | 4,462 |
| `KT-065` | 2022 | Trần Thị Hồng Liên , Cao Thị Giang | [Tác động của mối quan hệ giữa người lãnh đạo và nhân viên đến kết quả công việc của nhân viên môi giới bất động sản tại Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/635) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-doanh-nghiep-doi-moi` | 6,104 |
| `KT-066` | 2022 | Nguyễn Hồng Nga, Nguyễn Thị Thu Trang | [Tác động của tỷ lệ chi phí hoạt động tới hiệu quả hoạt động của các quỹ đầu tư cổ phiếu dạng mở trên thị trường chứng khoán Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/706) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `tai-chinh-ngan-hang` | 7,554 |
| `KT-067` | 2022 | Lê Thị Thu Hương, Phạm Bảo Dương, Lưu Văn Duy | [Hệ thống tiêu chí đánh giá vai trò của các tổ chức chính trị - xã hội trong xây dựng nông thôn mới ở Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/662) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-doanh-nghiep-doi-moi` | 7,151 |
| `KT-068` | 2022 | Phạm Thanh Lan | [Tổng quan về thuế tài sản đối với nhà đất và hàm ý chính sách cho Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/724) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-vi-mo-tai-khoa` | 5,416 |
| `KT-069` | 2022 | Nguyễn Thị Dương Nga, Dương Nam Hà, Nguyễn Thị Lý, Đỗ Huy Hùng, Phạm Thị Tô Diệu | [Tổng quan hệ thống chuỗi giá trị rau ở Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/683) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `thuong-mai-fdi-hoi-nhap` | 6,051 |
| `KT-070` | 2022 | Nguyễn Hữu Nhuần, Dương Nam Hà, Trần Thế Cường, Ninh Xuân Trung, Đỗ Huy Hùng, Phạm Hoàng Anh | [Chuyển đổi số trong hợp tác xã quốc tế và bài học kinh nghiệm cho Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/671) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-doanh-nghiep-doi-moi` | 7,052 |
| `KT-071` | 2022 | Nguyễn Thị Hải Ninh | [Sự hài lòng của người lao động đối với công việc làm thuê trong các hộ sản xuất nông nghiệp ở khu vực Đồng bằng Sông Hồng](https://js.ktpt.edu.vn/index.php/jed/article/view/713) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-lao-dong-xa-hoi` | 6,959 |
| `KT-072` | 2022 | Nguyễn Thị Dung, Mai Lan Phương, Nguyễn Quang Hà | [Công bằng và hiệu quả trong phân bố đất nông nghiệp hộ gia đình tỉnh Bắc Giang](https://js.ktpt.edu.vn/index.php/jed/article/view/705) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `phat-trien-ben-vung-vung` | 6,099 |
| `KT-073` | 2022 | Đồng Thanh Mai, Tô Thế Nguyên, Trần Văn Đức | [Ứng dụng mô hình ARDL phân tích mối quan hệ giữa di cư, thất nghiệp và tổng sản phẩm trên địa bàn (GRDP) của tỉnh Bắc Ninh](https://js.ktpt.edu.vn/index.php/jed/article/view/698) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-doanh-nghiep-doi-moi` | 6,791 |
| `KT-074` | 2022 | Nguyễn Thị Diễm Kiều, Nguyễn Khắc Quốc Bảo | [Tín dụng công nghệ tài chính và mở rộng tiếp cận tín dụng: Vai trò của mức độ e ngại sự không chắc chắn](https://js.ktpt.edu.vn/index.php/jed/article/view/727) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `tai-chinh-ngan-hang` | 6,630 |
| `KT-075` | 2022 | Đỗ Thị Diệp, Nguyễn Minh Đức, Trần Nguyên Thành, Lê Thu Hà | [Tình hình thực hiện chính sách chi trả dịch vụ môi trường rừng tại huyện Bắc Yên, tỉnh Sơn La](https://js.ktpt.edu.vn/index.php/jed/article/view/716) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `phat-trien-ben-vung-vung` | 7,265 |
| `KT-076` | 2022 | Nguyễn Thị Minh Thu, Trương Ngọc Tín, Lại Phương Thảo, Đỗ Minh Tuân, Đỗ Trường Lâm | [Giải pháp phát triển chuỗi giá trị dược liệu tại huyện Yên Thủy, tỉnh Hòa Bình](https://js.ktpt.edu.vn/index.php/jed/article/view/720) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `thuong-mai-fdi-hoi-nhap` | 6,453 |
| `KT-077` | 2022 | Hồ Ngọc Ninh, Trần Tuấn Sơn | [Các yếu tố ảnh hưởng đến sự hài lòng của doanh nghiệp và hợp tác xã về môi trường đầu tư trong nông nghiệp tại tỉnh Hòa Bình](https://js.ktpt.edu.vn/index.php/jed/article/view/697) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `phat-trien-ben-vung-vung` | 5,476 |
| `KT-078` | 2022 | Ngô Mỹ Trân, Lê Tấn Nghiêm, Ngô Trung Hiếu | [Ảnh hưởng của quyền lực giám đốc điều hành đến hiệu quả tài chính của các công ty niêm yết trên thị trường chứng khoán Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/744) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `tai-chinh-ngan-hang` | 5,640 |
| `KT-079` | 2022 | Bùi Quang Tuyến | [Tác động của phong cách lãnh đạo đến hoạt động đổi mới sáng tạo: Bằng chứng từ các doanh nghiệp vừa và nhỏ của Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/740) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-doanh-nghiep-doi-moi` | 5,816 |
| `KT-080` | 2022 | Nguyễn Hoàng Phong | [Các yếu tố tác động đến nguy cơ đóng cửa ở khu vực tư nhân trong đại dịch covid-19](https://js.ktpt.edu.vn/index.php/jed/article/view/480) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-doanh-nghiep-doi-moi` | 6,224 |
| `KT-081` | 2022 | Phạm Thị Hoàng Anh, Nguyễn Thị Lý | [Tác động của việc tuân thủ chuẩn mực Báo cáo tài chính quốc tế (IFRS) đến rủi ro của các ngân hàng thương mại Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/899) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `tai-chinh-ngan-hang` | 5,555 |
| `KT-082` | 2022 | Ngô Thị Tuyết Mai, Đỗ Thị Trang | [Tác động của UKVFTA đến xuất khẩu hàng may mặc của Việt Nam sang thị trường Vương Quốc Anh](https://js.ktpt.edu.vn/index.php/jed/article/view/780) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `thuong-mai-fdi-hoi-nhap` | 7,137 |
| `KT-083` | 2022 | Nguyễn Thị Phương Linh | [Phương thức làm việc tại nhà và kết quả công việc của nhân viên kinh doanh trong bối cảnh Covid-19](https://js.ktpt.edu.vn/index.php/jed/article/view/779) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-doanh-nghiep-doi-moi` | 5,645 |
| `KT-084` | 2022 | Phạm Thị Thúy Hằng, Vũ Thị Nữ | [Tác động của du lịch quốc tế đến tốc độ tăng trưởng kinh tế tại các quốc gia Châu Á](https://js.ktpt.edu.vn/index.php/jed/article/view/544) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-vi-mo-tai-khoa` | 6,418 |
| `KT-085` | 2022 | Lê Việt An, Nguyễn Tiến Dũng | [Cú sốc cung - cầu do đại dịch Covid-19 và hàm ý chính sách tài khóa cho Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/539) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-vi-mo-tai-khoa` | 7,551 |
| `KT-086` | 2022 | Phan Trọng Nghĩa, Trần Thanh Phong | [Ảnh hưởng của cấu trúc sở hữu và hành vi điều chỉnh lợi nhuận đến đồng biến động giá cổ phiếu của các công ty niêm yết trên thị trường chứng khoán Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/638) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `tai-chinh-ngan-hang` | 5,998 |
| `KT-087` | 2022 | Phạm Thị Hường | [Các nhân tố ảnh hưởng đến động lực làm việc của người lao động trong các doanh nghiệp kinh doanh vận tải và kho bãi ở Bình Định](https://js.ktpt.edu.vn/index.php/jed/article/view/479) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-lao-dong-xa-hoi` | 6,563 |
| `KT-088` | 2022 | Nguyễn Thị Kim Ánh, Nguyễn Thị Xuân Nương | [Các nhân tố ảnh hưởng đến chuyển đổi số của doanh nghiệp: Trường hợp nghiên cứu tại Bình Định](https://js.ktpt.edu.vn/index.php/jed/article/view/651) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-doanh-nghiep-doi-moi` | 6,321 |
| `KT-089` | 2022 | Phạm Thị Bích Duyên, Phạm Thị Kiều Khanh | [Các nhân tố ảnh hưởng đến ý định tham gia bảo hiểm xã hội tự nguyện của khu vực phi chính thức tại Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/477) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-lao-dong-xa-hoi` | 6,212 |
| `KT-090` | 2022 | Lại Minh Khôi, Ngô Thái Hưng | [Bitcoin và thị trường chứng khoán các nước ASEAN-6: tiếp cận bằng mô hình hồi quy phân vị](https://js.ktpt.edu.vn/index.php/jed/article/view/726) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `tai-chinh-ngan-hang` | 6,712 |
| `KT-091` | 2022 | Hồ Quế Hậu | [Phát triển kinh tế tuần hoàn ở Việt Nam: những bước đi ban đầu và giải pháp](https://js.ktpt.edu.vn/index.php/jed/article/view/682) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `phat-trien-ben-vung-vung` | 6,175 |
| `KT-092` | 2022 | Đỗ Quỳnh Anh, Nguyễn Thị Thu Thủy | [Ảnh hưởng của đầu tư trực tiếp nước ngoài đến bất bình đẳng tiền lương giữa lao động có kỹ năng và ít kỹ năng tại Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/945) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `kinh-te-lao-dong-xa-hoi` | 6,197 |
| `KT-093` | 2022 | Vũ Thị Vân Anh, Cảnh Chí Hoàng | [Tác động của đầu tư trực tiếp nước ngoài tới thay đổi cơ cấu ngành kinh tế tại vùng đồng bằng sông Hồng](https://js.ktpt.edu.vn/index.php/jed/article/view/814) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `phat-trien-ben-vung-vung` | 6,140 |
| `KT-094` | 2022 | Nguyễn Hữu Mạnh, Vương Thị Hương Giang | [Ảnh hưởng của chỉ số mức độ phát triển công nghệ thông tin và truyền thông đến lợi nhuận của ngân hàng thương mại Việt Nam](https://js.ktpt.edu.vn/index.php/jed/article/view/628) | Tạp chí Kinh tế và Phát triển (ĐH Kinh tế Quốc dân) | `tai-chinh-ngan-hang` | 6,118 |
| `KT-095` | 2022 | Bảo Nguyễn Khắc Quốc , Văn Lê | [Trái phiếu xanh trong thị trường chứng khoán toàn cầu](https://vjol.info.vn/KDCA/vi/article/view/168290) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `tai-chinh-ngan-hang` | 6,062 |
| `KT-096` | 2022 | Linh Đào Vũ Phương, Nam Phạm Khánh, Chơn Lê Văn | [Tác động của chính sách phúc lợi bắt buộc dành cho người lao động đến năng suất lao động của các doanh nghiệp nhỏ và vừa Việt Nam](https://vjol.info.vn/KDCA/vi/article/view/168313) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `kinh-te-lao-dong-xa-hoi` | 6,950 |
| `KT-097` | 2022 | Hằng Nguyễn Phan Thu , Nghi Lê Đình | [Ảnh hưởng của đại dịch COVID-19 đến độ biến thiên trên thị trường chứng khoán Việt Nam](https://vjol.info.vn/KDCA/vi/article/view/168297) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `tai-chinh-ngan-hang` | 6,400 |
| `KT-098` | 2022 | Thắng Phạm Vũ, Anh Bùi Tú | [Tăng trưởng kinh tế và ô nhiễm môi trường – Nghiên cứu thực nghiệm ở các nước ASEAN](https://vjol.info.vn/KDCA/vi/article/view/168323) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `thuong-mai-fdi-hoi-nhap` | 6,530 |
| `KT-099` | 2022 | Dũng Nguyễn Hữu , Bình Nguyễn Thị | [Lượng giá giá trị du lịch sinh thái khu dự trữ sinh quyển Cát Bà sử dụng phương pháp chi phí du hành theo vùng](https://vjol.info.vn/KDCA/vi/article/view/168280) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `phat-trien-ben-vung-vung` | 5,788 |
| `KT-100` | 2021 | N/A | [Sự sáng tạo thúc đẩy kết quả công việc được giao và hành vi đổi mới của nhân viên: Vai trò điều tiết của trao quyền về mặt tâm lý.](https://vjol.info.vn/KDCA/vi/article/view/167128) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `kinh-te-doanh-nghiep-doi-moi` | 8,200 |
| `KT-101` | 2022 | N/A | [THỰC TRẠNG TRIỂN KHAI CÔNG TÁC ĐÀO TẠO NGHỀ](https://jos.hueuni.edu.vn/index.php/hujos-ed/article/view/6647) | Tạp chí Khoa học Đại học Huế: Kinh tế và Phát triển | `kinh-te-doanh-nghiep-doi-moi` | 6,348 |
| `KT-102` | 2022 | N/A | [ĐÁNH GIÁ SỰ THAM GIA CỦA NGƯỜI DÂN ĐỊA PHƯƠNG TRONG PHÁT TRIỂN DU LỊCH DỰA VÀO CỘNG ĐỒNG](https://jos.hueuni.edu.vn/index.php/hujos-ed/article/view/6599) | Tạp chí Khoa học Đại học Huế: Kinh tế và Phát triển | `kinh-te-doanh-nghiep-doi-moi` | 12,183 |
| `KT-103` | 2021 | N/A | [ẢNH HƯỞNG CỦA DÒNG VỐN NƯỚC NGOÀI, ĐỘ MỞ THƯƠNG MẠI VÀ NGUỒN VỐN CON NGƯỜI ĐẾN](https://jos.hueuni.edu.vn/index.php/hujos-ed/article/view/6600) | Tạp chí Khoa học Đại học Huế: Kinh tế và Phát triển | `tai-chinh-ngan-hang` | 5,676 |
| `KT-104` | 2021 | N/A | [CHUYỂN ĐỔI SỐ TẠI CÁC DOANH NGHIỆP TRÊN ĐỊA BÀN TỈNH QUẢNG TRỊ: THỰC TRẠNG VÀ GIẢI PHÁP](https://jos.hueuni.edu.vn/index.php/hujos-ed/article/view/6436) | Tạp chí Khoa học Đại học Huế: Kinh tế và Phát triển | `kinh-te-doanh-nghiep-doi-moi` | 7,215 |
| `KT-105` | 2021 | N/A | [ĐÁNH GIÁ MÔI TRƯỜNG ĐẦU TƯ TẠI CÁC KHU CÔNG NGHIỆP TỈNH THỪA THIÊN HUẾ BẰNG PHƯƠNG PHÁP](https://jos.hueuni.edu.vn/index.php/hujos-ed/article/view/6371) | Tạp chí Khoa học Đại học Huế: Kinh tế và Phát triển | `phat-trien-ben-vung-vung` | 6,937 |
| `KT-106` | 2021 | N/A | [CÁC NHÂN TỐ ẢNH HƯỞNG ĐẾN Ý ĐỊNH ĐẦU TƯ CHỨNG KHOÁN CỦA NHÀ ĐẦU TƯ CÁ NHÂN TẠI](https://jos.hueuni.edu.vn/index.php/hujos-ed/article/view/6686) | Tạp chí Khoa học Đại học Huế: Kinh tế và Phát triển | `tai-chinh-ngan-hang` | 7,490 |
| `KT-107` | 2021 | N/A | [Urban land price changes in the period of 2017–2020: case study in Da Nang city](https://jos.hueuni.edu.vn/index.php/hujos-ed/article/view/6391) | Tạp chí Khoa học Đại học Huế: Kinh tế và Phát triển | `kinh-te-doanh-nghiep-doi-moi` | 6,280 |
| `KT-108` | 2021 | Trần Cương, Phạm Duy Anh | [Tác động của hiệu quả quản trị nhà nước đến thu hút vốn đầu tư trực tiếp nước ngoài ở các quốc gia Đông Nam Á](https://ctujsvn.ctu.edu.vn/index.php/ctujsvn/article/view/4079) | Tạp chí Khoa học Đại học Cần Thơ (Chuyên mục Kinh tế & Chính sách) | `chinh-sach-cong-quan-tri` | 8,362 |
| `KT-109` | 2022 | Tô Thị Vân Anh, Phạm Ngọc Anh, Trịnh Thị Hường | [Phân tích yếu tố ảnh hưởng đến cơ cấu chi tiêu giáo dục phổ thông của hộ gia đình Việt Nam năm 2020](https://ctujsvn.ctu.edu.vn/index.php/ctujsvn/article/view/4287) | Tạp chí Khoa học Đại học Cần Thơ (Chuyên mục Kinh tế & Chính sách) | `kinh-te-lao-dong-xa-hoi` | 6,027 |
| `KT-110` | 2021 | Trần Thanh Cao , Huỳnh Thanh Nhã | [Phân tích chuỗi giá trị sản phẩm đồ gỗ xuất khẩu sử dụng nguyên liệu gỗ keo (Acacia) vùng Nam Bộ](https://ctujsvn.ctu.edu.vn/index.php/ctujsvn/article/view/3979) | Tạp chí Khoa học Đại học Cần Thơ (Chuyên mục Kinh tế & Chính sách) | `thuong-mai-fdi-hoi-nhap` | 7,894 |
| `KT-111` | 2021 | Khổng Tiến Dũng | [Phân tích chuỗi giá trị lúa gạo chất lượng cao theo hướng gắn kết doanh nghiệp và hợp tác xã tại tỉnh An Giang](https://ctujsvn.ctu.edu.vn/index.php/ctujsvn/article/view/4077) | Tạp chí Khoa học Đại học Cần Thơ (Chuyên mục Kinh tế & Chính sách) | `thuong-mai-fdi-hoi-nhap` | 8,136 |
| `KT-112` | 2021 | Võ Hồng Tú, Nguyễn Thùy Trang | [Sự sẳn lòng tham gia đóng góp vào quỹ tín dụng nội bộ của thành viên hợp tác xã nông nghiệp trên địa bàn tỉnh Vĩnh Long](https://ctujsvn.ctu.edu.vn/index.php/ctujsvn/article/view/3760) | Tạp chí Khoa học Đại học Cần Thơ (Chuyên mục Kinh tế & Chính sách) | `tai-chinh-ngan-hang` | 5,027 |
| `KT-113` | 2022 | Sang Tang My, Nguyễn Quốc Anh | [Tác động của thu nhập ngoài lãi đến lợi nhuận của ngân hàng thương mại Việt Nam](https://jfm.edu.vn/index.php/jfm/article/view/314) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 8,423 |
| `KT-114` | 2022 | Huỳnh Ngọc Chương, Nguyễn Chí Hải | [Ảnh hưởng của vốn xã hội và biến đổi khí hậu đến di cư ở khu vực nông thôn Việt Nam](https://jfm.edu.vn/index.php/jfm/article/view/313) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 6,564 |
| `KT-115` | 2022 | Nguyễn Minh Hằng, Nguyễn Kim Quốc Trung | [Các yếu tố thuộc đặc điểm hội động quản trị tác động đến hiệu quả kinh doanh của các ngân hàng thương mại niêm yết tại Việt Nam](https://jfm.edu.vn/index.php/jfm/article/view/296) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `chinh-sach-cong-quan-tri` | 5,566 |
| `KT-116` | 2022 | N/A | [Mối quan hệ giữa quản lý tài chính và hiệu quả hoạt động của doanh nghiệp nhỏ và vừa tại Thành phố Hồ Chí Minh](https://jfm.edu.vn/index.php/jfm/article/view/284) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 3,581 |
| `KT-117` | 2022 | Hồ Thị  Lam, Nguyễn Ngọc Hoàng Anh | [Các yếu tố ảnh hưởng đến khả năng sinh lời của các ngân hàng thương mại niêm yết trên thị trường chứng khoán Việt Nam](https://jfm.edu.vn/index.php/jfm/article/view/252) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 8,532 |
| `KT-118` | 2022 | Tạ Văn Thành, Lâm Ngọc Thùy, Nguyễn Đông Triều, Hồ Thị Thảo Nguyên, Trần Bá Duy Linh | [Mối quan hệ giữa chất lượng dịch vụ, tiếp nhận thông tin trực tuyến và niềm tin thương hiệu thông qua hình ảnh thương hiệu tại các doanh nghiệp phát triển dự ánbất động sản nhà ở tại Việt Nam](https://jfm.edu.vn/index.php/jfm/article/view/263) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 6,212 |
| `KT-119` | 2022 | Đoàn Ngọc  Phúc | [Tác động của đầu tư trực tiếp nước ngoài đến tăng trưởng kinh tế Vùng Kinh tế trọng điểm phía Nam](https://jfm.edu.vn/index.php/jfm/article/view/258) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 3,872 |
| `KT-120` | 2022 | Hậu Phạm Trung, Trần Hoài Nam | [Đánh giá tác động của chương trình nông thôn mới đến cải thiện thu nhập hộ đồngbào dân tộc S’tiêng tại xã Hưng Phước, huyện Bù Đốp, tỉnh Bình Phước](https://jfm.edu.vn/index.php/jfm/article/view/288) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 5,412 |
| `KT-121` | 2022 | Đặng Hoàng Minh Quân, Phạm Minh Tiến, Võ Thành Tâm, Nguyễn Vĩnh | [Đóng góp TFP và hiệu quả kỹ thuật của một số ngành hàng nông nghiệp tỉnh Đồng Tháp: Tiếp cận dữ liệu hộ cá thể](https://jfm.edu.vn/index.php/jfm/article/view/311) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 6,725 |
| `KT-122` | 2022 | Lê Thị  Mến | [Thực trạng kiểm soát nội bộ của các doanh nghiệp nhỏ và vừa nhóm ngành sản suất tại Thành phố Hồ Chí Minh](https://jfm.edu.vn/index.php/jfm/article/view/322) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 6,692 |
| `KT-123` | 2022 | Chu Thị Thương, Nguyễn Thị Minh Hằng, Phan Thị Huyền, Lê Văn Tuấn, Phan Thị Bích Ngọc | [Mối quan hệ giữa tin học hóa kế toán và hiệu quả công việc của nhân viên kế toán tại các doanh nghiệp nhỏ và vừa trên địa bàn Thành phố Hồ Chí Minh](https://jfm.edu.vn/index.php/jfm/article/view/280) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 5,029 |
| `KT-124` | 2022 | Tác động của nợ công đến tăng trưởng kinh tế ở  các nước ASEAN | [Tác động của nợ công đến tăng trưởng kinh tế ở các nước ASEAN](https://jfm.edu.vn/index.php/jfm/article/view/298) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 6,871 |
| `KT-125` | 2022 | Nguyễn Hồng Thắng, Phạm Minh Tiến | [Quan hệ dài hạn giữa biến động thu và chi ngân sách thực tế so với dự toán ngân sách ở Việt Nam](https://jfm.edu.vn/index.php/jfm/article/view/277) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 6,693 |
| `KT-126` | 2022 | Đoàn Ngọc  Phúc, Lê Trung Đạo | [Ảnh hưởng của quản trị doanh nghiệp và cấu trúc sở hữu đến chi phí đại diện: Trường hợp các doanh nghiệp cổ phần hóa niêm yết ở Việt Nam](https://jfm.edu.vn/index.php/jfm/article/view/262) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `chinh-sach-cong-quan-tri` | 5,723 |
| `KT-127` | 2022 | N/A | [Tác động của covid 19 đến hiệu quả kinh doanh của các ngân hàng thương mại Việt Nam](https://jfm.edu.vn/index.php/jfm/article/view/257) | Tạp chí Nghiên cứu Tài chính - Marketing (ĐH Tài chính - Marketing) | `tai-chinh-ngan-hang` | 6,122 |
| `KT-128` | 2017 | Pham Van Dung | [Đảm bảo an ninh lương thực ở Việt Nam hiện nay](https://js.vnu.edu.vn/EAB/article/view/4109) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 3,410 |
| `KT-129` | 2017 | Dam Thi Tuyet | [Đánh giá năng lực ứng phó với biến đổi khí hậu của người dân ở cấp độ cộng đồng: Kết quả khảo sát tại thị trấn Rạng Đông, huyện Nghĩa Hưng, tỉnh Nam Định](https://js.vnu.edu.vn/EAB/article/view/4120) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `phat-trien-ben-vung-vung` | 4,806 |
| `KT-130` | 2017 | Tran Long | [Đánh giá các nhân tố ảnh hưởng đến quản trị chiến lược của các ngân hàng thương mại Việt Nam - Nghiên cứu thực](https://js.vnu.edu.vn/EAB/article/view/4113) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `chinh-sach-cong-quan-tri` | 5,977 |
| `KT-131` | 2017 | Pham Thi Hong Diep | [Vận dụng mô hình “Quản trị nhà nước tốt” ở Việt Nam](https://js.vnu.edu.vn/EAB/article/view/4094) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `chinh-sach-cong-quan-tri` | 6,234 |
| `KT-132` | 2017 | Ho Thuy Tien, Ho Thu Hoai, Ngo Van Toan | [Mô hình hóa biến động thị trường chứng khoán: Thực nghiệm từ Việt Nam](https://js.vnu.edu.vn/EAB/article/view/4101) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `tai-chinh-ngan-hang` | 5,774 |
| `KT-133` | 2017 | Vo Van Dut, Phan Ngoc Nhan Ai, Nguyen Xuan Thuan, Tran Que Anh | [Tác động của chất lượng nguồn lực đến năng suất tổng hợp của doanh nghiệp Việt Nam](https://js.vnu.edu.vn/EAB/article/view/4085) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 5,050 |
| `KT-134` | 2017 | Nguyen Thi Tam Hien, Nguyen Thi Phuong Thao, Vu Thi Thuong | [Mối quan hệ giữa môi trường và tăng trưởng kinh tế tại các nước châu Á - Thái Bình Dương](https://js.vnu.edu.vn/EAB/article/view/4057) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-vi-mo-tai-khoa` | 4,876 |
| `KT-135` | 2017 | Bui Trinh, Pham Le Hoa | [So sánh cấu trúc kinh tế và phát thải CO 2 giữa Việt Nam và Trung Quốc](https://js.vnu.edu.vn/EAB/article/view/4068) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 2,888 |
| `KT-136` | 2017 | Nguyen Thi Vinh Ha | [Đánh giá khả năng tổn thương do tai biến trượt lở đất đến sản xuất nông nghiệp tại tỉnh Hà Giang](https://js.vnu.edu.vn/EAB/article/view/4049) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `phat-trien-ben-vung-vung` | 4,706 |
| `KT-137` | 2017 | Nguyen Van Tuan | [Mối quan hệ giữa các cấu trúc quản trị và hiệu quả doanh nghiệp: Các hướng nghiên cứu tiềm năng](https://js.vnu.edu.vn/EAB/article/view/4050) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `chinh-sach-cong-quan-tri` | 4,802 |
| `KT-138` | 2017 | Khong Van Thang | [Tác động của đầu tư trực tiếp nước ngoài đối với kinh tế tỉnh Bắc Ninh](https://js.vnu.edu.vn/EAB/article/view/4052) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-doanh-nghiep-doi-moi` | 3,946 |
| `KT-139` | 2016 | Lương Thị Ngọc Hà | [Mối quan hệ của tăng trưởng và tính minh bạch trong khu vực công](https://js.vnu.edu.vn/EAB/article/view/3876) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `kinh-te-vi-mo-tai-khoa` | 4,642 |
| `KT-140` | 2016 | Nguyễn Tiến Dũng | [Thương mại Việt Nam và các nước RCEP: Tăng trưởng và thay đổi cơ cấu thương mại](https://js.vnu.edu.vn/EAB/article/view/3601) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `thuong-mai-fdi-hoi-nhap` | 4,670 |
| `KT-141` | 2016 | Đỗ Minh Cương | [Quản trị văn hoá doanh nghiệp để phát triển bền vững hệ thống doanh nghiệp Việt Nam](https://js.vnu.edu.vn/EAB/article/view/3884) | Tạp chí Khoa học ĐHQGHN: Kinh tế và Kinh doanh | `chinh-sach-cong-quan-tri` | 4,933 |
| `KT-142` | 2019 | Nguyen Chu Hoi | [An Integrated Approach in Management of Vietnam’s "Ha Long Bay – Cat Ba Limestone Islands Marine Area"](https://js.vnu.edu.vn/PaM/article/view/4192) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 4,246 |
| `KT-143` | 2019 | Vu Huy Thang | [Towards a Policy Framework for the Development of Vietnam Maritime Science and Technology Information System](https://js.vnu.edu.vn/PaM/article/view/4165) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 4,256 |
| `KT-144` | 2019 | Pham Minh Thuy | [Identifying the Conditions for the Establishment of Venture Capital Funds for Technology Innovation Activities in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4202) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 7,848 |
| `KT-145` | 2019 | Ngo Hoai Son, Nguyen Van Hoa | [Human Resource for Climate Change Response Policy Implementation in Ho Chi Minh City: Situation and Solutions](https://js.vnu.edu.vn/PaM/article/view/4190) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 7,042 |
| `KT-146` | 2019 | Nguyen Hoang Hai, Tran Tien Anh | [The Vietnamese Enterprise’s Technological Capacity in the Context of the 4th Industrial Revolution](https://js.vnu.edu.vn/PaM/article/view/4195) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 4,083 |
| `KT-147` | 2019 | Nguyen Huu Thanh Chung, Vo Dinh Hieu, Ngo Manh Dung | [Research Productivity and Quality of Higher Education Institutions in Vietnam: An Analysis Based on the Integrated Database of Web of Science and Scopus](https://js.vnu.edu.vn/PaM/article/view/4201) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 4,619 |
| `KT-148` | 2019 | Nguyen Dinh Tan | [Applying the "Pull-push" Theory in the Study of the Current Free Labour Migration from Rural to Urban Areas for Jobs in Vietnam](https://js.vnu.edu.vn/PaM/article/view/4198) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 6,657 |
| `KT-149` | 2019 | Ha Viet Hung | [Ethnic Minorities’ Migration Trends in the Central Highlands](https://js.vnu.edu.vn/PaM/article/view/4187) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 5,079 |
| `KT-150` | 2019 | Vu Cao Dam | [Socio-ecological Transformation for Sustainable Development in the Context of Hybrid War](https://js.vnu.edu.vn/PaM/article/view/4185) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 4,104 |
| `KT-151` | 2019 | Dao Thanh Truong, Nguyen Thi Quynh Anh | [Policy Implications on Socio Ecological and Economic Tranformation in Vietnam’s Agriculture: Experiences from Legato Project](https://js.vnu.edu.vn/PaM/article/view/4181) | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Chính sách và Quản lý | `chinh-sach-cong-quan-tri` | 8,010 |
| `KT-152` | 2022 | Hoài Nguyễn Thị Thanh , Hương Trầm Thị Xuân , Linh Nguyễn Thị Thùy | [Tác động của chính sách tiền tệ đến rủi ro hệ thống của các tổ chức tài chính: Nghiên cứu trường hợp tại Việt Nam](https://vjol.info.vn/KDCA/vi/article/view/168293) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `tai-chinh-ngan-hang` | 6,270 |
| `KT-153` | 2022 | Hằng Nguyễn Thu , Trà Vũ Thị Đan , Hiệp Nguyễn Mạnh , Trang Nguyễn Hoàng Minh | [Hợp đồng nhà thầu với chính phủ và khả năng tồn tại của doanh nghiệp trong đại dịch COVID-19](https://vjol.info.vn/KDCA/vi/article/view/168288) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `kinh-te-doanh-nghiep-doi-moi` | 5,958 |
| `KT-154` | 2022 | Huân Nguyễn Hữu , Quỳnh Tô Trần Diễm | [Tác động của COVID-19 đến giá cổ phiếu, lợi nhuận và hoạt động của ngân hàng thương mại Việt Nam](https://vjol.info.vn/KDCA/vi/article/view/168291) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `tai-chinh-ngan-hang` | 7,093 |
| `KT-155` | 2022 | Hùng Nguyễn Thanh | [Tác động của COVID-19 và cơ chế phục hồi của các công ty giao nhận vận tải hàng xuất nhập khẩu tại Thành phố Hồ Chí Minh](https://vjol.info.vn/KDCA/vi/article/view/168294) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `thuong-mai-fdi-hoi-nhap` | 5,788 |
| `KT-156` | 2022 | Luân Phạm Minh, Trang Nguyễn Thị Mai | [Vai trò trung gian của động lực nội sinh và ngoại sinh trong mối quan hệ giữa yêu cầu công việc thách thức và hiệu quả công việc: Trường hợp nhân viên thị trường bất động sản Việt Nam](https://vjol.info.vn/KDCA/vi/article/view/176181) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `kinh-te-doanh-nghiep-doi-moi` | 6,739 |
| `KT-157` | 2022 | Hiền Nguyễn Thị Thu , Tú Nguyễn Thị Ngọc, Tài Lê Hữu Thành, Hào Huỳnh Minh Gia, Trâm Nguyễn Bảo , Bình Lê Yến | [Các yếu tố xác định mức độ công bố thông tin công cụ tài chính của ngân hàng thương mại tại Việt Nam](https://vjol.info.vn/KDCA/vi/article/view/176179) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `tai-chinh-ngan-hang` | 6,380 |
| `KT-158` | 2022 | Hưng Ngô Thái , Tú Nguyễn Thị Cẩm , Bảo Bùi Minh , Đan Hồ Linh , Hiền Nguyễn Thanh | [Tác động của giá dầu, tỷ giá, lạm phát lên tăng trưởng kinh tế ở Việt Nam](https://vjol.info.vn/KDCA/vi/article/view/176183) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `tai-chinh-ngan-hang` | 6,329 |
| `KT-159` | 2022 | Hương Nguyễn Thị Thùy , Huân Nguyễn Hữu | [Tác động của dịch COVID-19 đến hiệu quả hoạt động của ngân hàng thương mại Việt Nam](https://vjol.info.vn/KDCA/vi/article/view/168305) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `tai-chinh-ngan-hang` | 8,251 |
| `KT-160` | 2022 | Vân Trần Thị Thu | [Vai trò của giáo dục trong quá trình chuyển tiếp từ trường học sang việc làm của thanh niên Việt Nam](https://vjol.info.vn/KDCA/vi/article/view/168312) | Tạp chí Nghiên cứu Kinh tế và Kinh doanh châu Á (ĐH Kinh tế TP.HCM) | `kinh-te-lao-dong-xa-hoi` | 8,952 |
