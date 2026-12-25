# Báo cáo Nghiên cứu Ngữ liệu Thực nghiệm — Luồng `luan-an-tien-si` (Mã nguồn `LA`)
## Giải phẫu 8 Tầng Văn phong Luận án Tiến sĩ Toàn văn Tiếng Việt Tiền-2023

> **Phạm vi ngữ liệu xác minh cứng (Strict Pre-2023):** **50 luận án tiến sĩ toàn văn** đã bảo vệ và công bố trong giai đoạn **2020–2022** (100% xác minh năm in trực tiếp trên trang bìa PDF `≤ 2022`), phân đoạn thành **191 đơn vị chương tu từ** (`LA-001` đến `LA-191`) với tổng dung lượng **3.695.525 tiếng**, **23.779 đoạn văn chính văn** và **86.106 câu**, tuyển chọn từ **5 cơ sở đào tạo sau đại học đầu ngành của Việt Nam**: Trường Đại học Kinh tế Quốc dân (23 luận án), Trường Đại học Sư phạm Hà Nội (19 luận án), Trường Đại học Luật Hà Nội (6 luận án), Trường Đại học Thương mại (1 luận án) và Đại học Huế (1 luận án).
>
> **Nhật ký loại trừ (`rejected.jsonl`):** 21 hồ sơ bị loại do không đạt chuẩn (PDF lỗi mã chữ/thiếu ký tự phông TCVN3 hoặc subset font hỏng, liên kết 404, file tóm tắt < 75 trang, hoặc thiếu cấu trúc chương chuẩn). Toàn bộ số liệu định lượng trích từ `metrics_report.json` và `doctoral_deep_metrics.json`; 100% trích dẫn nguyên văn khớp kiểm chứng máy với kho văn bản `corpus_raw/luan-an-tien-si/texts/LA-*.txt`.

---

## 0. Tổng quan Hồ sơ Ngữ liệu & Cấu trúc Phân tầng

### 0.1. Phân bố ngữ liệu theo khối ngành, cơ sở đào tạo, năm và tiểu thể loại chương

| Chiều phân loại | Phân nhóm | Số luận án | Số đơn vị chương | Tổng số tiếng | Tỷ trọng tiếng |
|---|---|---:|---:|---:|---:|
| **Khối ngành** | Kinh tế – Chính sách – Quản lý (NEU, TMU, HUEUNI) | 25 | 99 | 1.680.241 | 45,5% |
| | KHXH&NV: Lịch sử – Văn học – Hán Nôm – Ngôn ngữ (HNUE) | 11 | 40 | 807.788 | 21,9% |
| | Luật học: Kinh tế, Hiến pháp–Hành chính, Quốc tế, Lý luận (HLU) | 6 | 22 | 607.730 | 16,4% |
| | Khoa học Giáo dục & Tâm lý học (HNUE) | 8 | 30 | 599.766 | 16,2% |
| **Tiểu thể loại chương** | `mo_dau_tong_quan` (Mở đầu & Chương Tổng quan) | — | 49 | 814.556 | 22,0% |
| | `co_so_ly_luan` (Cơ sở lý luận & Phương pháp NC) | — | 43 | 977.202 | 26,4% |
| | `thuc_trang_ket_qua` (Thực trạng & Kết quả NC) | — | 55 | 1.006.349 | 27,2% |
| | `giai_phap_ket_luan` (Định hướng, Giải pháp & Kết luận) | — | 44 | 897.418 | 24,3% |
| **Năm bảo vệ (xác minh bìa PDF)** | Năm 2020 | 11 | 42 | — | — |
| | Năm 2021 | 11 | 42 | — | — |
| | Năm 2022 | 28 | 107 | — | — |
| **Tổng cộng toàn luồng** | **5 cơ sở đào tạo trọng điểm** | **50** | **191** | **3.695.525** | **100,0%** |

### 0.2. Chỉ số nền tảng toàn luồng (Baseline từ `corpus_analyzer.py`)

- **Quy mô đơn vị chương:** Trung bình **19.348,3 tiếng/chương** (trung vị 18.279; p25–p75: 11.924–24.803), trung bình **124,5 đoạn** và **20,9 tiêu mục**.
- **Độ dài đoạn văn chính văn:** Trung bình **151,6 tiếng** (trung vị **114 tiếng**, p25–p75: 60–199, p90: 311; CV = 0,92); trung bình **3,6 câu/đoạn** (trung vị **3 câu**, p75: 5 câu, p90: 7 câu).
- **Độ dài câu:** Trung bình **41,8 tiếng/câu** (trung vị **36,0 tiếng**, độ lệch chuẩn 30,6, CV = **0,73**; p10 = 16, p25 = 24, p75 = 51, p90 = 72).
- **Liên kết & Mạch lạc:** **83,7%** câu không mở đoạn bắt đầu **không dùng liên từ tường minh**; **90,8%** ranh giới liên đoạn có cầu nối ngữ nghĩa/hồi chỉ; **52,0%** cặp câu liền kề vận hành theo Đề móc xích tuyến tính (Rheme → Theme) và **50,3%** duy trì Đề liên tục (Constant Theme).

---

## Tầng 1: Kiến trúc Vĩ mô & Tiến trình Diễn ngôn (Macro-Structure & Rhetorical Staging)

### 1A. Cung diễn ngôn toàn luận án & Phân bổ dung lượng thực chứng

Khảo sát **41/50 luận án** có đủ 4 đơn vị chương độc lập cho thấy cấu trúc vĩ mô của luận án tiến sĩ Việt Nam có độ cân đối dung lượng cao, không "đầu voi đuôi chuột":

| Giai đoạn diễn ngôn vĩ mô | Tỷ trọng TB (%) | Trung vị (%) | Chức năng tu từ lõi |
|---|---:|---:|---|
| 1. `mo_dau_tong_quan` (Mở đầu & Tổng quan NC) | **21,3%** | 20,8% | Thiết lập lãnh địa, phê bình có kiểm soát, chốt khoảng trống & đề cương nghiên cứu |
| 2. `co_so_ly_luan` (Cơ sở lý luận & Phương pháp) | **30,4%** | 26,7% | Xây dựng khung khái niệm công cụ, mô hình/giả thuyết & thiết kế phương pháp |
| 3. `thuc_trang_ket_qua` (Thực trạng & Kết quả NC) | **23,8%** | 24,2% | Phân tích dữ liệu thứ cấp/sơ cấp, kiểm định mô hình hoặc khảo cứu văn bản/thực tiễn |
| 4. `giai_phap_ket_luan` (Giải pháp, Hàm ý & Kết luận) | **24,5%** | 23,0% | Thảo luận kết quả, đề xuất lộ trình giải pháp/kiến nghị, tổng kết đóng góp & hạn chế |

Đọc sâu toàn bộ 50 luận án cho thấy **3 biến thể kiến trúc vĩ mô theo khối ngành**:
1. **Mô hình 4 chương cổ điển (Luật học & Chính sách công — HLU, một phần NEU):** *Mở đầu → Ch.1 Tổng quan → Ch.2 Lý luận (& Kinh nghiệm quốc tế) → Ch.3 Thực trạng pháp luật & thực tiễn thi hành → Ch.4 Quan điểm, định hướng & giải pháp hoàn thiện → Kết luận*.
2. **Mô hình 5 chương định lượng (Kinh tế lượng, Tài chính, Quản trị — NEU, TMU, HUEUNI):** *Mở đầu → Ch.1 Tổng quan → Ch.2 Cơ sở lý thuyết & mô hình → Ch.3 Phương pháp nghiên cứu → Ch.4 Thực trạng & kết quả ước lượng → Ch.5 Thảo luận kết quả & hàm ý chính sách/quản trị → Kết luận*.
3. **Mô hình 4 chương Thực nghiệm Sư phạm / Khảo cứu Nhân văn (HNUE):**
   - *Giáo dục học:* *Mở đầu → Ch.1 Tổng quan & Cơ sở lý luận → Ch.2 Cơ sở thực tiễn → Ch.3 Đề xuất biện pháp → Ch.4 Thực nghiệm sư phạm → Kết luận và khuyến nghị*.
   - *Văn học – Lịch sử – Ngôn ngữ:* *Mở đầu → Ch.1 Tổng quan & Cơ sở lý thuyết (hoặc Khảo cứu văn bản) → Ch.2–Ch.3–Ch.4 Phân tích chuyên sâu theo trục thể loại/lịch sử/ngữ nghĩa (không có chương "Giải pháp" hành chính) → Kết luận*.

### 1B. Kiến trúc Phần Mở đầu sắc bén (CARS kiểu Luận án Việt Nam)

Mở đầu luận án tiến sĩ xuất sắc **không** dùng khuôn sáo *"Trong bối cảnh toàn cầu hóa hiện nay..."* (tần suất thực chứng = **0/191 đơn vị, 0,00/10k tiếng!**). Thay vào đó, dữ liệu `doc_openings_pct` cho thấy **83,8%** đơn vị mở trực diện bằng chủ đề trung tâm (`topical_subject_direct`) và **13,6%** mở bằng khung đề định vị phạm vi (`khung_de_framing_adjunct`), triển khai theo **4 chiến lược nhập đề thực chứng**:

1. **Đặt tiền đề nguyên lý hiến định / thể chế rồi thu hẹp vào đối tượng lõi** (điển hình ở Luật học & Quản lý công):
   > "Trong các nền chính trị dân chủ hiện đại, kiểm soát quyền lực nhà nước mà trọng tâm là kiểm soát việc thực hiện quyền hành pháp là điều kiện cơ bản để bảo đảm thực hiện tự do, dân chủ chính trị. Bởi lẽ, quyền hành pháp do Chính phủ đảm nhiệm là quyền lực nhà nước về tổ chức thực thi quyền lực, đưa pháp luật vào đời sống xã hội." [LA-008]
2. **Mở bằng nghịch lý / độ vênh thực chứng được neo bằng số liệu nguồn gốc** (điển hình ở Kinh tế & Chính sách công):
   > "Vùng đồng bào dân tộc thiểu số (DTTS) với gần 12,3 triệu người, chiếm 14,27% dân số cả nước, sống tập trung chủ yếu ở miền núi phía Bắc, duyên hải miền Trung, Tây Nguyên và đồng bằng sông Cửu Long. Đời sống của đa số đồng bào DTTS còn nhiều khó khăn, tính đến năm 2015, tỷ lệ hộ nghèo chiếm 23,1%, hộ cận nghèo chiếm 13,6% (Uỷ ban Dân tộc, 2016)." [LA-028]
3. **Mở bằng đối lập lý thuyết – thực tiễn hành vi** (điển hình ở Kinh tế hành vi, Thuế, Quản trị):
   > "Mục tiêu quan trọng của quản lý thuế là đảm bảo sự tuân thủ thuế tự nguyện của người nộp thuế. Nhưng trên thực tế, một số cá nhân có xu hướng tránh xa trách nhiệm thuế của mình (Kirchler và cộng sự, 2014)." [LA-059]
4. **Mở bằng mốc lịch sử đối nghịch hoặc biến chuyển hệ hình lý thuyết** (điển hình ở Lịch sử & Văn học):
   > "Với Hiệp ước Patenôtre (6.6.1884), triều đình nhà Nguyễn đã đầu hàng thực dân Pháp xâm lược. Tuy nhiên, người dân Nam Kỳ giàu lòng yêu nước vẫn cùng nhân dân Bắc Kỳ, Trung Kỳ vùng lên đấu tranh." [LA-128]
   > "Trong nhiều thập niên trở lại đây, Việt Nam đã có nhiều thay đổi vượt bậc về kinh tế, xã hội. Cuộc đổi mới toàn diện nền kinh tế năm 1986, sau đó là mốc sự kiện Việt Nam gia nhập WTO cùng nhiều chính sách mới đã tạo điều kiện thuận lợi, nhanh chóng giúp Việt Nam phát triển từ một trong những quốc gia nghèo nhất trên thế giới trở thành quốc gia thu nhập trung bình thấp." [LA-045]

### 1C. Phân tầng tiêu mục có chức năng tư duy

Kiểm đếm **3.105 tiểu mục đánh số** (`1.1`, `2.1.2`,...) trên 191 đơn vị chương cho thấy hai lớp tiểu mục phối hợp chặt chẽ:
- **Tiểu mục chức năng chuẩn hóa (28,6% — 888 tiểu mục):** neo khung xương lập luận bắt buộc (*Tính cấp thiết, Tổng quan nghiên cứu, Khoảng trống nghiên cứu, Khái niệm, Đặc điểm, Thực trạng, Nguyên nhân, Giải pháp, Tiểu kết chương*).
- **Tiểu mục chủ đề – phân tích (71,4% — 2.217 tiểu mục):** mang trực tiếp nội hàm chuyên môn hoặc mệnh đề luận điểm ở cấp tiểu mục bậc 3 (ví dụ trong Luật học: *"Thứ ba, nhiều dự án BĐS du lịch trong thời gian qua chưa đủ điều kiện huy động vốn nhưng CĐT cố tình vi phạm"* [LA-003]; hay trong Kinh tế lượng: *"2.2.2. Tác động của hội nhập tài chính đến đói nghèo qua kênh tăng trưởng kinh tế"*).

### 1D. Kiến trúc Kết luận luận án: Vượt lên tóm tắt bằng "Tự nhận diện Hạn chế & Hướng mở"

Khác với văn bản hành chính chỉ chốt khẩu hiệu, các luận án tiến sĩ chuẩn mực (đặc biệt ở khối Kinh tế, Quản trị, Tâm lý, Giáo dục) kết thúc chương cuối bằng cấu trúc **3 tầng**: *(i) Tổng hợp các đóng góp mới (lý luận & thực tiễn) → (ii) Khẳng định hàm ý chính sách/quản trị phân theo chủ thể → (iii) Thẳng thắn chỉ rõ hạn chế của dữ liệu/mô hình và mở hướng nghiên cứu tiếp theo*:
> "Những kết luận được rút ra từ kết quả nghiên cứu của luận án là phù hợp với thực tế tại Việt Nam nhưng do hạn chế về nguồn số liệu hiện có nên đây chỉ là bước khởi đầu và việc giải thích nguyên nhân của những hạn chế của những kết luận rút ra chưa có điều kiện nghiên cứu một cách đầy đủ. Hy vọng những hạn chế của luận án sẽ được giải thích đầy đủ hơn trong những nghiên cứu tiếp theo." [LA-027]
> "Bên cạnh các đề xuất, chương 5 cũng đã chỉ ra những đóng góp của luận án cả về mặt lý luận và thực tiễn, đồng thời nêu ra những hạn chế hiện hành còn tồn tại, mở ra các hướng nghiên cứu tiếp theo trong tương lai." [LA-058]

---

## Tầng 2: Kiến trúc Lập luận & Tu từ Học thuật (Argumentation Architecture & Rhetoric)

### 2A. Chuỗi Toulmin (Luận điểm → Luận cứ → Cầu chứng minh → Điều kiện hóa → Phản biện)

Trong văn luận án Việt Nam xuất sắc, tác giả **không bao giờ "nhảy cóc"** từ một con số hay một điều luật sang kết luận chính sách. Cầu chứng minh (Warrant) được thiết lập bằng cơ chế đối chiếu cơ chế kinh tế/pháp lý/tâm lý, rồi điều kiện hóa (Qualifier) bằng khung phạm vi:

- **Minh họa chuỗi Toulmin hoàn chỉnh trong Kinh tế học (`[LA-025]`):**
  1. *Luận cứ (Grounds):* `"Trong giai đoạn 1995-2018, cơ cấu lao động của Việt Nam chuyển dịch nhanh hơn gấp 2,4 lần cơ cấu VA"`
  2. *Luận điểm (Claim):* `"điều đó phản ánh tính kém hiệu quả của chuyển dịch cơ cấu lao động và tính không phù hợp của chuyển dịch cơ cấu lao động so với thực trạng tăng trưởng kinh tế."`
  3. *Cầu chứng minh (Warrant):* `"Tuy nhiên, tốc độ tăng VA của nhóm ngành công nghiệp và dịch vụ chậm hơn tốc độ tăng lao động chứng tỏ các ngành này không phát triển kịp thời, năng lực kinh tế của các ngành này không tăng kịp để đón nhận lao động được chuyển dịch từ các ngành nông nghiệp sang."`
  4. *Hệ quả quy kết (Backing/Consequence):* `"Điều đó làm cho năng suất lao động của các ngành công nghiệp và dịch vụ có xu hướng tăng chậm hoặc giảm xuống, tỷ lệ thất nghiệp thành thị có xu hướng tăng nhanh."` [LA-025]

### 2B. Năm sơ đồ lập luận đặc trưng trong Luận án Tiến sĩ Việt Nam

| Sơ đồ lập luận | Tín hiệu ngôn ngữ đo được (`metrics_report.json`) | Cơ chế vận hành trong ngữ liệu |
|---|---|---|
| **1. Độ vênh / Mâu thuẫn nội tại** (chủ trương vs. nghị định; luật này vs. luật kia; lượng vs. chất) | `arg_paradox_gap`: **54,5% df** (330 lượt; 0,89/10k) | Đặt song song hai văn bản/con số đối lập rồi chỉ ra điểm xung đột trực tiếp |
| **2. Nhân – quả đa tầng** (biểu hiện → nguyên nhân trực tiếp → căn nguyên thể chế/lịch sử) | `arg_warrant_he_qua`: **85,9% df** (1.164 lượt; 3,15/10k); `arg_warrant_so_di`: **16,2% df** | Tách rạch ròi triệu chứng bề mặt khỏi nguyên nhân nguồn lực, chế tài và cơ chế thực thi |
| **3. Khu biệt khái niệm & Định khung** ("A không đồng nhất với B"; "hiểu theo nghĩa hẹp") | `arg_conceptual_distinction`: **63,9% df** (370 lượt; 1,00/10k) | Gỡ nhiễu thuật ngữ dễ nhầm lẫn trong đời thường trước khi vận dụng đo lường |
| **4. Đối chuẩn quốc tế có điều kiện hóa** (kinh nghiệm ngoại → điều kiện Việt Nam → biên độ áp dụng) | `arg_intl_benchmark`: **46,6% df** (263 lượt; 0,71/10k) | Phản đối sao chép cơ học; luôn gắn bộ lọc văn hóa tập thể, thể chế và trình độ thị trường |
| **5. Nhượng bộ – Phản biện kiểm soát** ("Mặc dù / Không thể phủ nhận... Tuy nhiên / Song...") | `arg_concession_tuy_nhien`: **98,4% df** (6,57/10k); `arg_concession_mac_du`: **86,9% df** (2,30/10k); `arg_rebuttal_trai_lai`: **68,6% df** (1,29/10k) | Thừa nhận giá trị hợp lý của quan điểm đối lập/thành tựu hiện hữu trước khi lật biên giới hạn |

**Ví dụ nguyên văn cho từng sơ đồ lập luận:**

- **Sơ đồ 1 — Lập luận từ mâu thuẫn nội tại văn bản luật:**
  > "Pháp luật hiện hành đang thể hiện sự mâu thuẫn trong việc quy định hình thức trách nhiệm do vi phạm hợp đồng. Theo quy định tại Điều 16 Luật Kinh doanh BĐS năm 2014 thì việc phạt và bồi thường thiệt hại do bên mua, bên nhận chuyển nhượng, bên thuê, bên thuê mua chậm tiến độ thanh toán hoặc bên bán, bên chuyển nhượng, bên cho thuê, bên cho thuê mua chậm tiến độ bàn giao bất động sản do các bên thỏa thuận và phải được ghi rõ trong hợp đồng." [LA-003]
  > "Tuy nhiên, Điều 18 Luật Kinh doanh BĐS lại quy định những nội dung hợp đồng mua bán, cho thuê, cho thuê mua nhà, công trình xây dựng phải có, trong đó nêu rõ hợp đồng phải có thỏa thuận phạt mà vấn đề bồi thường thiệt hại không “phải có”. Như vậy, có thể thấy chính trong nội tại Luật Kinh doanh BĐS đã có sự mâu thuẫn." [LA-003]

- **Sơ đồ 2 — Lập luận nhân–quả đa tầng (Thực trạng → Nguyên nhân cấu trúc → Gánh nặng hệ thống):**
  > "Thực trạng này xuất phát từ nguyên nhân là đối với các cơ sở chưa đăng ký kinh doanh cơ quan thuế chưa đủ nguồn lực để quản lý một phần do chưa có chế tài xử lý còn chưa phù hợp, nên công tác quản lý thuế đối với các cơ sở SXKD cá thể còn bất cập và hạn chế." [LA-061]
  > "Bên cạnh đó, lực lượng quản lý mỏng, không đủ nhân lực và tài lực để thanh tra, kiểm tra, xử phạt đối với những hành vi trốn thuế, gian lận thuế, cũng như chế tài phạt chưa đủ sức răn đe nên nhiều cơ sở chưa thực hiện việc đăng ký thuế. Điều này đặt gánh nặng cho ngành Thuế trong công tác quản lý thu ngân sách nhà nước." [LA-061]

- **Sơ đồ 3 — Lập luận khu biệt khái niệm (Tâm lý học & Ngôn ngữ học):**
  > "Trong thực tế sử dụng từ ngữ tiếng Việt, hai khái niệm “động cơ” và “động lực” thường được dùng thay thế nhau vì có sự đan xen nhất định. Tuy nhiên, nội hàm của của động cơ và động lực không hoàn toàn giống nhau." [LA-144]
  > "Nhưng cần nhấn mạnh rằng, lệch chuẩn, phi chuẩn không hoàn toàn trùng với “sai”, “không đúng”. Vì thực tế cho thấy, nhiều trường hợp cách nói lệch chuẩn hay phi chuẩn ở giai đoạn này lại trở thành chuẩn của gia đoạn khác; cũng vậy, thói quen ngôn ngữ có thể làm cho không ít trường hợp lệch chuẩn trở thành thường dùng, quen dùng và trở thành chuẩn." [LA-111]

- **Sơ đồ 4 — Đối chuẩn quốc tế có điều kiện hóa văn hóa – thể chế:**
  > "Những phân tích trên cho thấy bối cảnh văn hóa giữa khu vực tư và khu vực công, cũng như môi trường thể chế ở mỗi quốc gia là yếu tố quan trọng tác động đến nhận thức và hành vi của NLĐ. Do đó, những nghiên cứu về QTNL nói chung, mối quan hệ giữa đánh giá và ĐLLV nói riêng xuất phát từ châu Âu hay Hoa Kỳ là các quốc gia phát triển, có nền văn hóa cá nhân cao cần phải được điều chỉnh thích hợp trước khi ứng dụng vào các quốc gia đang phát triển và có nền văn hóa tập thể như Việt Nam." [LA-079]

- **Sơ đồ 5 — Nhượng bộ – Phản biện sắc bén trong Lý luận văn học & Lịch sử:**
  > "Nếu chỉ thu hẹp cách hiểu theo một nghĩa đơn nhất, cho rằng sự kiện chấn thương là những biến cố khốc liệt xảy đến trong cuộc đời con người (chiến tranh, thảm họa), vô hình trung, một bộ phận văn học viết về bạo lực trong đời sống thường nhật sẽ bị gạt ra khỏi dòng chảy văn học chấn thương." [LA-133]
  > "Dĩ nhiên, không một lí thuyết nào là vạn năng, nhưng bản thân mỗi lí thuyết đều gợi dẫn những hướng tìm tòi cần thiết. Thành tựu nghiên cứu văn học ở Việt Nam trong khoảng ba thập niên gần đây đã chứng minh điều đó." [LA-132]

---

## Tầng 3 (TRỌNG TÂM 2): Kiến trúc Đoạn văn & Giải phẫu 5 Kiểu Đoạn Đặc trưng của Luận án Tiến sĩ

### 3A. Thống kê độ dài, nhịp độ và mô hình tổ chức đoạn theo tiểu thể loại & khối ngành

| Phân tầng ngữ liệu | TB tiếng/đoạn | Trung vị tiếng | TB câu/đoạn | % đoạn có trích dẫn | % đoạn có số liệu | Đặc trưng nhịp đoạn |
|---|---:|---:|---:|---:|---:|---|
| **Toàn luồng (23.779 đoạn)** | **151,6** | **114** | **3,60** | 15,0%* | 5,4%* | Cân bằng giữa đoạn triển khai sâu (120–250 tiếng) và đoạn chốt/dẫn ngắn (40–80 tiếng) |
| `mo_dau_tong_quan` | 149,0 | 117 | 3,50 | **36,3%** | 3,4% | Mật độ trích dẫn liên văn bản cao nhất toàn luận án |
| `co_so_ly_luan` | **157,1** | **121** | **3,78** | 25,4% | 6,7% | Đoạn dài nhất do phải định nghĩa, khu biệt và nối học thuyết |
| `thuc_trang_ket_qua` | 144,4 | 106 | 3,60 | 9,2% | **17,4%** | Đoạn gọn hơn, xoay quanh bình giải bảng biểu/hồi quy/thực tế |
| `giai_phap_ket_luan` | 155,8 | 113 | 3,58 | 12,7% | 7,7% | Đoạn dài vừa, câu phức kiến nghị kèm điều kiện thực thi |
| **Luật học (HLU)** | **182,3** | **146** | 3,67 | 9,4% | 6,1% | Đoạn dài nhất trong 4 khối ngành; mật độ quy phạm/điều khoản dày |
| **KHXH&NV (Sử–Văn–Ngôn ngữ)** | 174,3 | 128 | **4,74** | 24,1% | 7,3% | Nhiều câu/đoạn nhất (~4,7 câu) do câu ngắn gọn (36,7 tiếng) nối thành trường luận |
| **Kinh tế – Chính sách – Quản lý** | 142,3 | 110 | 3,31 | **24,6%** | **12,4%** | Đoạn súc tích, bám chặt biến số và kiểm định |
| **Giáo dục & Tâm lý học** | **128,9** | **93** | **3,24** | 12,9% | 5,5% | Đoạn ngắn gọn nhất, giàu phân mục quy trình sư phạm/thực nghiệm |

*\*Lưu ý phương pháp đo:* Ở bảng trên, dòng `Toàn luồng` lấy chuẩn regex bảo thủ của `corpus_analyzer.py` (yêu cầu ký hiệu đơn vị `%`/`tỷ`/`triệu`), còn 4 dòng tiểu thể loại và 4 dòng khối ngành lấy bộ nhận diện mở rộng của `doctoral_deep_dive.py` (tính cả giá trị thống kê `p <`, hệ số hồi quy và trích dẫn tích hợp `Tác giả (Năm)`).

Về **mô hình tổ chức đoạn văn** (`paragraph_openings_pct` và `paragraph_closings_pct`):
- **Diễn dịch (Deductive — chủ đạo ~60–65%):** mở trực tiếp bằng câu chủ đề (`topical_subject_direct` 68,6%) hoặc khung đề phạm vi (`khung_de_framing_adjunct` 16,1%), theo sau là triển khai bằng chứng/luận giải (`elaborative_or_evidence_closure` 79,3%).
- **Tổng – Phân – Hợp (Synthesis-Frame — ~15–20%):** xuất hiện dày đặc ở đoạn Tiểu kết, đoạn Khái niệm và đoạn Đánh giá thực trạng, kết bằng câu đúc kết (`synthesis_closure` 2,5%), hệ quả (`consequence_or_implication_closure` 5,2%) hoặc câu chốt ngắn ≤ 18 tiếng (`short_punchline_closure` 9,6%).
- **Song hành phân tầng (`frame_enumerator` 6,5%):** dùng chuỗi *"Thứ nhất… Thứ hai… Thứ ba…"* (**91,6% df**, 6,13/10k) và *"Một là… Hai là… Ba là…"* (**53,4% df**, 1,36/10k) để tách các nhóm nhân tố, bất cập hoặc giải pháp ngang cấp.
- **Móc xích tuyến tính & Quy nạp (~10–15%):** đặc biệt phổ biến ở đoạn *Khung khái niệm* (điểm từng học giả rồi quy nạp định nghĩa công cụ của luận án) và đoạn *Diễn giải dữ liệu* (nêu số liệu bảng → so sánh → chốt kết luận *"Điều này cho thấy..."*).

### 3B. Giải phẫu vi mô 5 kiểu đoạn xương sống của Luận án Tiến sĩ

#### Kiểu 1: Đoạn Tiểu kết / Kết luận chương (`Tiểu kết chương` / `Kết luận chương`)

Phát hiện tường minh trong **72 đơn vị chương** trải khắp 5 trường đại học, với cấu trúc định lượng ổn định đáng kinh ngạc:
- **Dung lượng chuẩn:** Trung bình **3,7 đoạn văn / 563,4 tiếng** (thường 2–4 đoạn cho một chương 15.000–25.000 tiếng, chiếm ~2–3% độ dài chương).
- **Cấu trúc 3 nước đi bắt buộc (3-Move Chapter Closure):**
  * **Bước 1 — Điểm chốt hồi cố (Retrospective Recap — 38,9% tường minh, còn lại ngầm qua tóm lược kết quả):** gọi tên lại nhiệm vụ cốt lõi mà chương vừa hoàn tất (dùng thì hoàn thành `"đã trình bày"`, `"đã hệ thống hóa"`, `"đã phân tích"`).
  * **Bước 2 — Đúc kết giá trị tổng hợp (Analytical Synthesis — 44,4% tường minh):** KHÔNG lặp lại mục lục một cách cơ học mà rút ra **kết luận nhận thức then chốt** (ví dụ: sự phân hóa tác động theo nhóm nước, 3 kết luận nền tảng, hay khoảng trống đã xác định).
  * **Bước 3 — Cầu nối dự báo sang chương kế tiếp (Prospective Bridge — có mặt ở 83,3% số Tiểu kết chương!!):** biến kết quả chương $N$ thành tiền đề/căn cứ cho chương $N+1$.

**Trích dẫn nguyên văn đối chứng liên ngành:**
- *Kinh tế lượng (NEU — mẫu mực 3 bước khép kín):*
  > "Kết quả nghiên cứu định lượng về tác động của hội nhập tài chính đến tình trạng nghèo đói của các nhóm quốc gia đang phát triển khu vực Châu Á có các mức thu nhập bình quân đầu người khác nhau là không giống nhau. Kết luận quan trọng nhất là hội nhập tài chính tác động tích cực nhất đến nhóm quốc gia có mức thu nhập trên trung bình và yếu nhất đối với các quốc gia có mức thu nhập trung bình, hoàn toàn phù hợp với nghiên cứu định tính ở Chương 3. Dựa trên các kết quả hữu ích thu thập được thông qua phương pháp nghiên cứu định lượng, các khuyến nghị nhằm tăng cường lợi ích của hội nhập tài chính đến quá trình giảm đói nghèo sẽ được đưa ra ở Chương 5 của luận án." [LA-053]
- *Tài chính – Ngân hàng (NEU — Tiểu kết Chương Phương pháp có cầu nối 2 vế):*
  > "Việc thiết kế, xây dựng và lựa chọn được các phương pháp nghiên cứu phù hợp để giải quyết được các câu hỏi nghiên cứu đạt được mục tiêu nghiên cứu có ý nghĩa quan trọng quyết định đến chất lượng của kết quả nghiên cứu đảm bảo tính tin cậy và có giá trị khoa học. Các nội dung nghiên cứu ở Chương này cũng là cơ sở khoa học cho việc bình luận và luận giải các kết quả nghiên cứu ở Chương sau." [LA-096]
- *Luật học (HLU — Tiểu kết Chương 1 định hướng toàn luận án):*
  > "Trên cơ sở hệ thống các công trình nghiên cứu ở trong nước và ở nước ngoài, luận án đã chỉ rõ những vấn đề đã thống nhất có liên quan đến đề tài mà luận án sẽ kế thừa và tiếp tục phát triển; những vấn đề đang còn nhiều ý kiến khác nhau và những vấn đề chưa được đề cập đến mà luận án cần tập trung giải quyết." [LA-001]
  > "Phù hợp với mục tiêu nghiên cứu của luận án, NCS đã xác định lý thuyết nghiên cứu, các câu hỏi nghiên cứu và giả thuyết nghiên cứu. Đây sẽ là định hướng cho quá trình nghiên cứu đề tài của NCS." [LA-001]
- *Ngôn ngữ học & Văn học nước ngoài (HNUE — Tiểu kết tổng hợp + xác lập khoảng trống + dẫn sang chương sau):*
  > "Dù có một số công trình nghiên cứu đề cập đến hát Xoan Phú Thọ ở các góc độ lịch sử, xã hội, văn hóa và nghệ thuật nhưng chưa có bất cứ một công trình nào có hướng nghiên cứu về đặc điểm ca từ hát Xoan Phú Thọ (từ góc độ Ngôn ngữ học)." [LA-117]
  > "Những kết luận trên là những kết luận rất nền tảng trong việc nghiên cứu về tương quan giữa thơ haiku và tranh mặc hội. Trên cơ sở đó, luận án triển khai nghiên cứu những biểu hiện cụ thể của Thiền tính trong thơ haiku và tranh mặc hội ở hai phương diện: cảm thức thẩm mĩ Thiền - phương thức nghệ thuật Thiền." [LA-136]

#### Kiểu 2: Đoạn Dẫn nhập chương (Chapter Advance Organizer)

Trong số các đơn vị chương có đoạn dẫn nhập tường minh ngay dưới tên chương (*n* = 26 đơn vị tiêu biểu), **65,4%** mở bằng **cầu nối hồi cố** (`trên cơ sở...`, `nếu như trọng tâm của chương hai là...`) và **34,6%** vẽ **bản đồ cấu trúc nội bộ** của chương. Ngữ liệu cho thấy **2 mẫu hình dẫn nhập chương rõ nét**:

- **Mẫu 2A — Dẫn nhập Bản đồ tuyến tính (Kinh tế, Tâm lý, Giáo dục, Ngôn ngữ):** Ngắn gọn (1 đoạn, 70–130 tiếng), nêu rõ 2–4 nhiệm vụ hoặc cấu trúc mục của chương:
  > "Trong Chương 3 luận án sử dụng mô hình kinh tế lượng với số liệu mảng để ước lượng tác động của chính sách giảm nghèo (Trường hợp CT135) đến thu nhập và tiếp cận các dịch vụ y tế, giáo dục của hộ nghèo. Cấu trúc của Chương gồm các phần: 3.1. Phương pháp mô hình số liệu mảng; 3.2. Dữ liệu sử dụng; 3.3. Mô hình đánh giá và cuối cùng là tóm tắt Chương." [LA-042]
  > "Trong chương này, nghiên cứu sinh sẽ hướng đến việc: (i) tổng hợp sự phát triển của CSR, (ii) trình bày các học thuyết nền tảng sẽ sử dụng phục vụ cho phân tích mối quan hệ giữa CSR đối với NV và CK của NV với tổ chức." [LA-072]
  > "Trên cơ sở mục đích, nhiệm vụ nghiên cứu của đề tài, trong chương này, chúng tôi tập trung làm sáng tỏ 4 nội dung chính là: Thực trạng ĐCHT bên trong của học sinh THCS. So sánh ĐCHT bên trong theo các lát cắt: giới tính, khối lớp, trường, học lực và tình trạng kinh tế gia đình." [LA-146]
- **Mẫu 2B — Dẫn nhập Bản lề Liên chương + Câu hỏi dẫn dắt + Khung nền (KHXH&NV đỉnh cao):** Khởi đầu bằng mệnh đề đối chiếu `Nếu như chương trước... thì chương này...`, đặt 1–2 câu hỏi nghiên cứu bản lề rồi chốt 3 trụ lý thuyết của chương:
  > "Nếu như trọng tâm của chương hai là ở cái nhìn nhân học của Faulkner về căn tính cộng đồng thì chương này tập trung vào sự diễn giải của nhà văn về nhân tính (human nature) - một trong những phạm trù căn cốt của nhân học triết học. Câu hỏi mà chúng tôi theo đuổi là: Với tư cách một nghệ sĩ, Faulkner đã có những diễn giải riêng về nhân tính như thế nào? Những diễn giải đó, đến lượt chúng, được định vị hoặc góp thêm tiếng nói vào lịch sử những quan niệm nhân học về con người ra sao?" [LA-182]

#### Kiểu 3: Đoạn Khung khái niệm & Xác lập Khái niệm Công cụ (`co_so_ly_luan`)

Đây là một trong những kiểu đoạn có kỷ luật hình thức cao nhất của luận án tiến sĩ Việt Nam. Thay vì trích chép một định nghĩa từ điển đơn lẻ, học giả triển khai theo **chuỗi 3 bước quy nạp – tổng hợp**:
1. **Bước 1 (Đặt vấn đề thuật ngữ / Điểm các quan niệm tiền nhiệm hoặc từ nguyên/văn bản luật):** thừa nhận tính đa diện hoặc chiết tự/đối chiếu 2–3 học giả tiêu biểu.
2. **Bước 2 (Khu biệt thuộc tính cốt lõi / Tách lớp nghĩa rộng – nghĩa hẹp):** đối chiếu điểm đồng – điểm dị giữa các cách tiếp cận.
3. **Bước 3 (Xác lập khái niệm công cụ của luận án):** dùng công thức neo phạm vi *"Từ những phân tích trên đây, trong luận án này, khái niệm X được hiểu là..."* hoặc *"Trên cơ sở kế thừa..., trong luận án này, X được hiểu theo nghĩa hẹp..."*.

**Trích dẫn nguyên văn:**
> "Từ các quan điểm nêu trên, có thể hiểu: “Cơ cấu ngành kinh tế là tập hợp tất cả các ngành kinh tế và mối quan hệ tương quan giữa các ngành thể hiện ở vai trò, vị trí và tỷ trọng của mỗi ngành trong tổng thể nền kinh tế quốc dân. Mối quan hệ này được hình thành trong những điều kiện kinh tế- xã hội nhất định, luôn vận động và hướng vào những mục tiêu cụ thể”." [LA-025]
> "Hiểu biết tài chính trên thế giới hiện nay có rất nhiều định nghĩa và chưa có một định nghĩa chính thống nào. Một số định nghĩa về hiểu biết tài chính như sau là “ mức độ đo lường cá nhân có thể hiểu và sử dụng thông tin liên quan đến tài chính” (Huston (2010))." [LA-108]
> "Từ những phân tích trên đây, trong luận án này khái niệm “chính sách thúc đẩy các hình thức hợp tác liên kết trong sản xuất - tiêu thụ sản phẩm” có thể được hiểu như sau: Chính sách thúc đẩy các hình thức hợp tác liên kết trong sản xuất - tiêu thụ sản phẩm là tổng thể các quan điểm, mục tiêu, nguyên tắc, công cụ và biện pháp mà chính phủ (trung ương và chính quyền các địa phương) ban hành và thực thi để tạo điều kiện phát triển các hình thức hợp tác, liên kết sản xuất- chế biến- tiêu thụ sản phẩm nhằm đạt các mục tiêu kinh tế, xã hội đã đề ra." [LA-037]
> "Trên cơ sở kế thừa các khái niệm về kiểm soát quyền lực nhà nước đã được các nhà nghiên cứu sử dụng trong các công trình khoa học pháp lý Việt Nam, trong luận án này, kiểm soát quyền lực nhà nước được hiểu theo nghĩa hẹp: “là toàn bộ những hoạt động xem xét, theo dõi, đánh giá, những biện pháp mà thông qua đó có thể ngăn ngừa, loại bỏ những nguy cơ, những việc làm sai trái của Nhà nước, cơ quan, nhân viên Nhà nước trong việc tổ chức và thực hiện quyền lực nhà nước, bảo đảm cho quyền lực nhà nước được tổ chức và thực hiện đúng mục đích mong muốn và đạt được hiệu quả cao” [47]." [LA-009]
> "Về mặt thuật ngữ, “hương ước” là một thuật ngữ Hán - Việt, trong đó “hương” là làng, quê; “ước” là giao kèo, thỏa thuận, quy ước; “hương ước” là những những giao kèo, thỏa thuận, quy ước của cộng đồng làng [106]. Như vậy, có thể hiểu, hương ước là tổng thể các quy tắc xử sự điều chỉnh các quan hệ xã hội trong phạm vi một làng." [LA-006]

#### Kiểu 4: Đoạn Phân tích Thực trạng – Nguyên nhân & Diễn giải Dữ liệu (`thuc_trang_ket_qua`)

Khác với báo cáo thống kê đơn thuần chỉ liệt kê số, đoạn thực trạng–nguyên nhân trong luận án tiến sĩ tốt luôn vận hành theo **4 bước kín**: *(1) Khái quát xu hướng/thực trạng → (2) Neo bằng chứng cụ thể (số liệu đa mốc thời gian / trích phỏng vấn sâu / vụ việc thực tiễn) → (3) Bước ngoặt tương phản/đánh giá bất cập ("Tuy nhiên...") → (4) Lý giải cơ chế hoặc căn nguyên ("Điều này cho thấy..." / "Nguyên nhân có thể do...")*:

> "Số người lao động qua đào tạo nghề cao nhất đã chuyển dịch từ nhóm tuổi 50-54 năm 2014 sang nhóm tuổi từ 15-24 tuổi vào năm 2016, khi số lượng người lao động qua đào tạo nghề nhiều nhất vào năm 2016 lên tới 61.140 người, chiếm gần 30% số lao động được đào tạo tạo nghề trong năm, đồng thời tăng 17.429 lao động so với năm 2014. Điều này cho thấy, năm 2016 chính sách đào tạo nghề của chính phủ đang tập trung vào đối tượng là lao động trẻ. Tuy vậy, đến năm 2018 ở nhóm tuổi này chỉ còn 13.529 lao động được đào tạo nghề, giảm tới hơn 77% so với năm 2016." [LA-030]
> "Kết quả tổng hợp nội dung phỏng vấn sâu và thảo luận nhóm về vấn đề điều tiết giá trị đất gia tăng nổi lên 02 điểm chính: (i) Nhà nước hiện nay chưa thực hiện điều tiết thỏa đáng phần giá trị đất gia tăng; (ii) Nguyên nhân của thực trạng này xuất phát từ bất cập của quy định chính sách và quá trình tổ chức thực thi triển khai chính sách điều tiết." [LA-085]
> "Cô L.Q – Cán bộ quản lý trường MN T.N trao đổi rằng, trường có tổ chức các thời điểm cho cha mẹ và trẻ đến lớp làm quen dần nhưng kết quả không như mong đợi. Nguyên nhân có thể do cách thực hiện thực sự chưa hiệu quả: cha mẹ và trẻ đến lớp làm quen với cô nhưng không có thời gian cha mẹ rút dần để trẻ làm quen với cô nên khi đi học chính thức trẻ vẫn khóc rất nhiều." [LA-163]

#### Kiểu 5: Đoạn Giải pháp & Kiến nghị có Luận cứ (`giai_phap_ket_luan`)

Điểm phân biệt rõ nhất giữa kiến nghị của luận án tiến sĩ với kiến nghị cảm tính/sáo rỗng kiểu AI là **liên kết chứng cứ 3 tầng**: *(1) Neo ngược trực tiếp vào bất cập ở Chương 3 hoặc giả thuyết đã kiểm định có ý nghĩa thống kê → (2) Xác định cụ thể công cụ/điều luật sửa đổi hoặc lộ trình 2 pha ("Trước mắt... Về lâu dài...") → (3) Nêu rõ mục tiêu hệ quả và ranh giới điều kiện (tránh cực đoan)*:

- *Kiến nghị neo trực tiếp vào giả thuyết đã kiểm định (NEU — Quản trị nhân lực công):*
  > "Giả thuyết H1 được chứng minh gợi ý cho các NQL rằng để nâng cao ĐLLV của CC ở Việt Nam trong bối cảnh ĐGTTCV cần có những giải pháp nâng cao nhận thức của CC về công bằng trong ĐGTTCV thông qua 4 khía cạnh: (1) Bảo đảm sự CB về phân phối trong ĐGTTCV (liên quan đến nhận thức về sự CB trong KQĐG, xếp loại); (2) Bảo đảm sự CB về thủ tục trong ĐGTTCV (liên quan đến thể chế đánh giá, như chính sách, quy chế, quy định, quy trình ĐG); (3) Bảo đảm sự CB về tương tác trong ĐGTTCV (liên quan đến ứng xử của NQL với công chức trong ĐGTTCV); (4) Bảo đảm sự CB về thông tin trong ĐGTTCV (liên quan đến việc cung cấp thông tin, giải thích, phản hồi về đánh giá,...)." [LA-082]
- *Kiến nghị phân lộ trình "Trước mắt – Về lâu dài" & neo điều luật cụ thể (HLU — Luật Kinh tế):*
  > "Như đã phân tích tại Chương 3 của luận án, cơ chế tiếp cận đất đai từ thị trường hiện chưa đảm bảo được quyền tự do kinh doanh đối với doanh nghiệp, chưa tuân thủ các quy luật của thị trường mà đang bị chi phối sâu bởi cơ chế hành chính với quá nhiều các quy định về quy trình, thủ tục, giấy phép còn hoặc những điều kiện ràng buộc quá khiên cưỡng." [LA-004]
  > "Trước mắt, cần thống nhất một phương pháp định giá đất theo cơ chế hành chính để bồi thường, giải phóng mặt bằng theo công thức giá đất phê duyệt hàng năm nhân với hệ số cao nhất là 5 để minh bạch, hài hoà lợi ích, thu hẹp khoảng cách giá đất giữa các tỉnh, thành phố giáp ranh, khơi thông công tác bồi thường, giải phóng mặt bằng - bước khó nhất trong các thủ tục triển khai dự án, nhất là các dự án BĐS du lịch quy mô lớn. Về lâu dài, cần hướng đến cơ chế hành chính (giá đất hàng năm) kết hợp với cơ chế thị trường (hệ số điều chỉnh hàng năm) để tính giá đất bồi thường, giải phóng mặt bằng." [LA-004]
- *Kiến nghị có điều kiện hóa ranh giới (NEU — Chính sách công, tránh cực đoan hóa giải pháp):*
  > "Tuyệt đối không thị trường hóa dạy nghề một cách tự do, không có sự kiểm soát, điều tiết của Nhà nước. Trong quá trình thúc đẩy công tác dạy nghề theo phương châm xã hội hóa, hiệu lực và hiệu quả quản lý của Nhà nước chỉ được phát huy khi các cơ sở đào tạo được thụ hưởng quyền tự chủ. Trách nhiệm quản lý nhà nước không được đồng nhất với trách nhiệm quản trị doanh nghiệp của cơ sở đào tạo." [LA-031]

---

## Tầng 4: Mạch lạc, Liên kết & Tiến triển Đề–Thuyết (Cohesion, Coherence & Information Flow)

### 4A. Tiến triển Đề–Thuyết (Theme–Rheme) & Quy luật Liên kết Ngầm áp đảo

Số liệu từ `metrics_report.json` trên **86.106 câu** và **23.779 đoạn** khẳng định một nguyên tắc cốt lõi của văn học thuật tiếng Việt bậc cao:
- **83,7% câu phi khởi đoạn vận hành KHÔNG cần liên từ mở câu** (`pct_noninit_sents_implicit_or_topical`), chỉ **16,3%** dùng liên từ tường minh (`Tuy nhiên`, `Do đó`, `Bên cạnh đó`...).
- Ở cấp **mở đầu đoạn văn** (`paragraph_openings_pct`), tỷ lệ dùng liên từ tường minh còn thấp hơn nữa — chỉ **5,5%**! Trong khi đó, **68,6%** đoạn mở trực tiếp bằng chủ đề (`topical_subject_direct`), **16,1%** mở bằng khung đề phạm vi/thời gian/góc nhìn (`khung_de_framing_adjunct`), và **6,5%** bằng khung liệt kê thứ bậc (`Thứ nhất`, `Một là`).
- Bất chấp tỷ lệ liên từ mở đầu đoạn thấp (5,5%), **90,8% cặp đoạn liền kề vẫn có cầu nối liên kết vững chắc** (`pct_inter_para_bridged`) nhờ ba cơ chế chủ lực:
  1. **Đề móc xích tuyến tính (`Rheme n → Theme n+1` = 52,0% cặp câu liền kề):** phần Thuyết (thông tin mới) ở cuối câu trước trở thành Đề (thông tin cũ) ở đầu câu sau.
  2. **Đề duy trì (`Constant Theme` = 50,3% cặp câu liền kề):** giữ nguyên đối tượng trung tâm qua 2–4 câu để đào sâu nhiều thuộc tính song song.
  3. **Danh từ bao quát hồi chỉ (Anaphoric Shell Nouns — `shell_encap` 7,73–10,53/10k tiếng tùy chương):** nén trọn vẹn lập luận câu/đoạn trước vào một danh ngữ chỉ định làm Đề cho câu/đoạn sau!

### 4B. Bản đồ Danh từ Bao quát Hồi chỉ (Shell Nouns) & Cầu nối Liên đoạn

| Nhóm phương tiện liên kết | Mã chỉ số (`metrics_report.json`) | DF (/191) | Tần suất / 10k tiếng | Vai trò tu từ |
|---|---|---:|---:|---|
| Danh từ bao quát `điều này / điều đó` | `coh_shell_dieu_nay` | **182 (95,3%)** | **5,40** | Nén cả mệnh đề dữ kiện/kết quả thành chủ ngữ lập luận |
| Danh từ bao quát `vấn đề/kết quả/xu hướng/cơ chế này` | `coh_shell_van_de_nay` | **161 (84,3%)** | **2,29** | Gán nhãn nhận thức cho đoạn trước (định danh nó là "kết quả", "hạn chế", "cơ chế") |
| Hồi chỉ văn bản `nêu trên / nói trên / trên đây` | `coh_backref_neu_tren` | **122 (63,9%)** | **1,20** | Ghim ngược về nhóm dữ liệu/luận điểm ở đoạn/mục ngay trước |
| Liên từ nhân–quả `do đó / vì vậy / vì thế` | `coh_explicit_do_do_vi_vay` | **191 (100%)** | **10,24** | Chốt hệ quả lập luận (cao gấp 3,8 lần `bên cạnh đó`!) |
| Liên từ chuyển hóa `từ đó / qua đó / trên cơ sở đó` | `coh_explicit_tu_do_qua_do` | **181 (94,8%)** | **5,02** | Nối luận cứ sang hàm ý, giải pháp hoặc bước phân tích kế tiếp |
| Liên từ bổ sung `ngoài ra` / `bên cạnh đó` / `hơn nữa` | `coh_explicit_ngoai_ra` / `ben_canh_do` / `hon_nua` | 84,3% / 82,2% / 65,4% | 2,73 / 2,60 / 1,04 | Bổ sung bình diện mới — **hạn chế dùng dày đặc ở đầu mọi đoạn** |

**Minh họa cầu nối Đề–Thuyết móc xích & danh từ bao quát hồi chỉ mượt không cần liên từ sáo:**
> "Thực tế đó cùng với hiệu quả thực tế của công tác vận hành và ảnh hưởng của đại dịch Covid-19 đã dẫn tới những điều chỉnh trong chính sách phân chia lợi nhuận trên thị trường." [LA-003]
> "Điều này xuất phát từ hệ thống thuế chưa đáp ứng và sự hiểu biết thấp về hệ thống thuế là nguyên nhân chính gây ra sự không tuân thủ của doanh nghiệp nhỏ và vừa. Vì vậy, các doanh nghiệp nhỏ và vừa cần được tạo môi trường thuận lợi, quản lý thuế đơn giản hiện đại giảm chi phí để tạo thuận lợi cho loại hình doanh nghiệp này phát triển phục vụ cho sự phát triển." [LA-188]
> "Sự thiếu vắng những quy định của pháp luật trong trường hợp trên đã tạo ra những “khoảng trống” để các nhà đầu tư lợi dụng trong quá trình làm thẩm định tài sản thế chấp là các dự án đầu tư BĐS du lịch." [LA-003]

---

## Tầng 5 (TRỌNG TÂM 1): Tổng quan Tài liệu Quy mô lớn, Đối thoại Liên văn bản & Dệt Dữ liệu

Đây là năng lực tạo nên đẳng cấp học thuật cao nhất của một luận án tiến sĩ (chiếm trung bình **21,3%** dung lượng toàn văn, khoảng **15.000–25.000 tiếng**). Dữ liệu phân tích trên toàn bộ **49 đơn vị `mo_dau_tong_quan`** (814.556 tiếng) và **191 đơn vị toàn luồng** giải mã hoàn chỉnh nghệ thuật tổng quan tài liệu của học giả Việt Nam.

### 5A. Hệ thống 4 Trục Phân loại Tổng quan Tài liệu Quy mô lớn (Literature Review Axes)

Để xử lý 100–300 công trình trong 25–45 trang mà không biến thành "bản liệt kê danh mục sách", các luận án tiến sĩ Việt Nam phân trục theo **4 nguyên tắc tổ chức** (thường **lồng ghép 2 tầng**):

| Trục phân loại | Số luận án áp dụng (trên 49 đơn vị `mo_dau_tong_quan`) | Tỷ lệ | Cơ chế lồng ghép điển hình |
|---|---:|---:|---|
| **1. Trục Chủ đề / Nhóm vấn đề / Biến số** | **37 / 49** | **75,5%** | Chia 2–4 nhóm công trình theo nội dung lõi hoặc nhóm nhân tố độc lập |
| **2. Trục Lý thuyết – Phương pháp** | **32 / 49** | **65,3%** | Tách nhánh *nghiên cứu lý thuyết* vs. *nghiên cứu thực nghiệm* (hoặc *định tính* vs. *định lượng*, *thang đo truyền thống* vs. *thang đo dòng tiền*) |
| **3. Trục Không gian (Nước ngoài / Trong nước)** | **25 / 49** | **51,0%** | Dùng làm khung tầng 1 (*1.1 Nghiên cứu ở nước ngoài → 1.2 Nghiên cứu ở trong nước*), bên trong mỗi tầng lại phân theo chủ đề |
| **4. Trục Thời gian / Giai đoạn** | **21 / 49** | **42,9%** | Phổ biến ở Lịch sử, Văn học, Ngôn ngữ và Luật học: chia theo mốc biến đổi thể chế/hệ hình lý thuyết |
| **Mục chốt: Đánh giá chung & Khoảng trống NC** | **29 / 49** | **59,2%** | Tiểu mục độc lập tổng kết 3 mảng: *Đã thống nhất (kế thừa) – Còn tranh luận – Chưa giải quyết (khoảng trống)* |

**Trích dẫn nguyên văn minh họa 4 cách phân trục tinh gọn:**
- *Phân trục theo 3 nhóm chủ đề đồng tâm từ rộng đến hẹp (Luật học — HLU):*
  > "Để phục vụ cho việc nghiên cứu đề tài luận án, tác giả thấy rằng cần tổng quan tình hình nghiên cứu ba nhóm công trình sau đây: Nhóm một: Các công trình nghiên cứu về quản lý nhà nước đối với thôn, làng; Nhóm hai: Các công trình nghiên cứu về vai trò của hương ước đối với việc tự quản của thôn, làng; và Nhóm ba: các công trình nghiên cứu về vai trò của hương ước trong việc quản lý nhà nước đối với thôn, làng vùng đồng bằng Bắc Bộ Việt Nam." [LA-005]
- *Phân trục theo 2 nhánh Lý thuyết vs. Thực nghiệm (Kinh tế học — NEU):*
  > "Chương 1 của luận án sẽ tổng quan các nghiên cứu nói trên với sự phân chia thành hai nhánh lớn: (1) các công trình nghiên cứu lý thuyết; và (2) các công trình nghiên cứu thực nghiệm về tác động của hội nhập tài chính đến tình trạng đói nghèo để xác định khoảng trống nghiên cứu, đối tượng và phạm vi nghiên cứu của luận án." [LA-051]
- *Phân trục theo 2 góc độ đo lường biến số (Kế toán – Tài chính — NEU):*
  > "Để cung cấp bức tranh tổng quát và đầy đủ nhất, tác giả đã tiến hành tổng quan theo 2 góc độ, gồm cả các nghiên cứu tập trung đo lường TTK theo các tỷ lệ truyền thống, gồm các chỉ tiêu CR, QR, CAR, CCC và gồm cả các nghiên cứu đo lường TTK theo tỷ lệ dòng tiền gồm CFR, CIC và CNCC." [LA-063]
- *Phân trục theo 3 giai đoạn diễn tiến hệ hình lý thuyết (Lý luận văn học — HNUE):*
  > "Từ khi ra đời đến nay, lí thuyết chấn thương đã có một diễn trình phát triển rất năng động trong bối cảnh học thuật của Hoa Kì và Châu Âu. Bắt nguồn từ một thuật ngữ được sử dụng trong lĩnh vực y học, được nhận diện thông qua hàng loạt triệu chứng về thể chất và thần kinh, chấn thương trở thành một khái niệm nổi bật trong ngành nghiên cứu nhân văn. Trong quá trình hình thành và phát triển, chúng tôi nhận thấy chặng đường của lí thuyết chấn thương có thể phân chia thành ba giai đoạn như sau:" [LA-132]

### 5B. Tổng hợp Liên văn bản (Synthesis) vs. Điểm danh từng nguồn (Listing)

Một phát hiện thực chứng cực kỳ đáng chú ý từ `doctoral_deep_metrics.json`:
- Trong `mo_dau_tong_quan`, **36,3%** đoạn văn chứa trích dẫn nguồn, và **18,9% đoạn văn trích dẫn từ 2 nguồn trở lên trong cùng một đoạn** — nghĩa là **52,1% các đoạn có trích dẫn đã thực hiện tổng hợp đa nguồn (multi-source synthesis)** thay vì chỉ tóm tắt từng bài riêng lẻ!
- Xét theo khối ngành: **Kinh tế – Chính sách – Quản lý** đạt tỷ lệ đoạn tổng hợp đa nguồn cao nhất (**13,0%** trên toàn bộ 99 đơn vị), tiếp theo là **KHXH&NV** (**11,5%**), **Giáo dục & Tâm lý** (**7,2%**), còn **Luật học** thiên về bình luận chuyên sâu từng công trình/chuyên khảo/bộ luật gắn với chú thích chân trang nên tỷ lệ trích ngoặc đa nguồn nội văn là **2,9%**.

**Bốn kỹ thuật tổng hợp liên văn bản (Synthesis Moves) rút ra trực tiếp từ ngữ liệu:**
1. **Gom nhóm theo hướng tiếp cận / trường phái lý thuyết (Taxonomic Grouping):**
   > "Xuất phát từ 2 quan điểm đánh giá về tính hiệu lực (phía cung và phía cầu), cho đến nay, các công trình nghiên cứu chỉ ra 2 cách tiếp cận chính để đo lường và đánh giá tính hiệu lực của KTNB. Theo phương pháp tiếp cận thứ nhất, tính hiệu lực của KTNB được xác định bởi sự phù hợp giữa kiểm toán và một số tiêu chuẩn phổ quát ngoại suy từ các đặc tính của nó (White, 1976). Từ cách tiếp cận này, Sawyer (1988) đã đưa ra năm tiêu chuẩn KTNB: sự phụ thuộc lẫn nhau, trình độ chuyên môn, phạm vi công việc, việc thực hiện công việc kiểm toán và quản lý của bộ phận KTNB. Cùng cách tiếp cận này còn có Anderson (1983) và Glazer và Jaenike (1980)." [LA-055]
2. **Gom cụm chứng cứ theo biến số / chuẩn đo lường (Multi-Citation Clustering):**
   > "Có nhiều nghiên cứu về các yếu tố tác động đến CPSD vốn của DN như các yếu tố tài chính doanh nghiệp (Stulz, 1999), sự không chắc chắn của chính sách kinh tế (Obenpong Kwabi và cộng sự, 2022), bất cân xứng thông tin (Duarte và cộng sự, 2008), chất lượng các khoản phải trả (Le và cộng sự, 2021)." [LA-184]
   > "Việc sử dụng thang đo PTBV dựa trên các chỉ tiêu của GRI được sử dụng khá phổ biến trong nhiều nghiên cứu trước đây về PTBVDN (Ng và Rezaee, 2012; Weber, 2017; García-Sánchez và Martínez-Ferrero, 2017; Swarnapali, 2017; Batista và Francisco, 2018; Pranugrahaning và cộng sự, 2021)." [LA-184]
3. **Đặt đối thoại trực diện giữa các kết quả trái chiều (Empirical Tension / Contradiction Synthesis):**
   > "Ngược lại, sử dụng tín dụng không chính thức là yếu tố làm gia tăng rào cản tiếp cận TDCT của các hộ gia đình. Tuy nhiên, trong nghiên cứu trước đó được thực hiện ở Đồng bằng sông Cửu Long của Phan (2013), tác giả lại chỉ ra rằng số tiền vay tín dụng phi chính thức làm tăng khả năng tiếp cận TDCT." [LA-107]
   > "Kết quả nghiên cứu cho thấy, TTK có tác động đa chiều đến HQTC của DN, tùy thuộc vào từng nền kinh tế, từng quốc gia, từng thời điểm và theo từng loại thước đo. Đó có thể là sự tác động thuận chiều, có thể là nghịch chiều, có thể là hỗn hợp và thậm chí là có nghiên cứu không tìm thấy tác động nào của TTK đến HQTC của DN." [LA-063]
4. **Kéo chuỗi diễn tiến lịch sử của một khái niệm xuyên nhiều thập kỷ (Diachronic Narrative Synthesis):**
   > "Theo quá trình phát triển nền kinh tế thị trường, đất đai đã dần chuyển từ là yếu tố sản xuất sang thành yếu tố của tiêu dùng và được sử dụng vào nhiều mục đích khác nhau (Hubacek & Vazquez, 2009). Do vậy, các chức năng và giá trị kinh tế của đất đai ngày càng được khẳng định và gia tăng cùng với sự phát triển của thị trường bất động sản (BĐS) (Piketty, 2014). Trong quá trình phát triển của hoạt động kinh tế - xã hội (KT-XH), giá trị đất đai ngày càng gia tăng do sự khan hiếm của đất đai và những kỳ vọng trong tương lai của người nắm giữ và SDĐ (Ryan-Collins, Lloyd, & Macfarlane, 2017)." [LA-083]

### 5C. Nghệ thuật Phê bình Mềm kiểu "Ghi nhận – Nhưng" (Soft Diplomatic Critique)

Trong văn hóa học thuật Việt Nam, đặc biệt ở bậc luận án tiến sĩ (nơi người đi trước thường là giáo sư đầu ngành hoặc thành viên hội đồng phản biện), học giả **tuyệt đối tránh phê phán gay gắt, bác bỏ cá nhân** (*"nghiên cứu X sai lầm/yếu kém"*). Thay vào đó, ngữ liệu chứng minh mô thức **"Ghi nhận – Kế thừa – Nhưng khoanh vùng giới hạn"** xuất hiện dày đặc (**292 lượt** mẫu phê bình mềm trong riêng 49 đơn vị `mo_dau_tong_quan`, tần suất **3,58/10k tiếng**, song hành với nhóm từ ghi nhận/kế thừa `lit_acknowledge_inherit` đạt **3,45/10k tiếng** — tỷ lệ cân bằng gần như **1 : 1**!).

**Cấu trúc 3 bước của Phê bình Mềm trong ngữ liệu thật:**
1. **Bước 1 — Ghi nhận đóng góp & Xác nhận giá trị kế thừa:** *"Các công trình trên đã góp phần hệ thống hóa..."*, *"Những nội dung của luận án là cơ sở quan trọng để NCS kế thừa..."*, *"Tuy đã trình bày khá đầy đủ về lý luận..."*.
2. **Bước 2 — Bước ngoặt nhượng bộ trang nhã:** *"Tuy nhiên,..."*, *"Mặc dù vậy,..."*, *"Song,..."*.
3. **Bước 3 — Khoanh vùng giới hạn khách quan theo 5 lý do không công kích:**
   - *(a) Giới hạn bối cảnh thời gian / luật cũ:*
     > "Những nội dung của luận án là cơ sở quan trọng để NCS kế thừa khi phân tích về pháp luật kinh doanh BĐS du lịch." [LA-001]
     > "Tuy nhiên, do luận án được thực hiện năm 2012, trước khi ban hành Luật kinh doanh BĐS năm 2014 nên nội dung chưa cập nhật với các quy định pháp luật hiện hành và thực tiễn thị trường trong gần 10 năm qua." [LA-001]
   - *(b) Giới hạn không gian / đối tượng nghiên cứu hẹp:*
     > "Tuy đã trình bày khá đầy đủ về lý luận, cũng như thực hiện khảo sát thực tiễn, xem xét và đánh giá các nhân tố ảnh hưởng đến kiểm toán nội bộ, song nghiên cứu còn bị giới hạn bởi phạm vi Ngân hàng Nông nghiệp và phát triển nông thôn Việt Nam, chưa có nhiều ý nghĩa tổng quan với loại hình ngân hàng nói chung và Ngân hàng thương mại cổ phần nói riêng." [LA-055]
   - *(c) Giới hạn góc độ chuyên ngành (lập luận liên ngành):*
     > "Tuy nhiên, đa phần các công trình nghiên cứu đề cập tới hương ước đều được triển khai trong bối cảnh nghiên cứu làng xã, do vậy, nặng về góc độ lịch sử - văn hóa - xã hội và thiếu một cái nhìn của khoa học luật học." [LA-005]
   - *(d) Giới hạn phương pháp luận (định tính thuần túy / thiếu bằng chứng định lượng):*
     > "Mặc dù vậy, nghiên cứu này tiếp cận dưới góc độ chính sách, thực hiện bằng phương pháp định tính là chủ yếu và không tập trung nghiên cứu mối quan hệ giữa ĐGTTCV và ĐLLV của công chức ở Việt Nam." [LA-079]
     > "Tuy nhiên các tác giả chưa chỉ ra những ảnh hưởng cụ thể cũng như thiếu bằng chứng thực nghiệm để đo lường mức độ ảnh của những yếu tố này." [LA-107]
   - *(e) Giới hạn độ bao quát (mới chỉ chạm từng "lát cắt" riêng lẻ):*
     > "Tuy nhiên các công trình này, hoặc là chỉ nghiên cứu về lý luận và thực tiễn kiểm soát quyền hành pháp của các cơ quan nhà nước (bao gồm cả Quốc hội, Tòa án) hoặc là chỉ phân tích đánh giá vai trò, thực tiễn kiểm soát quyền hành pháp của từng chủ thể Quốc hội, Tòa án, Thanh tra Chính phủ riêng lẻ chứ chưa phân tích, đánh giá có hệ thống, toàn diện cả việc kiểm soát từ phía Nhân dân và xã hội đối với việc thực hiện quyền hành pháp của Chính phủ." [LA-008]

### 5D. Định vị Khoảng trống Nghiên cứu có Chứng cứ & Chẩn đoán Chống dịch "lấp đầy khoảng trống"

Một phát hiện thực nghiệm sắc nét giúp hiệu chỉnh ngay kỹ năng viết học thuật tiếng Việt:
- Cụm **`"khoảng trống nghiên cứu"`** xuất hiện **94 lần / 37 đơn vị** — tập trung chủ yếu ở **Kinh tế – Chính sách – Quản lý** (94/94 lượt!), còn **Luật học**, **KHXH&NV** và **Giáo dục – Tâm lý** ưa dùng cách diễn đạt thuần Việt mang sắc thái khiêm tốn hơn: **`"những vấn đề chưa được giải quyết"`**, **`"hướng nghiên cứu vẫn còn bỏ ngỏ"`**, **`"chưa có công trình nào nghiên cứu một cách có hệ thống và chuyên sâu..."`** (`lit_gap_van_de_chua`: 0,49/10k ở Luật học, 0,35/10k ở KHXH&NV, 0,74/10k trong `mo_dau_tong_quan`).
- **Động từ kết hợp chuẩn Việt vs. cụm văn dịch/AI:** Trong 3,69 triệu tiếng tiền-2023, cụm dịch sát từ tiếng Anh *fill the research gap* = **`"lấp đầy khoảng trống"`** chỉ xuất hiện **3 lần / 191 đơn vị (0,01/10k tiếng)**! Thay vào đó, học giả Việt kết hợp khoảng trống/hạn chế bằng các động từ thuần Việt: **`chỉ ra khoảng trống nghiên cứu`**, **`rút ra khoảng trống nghiên cứu`**, **`xác định khoảng trống nghiên cứu`**, **`bổ sung cho các nghiên cứu trước`**, **`khắc phục hạn chế`**, **`làm rõ những vấn đề còn bỏ ngỏ`**, **`hoàn thiện hơn các khoảng trống nghiên cứu`** (hoặc nói nhẹ: `"góp phần bù lấp một phần khoảng trống"` [LA-079]).
- **Cấu trúc 3 trụ chứng minh khoảng trống nghiên cứu không bịa đặt:** Luận án xuất sắc luôn tách khoảng trống rõ ràng theo **3 trục**: *(1) Về lý luận/biến số → (2) Về thực tiễn/bối cảnh Việt Nam → (3) Về phương pháp/dữ liệu*:
  > "Việc tổng quan các nghiên cứu đã giúp cho tác giả chỉ ra được khoảng trống nghiên cứu mà luận án cần phải tiếp tục làm rõ, bao gồm: Về lý luận: chỉ mới xem xét ảnh hưởng của chuyển dịch cơ cấu lao động theo ngành với tăng trưởng NSLĐXH mà chưa xem xét đến ảnh hưởng chuyển dịch cơ cấu ngành theo sản lượng với tăng trưởng NSLĐXH." [LA-024]
  > "Hơn nữa, về mặt phương pháp, chưa có nghiên cứu nào sử dụng mô hình kinh tế lượng để đo lường ảnh hưởng của chuyển dịch cơ cấu ngành đối với tăng NSLĐXH tại Việt Nam. Do đó, luận án hy vọng có thể bổ sung cho các nghiên cứu trước và góp phần làm phong phú thêm hệ thống tài liệu tham khảo về ảnh hưởng của chuyển dịch cơ cấu ngành đến tăng trưởng NSLĐXH cả về mặt lý luận và thực tiễn." [LA-024]
  > "Nhiều nghiên cứu tại các quốc gia phát triển như nghiên cứu của Amstrong (2008) tại Hoa Kỳ, Chen và Huang (2009) tại Đài Loan, Chow và cộng sự (2012) tại Singapore, Fu và cộng sự (2015) tại Ireland, Lu và cộng sự (2015) tại Trung Quốc cho thấy hệ thống quản trị nguồn nhân lực kết quả cao đã thiếu vắng hoạt động “đảm bảo công việc” (job security). Nhưng khác với các quốc gia phát triển, hiện nay phần lớn các doanh nghiệp Việt Nam thường ký kết các hợp đồng không xác định thời hạn (36,1%) (Bộ Lao động Thương binh – Xã hội, 2017) với những lao động lành nghề, có chuyên môn tốt để giúp họ yên tâm công tác tại doanh nghiệp." [LA-087]

### 5E. Hệ thống Động từ Dẫn nguồn theo Dải Lập trường Nhận thức (Epistemic Reporting Verbs)

Đo lường trên toàn bộ 3,69 triệu tiếng (`metrics_report.json` & `doctoral_deep_metrics.json`) phân tầng rõ 4 dải động từ dẫn nguồn của luận án tiến sĩ:

| Dải lập trường nhận thức | Động từ tiêu biểu & Tần suất thực chứng | Phân bố đặc trưng | Chức năng lập luận |
|---|---|---|---|
| **1. Trung tính mô tả hoạt động NC** | `trình bày`, `nêu`, `đề cập`, `khảo sát`, `phân tích`, `mô tả` (`rep_neutral_trinh_bay`: **114,4/10k** ở `mo_dau_tong_quan`) | Cao nhất ở Kinh tế (92,3/10k) & Giáo dục (66,0/10k) | Lập bản đồ khách quan phạm vi và phương pháp của nguồn |
| **2. Tường thuật nhận định (phi cam kết)** | **`cho rằng`** (78,5% df; **4,25/10k**), `nhận định` (50,8% df; 0,87/10k), `quan niệm` | Đạt **11,7/10k** ở Tổng quan; cao ở KHXH&NV (8,1/10k) | Dẫn luận điểm của học giả mà không buộc NCS đồng ý hoàn toàn |
| **3. Xác chứng / Tán đồng thực chứng** | **`cho thấy`** (97,9% df; **7,89/10k**), **`chỉ ra`** (78,0% df; **3,50/10k**), **`khẳng định`** (84,8% df; **2,87/10k**), `nhấn mạnh` (63,9% df; 1,43/10k), `chứng minh` (55,0% df; 0,65/10k) | Áp đảo trong Kinh tế (**26,0/10k**) và Giáo dục (**21,3/10k**) | Xác nhận kết quả đã kiểm chứng để làm bàn đạp cho giả thuyết/mô hình |
| **4. Giữ khoảng cách / Giả định / Tranh luận** | `cho là` (31,4% df; 0,29/10k), `lập luận` (30,4% df; 0,37/10k), `coi là`, `giả định rằng`; lưu ý **`gợi ý rằng` rất hiếm** (chỉ 9,4% df; **0,07/10k**!) | `rep_distance_cho_la`: 3,3–3,5/10k ở Tổng quan & Lý luận | Đánh dấu ý kiến chủ quan hoặc giả định lý thuyết chuẩn bị được chất vấn |

### 5F. Nghệ thuật Dệt Số liệu, Kết quả Kiểm định & Chú thích Chân trang vào Văn xuôi

1. **Dệt kết quả kiểm định thống kê/kinh tế lượng (EFA, CFA, SEM, ANOVA, hồi quy) vào văn xuôi:** Không đổ bảng thô, mà đi theo trình tự **Ngưỡng chuẩn + Trị số thực nghiệm + Nguồn tham chiếu chuẩn mực → Kết luận hàm ý kinh tế/quản trị**:
   > "Kết quả các chỉ số đánh giá sự phù hợp của mô hình Model Fit trong phân tích CFA cho thấy: chỉ số CMIN/DF = 4,189 < 5, các chỉ số GFI, CFI và TLI đều lớn hơn 0,9; giá trị RMSEA = 0,077 < 0,08 (tương đối tốt). Các chỉ số này nhìn chung ở ngưỡng đảm bảo; do đó mô hình phân tích đề xuất là đáng tin cậy, phù hợp với dữ liệu khảo sát (Theo Hair, J và cộng sự, 2010)" [LA-022]
   > "Kết quả kiểm định giả thuyết cho thấy độ lớn của Thu nhập hàng tháng của chủ hộ được cảm nhận có mối quan hệ theo chiều dương với Khả năng tiếp cận tín dụng của hộ gia đình với hệ số ảnh hưởng thông qua biến chung là Đặc điểm chủ hộ với hệ số ảnh hưởng là 0.597, và sig = 0.006 < 0.05. Do đó có cơ sở để chấp nhận H2. Kết quả này thống nhất với kết quả của Chauke và cộng sự (2013), Dao và cộng sự (2016), Ha (2015)." [LA-110]
2. **Dệt tỷ trọng so sánh đa thời kỳ kèm bình giải cơ chế:**
   > "Năm 1995 tỷ trọng GTGT ngành nông nghiệp, ngành lâm nghiệp và ngành thủy sản lần lượt là 83,8% - 6,3% - 9,9% thì đến năm 2018 tỷ trọng GTGT tương ứng là 71,6% - 5% - 23,4%. Mặc dù cơ cấu GTGT trong nội bộ nhóm ngành nông, lâm nghiệp và thủy sản đã chuyển dịch theo đúng xu hướng nhưng khu vực ngành nông nghiệp vẫn chiếm tỷ trọng rất lớn và sự thay đổi tỷ trọng của các ngành nông nghiệp, lâm nghiệp và thủy sản diễn ra rất chậm và không ổn định từ năm 1995 đến năm 2018 (hình 3.2)." [LA-025]
3. **Quy chuẩn trích dẫn phân đôi rõ rệt theo trường phái:**
   - **Hệ thống Tác giả – Năm `(Author, Year)`** (`cit_author_year`: **55,5% df**, 6,33/10k): chuẩn thống trị ở Kinh tế – Quản trị – Tài chính – Chính sách (NEU, TMU).
   - **Hệ thống Số thứ tự `[N]` hoặc `[N, tr. X]`** (`cit_bracket_num`: **37,2% df**, 9,98/10k): chuẩn thống trị ở KHXH&NV, Giáo dục, Tâm lý (HNUE) và một phần Luật học/Kinh tế Huế (HUEUNI).
   - **Chú thích chân trang (Footnotes)** làm "tiếng nói thứ hai": đặc trưng đậm nét của **Luật học (HLU)** dùng để viện dẫn chính xác Điều/Khoản văn bản quy phạm pháp luật, đường dẫn thực tiễn báo chí/án lệ và trích xuất tài liệu tiếng Anh mà không làm đứt mạch câu pháp lý chính văn.

---

## Tầng 6 (TRỌNG TÂM 3): Siêu diễn ngôn Quy chiếu Liên chương, Quản trị Ngôi Tự xưng của NCS & Thanh ghi

### 6A. Phát hiện thực nghiệm đột phá: Phân đôi Truyền thống Ngôi Tự xưng theo Khối ngành

Phân tích toàn bộ **50 luận án** (và tách riêng từng chủ thể phát ngôn ở 4 khối ngành trong `doctoral_deep_metrics.json`) bóc trần một **quy luật phân đôi có tính định chế rõ rệt** mà các hướng dẫn viết học thuật trước đây chưa hề phát hiện:

| Khối ngành (Số luận án) | Ngôi tự xưng chủ đạo (số luận án) | `tác giả` (chủ thể)* | `luận án` (chủ thể) | `NCS / nghiên cứu sinh` | `chúng tôi` | `người viết` |
|---|---|---:|---:|---:|---:|---:|
| **Luật học** (*n* = 6, HLU) | **Tác giả (5), NCS (1)** — **0 Chúng tôi** | **4,56** | **2,11** | **1,48** | **0,25** | 0,00 |
| **Kinh tế – Chính sách – Quản lý** (*n* = 25, NEU/TMU/HUEUNI) | **Tác giả (12), Luận án (9), NCS (4)** — **0 Chúng tôi** | **5,81** | **3,06** | **2,81** | **0,38** | 0,00 |
| **KHXH&NV: Sử – Văn – Ngôn ngữ** (*n* = 11, HNUE) | **Chúng tôi (8/11 = 72,7%)**, Tác giả (3) — **0 NCS** | 3,64 | 1,57 | **0,00** | **7,45** | 0,46 |
| **Giáo dục & Tâm lý học** (*n* = 8, HNUE) | **Chúng tôi (7/8 = 87,5%)**, Luận án (1) — **0 NCS** | 3,85 | 1,23 | **0,08** | **13,89** | 0,32 |

*\*Đơn vị các cột định lượng: số lượt xuất hiện trên 10.000 tiếng. `tác giả (chủ thể)` chỉ đếm các tổ hợp tác giả là chủ thể hành động nghiên cứu (`tác giả lựa chọn/đề xuất/phân tích/luận án...`), loại trừ trường hợp nhắc "các tác giả trước".*

**Ba quy luật vàng rút ra từ bảng thực nghiệm trên:**
1. **Truyền thống Ngôi 3 / Phi nhân xưng thống trị tuyệt đối (31/31 = 100%) ở Luật học và Kinh tế – Chính sách – Quản lý:** Người viết luôn luân phiên linh hoạt giữa 3 nhãn ngôi ba — **`tác giả`** (khi diễn đạt thao tác nghiên cứu/nhận định), **`luận án`** (chủ thể phi nhân hóa khi nêu mục tiêu, phương pháp, đóng góp tổng thể) và **`NCS / nghiên cứu sinh`** (khi nhấn mạnh trách nhiệm lập luận/kiến nghị cá nhân trong Luật học và một số luận án NEU). Hầu như **không dùng `chúng tôi`** (chỉ 0,25–0,38/10k tiếng!).
   > "Từ những lý do trên, tác giả thấy rằng việc tiếp tục mở rộng so với các nghiên cứu trước đây về tác động của PTBVDN đến CPSD vốn là cần thiết để bổ sung thêm khung lý thuyết giải thích mối quan hệ giữa PTBVDN với CPSD vốn cũng như bổ sung bằng chứng thực nghiệm về mối quan hệ này là cần thiết." [LA-184]
   > "Với những vấn đề trên, NCS cho rằng với mục tiêu chiến lược phát triển du lịch quốc gia, Nhà nước nên cân nhắc bổ sung các ưu đãi hợp lý về đầu tư BĐS du lịch trong thời gian tới." [LA-004]
   > "Luận án sử dụng kết hợp các phương pháp nghiên cứu định tính và định lượng. Trong đó, phương pháp nghiên cứu định tính được sử dụng chủ yếu trong nghiên cứu này." [LA-083]
2. **Truyền thống Ngôi 1 Số nhiều Hàn lâm (`chúng tôi`) thống trị (15/19 = 78,9%) ở KHXH&NV và Giáo dục – Tâm lý học:** Tần suất `chúng tôi` đạt **7,45/10k tiếng** ở Sử–Văn–Ngôn ngữ và **13,89/10k tiếng** ở Giáo dục–Tâm lý (**cao gấp 20–70 lần** Kinh tế và Luật!), thể hiện tính khiêm tốn cộng đồng học thuật theo truyền thống Xô viết – Pháp – Sư phạm Việt Nam; đồng thời **tuyệt đối không tự xưng `NCS`** (0,00–0,08/10k tiếng) và thi thoảng xen `người viết` (0,32–0,46/10k).
   > "Thực hiện đề tài này, chúng tôi muốn trình bày một cách đọc: tiếp cận, diễn giải văn xuôi đương đại Việt Nam – một thực thể có sự vận động phức tạp – dưới góc nhìn lí thuyết chấn thương." [LA-132]
   > "Từ cách tiếp cận ngôn ngữ học, chúng tôi chọn đề tài THTM thuộc trường nghĩa “mắt” trong kho tàng ca dao người Việt và thơ ca Việt Nam 1945-1975 nhằm phát hiện giá trị ý nghĩa thẩm mỹ “mắt” trong tri nhận mang tính tư duy văn hóa dân tộc, trong đời sống tâm hồn dân tộc ở từng giai đoạn lịch sử cụ thể." [LA-114]
   > "Trên cơ sở tổng quan các nghiên cứu có liên quan đến đề tài luận án, chúng tôi nhận thấy: chưa có công trình nào nghiên cứu về đặc điểm từ ngữ lóng trên tư liệu của tiếng Hán và tiếng Việt." [LA-111]
3. **Bóc tách bẫy thống kê về đại từ ngôi thứ nhất số ít `"tôi"`:** Trong `metrics_report.json`, regex gốc đếm `voice_toi` cao (8,05/10k) vì bắt nhầm `"tôi"` bên trong `"chúng tôi"`. Khi tách `"tôi"` đơn lẻ và kiểm tra trực tiếp ngữ cảnh trên 15 văn bản mẫu, **trên 93% lượt `"tôi"` đơn lẻ hoàn toàn KHÔNG phải giọng tự xưng của NCS**, mà nằm trong: *(i) câu hỏi thang đo Likert* (`"Tôi có quyền tự quyết về quy trình thực hiện các công việc..."` [LA-021]), *(ii) trích lời phỏng vấn sâu* (`"Thông qua nhận xét, phản hồi của lãnh đạo và tập thể, tôi biết rõ hơn..."` [LA-081]), hoặc *(iii) danh từ khái niệm* (`"cái tôi"` [LA-007]). Chỉ 1/50 luận án xuất hiện một câu `"Vì vậy tôi đã lựa chọn đề tài nghiên cứu..."` [LA-063] rồi lập tức quay lại `"tác giả"` cho toàn bộ 160 trang còn lại. **Quy tắc cứng:** Không bao giờ dùng `"tôi"` số ít làm ngôi tự xưng chính văn luận án tiến sĩ!

### 6B. Siêu diễn ngôn Quy chiếu Liên chương (Cross-Chapter Endophoric Architecture)

Khác với bài báo khoa học dài 15 trang, một luận án tiến sĩ 200 trang dễ bị phân mảnh thành 4 bài tiểu luận rời rạc nếu thiếu hệ thống "đường ray" quy chiếu nội bộ. Thống kê toàn luồng ghi nhận:
- `meta_endophoric` xuất hiện ở **75,9% đơn vị chương** (684 lượt; 1,85/10k tiếng); riêng **quy chiếu tường minh tới `Chương N / chương trước / chương sau`** đạt **213 lượt trên 108/191 đơn vị (56,5%)**.
- Hệ thống quy chiếu vận hành trên **3 tầng phối hợp**:
  1. **Quy chiếu hồi cố liên chương (Retrospective Cross-Chapter Anchor):** nhắc lại khung lý luận/kết quả chương trước để làm điểm tựa chứng minh cho chương hiện tại:
     > "Về mặt lý luận, như đã phân tích ở Chương 1, giá trị của hợp đồng do các bên tự thoả thuận trong hợp đồng." [LA-166]
     > "Dựa trên cơ sở lý thuyết ở chương 1 và tổng quan nghiên cứu ở chương 2 tác giả đã đưa ra 3 giả thuyết nghiên cứu về tác động của PTBVDN đến CPSD vốn của doanh nghiệp." [LA-185]
     > "Cái ác, tội lỗi, đau khổ, trong văn Faulkner, như đã được đề cập ở chương trước, là một biểu hiện của lời nguyền." [LA-182]
     > "Trên cơ sở lý luận và thực trạng về kiểm soát việc thực hiện quyền hành pháp của Chính phủ đã được phân tích tại chương 2 và chương 3, chương 4 đã đề xuất quan điểm, giải pháp bảo đảm kiểm soát việc thực hiện quyền hành pháp của Chính phủ ở Việt Nam hiện nay." [LA-011]
  2. **Quy chiếu dự báo liên chương (Prospective Cross-Chapter Signpost):** đặt hẹn nội dung sẽ giải quyết ở chương sau (tập trung cao ở Mở đầu, Chương Phương pháp và Tiểu kết chương):
     > "Chi tiết của phương pháp nghiên cứu được trình bày cụ thể ở Chương 3." [LA-091]
     > "Phương pháp này sẽ được chúng tôi sử dụng trong chương 2 và chương 3." [LA-117]
     > "Đây cũng chính là điểm gặp gỡ giữa thơ haiku và tranh mặc hội và nội dung này sẽ được tìm hiểu sâu hơn về sự giống và khác nhau của chúng ở chương tiếp theo của luận án." [LA-137]
     > "Vấn đề này sẽ được chúng tôi giải quyết ở các chương sau của luận án." [LA-172]
  3. **Quy chiếu nội chương (Intra-Chapter Pointers — Bảng/Hình/Mục & Giải thích mã):** `endo_table_fig` tăng vọt **8,4 lần** từ Chương Tổng quan (**1,56/10k**) lên Chương Thực trạng/Kết quả (**13,08/10k**; riêng Kinh tế đạt **10,42/10k**, Luật học **0,00/10k** vì Luật hầu như không dùng bảng biểu định lượng!); đồng thời siêu diễn ngôn giải thích/chuyển mã (`meta_code_gloss`: *tức là, nghĩa là, nói cách khác, chẳng hạn*) xuất hiện ổn định ở **88,5% đơn vị** (**4,40/10k tiếng**).

### 6C. Thang độ Lập trường (Hedges vs. Boosters) & Ma trận Chuyển Thanh ghi nội Luận án

Dữ liệu phân tầng trong `doctoral_deep_metrics.json` chứng minh **giọng điệu của NCS không đứng yên suốt 200 trang**, mà dịch chuyển có kỷ luật theo chức năng từng chương và đặc thù từng ngành:

| Chiều phân tầng | Rào đón (`hedge_all` / 10k) | Khẳng định (`boost_all` / 10k) | Tỷ lệ Rào đón / Khẳng định | Giải mã thanh ghi thực chứng |
|---|---:|---:|---:|---|
| `mo_dau_tong_quan` | 40,30 | 18,57 | **2,17 : 1** | Cẩn trọng khi đánh giá tiền nhiệm; khẳng định vừa phải ở mục Đóng góp mới |
| `co_so_ly_luan` | **42,92** | 20,41 | **2,10 : 1** | Rào đón đạt ĐỈNH để định biên khái niệm và điều kiện vận dụng lý thuyết |
| `thuc_trang_ket_qua` | **35,48** | **15,45** | **2,30 : 1** | Tiết chế khẳng định tối đa (15,45) — để dữ liệu thực chứng tự lên tiếng! |
| `giai_phap_ket_luan` | 38,91 | **21,18** | **1,84 : 1** | Khẳng định đạt ĐỈNH (21,18) khi chốt giải pháp, quan điểm và kết luận |
| **Luật học** | 37,91 | **24,62** | **1,54 : 1** | Giọng quy phạm – quyết đoán nhất (khẳng định bản chất pháp lý & yêu cầu luật hóa) |
| **Kinh tế – Chính sách – Quản lý** | 39,04 | 20,25 | **1,93 : 1** | Trung dung kỹ thuật: rào đón kết quả mô hình, quyết đoán ở hàm ý chính sách |
| **KHXH&NV (Sử–Văn–Ngôn ngữ)** | 37,23 | **14,58** | **2,55 : 1** | Giọng diễn giải tinh tế, giàu độ mở, hạn chế khẳng định tuyệt đối |
| **Giáo dục & Tâm lý học** | **44,52** | 14,79 | **3,01 : 1** | Rào đón cao nhất (3:1) do đối tượng con người/trẻ em nhiều biến nhiễu tâm lý |

**Hệ thống tương tác người đọc (`Engagement`):** Luận án tiến sĩ là thể loại hàn lâm nghiêm cẩn bậc nhất, nên câu hỏi tu từ rất hiếm (`?` = **1,2/100 câu**, `rhetorical_question` mở đoạn = **1,0%**), dấu chấm than gần như bằng không (**0,2/100 câu**). Tương tác trí thức được tạo bằng đại từ cộng đồng quốc gia/khoa học (`chúng ta`: 58,1% df, 1,30/10k; `nước ta`: 40,8% df, 0,80/10k) và câu hỏi nghiên cứu bản lề dẫn dắt chương (`LA-182`).

---

## Tầng 7: Kiến trúc Câu, Cú pháp Tiếng Việt & Nhịp điệu Văn xuôi (Sentence Architecture, Syntax & Rhythm)

### 7A. Phân bố độ dài câu & Khác biệt cú pháp giữa 4 khối ngành

Trên **86.106 câu** của toàn luồng (`metrics_report.json`):
- **Độ dài trung bình:** **41,8 tiếng/câu** | Trung vị: **36,0 tiếng** | Độ lệch chuẩn: **30,6 tiếng** | Hệ số biến thiên (CV): **0,73** (chứng tỏ **độ dao động nhịp điệu câu rất cao**, hoàn toàn trái ngược với nhịp câu đều tăm tắp 28–35 tiếng của văn AI!).
- **Phân tầng 5 dải độ dài câu:** Câu rất ngắn `≤ 15 tiếng` (**8,8%**) | Câu gọn `16–30 tiếng` (**30,5%**) | Câu trung bình `31–50 tiếng` (**34,7%**) | Câu phức dài `51–75 tiếng` (**17,3%**) | Câu siêu dài `> 75 tiếng` (**8,8%**).
- **Khác biệt cú pháp liên ngành (từ `doctoral_deep_metrics.json`):**
  * **Luật học dài nhất:** TB **49,7 tiếng/câu** (trung vị 43) — do phải chứa đủ chủ thể, điều kiện giả định, viện dẫn điều khoản và ngoại lệ trong cùng một mệnh đề pháp lý.
  * **Kinh tế – Chính sách – Quản lý:** TB **43,0 tiếng/câu** (trung vị 37).
  * **Giáo dục & Tâm lý học:** TB **39,7 tiếng/câu** (trung vị 34).
  * **KHXH&NV (Sử – Văn – Ngôn ngữ) ngắn và giàu nhịp điệu nhất:** TB **36,7 tiếng/câu** (trung vị 31, CV = **0,77** — thấp hơn Luật học tới **13 tiếng/câu**!).

### 7B. Phân tầng dấu câu & Phát hiện thực chứng về Dấu gạch ngang dài (`—`)

Mật độ dấu câu trên **100 câu** (`punct_per_100_sents`):
- **Dấu phẩy (`,`): 217,5 / 100 câu** (trung bình ~2,2 dấu phẩy/câu để tách khung đề, cụm đồng vị và vế chính–phụ).
- **Dấu ngoặc đơn (`(`): 39,3 / 100 câu** (trích dẫn năm/tác giả, từ viết tắt, thuật ngữ gốc tiếng Anh/Hán, trị số thống kê).
- **Dấu hai chấm (`:`): 22,4 / 100 câu** và **dấu chấm phẩy (`;`): 18,4 / 100 câu** — đây là **cặp dấu phân tầng chủ lực** giúp câu phức 50–80 tiếng của luận án tiến sĩ vẫn rành mạch tuyệt đối (dấu `:` mở liệt kê có cấu trúc `(1)...; (2)...; (3)...` còn dấu `;` phân ranh các mệnh đề đẳng lập dài!).
- **Dấu gạch ngang ngắn en-dash (`–`): 3,3 / 100 câu**; **Dấu gạch ngang dài em-dash (`—`): 0,0 / 100 câu (gần như tuyệt đối bằng KHÔNG trong 86.106 câu tiền-2023!!)** — một bằng chứng định lượng cực mạnh để chẩn đoán văn sinh từ LLM (vốn lạm dụng `—` kiểu tiếng Anh!).

### 7C. Trọng tâm cuối câu, Tác tử nhấn mạnh thuần Việt & Tiết tấu Dài – Ngắn

- **Kỹ thuật luân phiên câu dài phân tích – câu ngắn chốt đanh (`short_after_long_cadence` = 10,0%):** Cứ 10 câu dài ≥ 40 tiếng lại có 1 câu chốt ≤ 18 tiếng ngay kế sau để nén toàn bộ phân tích vào một nhận định sắc gọn:
  > "Nếu như chấn thương lịch sử thường bắt nguồn từ những sự kiện mang tính chất vĩ mô, những nghịch cảnh khủng khiếp, bi kịch cộng đồng, thì ngược lại, chấn thương trong đời thường lại đến từ những sự kiện vi mô, những biến cố hằng ngày trong đời sống hiện sinh của từng cá thể. Tuy nhiên, đời thường đầy rẫy những cơ chế thỏa hiệp." [LA-134] *(57 tiếng → 11 tiếng!)*
  > "Du lịch là một ngành kinh tế bởi thông qua hoạt động du lịch, du khách chi tiêu một khoản tiền lớn mà họ kiếm được hoặc tích lũy được cho hoạt động vận chuyển, lưu trú, ăn uống, nghỉ ngơi, tham quan hoặc chi trả cho các dịch vụ khác trong thời gian du lịch. Chi tiêu của du khách trong các chuyến đi tạo ra thị trường du lịch." [LA-002] *(56 tiếng → 15 tiếng!)*
  > "Theo OECD [167], tuân thủ thuế của NNT đặt ra yêu cầu NNT thực hiện nghĩa vụ của mình theo quy định của pháp luật, đặc biệt: (1) Đăng ký đúng hạn trên hệ thống; (2) Kê khai kịp thời các thông tin cần thiết; (3) Báo cáo đầy đủ chính xác nghĩa vụ thuế; và (4) Nộp thuế đầy đủ đúng hạn. Bốn yếu tố này thường được xem là bốn trụ cột tuân thủ thuế." [LA-188] *(63 tiếng → 14 tiếng!)*
- **Các cấu trúc cú pháp nhấn mạnh thuần Việt có tần suất phủ cao (`metrics_report.json`):**
  * `chính … là …`: **94,8% df** (6,64/10k; cao nhất ở `co_so_ly_luan` 8,15/10k và Luật học 7,95/10k).
  * `không chỉ … mà còn …`: **72,8% df** (1,19/10k).
  * `nói chung … nói riêng …`: **71,7% df** (1,76/10k) — cấu trúc thu hẹp tiêu điểm kinh điển trong Mở đầu và Tổng quan luận án Việt Nam!
  * `càng … càng …`: **54,5% df** (0,76/10k) — đặc trưng cho diễn giải quan hệ tương quan định lượng/tâm lý (`"Kinh nghiệm của trẻ càng ít, trẻ càng khó khăn..."` [LA-162], `"Hệ thống này càng công bằng, khách quan thì ĐLLV của CC càng cao"` [LA-079]).
  * `thay vì …`: **45,5% df** (0,47/10k).

### 7D. Quản trị Danh hóa (`việc`/`sự`/`tính`) & Tránh Âu hóa Bị động (`được… bởi…`)

| Chỉ dấu cú pháp (/ 10k tiếng) | Toàn luồng | Luật học | Kinh tế – Chính sách | KHXH&NV | Giáo dục – Tâm lý | Khuyến nghị hiệu chỉnh |
|---|---:|---:|---:|---:|---:|---|
| `sự` (`syn_nom_su`) | **61,28** | 50,35 | **68,79** | 63,02 | 48,94 | Chấp nhận cao hơn báo chí, nhưng tránh chồng tầng |
| `việc` (`syn_nom_viec`) | **49,73** | **74,13** | 54,19 | **25,40** | 45,27 | Luật học tự nhiên cao (hành vi pháp lý); KHXH&NV giữ thấp (~25) |
| `tính + adj` (`syn_nom_tinh`) | **22,04** | 20,54 | **24,23** | 24,23 | 14,47 | Chuẩn danh hóa thuộc tính khái niệm (`tính hiệu lực`, `tính khả thi`) |
| Danh hóa chồng tầng (`việc… việc`, `sự… của sự`) | **0,04** | — | — | — | — | **Cực hiếm (5,8% df)** — luôn phải cắt bỏ khi biên tập! |
| Bị động Âu hóa `được … bởi …` | **2,62** | 2,67 | **3,46** | 1,93 | **1,13** | Kinh tế có dấu vết dịch tiếng Anh cao nhất (3,46); nên ưu tiên câu chủ động Việt |
| Bị động `bị … bởi …` | **0,90** | 0,72 | 1,05 | 1,20 | 0,25 | Chỉ dùng khi thực sự mang sắc thái bất lợi/chịu tác động tiêu cực |

---

## Tầng 8: Từ vựng, Kết hợp từ & Chẩn đoán Chống giọng AI / Văn dịch

### 8A. Tầng từ vựng & Chuẩn kết hợp từ tinh tuyển của Luận án Tiến sĩ

Từ bảng thống kê tần suất thực chứng trên 3,69 triệu tiếng (section kiểm đếm kết hợp từ), hệ thống kết hợp từ xương sống của luận án tiến sĩ Việt Nam chia thành **4 trường chức năng**:
1. **Động từ thao tác học thuật (Epistemic & Analytical Verbs):** `khảo sát` (75,9% df; 5,01/10k), `kiểm định` (48,2% df; 3,31/10k), `khẳng định` (84,8% df; 2,87/10k), `bổ sung` (80,1% df; 2,56/10k), `so sánh` (79,1% df; 2,03/10k), `làm rõ` (65,4% df; 1,42/10k), `khắc phục` (57,1% df; 1,10/10k), `kế thừa` (47,1% df; 0,92/10k), `luận giải` (20,9% df; 0,56/10k), `đối chiếu` (33,0% df; 0,41/10k), `cụ thể hóa` (30,4% df; 0,35/10k), `làm sáng tỏ` (23,0% df; 0,28/10k), `chỉ rõ` (31,4% df; 0,27/10k), `kiểm chứng` (20,4% df; 0,25/10k), `khảo cứu` (10,5% df — đặc trưng Hán Nôm/Lịch sử/Luật!), `hệ thống hóa` (21,5% df; 0,16/10k), `khái quát hóa` (15,2% df; 0,09/10k).
2. **Danh ngữ kiến trúc nghiên cứu:** `kết quả nghiên cứu` (71,2% df), `độ tin cậy` (44,5% df), `mô hình nghiên cứu` (40,3% df), `phương pháp nghiên cứu` (47,1% df), `giả thuyết nghiên cứu` (30,9% df), `cơ sở lý luận / cơ sở lí luận` (42,5% df tổng hợp), `phạm vi nghiên cứu` (41,4% df), `đối tượng nghiên cứu` (33,0% df), `câu hỏi nghiên cứu` (20,4% df), `khoảng trống nghiên cứu` (19,4% df), `khung lý thuyết` (12,6% df), `bằng chứng thực nghiệm` (14,1% df), `đóng góp mới` (15,2% df).
3. **Kết hợp từ quan hệ nhân quả & định lượng:** `tác động tích cực` (41,4% df), `có ý nghĩa thống kê` (27,2% df), `tác động tiêu cực` (26,2% df), `tác động thuận chiều` (15,7% df), `tác động ngược chiều` (9,9% df).
4. **Kết hợp từ chính sách – pháp lý:** `nâng cao hiệu quả` (42,4% df), `hoàn thiện pháp luật` (9,9% df — chủ lực ở Luật), `hạn chế, bất cập` (10,5% df), `hàm ý chính sách` (9,9% df), `hoàn thiện cơ chế` (7,3% df), `nâng cao hiệu lực` (6,3% df).

### 8B. Ẩn dụ học thuật được kiểm soát (Controlled Scholarly Metaphors)

Học giả Việt trong luận án tiến sĩ **có dùng ẩn dụ tư duy sắc bén**, nhưng khác hoàn toàn với ẩn dụ hoa mỹ sáo rỗng kiểu AI ở 2 quy tắc: **(i) luôn đặt ẩn dụ trong ngoặc kép để đánh dấu tính ước lệ**, và **(ii) lập tức giải mã/định khung bằng lập luận cụ thể**:
- Trong Luật học (`[LA-001]`, `[LA-003]`): `"chỉ là những “lát cắt” liên quan tới một vài sản phẩm"` [LA-001]; `"thủ tục đầu tư và vận hành dự án BĐS du lịch với “ma trận” các văn bản pháp luật như nêu trên đang là điểm nghẽn về pháp lý"` [LA-003]; `"khung pháp lý của Việt Nam vẫn “đi sau” so với sự phát triển của BĐS du lịch"` [LA-003].
- Trong Lý luận văn học (`[LA-132]`, `[LA-133]`): `"chấn thương cộng đồng thường đóng một cái mã lên đời sống tinh thần của từng cá thể"` [LA-133]; `"phải bằng ngôn từ của văn học, các dạng biểu hiện của chấn thương mới được gọi tên, mới lộ hình hài, mới cất lên được tiếng nói (the voice of wound)"` [LA-132].

### 8C. Bảng Chẩn đoán "Giọng AI / Văn dịch" ở 4 Cấp độ (Ngưỡng đối chứng Tiền-2023)

Dữ liệu thực chứng từ **3.695.525 tiếng tiền-2023** thiết lập ngưỡng định lượng chống giọng AI/văn dịch không chỉ ở từ vựng mà ở **cả 4 tầng cấu trúc**:

| Cấp độ chẩn đoán | Dấu hiệu Giọng AI / Văn dịch | Ngưỡng thực chứng Tiền-2023 (`luan-an-tien-si`) | Chuẩn thay thế thực chứng từ luận án Việt Nam |
|---|---|---|---|
| **1. Cấp Từ vựng sáo / Dịch calque** | `trong bối cảnh toàn cầu hóa hiện nay` / `điều quan trọng cần lưu ý` / `khai phá tiềm năng` / `mở ra hướng đi mới` / `toàn diện, bền vững và hiệu quả` | **0,00 / 10k tiếng (0/191 đơn vị!)** | Mở trực diện bằng đối tượng/số liệu/mốc lịch sử; dùng `cần lưu ý rằng`, `tạo cơ sở cho`, `đồng bộ, khả thi` |
| | `đóng vai trò then chốt` / `kỷ nguyên mới` / `lấp đầy khoảng trống` / `điều này gợi ý rằng` | **0,01 / 10k tiếng (2–3/191 đơn vị!)** | `giữ vai trò quan trọng`, `giai đoạn mới`, **`chỉ ra / bổ sung / khắc phục khoảng trống`**, **`điều này cho thấy / hàm ý rằng`** |
| | `một cách đáng kể` / `bức tranh toàn cảnh` / `đáng chú ý là` | **0,02–0,11 / 10k tiếng** | Dùng mức độ định lượng cụ thể (`tăng 17,4%`, `giảm mạnh`), `cái nhìn tổng thể`, `điểm đáng lưu ý là` |
| **2. Cấp Cú pháp & Dấu câu** | Lạm dụng dấu gạch ngang dài `—` (em-dash) chèn mệnh đề; độ dài câu phẳng lì (CV < 0,35); lạm dụng `được… bởi…` > 6/10k | `em_dash` = **0,0 / 100 câu**; CV câu = **0,73**; `được… bởi…` = **2,62 / 10k** | Dùng dấu phẩy, chấm phẩy `;` và ngoặc đơn `()`; phối câu dài phân tích với câu ngắn ≤ 18 tiếng chốt ý |
| **3. Cấp Kiến trúc Đoạn & Liên kết** | Mở mọi đoạn bằng `Bên cạnh đó,`, `Ngoài ra,`, `Hơn nữa,`; đoạn nào cũng kết bằng câu khẩu hiệu chung chung | Chỉ **5,5%** đoạn mở bằng liên từ tường minh; **83,7%** câu không dùng liên từ đầu câu | Mở đoạn bằng chủ đề trực tiếp (68,6%) hoặc khung đề phạm vi (16,1%); nối đoạn bằng Đề–Thuyết & shell nouns (`điều này`, `thực trạng này`) |
| **4. Cấp Tổng quan & Ngôi tự xưng** | Tổng quan theo kiểu "liệt kê vô hồn từng tác giả" hoặc phê phán gay gắt; lẫn lộn `chúng tôi` trong luận án Luật/Kinh tế hoặc tự xưng `tôi` số ít | **52%** đoạn trích dẫn ở Tổng quan là tổng hợp ≥ 2 nguồn; phê bình mềm 1:1 với ghi nhận; `tôi` tác giả **≈ 0%**; Luật/Kinh tế **0%** chọn `chúng tôi` làm ngôi chủ đạo | Phân trục tổng quan 2 tầng → phê bình mềm 3 bước → định vị khoảng trống 3 trụ; khóa nhất quán **ngôi 3 (`tác giả`/`luận án`/`NCS`)** cho Kinh tế–Luật và **`chúng tôi`** cho KHXH&NV–Giáo dục–Tâm lý |

---

## Phụ lục: Bảng Kiểm kê Toàn bộ 50 Luận án Tiến sĩ Tiền-2023 (191 Đơn vị Chương — 3.695.525 Tiếng)

| STT | Mã đơn vị | Tác giả (NCS) | Năm (xác minh bìa) | Cơ sở đào tạo | Chuyên ngành | Nhan đề Luận án | Trang | Số tiếng |
|---|---|---|---|---|---|---|---:|---:|
| 01 | `LA-001–LA-004` (4) | Đoàn Văn Bình | 2022 (`cover_imprint:2022`) | Trường Đại học Luật Hà Nội | Luật Kinh tế | Pháp luật về kinh doanh bất động sản du lịch ở Việt Nam | 213 | 84.111 |
| 02 | `LA-005–LA-007` (3) | Lại Thị Phương Thảo | 2022 (`cover_imprint:2022`) | Trường Đại học Luật Hà Nội | Lý luận và Lịch sử Nhà nước và Pháp luật | Vai trò của hương ước đối với Nhà nước tại thôn, làng vùng đồng bằng Bắc Bộ Việt Nam hiện nay | 213 | 143.020 |
| 03 | `LA-008–LA-011` (4) | Nguyễn Thị Hoài Phương | 2021 (`cover_imprint:2021`) | Trường Đại học Luật Hà Nội | Luật Hiến pháp và Luật Hành chính | Kiểm soát việc thực hiện quyền hành pháp của Chính phủ ở Việt Nam hiện nay | 228 | 122.526 |
| 04 | `LA-012–LA-015` (4) | Vũ Ngọc Dương | 2020 (`cover_imprint:2020`) | Trường Đại học Luật Hà Nội | Luật Quốc tế | Pháp luật Cộng đồng ASEAN về phòng, chống tội phạm xuyên quốc gia và thực tiễn thực hiện tại Việt Nam | 205 | 92.722 |
| 05 | `LA-016–LA-019` (4) | Đỗ Phương Thảo | 2020 (`cover_imprint:2020`) | Trường Đại học Luật Hà Nội | Luật Kinh tế | Hoàn thiện pháp luật về đối tượng chuyển giao trong hợp đồng nhượng quyền thương mại | 208 | 87.571 |
| 06 | `LA-020–LA-023` (4) | Hoàng Hải Vân | 2022 (`cover_imprint:2022`) | Trường Đại học Kinh tế Quốc dân | Quản lý công nghiệp | Cam kết và hành vi công dân tổ chức của lao động kỹ thuật trong các doanh nghiệp xây dựng Việt Nam | 215 | 66.425 |
| 07 | `LA-024–LA-027` (4) | Trần Thị Thu Huyền | 2021 (`cover_imprint:2021`) | Trường Đại học Kinh tế Quốc dân | Kinh tế phát triển | Nghiên cứu ảnh hưởng của chuyển dịch cơ cấu ngành kinh tế đến tăng trưởng năng suất lao động xã hội ở Việt Nam | 176 | 65.845 |
| 08 | `LA-028–LA-031` (4) | Lê Thị Thu Hương | 2020 (`cover_imprint:2020`) | Trường Đại học Kinh tế Quốc dân | Quản lý kinh tế | Chính sách dạy nghề cho lao động vùng dân tộc thiểu số khu vực Tây Bắc | 208 | 76.217 |
| 09 | `LA-032–LA-035` (4) | Nguyễn Thị Thu | 2020 (`cover_imprint:2020`) | Trường Đại học Kinh tế Quốc dân | Quản lý kinh tế | Nghiên cứu tác động của chính sách đến năng lực công chức cấp cơ sở – Trường hợp Thành phố Hà Nội | 209 | 84.979 |
| 10 | `LA-036–LA-039` (4) | Phạm Thị Thùy Linh | 2021 (`cover_imprint:2021`) | Trường Đại học Kinh tế Quốc dân | Kinh tế nông nghiệp | Chính sách thúc đẩy các hình thức hợp tác, liên kết sản xuất – tiêu thụ sản phẩm trong ngành thủy sản Việt Nam | 193 | 83.541 |
| 11 | `LA-040–LA-042` (3) | Phan Văn Cương | 2022 (`cover_imprint:2022`) | Trường Đại học Kinh tế Quốc dân | Kinh tế học | Sử dụng phương pháp mô hình hóa đánh giá tác động của chính sách giảm nghèo đến hộ gia đình người dân tộc thiểu số | 143 | 49.564 |
| 12 | `LA-043–LA-046` (4) | Nguyễn Thị Tuyết | 2022 (`cover_imprint:2022`) | Trường Đại học Kinh tế Quốc dân | Kinh tế học | Phân tích các nhân tố tác động tới cầu y tế ở Việt Nam | 171 | 59.550 |
| 13 | `LA-047–LA-050` (4) | Trịnh Viết Giang | 2022 (`cover_imprint:2022`) | Trường Đại học Kinh tế Quốc dân | Kế toán | Nghiên cứu kiểm soát nội bộ trong các doanh nghiệp bảo hiểm phi nhân thọ tại Việt Nam | 238 | 71.336 |
| 14 | `LA-051–LA-054` (4) | Nguyễn Thị Thanh Dương | 2021 (`cover_imprint:2021`) | Trường Đại học Kinh tế Quốc dân | Tài chính – Ngân hàng | Tác động của hội nhập tài chính lên đói nghèo của các nước đang phát triển khu vực châu Á | 188 | 77.892 |
| 15 | `LA-055–LA-058` (4) | Nguyễn Thị Hải Hà | 2022 (`cover_imprint:2022`) | Trường Đại học Kinh tế Quốc dân | Kế toán | Các nhân tố ảnh hưởng đến tính hiệu lực của kiểm toán nội bộ tại các ngân hàng thương mại Việt Nam | 202 | 83.878 |
| 16 | `LA-059–LA-062` (4) | Nguyễn Quỳnh Trang | 2022 (`cover_imprint:2022`) | Trường Đại học Kinh tế Quốc dân | Tài chính – Ngân hàng | Các yếu tố ảnh hưởng đến hành vi tuân thủ thuế của hộ kinh doanh cá thể trong các làng nghề ở Việt Nam | 242 | 70.000 |
| 17 | `LA-063–LA-066` (4) | Nguyễn Hồng Trang | 2022 (`cover_tail:2022`) | Trường Đại học Kinh tế Quốc dân | Kế toán, kiểm toán và phân tích | Tác động của tính thanh khoản đến hiệu quả tài chính của các công ty phi tài chính niêm yết trên thị trường chứng khoán Việt Nam | 163 | 72.322 |
| 18 | `LA-067–LA-070` (4) | Trần Thị Thu Huyền | 2022 (`cover_imprint:2022`) | Trường Đại học Kinh tế Quốc dân | Quản trị kinh doanh | Nghiên cứu tác động của trải nghiệm du lịch đáng nhớ tới ý định quay lại điểm đến của khách du lịch nội địa trong du lịch cộng đồng tại Việt Nam | 186 | 49.104 |
| 19 | `LA-071–LA-074` (4) | Nguyễn Ngọc Phú | 2022 (`cover_imprint:2022`) | Trường Đại học Kinh tế Quốc dân | Quản trị kinh doanh | Ảnh hưởng của việc thực hiện trách nhiệm xã hội của doanh nghiệp đến cam kết của nhân viên với tổ chức tại các doanh nghiệp xây dựng trên địa bàn đồng bằng sông Hồng | 130 | 48.218 |
| 20 | `LA-075–LA-078` (4) | Lê Thị Loan | 2022 (`cover_imprint:2022`) | Trường Đại học Kinh tế Quốc dân | Quản trị kinh doanh | Nghiên cứu mối quan hệ giữa ý định và hành vi trong khởi sự kinh doanh: vai trò của các yếu tố cá nhân và bối cảnh | 218 | 52.194 |
| 21 | `LA-079–LA-082` (4) | Đoàn Văn Tình | 2021 (`cover_imprint:2021`) | Trường Đại học Kinh tế Quốc dân | Quản trị nhân lực | Ảnh hưởng của sự công bằng, chính xác và hài lòng trong đánh giá thực thi công vụ đến động lực làm việc của công chức ở Việt Nam | 243 | 64.294 |
| 22 | `LA-083–LA-086` (4) | Nguyễn Thanh Lân | 2021 (`cover_imprint:2021`) | Trường Đại học Kinh tế Quốc dân | Quản trị kinh doanh | Nghiên cứu các yếu tố tác động đến gia tăng giá trị đất đô thị tại Việt Nam | 296 | 86.860 |
| 23 | `LA-087–LA-090` (4) | Nguyễn Duy Thành | 2021 (`cover_imprint:2021`) | Trường Đại học Kinh tế Quốc dân | Quản trị kinh doanh | Mối quan hệ giữa hệ thống quản trị nguồn nhân lực kết quả cao, đổi mới và kết quả hoạt động của các doanh nghiệp tại Việt Nam | 234 | 63.755 |
| 24 | `LA-091–LA-094` (4) | Vũ Quảng | 2020 (`cover_imprint:2020`) | Trường Đại học Kinh tế Quốc dân | Quản trị kinh doanh | Nghiên cứu các nhân tố ảnh hưởng đến chất lượng đầu ra sinh viên các trường đại học sư phạm Việt Nam | 169 | 55.753 |
| 25 | `LA-095–LA-098` (4) | Ngô Tiến Quý | 2020 (`cover_imprint:2020`) | Trường Đại học Kinh tế Quốc dân | Tài chính – Ngân hàng | Nghiên cứu các yếu tố ảnh hưởng đến khả năng vỡ nợ của khách hàng cá nhân tại Ngân hàng Hợp tác xã Việt Nam | 134 | 40.135 |
| 26 | `LA-099–LA-102` (4) | Đỗ Thị Thu Hiền | 2020 (`cover_imprint:2020`) | Trường Đại học Kinh tế Quốc dân | Tài chính – Ngân hàng | Nghiên cứu nhân tố ảnh hưởng đến quyết định cho vay đối với khách hàng doanh nghiệp nhỏ và vừa tại các ngân hàng thương mại khu vực Tây Bắc Việt Nam | 204 | 98.117 |
| 27 | `LA-103–LA-106` (4) | Phan Anh Tuấn | 2020 (`cover_imprint:2020`) | Trường Đại học Kinh tế Quốc dân | Tài chính – Ngân hàng | Nghiên cứu các nhân tố ảnh hưởng đến ý định tham gia bảo hiểm cây lúa của hộ nông dân khu vực đồng bằng sông Hồng | 216 | 78.063 |
| 28 | `LA-107–LA-110` (4) | Lê Hoàng Anh | 2020 (`cover_imprint:2020`) | Trường Đại học Kinh tế Quốc dân | Tài chính – Ngân hàng | Các nhân tố ảnh hưởng đến tiếp cận tín dụng của hộ kinh doanh cá thể tại Việt Nam | 220 | 66.114 |
| 29 | `LA-111–LA-113` (3) | Nguyễn Thị Hoài Tâm | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Ngôn ngữ học | Đặc điểm của từ ngữ lóng trên tư liệu của tiếng Hán và tiếng Việt | 165 | 49.162 |
| 30 | `LA-114–LA-116` (3) | Đỗ Thị Hương Bưởi | 2021 (`cover_imprint:2021`) | Trường Đại học Sư phạm Hà Nội | Ngôn ngữ học | Tín hiệu thẩm mỹ thuộc trường nghĩa “mắt” trong kho tàng ca dao người Việt và thơ ca Việt Nam 1945–1975 | 178 | 74.441 |
| 31 | `LA-117–LA-119` (3) | Trần Thị Diễm Hạnh | 2020 (`cover_imprint:2020`) | Trường Đại học Sư phạm Hà Nội | Ngôn ngữ học | Đặc điểm ca từ trong hát Xoan Phú Thọ | 263 | 55.452 |
| 32 | `LA-120–LA-123` (4) | Trần Thị Phượng | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Lịch sử Việt Nam | Kinh tế nông nghiệp tỉnh Sơn La từ đầu thế kỉ XIX đến năm 1945 | 248 | 86.944 |
| 33 | `LA-124–LA-127` (4) | Phùng Gia Bách | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Lịch sử thế giới | Quan hệ Ấn Độ – Indonesia giai đoạn từ năm 1991 đến năm 2018 | 213 | 69.636 |
| 34 | `LA-128–LA-131` (4) | Đặng Thị Huế | 2021 (`cover_imprint:2021`) | Trường Đại học Sư phạm Hà Nội | Lịch sử Việt Nam | Phong trào yêu nước chống Pháp ở Nam Kỳ giai đoạn 1885–1918 | 215 | 60.697 |
| 35 | `LA-132–LA-135` (4) | Đặng Hoàng Oanh | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Lý luận văn học | Văn xuôi Việt Nam giai đoạn 1975 đến nay từ cách đọc chấn thương | 165 | 74.674 |
| 36 | `LA-136–LA-139` (4) | Nguyễn Diệu Minh Chân Như | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Văn học nước ngoài | Thiền tính trong thơ haiku và tranh mặc hội Nhật Bản | 218 | 89.084 |
| 37 | `LA-140–LA-142` (3) | Phan Thanh Việt | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Hán Nôm | Nghiên cứu văn bản Ngự chế cổ kim thể cách thi pháp tập | 283 | 55.298 |
| 38 | `LA-143–LA-146` (4) | Nguyễn Phúc Lộc | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Tâm lý học | Động cơ học tập bên trong của học sinh trung học cơ sở | 227 | 64.284 |
| 39 | `LA-147–LA-150` (4) | Phan Thị Định | 2021 (`cover_imprint:2021`) | Trường Đại học Sư phạm Hà Nội | Tâm lý học | Thích ứng tâm lý với tái hòa nhập cộng đồng của người chấp hành xong biện pháp xử lý hành chính đưa vào trường giáo dưỡng | 203 | 70.246 |
| 40 | `LA-151–LA-154` (4) | Nguyễn Thị Xuân Yến | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Lý luận và Lịch sử giáo dục | Giáo dục kĩ năng làm việc nhóm cho trẻ mẫu giáo 5–6 tuổi qua hoạt động khám phá môi trường xung quanh | 220 | 52.093 |
| 41 | `LA-155–LA-157` (3) | Lưu Thị Dịu | 2021 (`cover_imprint:2021`) | Trường Đại học Sư phạm Hà Nội | LL&PPDH bộ môn Văn và Tiếng Việt | Phát triển năng lực đánh giá trong dạy học đọc hiểu văn bản ở môn Tiếng Việt cho sinh viên sư phạm tiểu học | 266 | 76.752 |
| 42 | `LA-158–LA-161` (4) | Nguyễn Thế Hưng | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | LL&PPDH bộ môn Văn và Tiếng Việt | Phát triển năng lực dạy học đọc hiểu văn bản đa phương thức cho sinh viên sư phạm Ngữ văn | 266 | 116.606 |
| 43 | `LA-162–LA-164` (3) | Trần Thị Kim Liên | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Giáo dục mầm non | Chuẩn bị cho trẻ 24 – 36 tháng tuổi thích ứng với trường mầm non | 248 | 65.899 |
| 44 | `LA-165–LA-167` (3) | Phạm Thị Trang | 2020 (`cover_imprint:2020`) | Trường Đại học Luật Hà Nội | Luật Kinh tế | Cơ chế kiểm soát rủi ro đối với hợp đồng có giá trị lớn trong công ty | 205 | 77.780 |
| 45 | `LA-168–LA-171` (4) | Chu Ngọc Quỳnh | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | LL&PPDH bộ môn Lịch sử | Thiết kế và sử dụng bảo tàng số hóa trong dạy học Lịch sử Việt Nam từ thế kỉ X đến thế kỉ XIX ở trường Trung học phổ thông | 288 | 79.139 |
| 46 | `LA-172–LA-175` (4) | Nguyễn Đức Toàn | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | LL&PPDH bộ môn Lịch sử | Sử dụng di sản văn hóa vùng ĐBSCL trong dạy học Lịch sử Việt Nam từ nguồn gốc đến năm 1918 ở trường THPT thành phố Cần Thơ | 291 | 74.747 |
| 47 | `LA-176–LA-179` (4) | Nguyễn Thị Minh Phượng | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Lý luận văn học | Tiểu thuyết lịch sử Việt Nam đương đại – nhìn từ góc độ thể loại | 177 | 105.184 |
| 48 | `LA-180–LA-183` (4) | Hồ Thị Vân Anh | 2022 (`cover_imprint:2022`) | Trường Đại học Sư phạm Hà Nội | Văn học nước ngoài | Tiểu thuyết William Faulkner từ góc nhìn nhân học văn hóa | 169 | 87.216 |
| 49 | `LA-184–LA-187` (4) | Nguyễn Thị Liên Hương | 2022 (`cover_imprint:2022`) | Trường Đại học Thương mại | Tài chính – Ngân hàng | Nghiên cứu tác động của phát triển bền vững doanh nghiệp đến chi phí sử dụng vốn tại các doanh nghiệp niêm yết Việt Nam | 176 | 49.908 |
| 50 | `LA-188–LA-191` (4) | Âu Thị Nguyệt Liên | 2022 (`cover_imprint:2022`) | Đại học Huế | Quản trị kinh doanh | Nghiên cứu dịch vụ hỗ trợ thuế và sự tuân thủ thuế của doanh nghiệp nhỏ và vừa | 240 | 66.177 |
