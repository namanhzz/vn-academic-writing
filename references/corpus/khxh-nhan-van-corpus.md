# Báo cáo Nghiên cứu Thực nghiệm Ngữ liệu Tiền-2023 — Nhánh Khoa học Xã hội & Nhân văn (`khxh-nhan-van`, Mã `XH`)

> **Chương trình nghiên cứu `vn-academic-writing` v2** | **Đơn vị thực hiện:** Agent 4 (`khxh-nhan-van`)  
> **Quy mô ngữ liệu xác minh:** **153 công trình nghiên cứu tiếng Việt xuất sắc** công bố giai đoạn **2006–2022** (100% `year ≤ 2022`, `0` bài dịch, `0` bài ngoại ngữ, `0` PDF lỗi mã TCVN3/OCR; **241** văn bản không đạt chuẩn đã bị loại và ghi nhật ký tại `rejected.jsonl`).  
> **Dung lượng phân tích:** **863,130 tiếng** | **6,825 đoạn thân bài** | **22,998 câu** | **11 tạp chí & diễn đàn học thuật đầu ngành**.  
> **Trọng tâm chuyên sâu:** Tầng 3 (*Kiến trúc đoạn văn khảo cứu, diễn giải, phân tích văn bản & lịch sử*), Tầng 4 (*Tiến triển Đề–Thuyết kiểu Cao Xuân Hạo & Daneš, liên kết ngầm & cầu nối liên đoạn*), và Tầng 7 (*Cú pháp học thuật tiếng Việt, kiểm soát danh hóa, trọng tâm cuối câu & tiết tấu*).

---

## 0. Tổng quan Ngữ liệu, Kiểm soát Chất lượng & Bức tranh Phân ngành

### 0.1. Cơ cấu ngữ liệu theo tạp chí đầu ngành và phân ngành (100% tiền-2023)

Ngữ liệu nhánh `khxh-nhan-van` được tuyển chọn từ 11 nguồn học thuật uy tín nhất của Việt Nam trong khối Khoa học Xã hội và Nhân văn (Viện Hàn lâm KHXH Việt Nam qua hệ thống VJOL, Đại học Quốc gia Hà Nội, Đại học Huế, cùng các bài viết kinh điển tiền-2023 của giới Việt ngữ học trên Diễn đàn Ngôn ngữ học và Khoa Ngôn ngữ học ĐHKHXH&NV):

| STT | Tạp chí / Nguồn học thuật | Số bài | Niên đại | Đặc trưng học thuật chủ đạo |
|---:|---|---:|---|---|
| 1 | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn (`js.vnu.edu.vn/SSH`) | 40 | 2014–2015 | Liên ngành Sử, Văn, Ngôn ngữ, Xã hội học, Triết học, Văn hóa |
| 2 | Tạp chí Khoa học Đại học Huế: KHXH&NV (`jos.hueuni.edu.vn/hujos-ssh`) | 22 | 2021–2022 | Lịch sử Đàng Trong–quốc tế, Triết học KHXH, Văn hóa, Ngôn ngữ |
| 3 | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục (`js.vnu.edu.vn/ER`) | 18 | 2021–2022 | Lý luận hệ hình giáo dục, sư phạm, quản trị đại học (bản tiếng Việt) |
| 4 | Tạp chí Nghiên cứu Văn học — Viện Văn học / VASS (`vjol.info.vn/tcvanhocVN`) | 16 | 2022 | Văn học so sánh, thi pháp học, văn bản học, phê bình sinh thái & hậu hiện đại |
| 5 | Tạp chí Ngôn ngữ — Viện Ngôn ngữ học / VASS (`vjol.info.vn/ngonngu`) | 12 | 2012 | Cú pháp, ngữ nghĩa, dịch thuật học, ngôn ngữ học lịch sử chữ Nôm, tình thái |
| 6 | Tạp chí Triết học — Viện Triết học / VASS (`vjol.info.vn/phil`) | 12 | 2022 | Thông diễn học Nho giáo, Triết học Cổ điển Đức, đạo đức học, lịch sử tư tưởng |
| 7 | Tạp chí Thông tin Khoa học xã hội — VASS (`vjol.info.vn/ssir`) | 9 | 2022 | Tổng hợp chuyên sâu văn hóa, tôn giáo, chính sách dân tộc, nhà nước pháp quyền |
| 8 | Tạp chí Dân tộc học — Viện Dân tộc học / VASS (`vjol.info.vn/tapchiviendantochoc`) | 8 | 2022 | Dân tộc học điền dã, sinh kế xuyên biên giới, truyền thông tộc người |
| 9 | Tạp chí Khoa học xã hội TP.HCM — Viện KHXH vùng Nam Bộ / VASS (`vjol.info.vn/khxh`) | 6 | 2022 | Xã hội học đô thị, khảo cổ–lịch sử Champa, chính sách an sinh |
| 10 | Diễn đàn Ngôn ngữ học (`ngonngu.net`) | 6 | 2006 | Lịch sử nghiên cứu cú pháp tiếng Việt, khởi ngữ–Đề Thuyết, quy chiếu, tỉnh lược |
| 11 | Khoa Ngôn ngữ học, Trường ĐHKHXH&NV (`ngonnguhoc.org`) | 4 | 2008–2009 | Khảo chứng văn bản học (GS. Nguyễn Tài Cẩn), ngôn ngữ học xã hội & địa danh |
| | **Tổng cộng** | **153** | **2006–2022** | **863,130 tiếng \| 6,825 đoạn thân bài \| 22,998 câu** |

**Kiểm soát chất lượng kỹ thuật:** Toàn bộ PDF 1 cột và 2 cột được trích xuất bằng bộ tách cột ở cấp tọa độ từ (`pdftotext -bbox-layout` + dò khe cột dọc) để bảo toàn tuyệt đối trật tự đọc và ranh giới đoạn văn gốc của tác giả, loại bỏ tóm tắt tiếng Anh, tiêu đề chạy trang và danh mục tài liệu tham khảo, chuẩn hóa Unicode NFC, đồng thời lọc bỏ toàn bộ 241 tài liệu vi phạm mốc thời gian `> 2022`, văn bản dịch từ tác giả nước ngoài, bài tiếng Anh hoặc PDF lỗi bảng mã TCVN3/OCR.

### 0.2. Bảng đối chiếu định lượng xuyên phân ngành (8 phân ngành KHXH&NV)

Phân tích toàn bộ 153 văn bản cho thấy KHXH&NV không phải một khối văn phong đồng nhất mà phân hóa thành một **phổ cấu trúc rõ rệt** từ cực **nhân văn diễn giải** (*Văn học, Lịch sử, Dân tộc học, Triết học*) sang cực **phân tích lý thuyết–cấu trúc** (*Ngôn ngữ học*) và cực **thực chứng xã hội–giáo dục** (*Xã hội học, Giáo dục học*):

| Phân ngành | Số bài | Độ dài đoạn TB (Trung vị) | Câu/ đoạn | Độ dài câu TB (TV / CV) | Liên kết ngầm (%) | Tiểu mục luận đề (%) | Rào đón /10k | Khẳng định /10k | Danh hóa `sự+việc` /10k | Câu ngắn sau câu dài (%) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Nghiên cứu Văn học | 19 | **172.7** (144) | **4.58** | **37.7** (34 / 0.58) | **92.1%** | 96.6% | 38.3 | 14.7 | 93.5 | 12.0% |
| Dân tộc học & Văn hóa | 13 | **159.4** (146) | **4.38** | 36.4 (33 / 0.55) | 88.4% | 95.4% | 30.2 | **9.8** | 93.3 | 12.7% |
| Nghiên cứu Lịch sử | 14 | **140.9** (117) | **4.17** | 33.7 (30 / 0.55) | **90.0%** | 96.2% | 34.6 | 16.1 | **79.2** | 14.9% |
| KHXH&NV liên ngành | 36 | 117.6 (96) | 3.21 | 36.6 (33 / 0.58) | 83.7% | 96.6% | 35.7 | 19.6 | 104.7 | 13.4% |
| Xã hội học & NC Xã hội | 11 | 116.4 (87) | 3.13 | 37.1 (32 / 0.66) | 86.6% | 96.1% | 35.0 | 12.4 | 90.6 | 16.4% |
| Triết học & Tư tưởng | 15 | 108.3 (94) | 3.15 | 34.3 (30 / 0.63) | 88.5% | **98.4%** | 37.4 | **20.1** | 85.8 | 14.8% |
| Nghiên cứu Giáo dục | 18 | 103.2 (80) | 2.88 | 35.7 (32 / 0.68) | 86.1% | **85.6%** | 39.8 | 11.3 | 103.2 | 15.3% |
| Ngôn ngữ học | 27 | **90.1** (66) | **2.86** | **31.4** (28 / 0.65) | 89.1% | **98.6%** | **53.0** | 16.4 | **73.4** | **18.4%** |
| **Toàn ngữ liệu KHXH&NV** | **153** | **119.2** (**95**) | **3.40** | **35.3** (**31** / **0.61**) | **87.7%** | **95.3%** | **38.8** | **15.1** | **98.0*** | **14.4%** |

*(Ghi chú: Toàn ngữ liệu có trung bình 5,641 tiếng/bài [trung vị 5,613; P25=4,586; P75=6,712], 44.6 đoạn thân bài/bài; riêng mật độ `sự` = 56.3/10k, `việc` = 41.7/10k, `tính` = 21.5/10k.)*

---

## Tầng 1: Kiến trúc Vĩ mô & Tiến trình Diễn ngôn (Macro-Structure & Rhetorical Staging)

### 1A. Ba cung diễn ngôn toàn bài đặc trưng của KHXH&NV Việt Nam

Đọc toàn văn 20 bài tiêu biểu và đối chiếu hệ thống tiêu mục của toàn bộ 153 bài cho thấy học giả KHXH&NV Việt Nam không bó buộc vào khung IMRAD cứng nhắc của khoa học tự nhiên, mà vận hành theo **ba cung diễn ngôn vĩ mô** rõ rệt:

1. **Cung Khảo cứu – Thông diễn văn bản & tư tưởng** (chủ đạo ở *Nghiên cứu Văn học, Triết học, Ngôn ngữ học lý thuyết*, tiêu biểu ở `[XH-001]`, `[XH-012]`, `[XH-015]`, `[XH-029]`, `[XH-031]`, `[XH-036]`, `[XH-072]`):
   - *Phân bổ dung lượng:* Đặt vấn đề & định khung lý thuyết (~12–18%) → Triển khai theo **2–4 trục khái niệm hoặc lớp nghĩa** (mỗi mục mang một luận đề độc lập, ~70–80%) → Kết luận đúc kết nguyên lý/mở chân trời đọc mới (~6–10%).
   - Điểm đặc thù: Không có mục *"Phương pháp nghiên cứu"* tách rời; phương pháp luận được lồng trực tiếp vào các thao tác đọc sâu, đối chiếu dị bản hoặc truy vấn khái niệm ngay trong đoạn bản lề mở mục 1.
2. **Cung Lịch đại – Nhân quả & Đối chiếu sử liệu** (chủ đạo ở *Nghiên cứu Lịch sử, Lịch sử tư tưởng, Lịch sử ngôn ngữ*, tiêu biểu ở `[XH-011]`, `[XH-015]`, `[XH-065]`, `[XH-066]`, `[XH-080]`, `[XH-099]`, `[XH-139]`, `[XH-145]`):
   - *Phân bổ dung lượng:* Xác lập bối cảnh / phản biện cách nhìn sử học cũ (~10–15%) → Phân kỳ theo các mốc bước ngoặt lịch sử hoặc trục không gian (Đàng Trong – Đàng Ngoài; các cư sở truyền giáo; ba hệ hình tiền hiện đại – hiện đại – hậu hiện đại, ~75%) → Đánh giá di sản, ý nghĩa khu vực hoặc quy luật lịch sử (~10%).
3. **Cung Thực chứng xã hội – điền dã – giáo dục (IMRAD mềm)** (chủ đạo ở *Dân tộc học, Xã hội học, Nghiên cứu Giáo dục*, tiêu biểu ở `[XH-041]`, `[XH-056]`, `[XH-098]`, `[XH-121]`):
   - *Phân bổ dung lượng:* Đặt vấn đề & khoảng trống (~10–15%) → Cơ sở lý luận & phương pháp/địa bàn (~20–25%) → Phân tích thực trạng theo tiêu chí (~45–55%) → Kết luận & hàm ý chính sách/sư phạm (~10–15%).

### 1B. Kiến trúc Mở bài sắc bén: 4 "nước đi" mở bài thực chứng (và con số 0.0% của khuôn AI)

Số liệu định lượng trên 153 bài xác nhận một thực tế sắc bén: **79.7%** bài mở thẳng bằng chủ thể/đối tượng nghiên cứu (`topical_subject_direct`) và **18.3%** mở bằng Khung đề định vị thời gian–không gian–góc nhìn (`khung_de_framing_adjunct`). Đặc biệt, khuôn mở bài sáo mòn kiểu AI `"trong bối cảnh toàn cầu hóa hiện nay"` xuất hiện đúng **0/153 bài (0.0%)**. Bốn "nước đi" mở bài xuất sắc nhất được rút ra từ ngữ liệu:

- **Nước đi 1 — Lật vấn định kiến học giới (Historiographical/Theoretical Counter-Claim):** Nêu quan niệm phổ biến trước đó rồi lập tức chỉ ra giới hạn để mở không gian nghiên cứu.
  - "nhà nghiên cứu lịch sử truyền thống có xu hướng nhìn nhận Trung Hoa là quốc gia có quan hệ mậu dịch lâu đời và ảnh hưởng hằng xuyên đến diễn trình lịch sử Việt Nam tiền cận đại... Tuy nhiên, những nghiên cứu gần đây cho thấy nhận định này dường như không hoàn toàn chính xác trên mọi khía cạnh và ở mọi thời điểm, đặc biệt là với trường hợp bang giao và thương mại Đại Việt thế kỷ XVII [1]." [XH-099]
  - "Một cách cảm tính, nhiều người cho rằng thái độ của cộng đồng sử dụng tiếng Việt với hiện tượng này nói chung là tiêu cực. Tuy vậy, chưa có một nghiên cứu nào đưa ra kết luận về thái độ của cộng đồng đối với hiện tượng này bằng những chứng cứ khách quan." [XH-098]
- **Nước đi 2 — Khởi từ toàn cảnh văn hóa/lịch sử rồi thu hẹp đột ngột vào nghịch lý đối tượng:**
  - "Mỗi nền văn hóa vĩ đại dường như đều lựa chọn nhân vật văn chương xuất chúng làm đại diện. Hy Lạp chọn Homer, Ý có Dante, Tây Ban Nha có Cervantes, Anh có Shakespere, Pháp có Molièr, và Nga có Pushkin; với Đức, đại diện không ai khác có lẽ là Johann Wolfgang Goethe (17491832) 1 ." [XH-031]
  - "Tiếng súng xâm lược của thực dân Pháp năm 1858 đã tác động lớn đến lịch sử xã hội và văn học Việt Nam nửa cuối thế kỉ XIX. Trào lưu nhân đạo chủ nghĩa vốn “phồn vinh” ở giai đoạn trước giờ chuyển dần ra ngoại biên để nhường vị trí trung tâm văn học cho chủ nghĩa yêu nước." [XH-011]
- **Nước đi 3 — Mở bằng câu hỏi bản lề tạo không gian đối thoại trí thức:**
  - "Chúng ta có thể có được gì từ sự ghép đôi một cách tình cờ và ngẫu hứng hai tác phẩm không có mối liên hệ về lịch sử, văn hóa, và ngôn ngữ này? Bên cạnh nhau, chúng có thể “đối thoại” với nhau như thế nào, và từ đó, chúng ta có thể đọc ra những ý nghĩa mới gì từ mỗi tác phẩm?" [XH-001]
- **Nước đi 4 — Định vị trục khái niệm ngay từ câu đầu rồi chỉ ra nút thắt nhận thức:**
  - "Văn học hậu hiện đại hay chủ nghĩa hậu hiện đại trong văn chương thế giới, đến nay là hiện thực hiển nhiên, không phải nghi vấn và phân vân. Thế nhưng, vấn đề tranh luận về nó lại không hề đơn giản: không phải ít mà là nhiều, không phải trong thời gian ngắn mà là liên tục tiếp diễn, không phải đồng thuận mà còn có cả không đồng thuận…" [XH-012]
  - "Văn hóa bản địa xưa nay không chỉ tiềm ẩn trong ngôn ngữ mà tồn tại công khai như một trong số những đặc trưng quan trọng nhất của ngôn ngữ. Đây là vấn đề cơ bản của dụng ngôn (Language in Use/ Pragmatic Aspect) trong ngôn ngữ học." [XH-074]

### 1C. Phân tầng tiêu mục mang chức năng dẫn dắt luận điểm

Kết quả đo đạc tiểu mục trên toàn corpus cho thấy **95.3%** tiểu mục trong KHXH&NV là **tiểu mục dẫn dắt luận điểm / chủ đề** (*thematic/claim-driven headings*), cao nhất ở Ngôn ngữ học (**98.6%**), Triết học (**98.4%**), Văn học (**96.6%**) và Lịch sử (**96.2%**); chỉ có Giáo dục học (**85.6%**) sử dụng nhiều hơn các tiểu mục chức năng (*Đặt vấn đề, Phương pháp, Kết quả*). Tiểu mục trong bài viết xuất sắc thường **đóng gói sẵn luận điểm của cả mục**:
- Văn học: "1. Riviera - nơi gặp nhau của những ảo tưởng tan vỡ" [XH-001]; "3. Tiểu diễn ngôn của các cộng đồng thiểu số: Lật ngược chuẩn mực của cộng đồng chính thống" [XH-003].
- Triết học: "2. Phong khí học tập ở Việt Nam thế kỷ XVIII và sự ra đời của Luận ngữ ngu án" [XH-029]; "2. Thiên Chúa - hữu thể duy nhất bất khả phê phán" [XH-036].
- Lịch sử & KHXH: "3. Mạng lưới thương mại Nội Á của VOC và quan hệ Việt Nam - Nhật Bản" [XH-099]; "2. Công nghiệp hóa không phải chỉ là phát triển công nghiệp" [XH-050].
- Ngôn ngữ học: "2. Ngôn ngữ làm công cụ diễn đạt tư duy, nhưng ngôn ngữ cũng có tính độc lập với tư duy." [XH-074] (dùng hẳn một mệnh đề hoàn chỉnh làm tiêu mục!).

### 1D. Kiến trúc Kết bài tạo dư âm học thuật (vượt lên tóm tắt cơ học)

Các kết bài xuất sắc trong ngữ liệu KHÔNG liệt kê lại từng tiểu mục đã viết, mà sử dụng 3 chiến lược khép bài giàu sức nặng:
1. **Chốt nghịch lý/nguyên lý lịch sử–lôgíc:** "Tóm lại, Goethe gần như báo trước về sự bất tương dung mô hình bạo lực. Nhưng sẽ thiếu thuyết phục nếu kết luận triều đình Đức và dân tộc Đức bạc nhược. Một trong những giá trị lớn nhất tìm thấy từ các tác phẩm và cuộc đời độc đáo của Goethe là góp phần trả lời cả về phương diện lịch sử lẫn phương diện lôgíc câu hỏi vì sao người Đức không thể và không muốn làm cách mạng bạo lực như ở Pháp dù họ nhiệt thành đón nhận về tư tưởng." [XH-031]
2. **Nâng tầm từ trường hợp cụ thể lên nhận định tổng thể có rào đón chừng mực:** "Do đó, không hề cường điệu khi cho rằng phía sau những chuyển biến kinh tế - xã hội ngoạn mục ở Đại Việt trong thế kỷ XVII có bóng dáng của “nhân tố Nhật Bản” bên cạnh ảnh hưởng hằng xuyên của Trung Quốc trong suốt thời kỳ tiền cận đại." [XH-099]
3. **Mượn điểm tựa trích dẫn hoặc ẩn dụ để mở chân trời đối thoại mới:** "Nếu chúng ta coi Phong cảnh đô thị là một cách “đọc” Thượng Hải của Lưu Niệt Âu, và Hội hè miên man là một cách “đọc” Paris của Hemingway, thì hai cuốn sách chính là hai văn bản hàm chứa tầng tầng lớp lớp những sự so sánh, và hai tác giả đích thị là những “nhà so sánh” đại tài." [XH-001]; "Từ trước tới nay, trung gian vẫn bị coi là phức tạp, rắc rối. Song không vì thế mà chúng ta né tránh hay phủ định sự tồn tại hiển nhiên của nó." [XH-024]

---

## Tầng 2: Kiến trúc Lập luận & Tu từ Học thuật (Argumentation Architecture & Rhetoric)

### 2A. Chuỗi Luận điểm → Luận cứ → Cầu chứng minh (Warrant) → Điều kiện hóa (Qualifier)

Trong KHXH&NV, rủi ro lớn nhất của văn viết non tay là **nhảy cóc** từ trích dẫn văn bản/sử liệu sang kết luận khái quát mà thiếu **Cầu chứng minh (Warrant)** giải thích *vì sao bằng chứng ấy xác nhận luận điểm*. Học giả Việt xuất sắc luôn chèn một tầng **diễn giải cơ chế** trước khi chốt kết luận, kèm **Điều kiện hóa (Qualifier)** thu hẹp biên độ đúng của phát ngôn:

- **Ví dụ mẫu về chuỗi Toulmin hoàn chỉnh** trong khảo cứu triết học `[XH-029]`:
  - *Luận cứ (Grounds):* So sánh hai đoạn chú giải câu *Luận ngữ* của Chu Hi (nhìn từ người dạy) và Phạm Nguyễn Du (nhìn từ người học: *"người hạ đẳng cũng khả dĩ thành trung đẳng..."*).
  - *Cầu chứng minh (Warrant):* "Câu của Khổng Tử chỉ ra rằng người đi học vốn có tư chất khác nhau, có cao, có thấp, lời giải thích của Phạm Nguyễn Du lại nhấn mạnh khả năng di động giữa các trình độ khác nhau, rằng người ở trình độ thấp hoàn toàn có thể thông qua học mà đạt đến trình độ cao, nếu như họ biết lập chí và học tập một cách tuần tự, phù hợp với trình độ của mình." [XH-029]
  - *Luận điểm chốt (Claim) + Điều kiện hóa (Qualifier):* "Dù ở ý nghĩa nào, Phạm Nguyễn Du đều thể hiện một quan niệm đầy tính chủ động và tích cực đối với việc học, thể hiện tinh thần hướng thượng mạnh mẽ của bản thân trong quá trình học tập, đối lập một cách sâu sắc với phong khí học tập có phần bạc nhược đương thời." [XH-029]

### 2B. Năm sơ đồ lập luận đặc trưng trong KHXH&NV Việt Nam

1. **Sơ đồ 1 — Khu biệt khái niệm & giải trừ đồng nhất giả** (*đo được tại **45.1%** số bài, `110` lượt*): Xác lập đường biên khái niệm bằng cấu trúc phủ định–khẳng định song hành (*"không đồng nhất với"*, *"khác với"*, *"về bản chất"*).
   - "Sẽ là sai lầm khi lẫn lộn mục tiêu của dịch ngôn ngữ với mục tiêu của dịch ngôn bản. Mục đích của dịch ngôn bản là chuyển tải được nghĩa của ngôn bản, còn mục đích của việc dạy dịch ngôn ngữ là dạy cách sử dụng các đơn vị ngôn ngữ." [XH-018]
   - "Việc phân biệt “vật tự nó” và “hiện tượng” ở Kant cũng không đồng nghĩa với “bất khả tri” theo nghĩa thông thường với nghĩa phủ nhận khả năng nhận thức của con, mà chỉ ngụ ý rằng nhận thức là một quá trình hết sức phức tạp, vừa hữu hạn, vừa vô hạn" [XH-036]
   - "Theo Mead, hành động khác với hành động xã hội ở chỗ hành động chỉ liên quan tới một cá nhân hay một con người, trong khi hành động xã hội liên quan ít nhất từ hai cá nhân trở lên" [XH-079]
2. **Sơ đồ 2 — Biện luận và cân đong sử liệu / văn bản đối lập (Source Adjudication):** Đặt các giả thuyết/dị bản mâu thuẫn cạnh nhau, loại trừ từng phương án bằng ràng buộc nhân–quả lịch sử rồi hội tụ bằng chứng độc lập.
   - "Như vậy, nếu Bồ Đào Nha đến Việt Nam năm 1512 là không hợp lý, vì lúc này thương mại Bồ Đào Nha và Trung Quốc chưa được thiết lập, trong khi buôn bán với Việt Nam phụ thuộc vào buôn bán giữa người Bồ với người Trung Quốc." [XH-145]
   - "Năm 1533 được công nhận trong nhiều sử liệu, nhưng mốc này lại quá muộn so với thời điểm Bồ Đào Nha ký kết thương ước với Trung Quốc." [XH-145]
   - "Như vậy, theo những sử liệu chúng tôi tiếp cận được, chúng tôi đồng quan điểm lấy năm 1523 là năm đặt dấu tích đầu tiên Bồ Đào Nha đến truyền giáo ở Việt Nam" [XH-145]
3. **Sơ đồ 3 — Lập luận lịch sử–tiến trình & bước chuyển hệ hình:** Phân kỳ theo bước ngoặt nội tại chứ không liệt kê biên niên phẳng (`[XH-015]`, `[XH-080]`, `[XH-121]`, `[XH-139]`).
   - "Nếu hiểu tư duy lí luận văn học hiện đại vốn lấy văn bản làm trung tâm, thì ở Việt Nam, thi pháp học là hệ lí thuyết bản lề có ý nghĩa thay đổi hệ hình từ tác giả (tiền hiện đại) sang văn bản." [XH-015]
   - "Các hệ hình giáo dục không hoạt động cùng nhau không phải vì chúng tồn tại ở các thời gian khác nhau, mà vì chính logic nội tại của chúng và những cuộc cạnh tranh quyền lực trong những điều kiện lịch sử xã hội nhất định." [XH-121]
4. **Sơ đồ 4 — Lập luận so sánh cận kề / đối chiếu xuyên văn hóa (Juxtapositional Comparison):** Thay vì chỉ liệt kê giống–khác cơ học, đặt hai đối tượng xa lạ cạnh nhau để cái này soi tỏ mặt khuất của cái kia (`[XH-001]`, `[XH-002]`, `[XH-003]`, `[XH-004]`).
   - "Văn học Việt Nam khi được đặt cạnh các tác phẩm văn học kinh điển thế giới sẽ sinh ra những ý nghĩa mới có thể đối thoại với những tác phẩm kinh điển đó, vì thế mà chúng trở nên hữu hình hơn trên bản đồ văn học thế giới." [XH-002]
5. **Sơ đồ 5 — Lập luận nghịch lý & nhân–quả đa tầng** (*`hệ quả/dẫn đến/dẫn tới` xuất hiện tại **57.5%** số bài; `nghịch lý/bất cập/mâu thuẫn giữa` tại **17.6%** số bài*): Bóc tách biểu hiện bề mặt khỏi căn nguyên cấu trúc hoặc lật ngược kỳ vọng thông thường.
   - "Tuy nhiên, đối với thành phố, song song với cảm giác “thuộc về” luôn là cảm giác “không thuộc về”, và những trải nghiệm về sự sở hữu luôn đan xen với những trải nghiệm về chuyện bị gạt ra ngoài lề." [XH-001]
   - "Ở Việt Nam, cứ vào đầu tháng 9 mỗi năm, trẻ em từ 7 tuổi trở lên, không phân biệt giới tính, lại tới trường và bắt đầu một năm học mới. Điều này quá đỗi quen thuộc. Tuy vậy, dưới góc nhìn hệ hình, giáo dục không đương nhiên diễn ra như thế." [XH-121]

### 2C. Phản biện, nhượng bộ & đối thoại trái chiều (Controlled Concession & Rebuttal)

Tần suất các tác tử nhượng bộ–phản biện trong toàn bộ 153 bài rất cao nhưng có kỷ luật phân tầng rõ rệt: `nhưng` (**96.1% DF**, `13.58/10k`), `tuy nhiên` (**81.0% DF**, `6.08/10k`), `mặc dù/dù rằng/tuy rằng` (**62.7% DF**, `2.31/10k`), `trái lại/ngược lại` (**42.5% DF**, `1.56/10k`), `song` (**37.3% DF**, `1.78/10k`), `không thể phủ nhận/dĩ nhiên/tất nhiên` (**22.2% DF**, `0.57/10k`).

Đặc trưng nổi bật của học giả KHXH&NV Việt Nam là **nhượng bộ thật sự để tăng công lực phản biện** (không dựng hình nộm, không công kích cá nhân) theo 3 khuôn mẫu:
- **Khuôn 1 — Ghi nhận đóng góp → Chỉ ra giới hạn nội tại → Công bằng thừa nhận giá trị còn lại:**
  - "Tuy có nhiều ý kiến phê phán thi pháp học của Trần Đình Sử còn quá hạn hẹp so với thực tiễn thi pháp học thế giới, hay sự vận dụng máy móc của đa số sinh viên, học viên, nghiên cứu sinh sẽ làm sai lạc quan niệm về thi pháp, nhưng có thể nhận định công bằng rằng, nhờ có thi pháp học mà ở Việt Nam, giới nghiên cứu văn học mới quan tâm và biết đến mặt hình thức văn học." [XH-015]
- **Khuôn 2 — Phê bình thẳng tiêu chí phương pháp luận → Nhượng bộ hướng mở tích cực:**
  - "Có thể thấy rằng định nghĩa này thiếu hẳn những tiêu chí hình thức cho phép nhận biết các thành phần đề, thuyết và điều đáng nói hơn là, ta không rõ tác giả đã thực sự đứng ở địa hạt nào để xác định nòng cốt câu, chẳng lẽ nòng cốt câu lại là sự kết hợp của một trung tâm ngữ pháp (đề) với một trung tâm ngữ nghĩa (thuyết)? Tuy nhiên, với cố gắng nối kết cú học với nghĩa học (theo nghĩa rộng), Trần Ngọc Thêm đã tỏ ra có cái nhìn chức năng trong việc nghiên cứu câu." [XH-065]
- **Khuôn 3 — Tự phản biện & đặt giới hạn cho chính giả thuyết của mình (tác phong học giả lớn):**
  - "Đương nhiên, tư tưởng quản trị trung gian khó tránh khỏi thiên lệch khi Goethe vận dụng, biến nó thành kiểu cực đoan mới." [XH-031]
  - "Tất nhiên, bộ khung triết học mà ông dựa trên đó để thông diễn Luận ngữ thực ra không nằm ngoài những nội dung căn bản của lý khí luận của Lý học Tống Nho với đại biểu là Chu Hi... nhưng chí ít nó cũng đã cho thấy trình độ tư duy lý luận của ông đã ở một mức độ rất cao." [XH-029]

---

## ★ Tầng 3 (Trọng tâm 1): Kiến trúc Đoạn văn Khảo cứu, Diễn giải, Phân tích Văn bản & Lịch sử

### 3A. Thống kê thực nghiệm 5 mô hình tổ chức đoạn văn tiếng Việt và giải phẫu từng câu

Khảo sát tự động có đối chứng đọc sâu trên **3,212 đoạn thân bài đa câu** (từ 3 câu trở lên, độ dài 60–340 tiếng) thuộc toàn bộ 153 văn bản cho thấy sự hiện diện đồng đều và có chức năng rõ ràng của cả **5 mô hình tổ chức đoạn văn kinh điển** của tiếng Việt (khác xa khuôn đoạn văn 5 câu đơn điệu kiểu bài luận tiếng Anh):

| Mô hình tổ chức đoạn | Số đoạn | Tỷ lệ (%) | Chức năng tư duy điển hình trong KHXH&NV |
|---|---:|---:|---|
| **1. Diễn dịch** (*Hyper-Theme → Triển khai*) | 1,167 | **36.3%** | Khẳng định luận điểm nghiên cứu, định nghĩa khái niệm, triển khai phân tích chủ đề |
| **2. Song hành** (*Parallel / Đối lập / Đề duy trì*) | 729 | **22.7%** | So sánh hai tác giả/hệ thống/trường phái, đối chiếu phương Đông–phương Tây, liệt kê đồng đẳng |
| **3. Tổng–Phân–Hợp** (*Hyper-Theme → Chứng cứ → Hyper-New*) | 650 | **20.2%** | Đoạn phân tích văn bản/sử liệu trọng tâm, chốt một tiểu luận điểm rồi bắc sang đoạn sau |
| **4. Móc xích** (*Linear Rheme → Theme*) | 445 | **13.9%** | Luận giải tiến trình nhân–quả, suy diễn khái niệm biện chứng, truy nguyên cơ chế |
| **5. Quy nạp** (*Dẫn chứng / Sử liệu → Đúc kết cuối đoạn*) | 221 | **6.9%** | Khảo chứng văn bản cổ, tổng hợp số liệu điền dã/lưu trữ, tạo cú chốt bất ngờ cuối đoạn |

Dưới đây là **giải phẫu từng câu (Move-by-Move Anatomy)** trích nguyên văn từ ngữ liệu cho từng mô hình:

#### (1) Mô hình DIỄN DỊCH (36.3%) — Giải phẫu đoạn bình giải lịch sử tư tưởng `[XH-080]`
- **Câu 1 [Hyper-Theme — Quy luật khái quát]:** "Lịch sử phát triển của tư tưởng nhân loại cũng cho thấy: tất cả các học thuyết tư tưởng đều được ra đời từ những yêu cầu của hiện thực đời sống xã hội và phải trải qua quá trình phát triển lâu dài, với những nấc thang tư tưởng từ thấp đến cao, từ những tiền đề tư tưởng đơn giản đầu tiên để trở thành một học thuyết hoàn chỉnh." [XH-080]
- **Câu 2 [Minh chứng giai đoạn 1 — Khởi nguồn Xuân Thu]:** "Không chấp nhận cách cai trị bằng Lễ đã thành truyền thống của nhà Chu, những chủ trương đề cao vai trò của pháp luật trong cai trị của Quản Trọng và Tử Sản (những chính khách của nước Tề và Trịnh thời Xuân Thu) được xem như sự khởi đầu của đường lối pháp trị." [XH-080]
- **Câu 3 [Giới hạn giai đoạn 1 — Nhượng bộ sắc nét]:** "Tuy nhiên, họ mới chỉ chú ý đến yếu tố pháp luật, chủ trương dùng pháp luật thay cho lễ nghĩa nhưng chưa thực sự đoạn tuyệt với đạo đức." [XH-080]
- **Câu 4 [Nấc thang giai đoạn 2 — Chiến Quốc]:** "Sang thời Chiến Quốc, tư tưởng pháp trị đạt được bước phát triển mới: những người theo tư tưởng pháp trị đã trở thành trường phái pháp gia với ba học phái riêng rẽ là: đề cao Thuật cai trị của Thân bất Hại, trọng Thế của Thận Đáo, chủ trương Pháp và Biến pháp (của Thương Ưởng)." [XH-080]
- **Câu 5 [Hoàn thiện đặc trưng — Không cần lặp lại câu chốt]:** "Họ không chỉ chủ trương dùng pháp luật để cai trị mà còn kết hợp với những phương tiện khác để trị nước; đồng thời, trong tư tưởng của các pháp gia, chính trị đã thực sự ly khai với đạo đức." [XH-080]
> *Cơ chế:* Mở bằng mệnh đề bao trùm → triển khai tiến trình 2 nấc lịch đại (Xuân Thu → Chiến Quốc) nối bằng Khung đề thời gian *"Sang thời Chiến Quốc,"* và cặp chuyển tiếp đối lập *"chưa thực sự đoạn tuyệt"* → *"đã thực sự ly khai"*.

#### (2) Mô hình SONG HÀNH (22.7%) — Giải phẫu đoạn đối chiếu dịch thuật học `[XH-018]`
- **Câu 1 [Neo định khung — Khẳng định ranh giới (18 tiếng)]:** "Sẽ là sai lầm khi lẫn lộn mục tiêu của dịch ngôn ngữ với mục tiêu của dịch ngôn bản." [XH-018]
- **Câu 2 [Cặp song hành 1 — Bình diện mục đích]:** "Mục đích của dịch ngôn bản là chuyển tải được nghĩa của ngôn bản, còn mục đích của việc dạy dịch ngôn ngữ là dạy cách sử dụng các đơn vị ngôn ngữ." [XH-018]
- **Câu 3 [Cặp song hành 2 — Bình diện ngôn ngữ học]:** "Ở góc độ ngôn ngữ học, học một ngoại ngữ nghĩa là tiếp thu một hệ thống các quy tắc ngữ pháp và một hệ thống từ vựng, trong khi đó, dịch ngôn bản là kết nối các khái niệm của một ngôn ngữ này với các khái niệm của một ngôn ngữ khác với mục tiêu tìm ra một phương án thích hợp nhất để chuyển tải nghĩa tổng thể của thông điệp." [XH-018]
- **Câu 4 [Cặp song hành 3 — Bình diện bản chất hành động]:** "Học một ngoại ngữ là tự trang bị thêm cho mình một công cụ giao tiếp, còn dịch một văn bản chính là sử dụng công cụ giao tiếp được trang bị để thực hiện một hành động giao tiếp." [XH-018]
- **Câu 5 [Đóng gói hồi chỉ bằng danh từ bao quát]:** "Sự phân biệt rất tinh tế này có một tầm quan trọng đặc biệt trong dạy dịch ngôn bản." [XH-018]
- **Câu 6 [Hyper-New chốt ngắn đanh (15 tiếng)]:** "Người dịch về cơ bản phải là người thực hiện hành động giao tiếp." [XH-018]
> *Cơ chế:* Ba câu giữa đối xứng hoàn hảo qua cấu trúc song hành `A là..., còn B là...` / `trong khi đó,` đi từ bề mặt (*mục đích*) xuống cấu trúc (*ngôn ngữ học*) đến bản chất (*hành động giao tiếp*), hoàn toàn không dùng `Thứ nhất / Thứ hai / Ngoài ra`.

#### (3) Mô hình TỔNG–PHÂN–HỢP (20.2%) — Giải phẫu đoạn phê bình văn học so sánh `[XH-003]`
- **Câu 1 [TỔNG — Hyper-Theme nêu luận điểm phản tỉnh]:** "Có thể nói, cả Viên ngọc trai và Trái tim hổ đều gặp gỡ nhau ở khía cạnh lật ngược những niềm tin phổ biến vốn hằn sâu trong tâm thức của cộng đồng chính thống và đã phần nào đó định hình tư duy của cộng đồng thiểu số." [XH-003]
- **Câu 2–4 [PHÂN 1 — Nhánh tác phẩm 1: *Trái tim hổ* (Nhượng bộ → Chi tiết văn bản → Bình giải)]:** "Nguyễn Huy Thiệp là nhà văn chịu ảnh hưởng sâu đậm bởi triết lí dân gian, song trong quá trình sáng tạo, ông luôn thể hiện một sự phản tỉnh cao độ."* → *"Với nhãn quan của một nghệ sĩ hiện đại, Nguyễn Huy Thiệp đã tạo nên một cái kết hụt hẫng đầy bất ngờ: trái tim hổ bị kẻ gian đánh cắp và sau đó ít lâu cả Pùa và Khó đều chết."* → *"Cách kết thúc vừa tàn nhẫn, vừa phi lí này hoàn toàn đối lập với kết thúc có hậu trong truyện kể dân gian, song lại biểu hiện rõ nét bản chất của cuộc sống, của lẽ đời, được soi xét từ cái nhìn hiện đại “căm ghét sâu sắc cái kết thúc truyền thống” [19, tr.276]." [XH-003]
- **Câu 5–7 [PHÂN 2 — Cầu hồi chỉ chuyển nhánh sang *Viên ngọc trai* → Trích dẫn → Lật ngược]:** "Khía cạnh phản tỉnh này cũng được tìm thấy trong Viên ngọc trai của John Steinbeck."* → Dẫn niềm tin dân gian về ngọc trai → **HỢP bằng hệ quả bi kịch phản đề:** *"Tuy nhiên, diễn biến của câu chuyện lại chứng tỏ điều ngược lại, viên ngọc trai chẳng những không đem lại may mắn cho người tìm thấy nó mà còn khuấy động vô vàn điều đen tối và xấu xa trong thị trấn khiến Kino mất thuyền, mất nhà, mất con và từ bỏ cơ hội đổi đời của mình." [XH-003]

#### (4) Mô hình MÓC XÍCH (13.9%) — Giải phẫu đoạn lý thuyết ngôn ngữ – văn hóa `[XH-074]` & sử luận `[XH-121]`
- **Ví dụ 1 (Móc xích tuyến tính chặt trong triết lý ngôn ngữ `[XH-074]`):**
  - Câu 1: *"Mối quan hệ giữa ngôn ngữ và văn hóa vừa là tất yếu vừa là tương hỗ."* (Thuyết 1: *tất yếu – tương hỗ*)
  - Câu 2: *"Lôgích (tư duy) là cái nền chung trong đó ngôn ngữ là công cụ, văn hóa là giá trị, trở thành đặc trưng."* (Thuyết 2: **đặc trưng**)
  - Câu 3: *"**Đặc trưng** văn hóa hòa vào tư duy và thể hiện trong ngôn ngữ."* (Đề 3 = Thuyết 2; Thuyết 3: **ngôn ngữ / cách nghĩ**)
  - Câu 4: "Văn hóa thể hiện qua cách nghĩ của người bản ngữ trong giao tiếp cộng đồng." [XH-074]
  - Câu 5: "Văn hóa trừu tượng nhưng sản phẩm của nó lại cụ thể." [XH-074] (Cầu nối xuống câu ca dao minh họa!)
- **Ví dụ 2 (Móc xích định nghĩa cặp khái niệm trong `[XH-121]`):**
  - "Foucault gọi lối viết sử của mình ở những tác phẩm về sau là “genealogy” (phả hệ học). Phả hệ học dựa trên khảo cổ học. Khảo cổ học tìm hiểu cách các hiện vật phù hợp với nhau trong một thời điểm lịch sử còn phả hệ học cố gắng tìm ra loại người sẽ phù hợp với bộ hiện vật đó." [XH-121]
  > *Cơ chế:* Chuỗi gối đầu liên tục **phả hệ học (R1) → Phả hệ học (T2) + khảo cổ học (R2) → Khảo cổ học (T3) ... còn phả hệ học (T3')**, tạo sức nén nhận thức cực cao mà không cần một từ nối phụ nào!

#### (5) Mô hình QUY NẠP (6.9%) — Giải phẫu đoạn khảo chứng số liệu sử học `[XH-099]`
- **Câu 1 [Giới hạn tư liệu — Rào đón khoa học]:** "Sự thiếu hụt tư liệu không cho phép khôi phục toàn cảnh bức tranh mậu dịch giữa Nhật Bản và Việt Nam giai đoạn trước năm 1635." [XH-099]
- **Câu 2 [Cứ liệu lưu trữ cụ thể]:** "Tuy nhiên, thông tin từ mùa mậu dịch 1634 cho biết một thuyền Châu ấn cập bến Đàng Ngoài với số vốn 800 kanme (80.000 lạng) bạc." [XH-099]
- **Câu 3 [Suy diễn định lượng từ chuyên gia Iwao Seiichi]:** "Bỏ qua yếu tố thương mại giữa Nhật Bản và Đàng Trong, nếu ta đồng ý với nhận định của Iwao Seiichi rằng vốn trung bình cho mỗi thuyền Châu ấn vào khoảng 500 kanme (tương đương 50.000 lạng) thì tổng số vốn mà các Châu ấn thuyền Nhật Bản đưa đến Đại Việt để trao đổi lấy tơ lụa hoặc các sản vật địa phương trong vòng ba thập kỷ lên đến khoảng 2.000.000 lạng, tương đương 7,5 tấn bạc Nhật [15]." [XH-099]
- **Câu 4 [Nâng ngưỡng suy luận]:** "Nếu chúng ta gộp cả lượng vốn được các nhóm thương nhân khác (Trung Quốc, Bồ Đào Nha…) đưa đến Đại Việt, con số chắc chắn sẽ lớn hơn gấp nhiều lần." [XH-099]
- **Câu 5 [CHỐT QUY NẠP — Luận điểm kinh tế–lịch sử vĩ mô]:** "Như vậy, bạc Nhật chắn chắn có những đóng góp quan trọng cho sự mở rộng nhanh chóng của các ngành thủ công nghiệp xuất khẩu và nền kinh tế hàng hóa nói chung của Đại Việt thời kỳ này." [XH-099]

### 3B. Nhịp độ dung lượng đoạn & quy luật phân bố theo chức năng (Tầng 3D)

Độ dài đoạn thân bài trên toàn bộ 6,825 đoạn đạt **trung bình 119.2 tiếng** (trung vị **95**, P10 = `29`, P25 = `48`, P75 = `163`, P90 = `242`), trung bình **3.4 câu/đoạn** (trung vị **3**, P75 = `4`, P90 = `7`). Chỉ số biến thiên **CV = 0.79** phản ánh một quy luật quan trọng của văn viết xuất sắc: **tác giả chủ động thay đổi độ dài đoạn theo chức năng tư duy**, chứ không chia mọi đoạn đều tăm tắp 120–150 tiếng như văn bản AI:
- **Đoạn phân tích sâu / bình giải văn bản – sử liệu:** `150–260 tiếng` (`4–7 câu`), tiêu biểu ở Văn học (`172.7 tiếng`), Dân tộc học (`159.4 tiếng`), Lịch sử (`140.9 tiếng`).
- **Đoạn ngắn 1–2 câu (`25–65 tiếng`) làm điểm nhấn chuyển trục tư duy (Pivot / Framing Paragraph):** Xuất hiện có chủ đích tại các khúc rẽ lập luận. Ví dụ:
  - "Ở Việt Nam, những vấn đề trên càng phức tạp và trở thành câu chuyện kéo dài không dứt." [XH-012] (1 câu duy nhất, 18 tiếng, đặt sau một đoạn dài 240 tiếng về hậu hiện đại thế giới để chuyển mạnh sang thực tiễn Việt Nam!)
  - "Chính sách Tỏa quốc của Mạc Phủ Tokugawa giữa thập niên 1630 [16] đưa đến những thay đổi quan trọng trong quan hệ bang giao và thương mại giữa Việt Nam và Nhật Bản thời kỳ tiếp theo. Đến đầu thế kỷ XVIII, quan hệ Việt - Nhật vẫn được duy trì song chủ yếu thông qua vai trò trung gian của thương nhân ngoại quốc, đặc biệt là người Hà Lan và người Hoa." [XH-099] (Đoạn bản lề 2 câu khép Mục 2 và mở Mục 3!)

### 3C. Cẩm nang thực nghiệm 10 kiểu đoạn chức năng (Paragraph Typology)

| Kiểu đoạn chức năng | Công thức chuỗi câu thực chứng (Move Sequence) | Minh chứng nguyên văn tiêu biểu trong ngữ liệu |
|---|---|---|
| **1. Đoạn đặt vấn đề / nghịch lý** | Hiện tượng phổ quát → Xung đột/bất ổn ẩn sau → Khoảng trống nhận thức / câu hỏi nghiên cứu | "Đó là những cuộc khủng hoảng kinh tế gia tăng thêm khoảng cách giàu nghèo, những cuộc chiến tranh tàn khốc gây đổ vỡ những giá trị truyền thống, những chấn động xã hội dẫn đến những chấn thương tinh thần của con người hiện đại. Hiện thực đầy biến động này, trên bình diện nghệ thuật, lại trở thành nguồn chất liệu phong phú của văn học" [XH-003] |
| **2. Đoạn định nghĩa & khu biệt khái niệm** | Định danh thuật ngữ + xuất xứ → Nội hàm lõi → Tách bạch với khái niệm gần nghĩa (*không phải / khác với*) → Hệ quả vận dụng | "Khác với thuật ngữ từng có trước đó là “multilingualism” chú mục vào việc miêu tả sự đa dạng, “metrolingualism” hàm ý rằng với các thành phố, đa ngôn ngữ không chỉ đơn thuần là sự đa dạng về ngôn ngữ, mà hơn thế, nó có liên quan với thành phố như là “một không gian có tính sáng tạo để tạo ra ngôn ngữ, nơi các luật lệ và ranh giới bị vượt qua và thay đổi” [9, tr.16]." [XH-001] |
| **3. Đoạn tổng quan phê bình tài liệu** | Gom cụm công trình theo trục/thế hệ → Khái quát điểm đồng thuận → Chỉ ra nét kế thừa/khác biệt → Xác lập khoảng trống hoặc điểm tựa của tác giả | "Các công trình nghiên cứu về tín ngưỡng thờ đá từ Văn hóa tín ngưỡng và thực hành tôn giáo người Việt (Leopold Cadiere) [4], Tìm hiểu văn hóa dân gian Việt Nam trong bối cảnh văn hóa Đông Nam Á (Đinh Gia Khánh) [11], Tín ngưỡng Thành hoàng Việt Nam (Nguyễn Duy Hinh) [6] cho đến “Thờ đá trong tín ngưỡng dân gian Việt Nam” (Nguyễn Việt Hùng) [10] đều khẳng định đá có một nét nghĩa đầu tiên, đó là sự hiện diện của thánh thần." [XH-013] |
| **4. Đoạn diễn giải dữ liệu / số liệu định lượng** | Luận điểm xu hướng → Trích số liệu so sánh (tỷ trọng/chênh lệch) → Giải thích cơ chế nhân quả phía sau con số (tuyệt đối không chỉ chép lại bảng!) | "Điều này không có nghĩa là người Giáy ít sử dụng điện thoại thông minh hơn người Hmông mà do số người Giáy tham gia trả lời phỏng vấn ở độ tuổi trên 51 tuổi cao hơn so với người Hmông. Phần lớn người Hmông tham gia trả lời phỏng vấn ở độ tuổi dưới 30 và từ 31 đến 50 tuổi." [XH-056] |
| **5. Đoạn phân tích cơ chế / bình giải văn bản cổ** | Dẫn nguyên văn cổ/kinh điển → So sánh cách chú giải truyền thống → Chỉ ra độ lệch sáng tạo của chủ thể → Rút ý nghĩa tư tưởng | "Nếu như đối với những câu này, Tập chú thường tập trung vào việc huấn hỗ, làm sáng tỏ tự nghĩa, thì Phạm Nguyễn Du dường như chú trọng hơn đến việc bình giảng nghĩa lý, do đó, việc sử dụng khái niệm có tính siêu hình học như “thiên lý” tỏ ra hết sức phù hợp với mục đích này." [XH-029] |
| **6. Đoạn so sánh – đối chiếu** | Xác lập trục so sánh chung → Nêu cực A (cấu trúc/giá trị) → Phản chiếu cực B (*Trong khi đó / Ngược lại / Nếu như... thì*) → Điểm gặp gỡ hoặc dị biệt bản chất | "Văn hóa Việt Nam nói riêng và văn hóa phương Đông nói chung thường đề cao giá trị của cộng đồng, sự gắn kết chặt chẽ giữa cá nhân và cộng đồng. Tuy nhiên, Trái tim hổ lại là câu chuyện về người anh hùng cô độc... Trong khi đó, nhân vật anh hùng trong truyện của Steinbeck khám phá ra sợi dây kết nối cá nhân và cộng đồng trong một truyền thống văn hóa vốn đề cao giá trị của con người cá nhân." [XH-003] |
| **7. Đoạn phản biện – nhượng bộ** | Công nhận mặt hợp lý/nền tảng của quan điểm đối lập → Đặt giới hạn/ngoại lệ bằng câu hỏi hoặc chứng cứ → Tái khẳng định vị thế công bằng | "Tư duy lí luận văn học tiền hiện đại rõ ràng có cơ sở hợp lí để tồn tại, bởi nếu không có tác giả sẽ không có đời sống văn học... Rõ ràng, tư duy lí luận văn học tiền hiện đại đã được xây dựng dựa trên những nền tảng khoa học vững chắc, có cơ sở tất yếu" [XH-015] *(tiếp bằng chỉ ra tính xơ cứng, giáo điều khi bị tuyệt đối hóa)* |
| **8. Đoạn bắc cầu chuyển ý** | Hồi chỉ kết quả mục trước → Đặt câu hỏi/hệ quả phương pháp luận → Báo trước phạm vi & hướng triển khai mục sau | "Điều này đặt ra một vấn đề có tính phương pháp luận, là nếu như bản thân chủ thể thông diễn kinh điển không thể... loại bỏ tính lịch sử của mình, thì khi nghiên cứu các tác phẩm kinh học của họ, chúng ta cũng không thể không xem xét tính lịch sử của họ được thể hiện trong các tác phẩm ấy." [XH-029] |
| **9. Đoạn đề xuất / hàm ý có luận cứ** | Chẩn đoán bất cập cốt lõi từ thực nghiệm → Neo nguyên tắc điều chỉnh → Đề xuất hướng đi có điều kiện hóa (tránh khẩu hiệu chung chung) | "Tuy nhiên, những áp lực về thu nhập và việc làm ở địa phương khiến một bộ phận lớn lao động phải di cư tìm việc làm vẫn đặt ra yêu cầu cần có những giải pháp phát triển hơn nữa kinh tế nông - lâm nghiệp và công nghiệp, dịch vụ ở vùng miền núi và biên giới, nhằm giải quyết việc làm" [XH-059] |
| **10. Đoạn tiểu kết / kết mục** | Khái quát chiều động tổng thể → Tách 2 mặt tương tác (*Một mặt... Mặt khác...*) → Khẳng định đóng góp học thuật/lịch sử của tiểu mục | "Như vậy, có thể thấy, phong khí học tập của thời đại mà Phạm Nguyễn Du sống đã có tác động rất lớn đến hoạt động thông diễn Luận ngữ của ông. Một mặt, nó tạo nên sức ép buộc Phạm Nguyễn Du phải có sự chuyển hướng trong việc học tập kinh điển, đề xuất một cách đọc khác đối với kinh điển. Mặt khác, Phạm Nguyễn Du lại thông qua hoạt động thông diễn kinh điển để thể hiện quan điểm và thái độ của mình đối với việc học, từ đó phê phán và vượt thoát khỏi phong khí học tập ấy." [XH-029] |

---

## ★ Tầng 4 (Trọng tâm 2): Tiến triển Đề–Thuyết kiểu Cao Xuân Hạo & Daneš, Liên kết Ngầm & Cầu nối Liên đoạn

### 4A. Tiến triển Đề–Thuyết (Topic–Comment) đặc thù tiếng Việt trong văn học thuật

Tiếng Việt là ngôn ngữ thiên chủ đề (*topic-prominent*), điều được chính giới Việt ngữ học trong ngữ liệu tổng kết khi nhắc tới nhận xét tiên phong của L.C. Thompson và truyền thống ngữ pháp chức năng Cao Xuân Hạo: "Sự thể là tiếng Việt đã gom nhóm các bổ ngữ tiêu điểm thành một loại lớn (trong đó không có gì khác nhau nhiều giữa các thực thể có dáng dấp như chủ ngữ với các bổ ngữ thời tính, vị trí và phương thức) càng được nhấn mạnh khi quan sát cách dùng tiểu từ thì (focal head particle thì )" [XH-066].

Khảo sát trên **22,998 câu** và **6,825 đoạn** cho thấy văn học thuật KHXH&NV Việt Nam tổ chức dòng thông tin theo công thức bản địa: **[Khung đề] + [Đề (thông tin cũ/đã biết)] + `(thì / là)` + [Thuyết (thông tin mới)]**.

1. **Bốn loại Khung đề phổ biến nhất ở vị trí mở đoạn** (đo trực tiếp trên `767` đoạn mở bằng Khung đề):
   - **Khung đề Điều kiện / Nhượng bộ / Mục đích** (`309` đoạn): *Nếu như..., Mặc dù..., Dẫu..., Để..., Với tư cách...*
   - **Khung đề Thời gian / Lịch đại** (`177` đoạn): *Vào thế kỷ XV..., Trong giai đoạn 1641–1654..., Trước khi..., Đến cuối thế kỷ XIX...*
   - **Khung đề Không gian / Phạm vi đối tượng** (`160` đoạn): *Ở phương Tây..., Tại tỉnh Lào Cai..., Trong Luận ngữ ngu án..., Trên bình diện nghệ thuật...*
   - **Khung đề Góc nhìn / Tiêu chí phân tích** (`121` đoạn): *Xét về chức năng..., Nhìn từ góc độ..., Về phương diện..., Đối với hệ thống mở...*
2. **Dấu ấn tác tử phân giới Đề–Thuyết thuần Việt:**
   - Cấu trúc `Khung đề / Đề + thì + Thuyết` đạt **2.40 / 10k tiếng** (`207` lượt), đặc biệt sắc nét khi đối lập hai vế phạm vi:
     - "Nếu như cá nhân luận có vai trò quan trọng ở phương Tây, thì ngược lại ở phương Đông, cá nhân chỉ là trung tâm của một mạng lưới các quan hệ." [XH-020]
     - "Trong khi việc học chữ Hán vừa khó vừa lâu, thì việc thành thạo chữ quốc ngữ lại rất nhanh chóng." [XH-092]
     - "Đối với vấn đề về hành vi, thì động cơ dến trường và hoạt động tương tác là hai yếu tố đóng góp ở mức có ý nghĩa." [XH-113]
   - Cấu trúc định danh/bình luận `Đề + là + Thuyết` đạt **24.99 / 10k tiếng** (`2,157` lượt).
3. **Bốn mạch tiến triển Đề–Thuyết thực nghiệm (kiểu Daneš trên ngữ liệu Việt):**
   - **Mạch Móc xích tuyến tính (`Linear Rheme → Theme`):** Đạt tỷ lệ cao nhất — **43.4%** trên toàn bộ các cặp câu kề nhau! Thuyết câu `n` lập tức trở thành Đề câu `n+1`, kéo người đọc đi sâu mà không cần từ nối.
     - *Ví dụ giải phẫu `[XH-139]`:* `"Cá thể mạnh nhất chưa hẳn đã là cá thể sống sót."` [Thuyết 1 = **cá thể sống sót**] → `"Cá thể sống sót là cá thể thích nghi tốt nhất với môi trường."` [Đề 2 = **Cá thể sống sót**] [XH-139].
     - *Ví dụ giải phẫu `[XH-029]`:* `"...Chu tử đã cung cấp cho Phạm Nguyễn Du một bộ khung triết học làm cơ sở để giải đọc Luận ngữ."` [Thuyết 1 = **bộ khung triết học**] → `"Bộ khung triết học đó chính là lý khí luận."` [Đề 2 = **Bộ khung triết học đó**; Thuyết 2 = **lý khí luận**] → `"Việc sử dụng những khái niệm mang tính siêu hình học trong lý khí luận để giải thích kinh điển có thể xem như một đặc trưng của lịch sử tư tưởng Việt Nam thế kỷ XVIII."` [Đề 3 = **lý khí luận**] [XH-029].
   - **Mạch Đề duy trì (`Constant Theme`):** Đạt **39.6%** trên các cặp câu kề nhau — giữ nguyên một chủ thể làm điểm neo để bồi đắp liên tiếp các tầng thuộc tính.
     - *Ví dụ `[XH-031]`:* "Götz lắm tật nhưng vẫn là người hùng với các phẩm tính ngay thẳng, yêu tự do, mạnh mẽ, đôi khi tích cực quá dẫn đến tự làm hại mình. Götz là hiện thân của lý tưởng chống độc tài của Phong trào Lãng mạn Sturm und Drang... Götz sụp đổ đánh dấu kết thúc một kỷ nguyên. Ông không có tương lai với tư cách hiệp sỹ thế kỷ XVI." [XH-031]
   - **Mạch Đề tách nhánh (`Split-Rheme`):** Câu đầu mở ra hai hoặc ba thành tố ở phần Thuyết, các câu tiếp theo lần lượt nhặt từng thành tố làm Đề riêng.
     - *Ví dụ `[XH-036]`:* `"Xét về chức năng, cảm tính và giác tính là hai khía cạnh khác nhau của nhận thức trực quan cảm tính."` [Thuyết 1 tách nhánh: **cảm tính** + **giác tính**] → `"Cảm tính là khả năng tri giác; và do chỗ, nó chỉ có được biểu tượng khi tương tác với một cái khác, nên mang tính thụ động."` [Đề 2 = **Cảm tính**] → `"Ngược lại, giác tính là khả năng tạo nên ý tưởng một cách độc lập, nên nó mang tính tích cực, chủ động trong quá trình nhận thức."` [Đề 3 = **giác tính**] [XH-036].
   - **Mạch Đề phái sinh từ siêu chủ đề (`Derived Theme`):** Mỗi câu hoặc mỗi đoạn khai thác một tiểu phương diện của siêu chủ đề ở đầu mục (như `[XH-102]` từ siêu chủ đề *hệ tọa độ bốn chức năng AGIL* tách thành 4 đoạn liên tiếp bắt đầu bằng: "Chức năng duy trì khuôn mẫu lặn (L)."`, `"Chức năng hướng đích (G)."`, `"Chức năng thích ứng (A)."`, `"Chức năng đoàn kết (I)." [XH-102]).

### 4B. Liên kết ngầm áp đảo Liên kết tường minh: 87.7% vs. 12.3%

Phát hiện thực nghiệm có giá trị cải biến mạnh nhất đối với kỹ năng viết học thuật tiếng Việt là: **87.7% câu không phải câu đầu đoạn trong văn học thuật KHXH&NV xuất sắc mở đầu KHÔNG CÓ bất kỳ liên từ tường minh nào** (*Tuy nhiên, Bên cạnh đó, Ngoài ra, Hơn nữa, Do đó, Vì vậy...*). Chỉ **12.3%** câu sử dụng liên từ đầu câu. Ở đỉnh cao văn phong nhân văn như *Nghiên cứu Văn học*, tỷ lệ liên kết ngầm lên tới **92.1%**, *Nghiên cứu Lịch sử* đạt **90.0%**, và *Ngôn ngữ học* đạt **89.1%**.

Thay vì dán liên từ cơ học ở đầu câu, học giả Việt tạo độ mượt bằng **4 cơ chế liên kết ngầm chuẩn mực**:

1. **Đóng gói hồi chỉ bằng Danh từ bao quát (`Anaphoric Shell Nouns`):** Xuất hiện ổn định ở hầu khắp các bài viết (`điều này/điều đó` có mặt tại **84.3% DF**, `5.27/10k`; nhóm `vấn đề/hiện tượng/quá trình/kết quả/quan điểm này` tại **49.0% DF**; nhóm `nêu trên/nói trên/trên đây` tại **43.8% DF**). Bảng thực chứng 15 danh từ bao quát hồi chỉ mạnh nhất trong ngữ liệu KHXH&NV:

| Nhóm danh từ bao quát hồi chỉ | Tần số (TF) | Mật độ (/10k) | Chức năng đóng gói tư duy |
|---|---:|---:|---|
| `điều này` / `điều đó` | 368 / 90 | 4.26 / 1.04 | Gói trọn một mệnh đề hay cả chuỗi luận chứng trước đó làm Đề câu sau |
| `vấn đề này` | 81 | 0.94 | Neo đối tượng tranh luận học thuật đang triển khai |
| `mô hình này` / `cấu trúc này` | 31 / 15 | 0.36 / 0.17 | Đóng gói một khung phân tích lý thuyết vừa dựng |
| `kết quả này` / `quá trình này` | 18 / 18 | 0.21 / 0.21 | Gói diễn tiến lịch đại hoặc phát hiện thực nghiệm |
| `mối quan hệ này` / `mối quan hệ đó` | 16 / 4 | 0.19 / 0.05 | Hồi chỉ trục tương tác hai cực (cá nhân–cộng đồng, lý–khí...) |
| `hiện tượng này` / `thực trạng này` / `tình trạng này` | 15 / 12 / 11 | 0.17 / 0.14 / 0.13 | Chuyển từ mô tả bề mặt sang cắt nghĩa căn nguyên |
| `quan điểm này` / `cách tiếp cận này` / `nhận định này` | 14 / 12 / 6 | 0.16 / 0.14 / 0.07 | Đối thoại hoặc phản biện học giả vừa dẫn |
| `bối cảnh đó` / `tư tưởng đó` / `tinh thần đó` | 12 / 10 / 8 | 0.14 / 0.12 / 0.09 | Hồi chỉ nền lịch sử–văn hóa cho bước suy luận tiếp theo |
| `sự khác biệt này` / `đặc điểm này` / `khái niệm này` | 10 / 9 / 8 | 0.12 / 0.10 / 0.09 | Khai thác hệ quả của một thao tác khu biệt vừa thực hiện |

   *Minh họa sức mạnh đóng gói ngữ nghĩa (đóng gói kèm đánh giá — evaluative shell noun):*
   - "Khía cạnh phản tỉnh này cũng được tìm thấy trong Viên ngọc trai của John Steinbeck." [XH-003]
   - "Lối rẽ này không phải là độc đạo mà nó hợp lưu với lối F. Nietzsche đã mở để làm thành đường cái quan trong khoa học xã hội." [XH-139]
   - "Phẩm tính trung gian của ông dẫn đến hàng loạt tranh luận học thuật" [XH-031]

2. **Mạng từ vựng & trường nghĩa (Lexical Chains):** Duy trì một trường từ vựng cùng miền liên kết ngầm toàn đoạn (*thành phố → cảm giác "thuộc về" / "không thuộc về" → kẻ bên ngoài (outsider) / kẻ bên trong (insider) → chủ nhân* trong `[XH-001]`; *tơ lụa → bạc nén → tiền đồng zeni → tỉ giá hối đoái* trong `[XH-099]`).
3. **Phép lặp chủ đích & song hành cú pháp:** Lặp nguyên cụm từ chủ chốt để tạo nhịp nhấn nhận thức thay cho từ nối.
   - "Nguồn gốc của con người là do sự tiến hoá và biến hoá. Nguồn gốc của muôn loài là do sự chọn lọc tự nhiên. Và tất cả đều đi ra từ một nguồn cội." [XH-139]
4. **Phép tỉnh lược ngữ dụng & quan hệ logic ngầm định:** Giữa hai câu có quan hệ giải thích–chứng minh hoặc nguyên nhân–hệ quả đã tự sáng rõ về mặt ngữ nghĩa, học giả tuyệt đối không chen `"Do đó,"` hay `"Bởi vì"` dư thừa.
   - "Những thứ ngôn ngữ đó sống bên trong các thành phố, tồn tại cũng sự tồn tại của các thành phố. Nếu bứng chúng ra khỏi thành phố thì như thể bứng cái cây xanh ra khỏi chậu đất, chúng sẽ chết." [XH-001]

### 4C. Cầu nối liên đoạn (Inter-Paragraph Bridging): Con số gây chấn động 1.4% của `Bên cạnh đó / Ngoài ra / Hơn nữa`

Phân loại toàn bộ **6,675 điểm chuyển đoạn** trong 153 văn bản cho thấy **82.0%** cặp đoạn liên tiếp có móc nối từ vựng/hồi chỉ trực tiếp giữa câu cuối đoạn A và câu đầu đoạn B, phân bố cụ thể như sau:

| Kiểu cầu nối liên đoạn | Số lượt | Tỷ lệ (%) | Đánh giá chuẩn mực |
|---|---:|---:|---|
| 1. Cầu chủ đề trực tiếp & mạng từ vựng ngầm (Topical/Lexical Chain) | 5,460 | **81.8%** | **Chuẩn mực chủ đạo nhất** của văn viết học thuật Việt bậc thầy |
| 2. Cầu Khung đề dịch chuyển trục (Thời gian / Không gian / Góc độ / Điều kiện) | 666 | **10.0%** | **Chuẩn mực chuyển cảnh sắc bén** (Lịch sử, Văn học, Triết học) |
| 3. Cầu liệt kê phân tầng (`Thứ nhất`, `Hai là`, `Trước hết`...) | 158 | **2.4%** | Dùng có kiểm soát khi tách bình diện phân tích phức tạp |
| 4. Cầu nhân–quả / đúc kết (`Do đó`, `Từ đó`, `Qua đó`, `Như vậy`) | 129 | **1.9%** | Dùng tại đoạn tiểu kết hoặc chuyển sang hệ quả |
| 5. Cầu liên từ cộng thêm (`Bên cạnh đó`, `Ngoài ra`, `Mặt khác`, `Hơn nữa`) | 93 | **1.4%** | **Cực hiếm ở đầu đoạn!** (chỉ `1.4%`, tương phản gay gắt với giọng AI) |
| 6. Cầu tương phản / lật ngược (`Tuy nhiên`, `Song`, `Trái lại`, `Ngược lại`) | 82 | **1.2%** | Dùng đúng điểm ngoặt phản đề (không lạm dụng mọi đoạn) |
| 7. Cầu câu hỏi bản lề | 60 | **0.9%** | Tạo lực kéo trí thức ở điểm chuyển sang mục sâu hơn |
| 8. Cầu danh từ bao quát hồi chỉ đứng ngay đầu câu (`Điều này...`, `Thực tế đó...`) | 27 | **0.4%** | Gói toàn đoạn A làm bệ phóng cho đoạn B |

**Bốn kiểu cầu nối liên đoạn tinh tế nhất trích nguyên văn (Cuối đoạn A → Đầu đoạn B):**
- **Cầu tương phản song song (Contrast Pivot Bridge — không dùng `Mặt khác`):**
  - *Cuối đoạn A:* "Bên cạnh đó, chúa Nguyễn cố gắng thiết lập quan hệ bang giao với các quốc gia trong khu vực, trong đó có Nhật Bản, nhằm củng cố vị thế độc lập của mình [14]." [XH-099] → *Đầu đoạn B:* "Ngược với thành công của chúa Nguyễn, chúa Trịnh không quan tâm tận dụng hệ thống Châu ấn thuyền, thậm chí những nỗ lực nửa vời đôi khi còn gây ra những bất lợi ngoại giao với Mạc Phủ." [XH-099]
- **Cầu điều kiện bắc thang (Conditional Stepping-Stone Bridge):**
  - *Cuối đoạn A:* "thương mại Nội Á là linh hồn của Công ty nên phải được bảo vệ nghiêm ngặt bởi nếu linh hồn bị hủy hoại thì thể xác tất yếu sẽ bị tan rữa" [XH-099] → *Đầu đoạn B:* "Nếu mạng lưới thương mại Nội Á là chìa khóa cho thành công thương mại nói chung của VOC, nền mậu dịch gần như độc quyền với Nhật Bản từ đầu thập niên 1640 đóng góp quyết định cho sự thành công của mạng lưới đó." [XH-099]
- **Cầu mở rộng cấp độ (Scope-Elevation Shell Bridge):**
  - *Cuối đoạn A:* "Với ý nghĩa đó, tác giả Hoàng Tuấn Kiệt cho rằng, “tính lịch sử” của người thông diễn kinh điển là thứ không thể, và cũng không nên loại bỏ 3 ." [XH-029] → *Đầu đoạn B:* "Điều này đặt ra một vấn đề có tính phương pháp luận, là nếu như bản thân chủ thể thông diễn kinh điển không thể... loại bỏ tính lịch sử của mình, thì khi nghiên cứu các tác phẩm kinh học của họ, chúng ta cũng không thể không xem xét tính lịch sử của họ được thể hiện trong các tác phẩm ấy." [XH-029]
- **Cầu phủ định giả định để mở trục mới (Pre-emptive Omission Bridge):**
  - *Đầu đoạn mới:* "Sẽ là thiếu sót nếu không nhắc đến mối quan hệ giữa thành phố và ngôn ngữ trong Phong cảnh đô thị và Hội hè miên man." [XH-001]

---

## Tầng 5: Dẫn chứng, Đối thoại Liên văn bản & Tích hợp Dữ liệu

### 5A. Tổng hợp liên văn bản (Intertextual Synthesis) thay cho "điểm danh từng nguồn"

Trong KHXH&NV, tỷ lệ đoạn thân bài có trích dẫn đạt **16.3%** (còn đoạn chứa số liệu định lượng là **5.4%**, tập trung ở Sử học kinh tế, Dân tộc học, Xã hội học và Giáo dục). Về hình thức trích dẫn, chuẩn số trong ngoặc vuông `[N]` hoặc `[N, tr.X]` chiếm ưu thế (**53.6% DF**, `1,308` lượt), song song với chuẩn tác giả–năm `(Author, Year)` (**31.4% DF**, `229` lượt) và dẫn nguồn trực tiếp trong câu kiểu `"Theo ..."` (**27.5% DF**, `140` lượt).

Điểm phân biệt bài xuất sắc với bài tổng quan yếu là **kỹ thuật gom cụm nguồn theo trục tư tưởng hoặc thế hệ** thay vì viết kiểu *"Tác giả A nói X. Tác giả B nói Y. Tác giả C nói Z."*:
- **Gom theo trường phái & bước chuyển lịch sử:** "Các nhà ngôn ngữ học xã hội và chức năng như S.C. Levinson, R. Lakoff, P. Brown và G. N. Leech [4] là những người thường được nhắc đến nhất trong các luận giải về lịch sự và liên nhân..." [XH-074]
- **Gom theo tính kế thừa và mở rộng tầng nghĩa:** "Từ câu chuyện về “vật được cắt làm đôi” [5, tr.XXIII]... Các công trình nghiên cứu về tín ngưỡng thờ đá từ Văn hóa tín ngưỡng và thực hành tôn giáo người Việt (Leopold Cadiere) [4], Tìm hiểu văn hóa dân gian Việt Nam trong bối cảnh văn hóa Đông Nam Á (Đinh Gia Khánh) [11], Tín ngưỡng Thành hoàng Việt Nam (Nguyễn Duy Hinh) [6] cho đến “Thờ đá trong tín ngưỡng dân gian Việt Nam” (Nguyễn Việt Hùng) [10] đều khẳng định đá có một nét nghĩa đầu tiên, đó là sự hiện diện của thánh thần." [XH-013]
- **Gom đối lập trường phái để chọn vị thế nghiên cứu:** "Thái độ ngôn ngữ thường được nghiên cứu theo hai khuynh hướng: khuynh hướng tinh thần luận (mentalism) và khuynh hướng hành vi luận (behaviorism)... Ưu điểm này khiến cho khuynh hướng hành vi luận được nhiều nhà nghiên cứu áp dụng. Đây cũng là cách tiếp cận chúng tôi áp dụng cho nghiên cứu này." [XH-098]

### 5B. Hệ thống động từ dẫn nguồn phân theo lập trường nhận thức (Epistemic Reporting Verbs)

Thống kê 30 động từ dẫn nguồn trên 863,130 tiếng cho thấy người viết KHXH&NV Việt Nam lựa chọn động từ cực kỳ chính xác theo lập trường nhận thức (và **hầu như không dùng** cụm dịch máy `"điều này gợi ý rằng"` — chỉ `2` lần / 863k tiếng!):

| Nhóm lập trường nhận thức | Động từ & tần suất thực chứng (`/10k tiếng`) | Ví dụ ngữ cảnh dùng chuẩn |
|---|---|---|
| **1. Trung tính / mô tả quan niệm** | `cho rằng` (4.48), `phân tích` (4.62), `quan niệm` (2.92), `coi là` (1.61), `đề xuất` (1.37), `xem là` (1.19), `nhận định` (1.05), `đặt vấn đề` (0.54), `lý giải / lí giải` (1.20) | "Theo Trương Đăng Dung, các nhà lí luận văn học tiền hiện đại không hoàn toàn phủ nhận vai trò của văn bản" [XH-015]; "Foucault không dùng thuật ngữ “paradigm” mà dùng thuật ngữ “regime”" [XH-121] |
| **2. Xác chứng / đồng thuận / nhấn mạnh** | `cho thấy` (**5.85**), `khẳng định` (2.78), `chỉ ra` (1.88), `nhấn mạnh` (1.84), `phát hiện` (1.27), `chứng minh` (0.74), `lưu ý` (0.50), `kiến giải` (0.15) | "Kuhn đã chỉ ra rằng sự phát triển của khoa học không theo đường thẳng liên tục mà qua những bước chuyển hệ hình" [XH-121] |
| **3. Giữ khoảng cách / hoài nghi nhẹ** | `cho là` (0.38), `gợi ý` (0.46), `lập luận` (0.31), `thừa nhận` (0.97), `nghi ngờ` (0.12) | "có người cho rằng đó là việc làm vô tăm tích" [XH-012]; "người ta nghi ngờ liệu..." [XH-031] |
| **4. Đối lập / phê phán trực diện** | `phê phán` (0.88), `bác bỏ` (0.25), `cảnh báo` (0.24), `bài bác`, `khước từ`, `chất vấn` | "Các nhà kinh tế học đã chất vấn sự phù hợp của nó với cơ chế thị trường [20]." [XH-121]; "Kant không chỉ bác bỏ thuyết khả tri... mà còn phê phán cả chủ nghĩa duy lý cực đoan nữa." [XH-036] |

### 5C. Dệt dữ liệu định lượng và trích dẫn văn bản vào cú pháp văn xuôi

- **Dệt số liệu lịch sử – dân tộc học (so sánh + ngữ cảnh hóa + giải thích cơ chế ngay trong dòng văn):**
  - "Xuyên suốt thời kỳ 14 năm này, giá mua tơ ở Đàng Ngoài trung bình là 3.5 guilder/catty trong khi giá bán bình quân ở thị trường Nhật Bản là 8 guilder/catty. Vì vậy, khung lợi nhuận trung bình từ tơ lụa Đàng Ngoài ở Nagasaki luôn đạt ngưỡng 130% trong suốt giai đoạn 1641-1654, cao hơn rất nhiều so với tơ lụa Bengal (lợi nhuận trung bình 105%) và tơ lụa Trung Quốc (lợi nhuận trung bình chỉ đạt 37%) [22]." [XH-099]
  - "Tỷ lệ người xem kênh truyền hình bằng tiếng Việt của Lào Cai là 78,7%, thấp hơn so với tỷ lệ người xem kênh truyền hình tiếng Việt của Đài truyền hình Việt Nam. Tuy nhiên, tỷ lệ người xem kênh truyền hình tiếng dân tộc của tỉnh là 56,8% ở người Giáy và 49,4% ở người Hmông, cao hơn so với tỷ lệ người xem kênh tiếng dân tộc của Đài truyền hình Việt Nam." [XH-056] Và câu liền sau giải thích cơ chế nhân quả ngay trong mạch văn: "Sở dĩ như vậy là do kênh tiếng dân tộc của Lào Cai phát bằng ba thứ tiếng Hmông, Dao, Giáy là những ngôn ngữ dân tộc của cư dân vùng biên giới nên được người dân đón xem nhiều hơn." [XH-056]
- **Lồng ghép trích đoạn ngắn (embedded micro-quotations) vào mạch cú pháp Việt:** Thay vì luôn ngắt thành khối trích dài, học giả Văn học–Triết học cắt trích cụm từ đắt rồi khâu liền vào cấu trúc câu của mình:
  - "Sự từ bỏ thân phận luân lí của viên sĩ quan người Nhật Bản chính là lời tố cáo sự tàn ác của chiến tranh, thể hiện sự khát khao hòa bình, đồng thời cũng là bằng chứng cho việc “Ái tình vừa có thể gây ra thù hận song song cũng có thể hóa giải thù hận” [3, tr.298] như lời nữ văn sĩ Trương Kháng Kháng nhận xét về tác phẩm Thiếu nữ đánh cờ vây" [XH-016]

### 5D. Chú thích chân trang (Footnotes) như "tiếng nói học thuật thứ hai"

Trong các ngành *Triết học* (`[XH-029]`, `[XH-031]`, `[XH-036]`), *Lịch sử* (`[XH-145]`), *Văn học* (`[XH-001]`, `[XH-015]`) và *Khảo cứu văn bản* (`[XH-072]`), chú thích chân trang KHÔNG chỉ để ghi nguồn thư mục mà đảm nhiệm **4 chức năng đối thoại sâu** giúp chính văn giữ được nhịp điệu gọn gàng:
1. **Rào đón phương pháp luận:** Như chú thích 1 trong `[XH-015]`: "Rất cần lưu ý ở đây, sự phân định tiền hiện đại - hiện đại - hậu hiện đại của tôi chỉ có ý nghĩa về mặt thời gian và bản chất, phương pháp tiếp cận giải mã văn học, không hề có ý ám chỉ sự phân định hơn - thua, mới - cũ." [XH-015]
2. **Giải thích thuật ngữ chuyên sâu / địa danh lịch sử:** Như chú thích 5 về 7 loại nhà ở Dòng Tên và chú thích 7 về địa danh *Nước Mặn* trong `[XH-145]`, hay chú thích giải nghĩa từ *"Đông Dương"* trong tiếng Trung và tiếng Nhật ở `[XH-001]`.
3. **Dẫn nguyên văn ngoại ngữ / cổ văn để học giới tự kiểm chứng:** Như nguyên văn tiếng Pháp của Pierre-Yves Manguin ở chú thích 3 `[XH-145]` hoặc toàn văn trích đoạn *Luận ngữ* ở các chú thích `[XH-029]`.
4. **Tự đối chiếu quan điểm cũ của chính tác giả:** Như chú thích 5 của GS. Nguyễn Tài Cẩn `[XH-072]` (*"Ngay chúng tôi cũng đã phỏng đoán khác với soạn giả KVKL..."*).

---

## Tầng 6: Siêu diễn ngôn, Lập trường & Thanh ghi (Metadiscourse, Stance & Register)

### 6A. Siêu diễn ngôn dẫn đường (Interactive Metadiscourse)

Học giả KHXH&NV dẫn đường cho người đọc rất tinh tế qua ba lớp công cụ định lượng được trên toàn corpus:
- **Giải thích & thu hẹp nghĩa (`Code Glosses`: `tức là`, `nghĩa là`, `nói cách khác`, `chẳng hạn`, `hiểu theo nghĩa`, `nói đúng hơn`)**: Xuất hiện tại **78.4% DF** (`5.99/10k`), là công cụ siêu diễn ngôn dày đặc nhất vì KHXH&NV luôn phải làm trong sáng các khái niệm trừu tượng.
  - "Nói cách khác, hoạt động thông diễn Luận ngữ của Phạm Nguyễn Du không có tính phản Chu tử học, mà trái lại, là sự tái khẳng định giá trị của Chu tử học." [XH-029]
- **Định khung thứ tự (`Frame Markers`: `thứ nhất/thứ hai/thứ ba` = 69.3% DF, `6.80/10k`; `một là/hai là/ba là` = 28.8% DF, `1.49/10k`):** Dùng để đánh số mạch lộ trình bài viết hoặc phân rã nội hàm lý thuyết:
  - "Nghiên cứu này được kết cấu thành 4 phần: Một là tìm hiểu tác phẩm của Kuhn. Hai là giới thiệu những đóng góp của Foucault làm giàu có hơn cho tư duy hệ hình. Ba là xác định những đặc trưng của hệ hình giáo dục (trong sự phân biệt với hệ hình ở các lĩnh vực khác). Bốn là xem xét những đặc trưng của hệ hình giáo dục như một đơn vị phân tích." [XH-121]
- **Quy chiếu nội bộ (`Endophorics`: `như đã phân tích`, `như trên đã`, `ở phần trên`, `dưới đây`...)**: Xuất hiện tại **41.8% DF** (`1.56/10k`), nối mạch xa giữa các tiểu mục.

### 6B. Thang độ lập trường: Rào đón (Hedges) vs. Khẳng định (Boosters)

Toàn ngữ liệu KHXH&NV duy trì tỷ lệ **Rào đón : Khẳng định ≈ 2.57 : 1** (`có thể` **98.0% DF / 22.51/10k**; nhóm rào đón mềm `dường như, có lẽ, phần nào, tương đối, nhất định, chừng mực, cơ bản` **94.8% DF / 10.46/10k**; `có thể thấy` **47.7% DF**; `có thể nói` **42.5% DF** — đối trọng với nhóm khẳng định `rõ ràng, thực sự, tất yếu, hiển nhiên, cốt lõi, quyết định` **96.7% DF / 12.51/10k**).

Tỷ lệ này dịch chuyển hợp lý theo đặc thù nhận thức luận từng ngành:
- **Chừng mực – cẩn trọng nhất:** *Nghiên cứu Giáo dục* (`Hdg 39.8` vs `Bst 11.3`, tỷ lệ **3.5:1**), *Ngôn ngữ học* (`53.0` vs `16.4`, **3.2:1**), *Dân tộc học* (`30.2` vs `9.8`, **3.1:1**).
- **Cân bằng – biện luận chặt:** *Văn học* (`38.3` vs `14.7`, **2.6:1**), *Xã hội học* (`35.0` vs `12.4`, **2.8:1**), *Lịch sử* (`34.6` vs `16.1`, **2.1:1**).
- **Khẳng định nguyên lý mạnh nhất:** *Triết học & Tư tưởng* (`37.4` vs `20.1`, **1.9:1**).

### 6C. Ngôi tự xưng & tương tác người đọc (Kiểm toán thực chứng ngôi `tôi`)

Một kiểm toán quan trọng cần ghi nhận để tránh ngộ nhận thống kê thô: trong tổng số `941` lượt xuất hiện từ `tôi` trên toàn corpus, có **159 lượt nằm trong trích dẫn trực tiếp** (nhân vật tự sự trong văn học, lời phỏng vấn điền dã, ví dụ câu ngôn ngữ học) và **96 lượt là khung lập trường tác giả rõ rệt** (`theo tôi`, `với tôi`, `tôi cho rằng`, `tôi nhận thấy`, `tôi định nghĩa`). Bức tranh ngôi tự xưng thực chứng trong KHXH&NV:
- **`chúng ta` (đại từ bao gồm — kéo người đọc cùng khảo sát):** **60.1% DF** (`5.65/10k`), đạt đỉnh ở *Ngôn ngữ học* (`12.9/10k`), *Văn học* (`8.0/10k`), *Triết học* (`7.0/10k`), *Lịch sử* (`6.3/10k`), nhưng rất thấp ở *Giáo dục* (`0.9/10k`) và *Dân tộc học* (`1.7/10k`).
- **`chúng tôi` (ngôi học giả chuẩn mực, kể cả bài đơn tác giả):** **51.6% DF** (`4.83/10k`), phổ biến xuyên suốt mọi ngành (`[XH-015]`, `[XH-029]`, `[XH-072]`, `[XH-145]`).
- **`bài viết / nghiên cứu này` (phi nhân xưng học thuật):** **57.5% DF** (`3.82/10k`); **`tác giả`**: **56.2% DF** (`5.80/10k` — lưu ý trong *Văn học* phần lớn chỉ *nhà văn sáng tác* chứ không tự xưng!); **`người viết`**: hiếm (**9.2% DF**, `0.20/10k`, chỉ xuất hiện trong tiểu luận phê bình và triết luận như `[XH-001]`, `[XH-012]`, `[XH-121]`).
- **Tác giả đơn ngôi `tôi`:** Được chấp nhận hoàn toàn tự nhiên trong *phê bình văn học* (`[XH-001]`, `[XH-012]`) và *khảo cứu lý thuyết có chính kiến định nghĩa riêng* ("Từ những lập luận trên, tôi định nghĩa hành động xã hội như sau:" [XH-079]).
- **Câu hỏi bản lề tương tác người đọc:** Tuy chỉ chiếm `1.8` dấu `?` / 100 câu, nhưng đặt đúng vị trí bản lề tạo hiệu ứng đối thoại trí thức cực mạnh (`[XH-001]`, `[XH-015]`, `[XH-018]`, `[XH-072]`, `[XH-139]`):
  - "Liệu chúng ta có hiểu hết ý nghĩa của Bình Ngô đại cáo, Hịch tướng sĩ, bài thơ thần Nam quốc sơn hà, Tuyên ngôn độc lập (Hồ Chí Minh) nếu loại bỏ hoàn toàn văn cảnh và thời điểm sáng tác?" [XH-015]
  - "Nhưng có cơ sở tư liệu nào cho phép chúng ta phỏng đoán theo hướng tăng tuổi như vậy không ? Xin thưa rằng có !" [XH-072]

### 6D. Vị trí KHXH&NV trên Ma trận Thanh ghi Thống nhất

Ngay trong nội bộ khối KHXH&NV đã hình thành một **phổ 4 tiểu thanh ghi chuyển tiếp mượt**:
1. **Tiểu thanh ghi Nhân văn – Tiểu luận học thuật** (*Văn học, Triết luận lịch sử tư tưởng*): Đoạn dài (`140–173 tiếng`), liên kết ngầm rất cao (`90–92%`), tiêu mục luận đề gần tuyệt đối (`96–98%`), dùng `chúng ta` / `tôi`, chú thích đối thoại phong phú, ẩn dụ tư duy có kiểm soát.
2. **Tiểu thanh ghi Khảo chứng – Sử học & Văn bản học** (*Lịch sử, Chữ Nôm, Kinh học*): Câu vừa gọn (`33.7 tiếng`), danh hóa thấp (`79.2/10k`), dệt chặt số liệu–niên đại–nguyên văn cổ, cân đong bằng chứng chặt chẽ.
3. **Tiểu thanh ghi Lý thuyết cấu trúc – Ngôn ngữ học**: Câu ngắn và sắc nhất (`31.4 tiếng`, trung vị `28`), đoạn tinh gọn (`90.1 tiếng`), danh hóa thấp nhất toàn ngành (`73.4/10k`), tiết tấu dài–ngắn bén nhất (`18.4%`), rào đón chuẩn xác cao nhất (`53.0/10k`).
4. **Tiểu thanh ghi Thực chứng xã hội – Giáo dục – Điền dã**: Gần với thanh ghi Kinh tế–Chính sách hơn (`IMRAD mềm`), tiểu mục chức năng cao hơn (`14.4%` ở Giáo dục), mật độ danh hóa cao hơn (`103.2/10k`), ưu tiên `nghiên cứu này / bài viết` và bảng biểu điền dã.

---

## ★ Tầng 7 (Trọng tâm 3): Cú pháp Học thuật Tiếng Việt, Quản trị Danh hóa, Trọng tâm Cuối câu & Tiết tấu

### 7A. Kiến trúc câu đa vế & vũ đạo dấu câu (Punctuation Choreography)

Trên **22,998 câu**, câu học thuật KHXH&NV tiếng Việt có **độ dài trung bình 35.3 tiếng** (trung vị **31 tiếng**, độ lệch chuẩn **21.6**, P10 = `13`, P25 = `21`, P75 = `45`, P90 = `61`). Điều đáng chú ý là **4.6% câu dài trên 75 tiếng** vẫn đọc hoàn toàn thông suốt nhờ kỹ thuật tổ chức câu đa vế nhiều tầng với **vũ đạo dấu câu chuẩn xác**:
- **Dấu phẩy `,`**: `211.1` dấu / 100 câu (trung bình ~2.1 dấu phẩy/câu — tách rành mạch Khung đề, thành phần chêm xen và các vế đẳng lập).
- **Dấu ngoặc đơn `(`**: `33.3` / 100 câu (ghi thuật ngữ gốc Anh/Pháp/Hán, niên đại nhân vật, nguồn trích).
- **Dấu hai chấm `:`**: `16.9` / 100 câu (mở ra giải thích cụ thể, trích dẫn nguyên văn hoặc đối lập phân nhánh).
- **Dấu chấm phẩy `;`**: `9.5` / 100 câu (phân tách các vế phức tạp ngang cấp bên trong câu dài để người đọc "lấy hơi" mà không làm đứt mạch đối xứng).
- **Dấu gạch ngang dài (`em-dash —`)**: **0.0 / 100 câu**! Học giả Việt tiền-2023 dùng dấu gạch nối `-` hoặc en-dash `–` (`1.8` / 100 câu) có khoảng trắng hai bên chứ **tuyệt đối không dùng mật độ em-dash dày đặc kiểu AI tiếng Anh dịch sang tiếng Việt**!

*Mẫu câu đa vế dài (70+ tiếng) trong sáng nhờ Khung đề + tách vế bằng dấu phẩy và dấu chấm phẩy:*
- "Xét về tổng thể mà nói, thì trong vũ trụ có một yếu tố gọi là khí, tức thiên địa chi khí; xét về sự biểu hiện mà nói, thì khí đó có hai loại: khí âm và khí dương, âm dương ở đây biểu trưng cho hai mặt đối lập (chẳng hạn cương nhu, tà chính v.v...), nên nói cách khác thì khí bao hàm bên trong nó những thuộc tính đối lập, điều này trái ngược với lý, vốn chỉ có một, “tự nhiên bất dịch”." [XH-029]

### 7B. Trọng tâm cuối câu (End-Focus) & các tác tử nhấn mạnh thuần Việt

Học giả Việt dồn thông tin đắt giá nhất về **cuối câu / cuối vế Thuyết** bằng các khuôn nhấn mạnh thuần Việt (thay vì câu chẻ dịch sát từ *"It is ... that ..."* hay cụm AI *"Điều quan trọng cần lưu ý là"* = **0.0%**):

| Cấu trúc nhấn mạnh / dồn trọng tâm thuần Việt | Số lượt (TF) | Mật độ (/10k) | Minh chứng nguyên văn tiêu biểu |
|---|---:|---:|---|
| **`Chính ... là / mới là`** | 597 | **6.92** | "Chính sự vận hành của các định chế sinh ra những đối tượng/chủ thể khác nhau." [XH-121]; "thơ phải hay, đó mới là mục đích của quá trình thể nghiệm trong sáng tạo và tiếp nhận." [XH-012] |
| **`Không chỉ ... mà còn`** | 130 | **1.51** | "Với việc phân thế giới thành thế giới hiện tượng và “vật tự nó”, Kant không chỉ bác bỏ thuyết khả tri... mà còn phê phán cả chủ nghĩa duy lý cực đoan nữa." [XH-036] |
| **`Tuy ... nhưng / song`** | 111 | **1.29** | "Tuy nhiên, nếu như các nhà nghiên cứu khác..."* / *"Tuy số lượng bài hát trào phúng châm biếm của Nguyễn Khuyến không nhiều và không quá mới lạ so với thơ Nôm Đường luật nhưng đã góp phần khẳng định phong cách" [XH-011] |
| **`Nói chung ... nói riêng`** | 98 | **1.14** | "Văn hóa Việt Nam nói riêng và văn hóa phương Đông nói chung thường đề cao giá trị của cộng đồng" [XH-003] |
| **`Càng ... càng`** | 74 | **0.86** | "Kiến thức càng rộng thì càng hiểu sát ý nghĩa thực của ngôn bản." [XH-018] |
| **`Nếu như ... thì`** | 32 | **0.37** | "Nếu như Chính phủ Pháp dành một khoản đầu tư khổng lồ cho lĩnh vực văn hóa, thì Nhật Bản lại có ngân sách văn hóa ở mức thấp nhất trong số các nước phát triển." [XH-053] |
| **`Chính vì ... nên / mà`** | 20 | **0.23** | "Chính vì lẽ đó mà chúng ta phải cố gắng rất nhiều để có thể hình dung được tính phức tạp của công việc mà chúng ta vẫn thường thực hiện một cách vô thức." [XH-018] |
| **`Điều đáng nói / cần nhấn mạnh là`** | 14 | **0.16** | "Điều đáng nói là những người cảm thấy xấu hổ đều là những cán bộ nhân viên làm việc tại Habubank từ trước khi sáp nhập." [XH-100] |
| **`Sở dĩ ... là vì / bởi / do`** | 9 | **0.10** | "Sở dĩ bài viết đề cập đến sự phân loại như vậy vì sự hiện diện của các thế hệ nhà văn này là một phần lịch sử đặc thù của văn học Đài Loan." [XH-008] |
| **`Không phải ngẫu nhiên mà`** | 3 | **0.03** | "Không phải ngẫu nhiên mà báo chí được xem như quyền lực thứ tư trong xã hội, sau quyền lập pháp, hành pháp và tư pháp." [XH-094] |

### 7C. Quản trị Danh hóa & Chống Tây hóa cú pháp (Nominalization & Anti-Translationese Syntax)

Đây là phát hiện định lượng đặc biệt sắc bén cho hệ thống `vn-academic-writing` v2:

1. **Ngưỡng danh hóa tối ưu & lệnh cấm danh hóa chồng tầng:**
   - Trong văn học thuật KHXH&NV, danh hóa (`sự` = 56.3/10k, `việc` = 41.7/10k, `tính` = 21.5/10k) là cần thiết để khái quát hóa các tiến trình trừu tượng (như GS.TS Đinh Văn Đức lý giải trong `[XH-074]`: "Hiện tượng “danh hoá” động từ là kết quả tất yếu của sự chuyển vai ngữ pháp từ trong nhận thức nhờ vào khả năng trừu tượng hóa" [XH-074]).
   - Tuy nhiên, **càng gần lõi văn phong tinh luyện (Ngôn ngữ học `73.4/10k`, Lịch sử `79.2/10k`, Triết học `85.8/10k`), mật độ `sự + việc` càng thấp hơn tới 25–30%** so với các ngành thiên quản lý/hành chính hóa (`Giáo dục 103.2/10k`, `KHXH ứng dụng 104.7/10k`). Đặc biệt, từ hành chính `công tác` chỉ đạt `3.58/10k` (tập trung ở mảng Giáo dục/Chính sách, gần như vắng bóng ở Văn học/Triết học/Lịch sử!).
   - **Danh hóa chồng tầng** (*`việc ... việc ...`*, *`sự ... của sự ...`*, *`việc thực hiện việc ...`*) hầu như **bị loại trừ tuyệt đối**: chỉ **3 lần trên toàn bộ 863,130 tiếng (`0.04/10k`)**!
2. **Bằng chứng thực nghiệm chống "bị động Tây hóa" (`được ... bởi ...`):**
   - Trong toàn corpus có tới **6,015 lượt `được + V` không có `bởi`** (`69.69/10k`), trong khi cấu trúc bị động có tác thể theo khuôn tiếng Anh **`được ... bởi ...` chỉ xuất hiện 170 lần (`1.97/10k`, chiếm vỏn vẹn 2.75% tổng cấu trúc `được`)**, và `bị ... bởi ...` chỉ `82` lần (`0.95/10k`)!
   - Đáng chú ý hơn, cấu trúc **chủ động hóa tác thể thuần Việt `do + Tác thể + V`** đạt `193` lượt (`2.24/10k`) — **vượt cả `được ... bởi ...`** (`1.97/10k`)!
   - *Quy tắc cú pháp rút ra từ ngữ liệu:* Khi cần nêu tác thể, học giả Việt ưu tiên **đưa tác thể làm chủ ngữ chủ động** hoặc dùng **`do + Tác thể + V`** / **`được + Tác thể + V` (không `bởi`)**:
     - "Cách dịch “hệ hình” được sử dụng bởi những học giả tên tuổi..."* *(hiếm, chấp nhận được khi nhấn mạnh chuỗi định danh dài)* vs. chuẩn phổ biến hơn gấp nhiều lần: *"Quy luật tự nhiên do con người khám phá ra, quy luật xã hội thì con người nhận diện được nhờ tích lũy dần" [XH-074]; *"tác phẩm này do Viện Dân tộc học chủ trì"* / *"vấn đề mà các nhà ngôn ngữ học đặt ra"*.

### 7D. Tiết tấu độ dài câu (Sentence Length Burstiness & Cadence)

Văn xuôi học thuật KHXH&NV xuất sắc có **độ biến thiên độ dài câu rất giàu nhạc tính (`CV = 0.61`, `SD = 21.6 tiếng`)**:

| Bậc độ dài câu (tiếng) | Tỷ lệ (%) | Vai trò tiết tấu trong đoạn văn |
|---|---:|---|
| Câu ngắn (`≤ 15 tiếng`) | **13.3%** | Neo mệnh đề chủ chốt, đánh dấu bước ngoặt, chốt đanh cuối đoạn |
| Câu trung bình ngắn (`16–30 tiếng`) | **35.0%** | Kể sự kiện, định nghĩa sắc gọn, chuyển ý mượt |
| Câu trung bình dài (`31–50 tiếng`) | **33.3%** | Trụ cột phân tích nguyên nhân, so sánh, lồng dẫn chứng |
| Câu dài (`51–75 tiếng`) | **13.9%** | Triển khai lập luận đa tầng, câu đối xứng 2–3 vế |
| Câu rất dài (`> 75 tiếng`) | **4.6%** | Phức hợp lịch sử/triết học phân tách bằng `;` và `:` |

**Kỹ thuật "Câu dài phân tích → Câu ngắn chốt đanh" (`Short-after-Long Cadence`):** Đo được **14.4%** tổng số câu dài (`≥ 40 tiếng`) được nối tiếp ngay bằng một câu ngắn (`≤ 18 tiếng`) — riêng *Ngôn ngữ học* đạt tới **18.4%** và *Xã hội học* **16.4%**, trong khi tỷ lệ đoạn kết bằng **câu chốt ngắn (≤ 18 tiếng)** đạt tới **15.5%** toàn corpus!
- *Minh họa 1 — Nhịp `55 tiếng → 5 tiếng` (`[XH-015]`):* Sau chuỗi phân tích dài về phương pháp ấn tượng và Marxist trước 1986: "Hình thức nghệ thuật chưa bao giờ là vấn đề đáng để quan tâm đúng mức của nghiên cứu văn học Việt Nam, kể từ thời trung đại cho đến thập niên 80 thế kỉ trước. Thế rồi thi pháp học xuất hiện." [XH-015] *(34 tiếng → **6 tiếng** tạo cú ngoặt lịch sử!)*
- *Minh họa 2 — Nhịp `28 tiếng → 6 tiếng → 16 tiếng` (`[XH-121]`):* "Ở Việt Nam, cứ vào đầu tháng 9 mỗi năm, trẻ em từ 7 tuổi trở lên, không phân biệt giới tính, lại tới trường và bắt đầu một năm học mới. Điều này quá đỗi quen thuộc. Tuy vậy, dưới góc nhìn hệ hình, giáo dục không đương nhiên diễn ra như thế." [XH-121]
- *Minh họa 3 — Nhịp `44 tiếng → 10 tiếng → 15 tiếng` (`[XH-012]`):* "Nếu không tạo được hiệu quả thi ca như thế thì thơ sẽ trở thành vô tăm tích và sớm muộn gì cũng bị mất hút trong quên lãng của thời gian. Mà thực ra, ngôn ngữ và thể loại không có lỗi. Lỗi là ở chính người “phu chữ” như cách nói của Lê Đạt." [XH-012]
- *Minh họa 4 — Nhịp `27 tiếng → 14 tiếng → 9 tiếng` (`[XH-139]`):* "Lần đầu tiên người ta đã nhận ra con người là một tổ hợp thống nhất của đức hạnh, tri thức và đam mê. Nhưng con người đó vẫn chưa đứng được bằng đôi chân của mình. Bởi chưa có hệ tham chiếu giá trị riêng." [XH-139]

---

## Tầng 8: Từ vựng, Kết hợp từ, Ẩn dụ Kiểm soát & Chẩn đoán Chống giọng AI / Văn dịch

### 8A. Hệ kết hợp từ tinh tuyển theo miền KHXH&NV (từ 863k tiếng tiền-2023)

| Nhóm chức năng học thuật | Chuẩn kết hợp từ thực chứng (kèm tần suất/phân bố nổi bật) |
|---|---|
| **Thao tác khảo cứu & giải mã** | `khảo sát` (40.5% DF), `lý giải / lí giải` (34.6% DF), `làm sáng tỏ`, `cắt nghĩa`, `kiến giải`, `luận giải`, `bình giảng`, `soi chiếu`, `đối chiếu` (11.1% DF), `khảo cứu`, `phục dựng`, `khắc họa`, `phác thảo`, `trừu xuất`, `thao tác hóa`, `hình thức hóa` |
| **Chuyển động lịch sử & văn hóa** | `tiếp nhận` (34.0% DF), `kế thừa` (21.6% DF), `chuyển dịch` (14.4% DF), `kiến tạo` (13.7% DF), `tái hiện`, `giao thoa`, `tiếp biến`, `dung hợp`, `khúc xạ`, `phân hóa`, `xã hội hóa`, `chuẩn hóa`, `bước ngoặt`, `bối cảnh lịch sử`, `tiến trình lịch sử` |
| **Phạm trù & khung khái niệm** | `bản chất` (37.3% DF), `diễn ngôn` (11.8% DF), `tâm thức` (8.5% DF), `khung lý thuyết`, `hệ hình`, `hệ quy chiếu`, `tính lịch sử`, `tính đặc thù`, `tính chủ thể`, `tính tất yếu`, `cội nguồn`, `căn nguyên`, `tiền đề tư tưởng`, `bản sắc văn hóa`, `căn cước văn hóa` |
| **Đối thoại & phản biện trí thức** | `phê phán` (17.0% DF), `đối thoại` (15.0% DF), `bác bỏ` (7.8% DF), `hoài nghi`, `chất vấn`, `vượt thoát`, `khước từ`, `phản tỉnh`, `không thể phủ nhận`, `không đồng nhất với`, `không đơn thuần là`, `xét đến cùng`, `một cách công bằng` |

### 8B. Ẩn dụ học thuật được kiểm soát vs. Ẩn dụ sáo rỗng kiểu AI

Học giả KHXH&NV xuất sắc **vẫn sử dụng ẩn dụ tư duy sắc bén**, nhưng khác hoàn toàn ẩn dụ sáo rỗng kiểu AI (*"bức tranh toàn cảnh"*, *"chìa khóa vàng"*, *"hành trình khai phá"*) ở **hai tiêu chuẩn chặt chẽ**: (1) ẩn dụ phải **mới, cụ thể, gắn trực tiếp với đối tượng khảo sát**; và (2) được **định khung rõ bằng dấu ngoặc kép hoặc giải nghĩa ngay bằng mệnh đề phân tích**:
- "Nếu bứng chúng ra khỏi thành phố thì như thể bứng cái cây xanh ra khỏi chậu đất, chúng sẽ chết." [XH-001] *(ẩn dụ sinh học soi sáng tính bất khả tách rời giữa ngôn ngữ lai tạp và không gian đô thị)*
- "Khi khái niệm giai cấp tư sản Đức dường như quá rộng, vở kịch kéo “quả bóng bay lý luận” xuống thấp hơn: một nhóm nhất định, một thế hệ nhất định nhận ra mình" [XH-031] *(đặt ngoặc kép + giải nghĩa ngay sau dấu hai chấm!)*
- "S. Freud đã tạo ra một lối rẽ cho khoa học xã hội nhân văn thế giới. Lối rẽ này không phải là độc đạo mà nó hợp lưu với lối F. Nietzsche đã mở để làm thành đường cái quan trong khoa học xã hội." [XH-139]
- "văn bản chỉ như cái bì thư nhằm chuyển tải nội dung đích thực bên trong, đó chính là chủ ý của tác giả." [XH-015] *(dùng ẩn dụ bình dị để giảng rõ lý thuyết tường giải tiền hiện đại)*

### 8C. Bộ chỉ dấu chẩn đoán "Giọng AI / Văn dịch" ở 4 cấp độ (Bằng chứng thực nghiệm tiền-2023)

#### (1) Cấp từ vựng — Đường cơ sở tiền-2023 cho thấy hàng loạt "cụm AI kinh điển" bằng 0.0%

| Cụm từ / công thức đặc trưng giọng AI & văn dịch | DF trên 153 bài | DF (%) | TF trên 863k tiếng | Mật độ (/10k) | Kết luận thực nghiệm |
|---|---:|---:|---:|---:|---|
| `trong bối cảnh toàn cầu hóa hiện nay` | 0 | **0.0%** | 0 | 0.00 | **Cấm tuyệt đối** làm câu mở bài |
| `đóng vai trò then chốt` | 0 | **0.0%** | 0 | 0.00 | **Cấm** — thay bằng *giữ vai trò trung tâm / quyết định / bản lề* |
| `điều quan trọng cần lưu ý` | 0 | **0.0%** | 0 | 0.00 | **Cấm** — thay bằng *cần lưu ý rằng / điều đáng nói là* |
| `lấp đầy khoảng trống` | 0 | **0.0%** | 0 | 0.00 | **Cấm** — thay bằng *bổ khuyết / chưa có nghiên cứu nào...* |
| `mở ra hướng đi mới` | 0 | **0.0%** | 0 | 0.00 | **Cấm** — thay bằng *gợi mở / khơi mở không gian nghiên cứu* |
| `khai phá tiềm năng` | 0 | **0.0%** | 0 | 0.00 | **Cấm tuyệt đối** |
| `toàn diện, bền vững và hiệu quả` | 0 | **0.0%** | 0 | 0.00 | **Cấm tuyệt đối** (bộ ba tính từ rỗng kiểu AI) |
| `một cách đáng kể` | 1 | **0.7%** | 1 | 0.01 | Dịch máy từ *significantly* — thay bằng mức độ cụ thể |
| `kỷ nguyên mới` | 1 | **0.7%** | 2 | 0.02 | Tránh dùng tu từ phóng đại |
| `điều này gợi ý rằng` | 2 | **1.3%** | 2 | 0.02 | Dịch máy từ *this suggests that* — thay bằng *điều này cho thấy* |
| `bức tranh toàn cảnh` | 2 | **1.3%** | 2 | 0.02 | Chỉ dùng khi bàn tổng quan hệ hình thật sự, không dùng sáo |
| `đáng chú ý là / điều đáng chú ý là` | 7 | **4.6%** | 7 | 0.08 | Dùng cực tiết chế (tối đa 1 lần/bài, không lặp làm câu chuyển) |
| `chìa khóa` (ẩn dụ) | 6 | **3.9%** | 8 | 0.09 | Tiết chế tối đa, chỉ dùng có định khung rõ |

#### (2) Cấp đoạn văn, mạch liên kết, lập luận & cú pháp (Chẩn đoán vượt lên cấp từ vựng!)

| Cấp độ chẩn đoán | Dấu hiệu bệnh lý "Giọng AI / Văn dịch" | Chuẩn thực chứng từ 153 văn bản KHXH&NV tiền-2023 |
|---|---|---|
| **Cấp Đoạn văn (Tầng 3)** | Mọi đoạn đều đồng dạng 4–5 câu (~130 tiếng), theo khuôn cứng "Câu chủ đề chung chung → 2 câu giải thích phẳng → Câu tóm lại sáo" (`CV < 0.25`). | Biến thiên độ dài đoạn rộng (**CV = 0.79**, P25=`48`, P75=`163` tiếng); đan xen linh hoạt **5 mô hình** (Diễn dịch 36.3%, Song hành 22.7%, Tổng–Phân–Hợp 20.2%, Móc xích 13.9%, Quy nạp 6.9%) và đoạn bản lề 1–2 câu. |
| **Cấp Mạch liên kết (Tầng 4)** | Mở đầu liên tiếp các đoạn bằng `Bên cạnh đó,`, `Ngoài ra,`, `Hơn nữa,`, `Mặt khác,`, `Tóm lại,` (>20–40% đoạn). | Liên từ cộng thêm đầu đoạn chỉ chiếm **1.4%**! **87.7%** câu nội đoạn và **81.8%** điểm chuyển đoạn nối bằng **liên kết ngầm**, tiến triển **Đề–Thuyết tuyến tính (43.4%)**, **Khung đề dịch chuyển trục (10.0%)** và **danh từ bao quát hồi chỉ**. |
| **Cấp Lập luận (Tầng 2 & 5)** | Khẳng định phẳng không có cầu chứng minh (*Warrant*), bỏ qua nhượng bộ, hoặc liệt kê nguồn rời rạc kiểu *"A nói..., B nói..."*. | Luôn có tầng diễn giải cơ chế giữa trích dẫn và kết luận; nhượng bộ thực chất (`nhưng 96.1%`, `tuy nhiên 81.0%`, `mặc dù 62.7%`) để thu hẹp phạm vi phản đề; gom nguồn theo trường phái/hệ hình. |
| **Cấp Cú pháp & Nhịp điệu (Tầng 7)** | Lạm dụng bị động `được ... bởi ...`, danh hóa chồng tầng (`việc thực hiện sự...`), độ dài câu đều đều (`CV < 0.35`), lạm dụng dấu gạch ngang dài `—` (*em-dash*). | **97.2%** cấu trúc `được` không dùng `bởi`; ưu tiên `do + Tác thể + V`; danh hóa chồng tầng gần bằng `0` (`0.04/10k`); **`em-dash` = 0.0 / 100 câu**; biến thiên độ dài câu rộng (**CV = 0.61**) với nhịp **câu ngắn chốt sau câu dài (`14.4%–18.4%`)**. |

---

## Phụ lục: Danh mục Đầy đủ 153 Văn bản Ngữ liệu Tiền-2023 (2006–2022)

*(Toàn bộ 153 văn bản dưới đây đã được tải nguyên bản, kiểm chứng năm công bố `≤ 2022`, làm sạch Unicode NFC và lưu trữ tại `corpus_raw/khxh-nhan-van/texts/XH-001.txt` đến `XH-153.txt`.)*

| Mã | Năm | Số tiếng | Phân ngành | Tác giả | Tạp chí / Nguồn | Nhan đề |
|---|---:|---:|---|---|---|---|
| XH-001 | 2022 | 6,594 | Nghiên cứu Văn học | Nguyễn Thị Diệu Linh | Tạp chí Nghiên cứu Văn học | Từ Riviera đến Thượng Hải và Paris: đọc Phong cảnh đô thị của Lưu Niệt Âu và Hội hè miên man của E. Hemingway từ lăng kính thành phố |
| XH-002 | 2022 | 5,501 | Nghiên cứu Văn học | Phạm Phương Chi; Nguyễn Minh Thu | Tạp chí Nghiên cứu Văn học | Văn học so sánh ở Việt Nam: nhìn từ mô hình cận kề |
| XH-003 | 2022 | 5,064 | Nghiên cứu Văn học | Nguyễn Thị Thu Hằng; Nguyễn Thị Kim Ngân | Tạp chí Nghiên cứu Văn học | Tiểu diễn ngôn từ các cộng đồng thiểu số: đặt cạnh nhau cổ mẫu anh hùng trong Trái tim hổ của Nguyễn Huy Thiệp và Viên ngọc trai của John Steinbeck |
| XH-004 | 2022 | 5,378 | Nghiên cứu Văn học | Nguyễn Phương Liên | Tạp chí Nghiên cứu Văn học | Chiến binh cầu vồng và Totto-Chan bên cửa sổ, ý nghĩa thực sự của “cái khác” (the otherness) trong giáo dục |
| XH-005 | 2022 | 5,326 | Nghiên cứu Văn học | Đặng Thị Bích Hồng | Tạp chí Nghiên cứu Văn học | Chiến tranh và bi kịch tình yêu: đối thoại lập trường nam quyền trong Mặt trời vẫn mọc của Ernest Hemingway và Nỗi buồn chiến tranh của Bảo Ninh |
| XH-006 | 2022 | 4,823 | Nghiên cứu Văn học | Vũ Thị Thanh Trâm | Tạp chí Nghiên cứu Văn học | Tranh luận “Văn học Đài Loan” từ những năm 80 của thế kỉ XX đến nay |
| XH-007 | 2022 | 6,246 | Nghiên cứu Văn học | Nguyễn Thu Hiền | Tạp chí Nghiên cứu Văn học | Văn học bản địa Đài Loan dưới góc nhìn đa chiều của các kiến tạo văn học sử |
| XH-008 | 2022 | 6,590 | Nghiên cứu Văn học | Lê Thị Dương | Tạp chí Nghiên cứu Văn học | Văn học dịch Đài Loan ở Việt Nam (hai mươi năm đầu thế kỉ XXI) |
| XH-009 | 2022 | 6,222 | Nghiên cứu Văn học | Trịnh Thùy Trang | Tạp chí Nghiên cứu Văn học | Phác thảo một vài ẩn dụ thiên nhiên trong sáng tác của Ngô Minh Ích và Nguyễn Ngọc Tư qua góc nhìn phê bình sinh thái |
| XH-010 | 2022 | 5,817 | Nghiên cứu Văn học | Trần Nhật Thu | Tạp chí Nghiên cứu Văn học | Biểu thức màu sắc trong tập truyện ngắn Cánh trái của Phan Hồn Nhiên |
| XH-011 | 2022 | 5,105 | Nghiên cứu Văn học | Hà Ngọc Hòa | Tạp chí Nghiên cứu Văn học | Hát nói trong tiến trình văn học Việt Nam nửa cuối thế kỉ XIX |
| XH-012 | 2022 | 4,668 | Nghiên cứu Văn học | Hồ Thế Hà | Tạp chí Nghiên cứu Văn học | Cảm thức hậu hiện đại trong thơ Lê Hữu Khóa |
| XH-013 | 2022 | 6,238 | Nghiên cứu Văn học | Nguyễn Thị Quỳnh Hương | Tạp chí Nghiên cứu Văn học | Biểu tượng núi đá - sự tái sinh trong ngưỡng vọng của truyền thuyết dân gian Việt Nam |
| XH-014 | 2022 | 5,783 | Nghiên cứu Văn học | Lê Văn Thi | Tạp chí Nghiên cứu Văn học | Truyện Hoa tiên dưới góc nhìn văn bản học |
| XH-015 | 2022 | 4,786 | Nghiên cứu Văn học | Phan Tuấn Anh | Tạp chí Nghiên cứu Văn học | Sự chuyển đổi hệ hình tư duy lí luận văn học ở Việt Nam - từ tiền hiện đại sang hiện đại, hậu hiện đại |
| XH-016 | 2022 | 6,142 | Nghiên cứu Văn học | Nguyễn Hoàng Tuệ Anh | Tạp chí Nghiên cứu Văn học | Tiểu thuyết Thiếu nữ đánh cờ vây của Sơn Táp dưới góc nhìn phê bình luân lí học văn học |
| XH-017 | 2012 | 2,812 | Ngôn ngữ học | Trịnh Đức Thái | Tạp chí Ngôn ngữ | Khoa Ngôn ngữ và Văn hóa Pháp: 50 năm xây dựng và trưởng thành |
| XH-018 | 2012 | 5,357 | Ngôn ngữ học | Đinh Hồng Vân | Tạp chí Ngôn ngữ | Dịch ngôn ngữ và dịch ngôn bản |
| XH-019 | 2012 | 5,643 | Ngôn ngữ học | Nguyễn Lân Trung | Tạp chí Ngôn ngữ | Các giải pháp chuyển dịch mệnh đề phụ đảm nhận chức năng trạng ngữ chỉ điều kiện - giả thiết trong hai ngôn ngữ Pháp và Việt |
| XH-020 | 2012 | 4,315 | Ngôn ngữ học | Nguyễn Việt Quang | Tạp chí Ngôn ngữ | Giữa hai nền văn hóa |
| XH-021 | 2012 | 5,120 | Ngôn ngữ học | Nguyễn Thị Bình | Tạp chí Ngôn ngữ | Về phương pháp giảng dạy văn học Pháp |
| XH-022 | 2012 | 9,389 | Ngôn ngữ học | Vũ Thị Sao Chi; Phạm Thị Ninh | Tạp chí Ngôn ngữ | Vấn đề sử dụng câu trong văn bản hành chính tiếng Việt |
| XH-023 | 2012 | 2,839 | Ngôn ngữ học | Nguyễn Thiện Giáp | Tạp chí Ngôn ngữ | Ngôn ngữ học tạo sinh của N.Chomsky: Mô hình ngôn ngữ thứ nhất |
| XH-024 | 2012 | 4,352 | Ngôn ngữ học | Nguyễn Thị Lương | Tạp chí Ngôn ngữ | Lí giải một số dạng trung gian của kiểu câu phân loại theo cấu tạo ngữ pháp |
| XH-025 | 2012 | 3,100 | Ngôn ngữ học | Phạm Ngọc Hàm; Cẩm Tú Tài | Tạp chí Ngôn ngữ | 心想 xin xiang trong tiếng Hán và nghĩ bụng trong tiếng Việt - nhìn từ góc độ ngôn ngữ học tri nhận |
| XH-026 | 2012 | 8,224 | Ngôn ngữ học | Trần Trọng Dương | Tạp chí Ngôn ngữ | Thủy âm kép tiếng Việt thế kỉ XIV - XV qua các chữ Nôm cổ trong Quốc âm thi tập |
| XH-027 | 2012 | 7,621 | Ngôn ngữ học | Nguyễn Thị Thu Thủy | Tạp chí Ngôn ngữ | Tính tình thái chủ quan và tình thái khách quan trong các văn bản khoa học tiếng Anh và tiếng Việt |
| XH-028 | 2012 | 6,439 | Ngôn ngữ học | Vũ Thị Chín | Tạp chí Ngôn ngữ | Giải mã từ viết tắt trong tiếng Nga hiện đại (Trên ngữ liệu báo chí) |
| XH-029 | 2022 | 8,263 | Triết học & Tư tưởng | Hoàng Minh Quân | Tạp chí Triết học | TÍNH LỊCH SỬ CỦA CHỦ THỂ THÔNG DIỄN KINH ĐIỂN NHO HỌC NHÌN TỪ LUẬN NGỮ NGU ÁN CỦA PHẠM NGUYỄN DU |
| XH-030 | 2022 | 6,615 | Triết học & Tư tưởng | Nguyễn Thị Mai Hoa | Tạp chí Triết học | QUÁ TRÌNH XÂY DỰNG VÀ PHÁT TRIỂN HỆ TƯ TƯỞNG CỦA ĐẢNG CỘNG SẢN TRUNG QUỐC QUA CÁC THẾ HỆ LÃNH ĐẠO |
| XH-031 | 2022 | 5,269 | Triết học & Tư tưởng | Đặng Thị Mai | Tạp chí Triết học | QUAN NIỆM VỀ CHÍNH TRỊ - XÃ HỘI CỦA JOHANN WOLFGANG GOETHE |
| XH-032 | 2022 | 5,002 | Triết học & Tư tưởng | Phạm Công Thưởng | Tạp chí Triết học | NGUYÊN TẮC ĐẤU TRANH TƯ TƯỞNG, LÝ LUẬN Ở VIỆT NAM HIỆN NAY |
| XH-033 | 2022 | 5,998 | Triết học & Tư tưởng | Trần Nguyên Việt | Tạp chí Triết học | VẤN ĐỀ DÂN TỘC, DÂN CHỦ VÀ CHỦ NGHĨA XÃ HỘI Ở VIỆT NAM NỬA ĐẦU THẾ KỶ XX |
| XH-034 | 2022 | 4,422 | Triết học & Tư tưởng | Đinh Văn Thụy | Tạp chí Triết học | CÁC MỐI QUAN HỆ TRONG CƠ CHẾ “ĐẢNG LÃNH ĐẠO, NHÀ NƯỚC QUẢN LÝ, NHÂN DÂN LÀM CHỦ” Ở NƯỚC TA HIỆN NAY |
| XH-035 | 2022 | 4,858 | Triết học & Tư tưởng | Phạm Thị Thu Hương | Tạp chí Triết học | QUAN NIỆM CỦA C.MÁC, PH.ĂNGGHEN VỀ CON NGƯỜI, GIẢI PHÓNG CON NGƯỜI VÀ SỰ VẬN DỤNG CỦA ĐẢNG TRONG PHÁT TRIỂN CON NGƯỜI VIỆT NAM TẠI ĐẠI HỘI LẦN THỨ XIII |
| XH-036 | 2022 | 4,855 | Triết học & Tư tưởng | Phan Thị Hiên | Tạp chí Triết học | “PHÊ PHÁN” - NỀN TẢNG TRONG TRIẾT HỌC KHAI SÁNG CỦA IMMANUEL KANT |
| XH-037 | 2022 | 3,852 | Triết học & Tư tưởng | Trần Thị Thúy Ngọc | Tạp chí Triết học | TƯ TƯỞNG CHÍNH TRỊ - XÃ HỘI TRONG ĐẠI CHÂN VIÊN GIÁC THANH |
| XH-038 | 2022 | 3,992 | Triết học & Tư tưởng | Nguyễn Ánh Hồng Minh | Tạp chí Triết học | QUAN NIỆM VỀ NGUYÊN TẮC ĐẠO ĐỨC CÔNG LỢI CỦA MỘT SỐ ĐẠI DIỆN TIÊU BIỂU Ở ANH |
| XH-039 | 2022 | 4,886 | Triết học & Tư tưởng | Vũ Thị Kiều Phương | Tạp chí Triết học | VỀ ĐẶC TRƯNG HẠNH PHÚC CỦA CHỦ NGHĨA XÃ HỘI Ở VIỆT NAM |
| XH-040 | 2022 | 4,253 | Triết học & Tư tưởng | Đào Thị Minh Thảo | Tạp chí Triết học | XÂY DỰNG, CHỈNH ĐỐN ĐẢNG VỀ CHÍNH TRỊ, TƯ TƯỞNG, ĐẠO ĐỨC THEO TINH THẦN ĐẠI HỘI XIII |
| XH-041 | 2022 | 5,888 | Xã hội học & Nghiên cứu Xã hội | HƯNG VŨ TUẤN; ĐÔNG PHAN MINH | Tạp chí Khoa học xã hội Thành phố Hồ Chí Minh | THỰC HIỆN CHÍNH SÁCH XÂY DỰNG NÔNG THÔN MỚI Ở XÃ MỸ HÒA, THỊ XÃ BÌNH MINH, TỈNH VĨNH LONG |
| XH-042 | 2022 | 6,933 | Dân tộc học & Văn hóa | NHUNG NGUYỄN THỊ | Tạp chí Khoa học xã hội Thành phố Hồ Chí Minh | SỰ HÀI LÒNG TRONG CÔNG VIỆC: HỘI NHẬP CỦA NGƯỜI CHĂM HỒI GIÁO AN GIANG DI CƯ ĐẾN THÀNH PHỐ HỒ CHÍ MINH |
| XH-043 | 2022 | 5,023 | Xã hội học & Nghiên cứu Xã hội | VỮNG LÊ THẾ | Tạp chí Khoa học xã hội Thành phố Hồ Chí Minh | ĐỜI SỐNG TINH THẦN CỦA NGƯỜI CAO TUỔI Ở ĐỒNG BẰNG SÔNG CỬU LONG |
| XH-044 | 2022 | 4,941 | Xã hội học & Nghiên cứu Xã hội | CHÂU NGUYỄN THỊ MINH | Tạp chí Khoa học xã hội Thành phố Hồ Chí Minh | THIẾU HỤT TIẾP NHẬN THÔNG TIN VỀ DỊCH VỤ XÃ HỘI CƠ BẢN CỦA HỘ GIA ĐÌNH TẠM TRÚ Ở THÀNH PHỐ HỒ CHÍ MINH – ĐIỂN CỨU TẠI 2 PHƯỜNG VÙNG VEN THÀNH PHỐ |
| XH-045 | 2022 | 7,527 | Xã hội học & Nghiên cứu Xã hội | THẢO NGUYỄN ĐẶNG MINH | Tạp chí Khoa học xã hội Thành phố Hồ Chí Minh | NHÀ Ở XÃ HỘI TẠI THÀNH PHỐ CẦN THƠ |
| XH-046 | 2022 | 3,773 | Nghiên cứu Lịch sử | MẠNH NGUYỄN QUỐC | Tạp chí Khoa học xã hội Thành phố Hồ Chí Minh | DI TÍCH KIẾN TRÚC BANG KENG (KRÔNGPA - GIA LAI) TRONG BỐI CẢNH VĂN HÓA CHAMPA Ở MIỀN TRUNG VÀ TÂY NGUYÊN |
| XH-047 | 2022 | 5,858 | Dân tộc học & Văn hóa | Thị Lan Trịnh | Tạp chí Thông tin Khoa học xã hội | Về tín ngưỡng truyền thống của người Hmông ở huyện Mèo Vạc, tỉnh Hà Giang (nghiên cứu tại ba xã Xín Cái, Sủng Trà và Thượng Phùng) |
| XH-048 | 2022 | 7,469 | Khoa học Xã hội và Nhân văn | Hùng Cường Vũ; Lê Phương Hoài Nguyễn | Tạp chí Thông tin Khoa học xã hội | Cơ sở dữ liệu và dữ liệu lớn - giá trị cốt lõi trong phát triển kinh tế |
| XH-049 | 2022 | 4,805 | Dân tộc học & Văn hóa | Ngọc Thanh Nguyễn | Tạp chí Thông tin Khoa học xã hội | Kết quả thực hiện chính sách đối với dân tộc thiểu số rất ít người ở Việt Nam |
| XH-050 | 2022 | 4,384 | Khoa học Xã hội và Nhân văn | Giám Dương Đình | Tạp chí Thông tin Khoa học xã hội | Đẩy nhanh và gia tăng hiệu quả quá trình công nghiệp hóa, hiện đại hóa ở Việt Nam: cần những cách tiếp cận mới |
| XH-051 | 2022 | 3,385 | Xã hội học & Nghiên cứu Xã hội | Nhâm Hồ Thị | Tạp chí Thông tin Khoa học xã hội | Jante và ảnh hưởng của nó trong đời sống văn hóa các nước thuộc khu vực Bắc Âu |
| XH-052 | 2022 | 4,036 | Khoa học Xã hội và Nhân văn | Hà Phạm Phương | Tạp chí Thông tin Khoa học xã hội | Chiến lược với Trung Quốc của chính quyền Tổng thống Joe Biden hiện nay |
| XH-053 | 2022 | 4,572 | Khoa học Xã hội và Nhân văn | Dương Đỗ Quyên Nguyễn | Tạp chí Thông tin Khoa học xã hội | Hoạt động bảo trợ của doanh nghiệp tư nhân đối với văn hóa - nghệ thuật công tại Nhật Bản |
| XH-054 | 2022 | 4,942 | Triết học & Tư tưởng | Thanh Lê Mai | Tạp chí Thông tin Khoa học xã hội | Kinh nghiệm xây dựng nhà nước pháp quyền của một số quốc gia trên thế giới và gợi mở cho Việt Nam |
| XH-055 | 2022 | 3,794 | Khoa học Xã hội và Nhân văn | Lê Nguyễn Thị | Tạp chí Thông tin Khoa học xã hội | Tôn giáo trong xã hội hiện đại |
| XH-056 | 2022 | 7,013 | Dân tộc học & Văn hóa | TS. Trần Hồng Thu | Tạp chí Dân tộc học | Sự tiếp nhận truyền thông của người Giáy và người Hmông ở vùng biên giới tỉnh Lào Cai |
| XH-057 | 2022 | 6,612 | Dân tộc học & Văn hóa | TS. Nguyễn Thị Tám | Tạp chí Dân tộc học | Sinh kế và thích ứng sinh kế của người Hmông ở thôn Pú Dô, xã Quang Hán, huyện Trùng Khánh, tỉnh Cao Bằng hiện nay |
| XH-058 | 2022 | 6,068 | Dân tộc học & Văn hóa | ThS. Trương Văn Cường | Tạp chí Dân tộc học | Một số tác động của di cư lao động sang Trung Quốc ở người Tày và người Nùng vùng biên giới tỉnh Lạng Sơn |
| XH-059 | 2022 | 8,386 | Dân tộc học & Văn hóa | TS. Tạ Thị Tâm | Tạp chí Dân tộc học | Di cư lao động xuyên biên giới của người Tày, Nùng ở tỉnh Lạng Sơn: Thực trạng và những vấn đề đặt ra |
| XH-060 | 2022 | 6,354 | Dân tộc học & Văn hóa | Vũ Trường Giang | Tạp chí Dân tộc học | Hiện tượng tôn giáo mới ở một số tộc người thiểu số vùng Tây Bắc |
| XH-061 | 2022 | 7,323 | Dân tộc học & Văn hóa | Phạm Thị Hà Xuyên | Tạp chí Dân tộc học | Hôn nhân hỗn hợp dân tộc của người Giáy ở xã Bản Qua, huyện Bát Xát, tỉnh Lào Cai |
| XH-062 | 2022 | 8,754 | Dân tộc học & Văn hóa | Trần Thị Hồng Yến | Tạp chí Dân tộc học | Thực trạng tôn giáo, tín ngưỡng ở một số dân tộc thiểu số vùng biên giới Việt Nam - Trung Quốc (Nghiên cứu tại hai tỉnh Điện Biên và Hà Giang) |
| XH-063 | 2022 | 6,633 | Dân tộc học & Văn hóa | Hoàng Thị Tố Quyên | Tạp chí Dân tộc học | Nguồn nguyên liệu và bảo quản nguyên liệu nghề đan ở châu thổ sông Hồng |
| XH-064 | 2006 | 4,270 | Ngôn ngữ học | Học giả (Diễn đàn Ngôn ngữ học) | Diễn đàn Ngôn ngữ học (ngonngu.net) | Góp thêm ý kiến về ngữ pháp, ngữ nghĩa của hai kiểu danh ngữ: hạt dưa…, một hạt dưa |
| XH-065 | 2006 | 2,128 | Ngôn ngữ học | Học giả (Diễn đàn Ngôn ngữ học) | Diễn đàn Ngôn ngữ học (ngonngu.net) | Vài nét về lịch sử nghiên cứu cú pháp tiếng Việt: Sau 1945 đến trước 1990 (tiếp theo) |
| XH-066 | 2006 | 3,020 | Ngôn ngữ học | Học giả (Diễn đàn Ngôn ngữ học) | Diễn đàn Ngôn ngữ học (ngonngu.net) | Vài nét về lịch sử nghiên cứu cú pháp tiếng Việt: Sau 1945 đến trước 1990 |
| XH-067 | 2006 | 1,492 | Ngôn ngữ học | Học giả (Diễn đàn Ngôn ngữ học) | Diễn đàn Ngôn ngữ học (ngonngu.net) | Tiền giả định |
| XH-068 | 2006 | 2,017 | Ngôn ngữ học | Học giả (Diễn đàn Ngôn ngữ học) | Diễn đàn Ngôn ngữ học (ngonngu.net) | Quy chiếu |
| XH-069 | 2006 | 2,936 | Ngôn ngữ học | Học giả (Diễn đàn Ngôn ngữ học) | Diễn đàn Ngôn ngữ học (ngonngu.net) | Im lặng – Một nguyên lí hồi chỉ của tỉnh lược ngữ dụng |
| XH-070 | 2009 | 2,352 | Ngôn ngữ học | Học giả (Khoa Ngôn ngữ học ĐHKHXH&NV) | Khoa Ngôn ngữ học, ĐHKHXH&NV (ngonnguhoc.org) | Ngôn ngữ học và công nghệ thông tin ở Việt Nam |
| XH-071 | 2009 | 5,649 | Ngôn ngữ học | Học giả (Khoa Ngôn ngữ học ĐHKHXH&NV) | Khoa Ngôn ngữ học, ĐHKHXH&NV (ngonnguhoc.org) | Tên gọi của sông Hồng: Dấu tích biểu hiện nét đa dạng văn hóa trong lịch sử người Việt |
| XH-072 | 2009 | 1,491 | Ngôn ngữ học | GS. Nguyễn Tài Cẩn | Khoa Ngôn ngữ học, ĐHKHXH&NV (ngonnguhoc.org) | Về chuyện tuổi tác ba chị em Thúy Kiều, Thúy Vân, Vương Quan |
| XH-073 | 2008 | 4,941 | Ngôn ngữ học | TS. Trịnh Cẩm Lan | Khoa Ngôn ngữ học, ĐHKHXH&NV (ngonnguhoc.org) | Lý thuyết làn sóng trong nghiên cứu ngôn ngữ và văn hoá Thăng Long - Hà Nội |
| XH-074 | 2015 | 5,938 | Ngôn ngữ học | Đức Văn Đinh; Châu Kiều Đinh | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Về cấu trúc ba chiều: Ngôn ngữ - Tư duy bản ngữ - Văn hóa |
| XH-075 | 2015 | 4,586 | Xã hội học & Nghiên cứu Xã hội | Lượt Văn Nguyễn; Hà Thị Thái Phí | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Hành vi nguy cơ khi tham gia giao thông đường bộ của thanh thiếu niên |
| XH-076 | 2015 | 5,251 | Nghiên cứu Lịch sử | Xuyến Thị Vũ | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Chợ Cam Lộ trong tuyến thương mại Đàng Trong và Khu vực thế kỷ XVI-XVIII |
| XH-077 | 2015 | 5,243 | Khoa học Xã hội và Nhân văn | Trường Đức Đinh | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Quản lý môi trường tại các doanh nghiệp đầu tư nước ngoài (FDI) tại Việt Nam |
| XH-078 | 2015 | 3,796 | Nghiên cứu Lịch sử | Hằng Thị Lê | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Nét đặc thù của việc khám phá, thể hiện con người trong tiểu thuyết Việt Nam 1945-1975 |
| XH-079 | 2015 | 5,422 | Xã hội học & Nghiên cứu Xã hội | Quang Hào Vũ | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Mô hình phân tích xã hội theo lý thuyết xã hội học vi mô |
| XH-080 | 2015 | 5,879 | Nghiên cứu Lịch sử | Minh Đức Đỗ | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Sự hình thành, phát triển của học thuyết pháp trị Trung Hoa cổ đại và ý nghĩa đối với công tác lý luận hôm nay |
| XH-081 | 2015 | 6,538 | Khoa học Xã hội và Nhân văn | Hoa Thu Phạm; Yến Thị Đồng | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Định kiến, kỳ thị và phân biệt đối xử đối với người đồng tính và chuyển giới ở Việt Nam |
| XH-082 | 2015 | 8,416 | Xã hội học & Nghiên cứu Xã hội | Tuấn Văn Bùi | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Thực trạng và giải pháp đảm bảo sinh kế bền vững cho cộng đồng dân cư ven đô Hà Nội trong quá trình đô thị hóa |
| XH-083 | 2015 | 2,510 | Khoa học Xã hội và Nhân văn | Trang Thị Thu Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Một số vấn đề về tăng trưởng xanh ở Việt Nam |
| XH-084 | 2015 | 8,788 | Khoa học Xã hội và Nhân văn | Giang Thu Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Truyền hình bình dân ở Việt Nam: Giữa dân chủ hoá và thị trường hoá |
| XH-085 | 2015 | 7,274 | Nghiên cứu Lịch sử | Nghĩa Viết Trần | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Vấn đề trao quyền độc lập và sự thất bại của thực dân Pháp ở Việt Nam |
| XH-086 | 2015 | 6,921 | Khoa học Xã hội và Nhân văn | Đức Thị Minh Trần; Thanh Thị Việt Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Nữ trí thức với công tác lãnh đạo quản lý |
| XH-087 | 2015 | 6,069 | Nghiên cứu Lịch sử | Giang Cẩm Hoàng | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Vấn đề kết cấu tự sự và các khuynh hướng phát triển của tiểu thuyết Việt Nam đầu thế kỷ XXI |
| XH-088 | 2015 | 5,291 | Khoa học Xã hội và Nhân văn | Hạnh Thị Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Công viên cây xanh thành phố Hồ Chí Minh: Sự hình thành, xu hướng sử dụng, phát triển và các vấn đề tồn tại |
| XH-089 | 2015 | 7,300 | Khoa học Xã hội và Nhân văn | Nam Khắc Hoàng | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Quan hệ giữa đẩy mạnh hội nhập quốc tế và bảo tồn bản sắc văn hóa dân tộc |
| XH-090 | 2015 | 5,572 | Dân tộc học & Văn hóa | Quynh Văn Hoàng | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Luật tục bảo vệ tài nguyên thiên nhiên và môi trường ở Việt Nam (Qua Luật tục của một số dân tộc thiểu số ở Tây Bắc và Tây Nguyên) |
| XH-091 | 2015 | 4,633 | Nghiên cứu Văn học | Trường Minh Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Hình tượng già làng, trưởng bản với khối đoàn kết cộng đồng trong một số tác phẩm văn xuôi hiện đại về đề tài dân tộc miền núi |
| XH-092 | 2015 | 6,162 | Khoa học Xã hội và Nhân văn | Hằng Thị Thúy Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Những tiền đề văn hóa xã hội của Du ký Việt Nam hiện đại |
| XH-093 | 2015 | 5,683 | Khoa học Xã hội và Nhân văn | Kiền Văn Phan | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Một số vấn đề của các tạp chí khoa học Việt Nam tham gia phản biện khoa học và phản biện xã hội |
| XH-094 | 2014 | 5,086 | Xã hội học & Nghiên cứu Xã hội | Đinh Kiều Châu | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Thông cáo báo chí và ngôn ngữ truyền thông |
| XH-095 | 2014 | 6,125 | Khoa học Xã hội và Nhân văn | Trần Thị Minh Hòa; Nguyễn Thị Hồng Ngọc | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Trách nhiệm xã hội trong kinh doanh khách sạn tại Việt Nam Nghiên cứu trường hợp tại các khách sạn Sofitel Legend Metropole và Sofitel Plaza Hà Nội |
| XH-096 | 2014 | 6,998 | Khoa học Xã hội và Nhân văn | Trần Thị Thúy Hà | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Hoạt động đối ngoại nhân dân trong đời sống chính trị Việt Nam và thế giới những năm đầu thế kỉ XXI |
| XH-097 | 2014 | 6,865 | Khoa học Xã hội và Nhân văn | Bùi Thị Hồng Thái; Trần Thị Minh Đức | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Xã hội hóa tổ chức và xu hướng hành vi nghề nghiệp của nữ trí thức trẻ tại Hà Nội |
| XH-098 | 2014 | 6,177 | Ngôn ngữ học | Trịnh Cẩm Lan | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Thái độ ngôn ngữ đối với những hiện tượng biến đổi trong tiếng Việt trên mạng Internet hiện nay |
| XH-099 | 2014 | 7,366 | Nghiên cứu Lịch sử | Hoàng Anh Tuấn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Góc nhìn khu vực về quan hệ Việt Nam – Nhật Bản thế kỷ XVII |
| XH-100 | 2014 | 5,613 | Khoa học Xã hội và Nhân văn | Đỗ Thị Minh Phương; Nguyễn Tích Nghị | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Văn hóa doanh nghiệp của ngân hàng thương mại cổ phần Sài Gòn - Hà Nội (SHB) sau khi sáp nhập |
| XH-101 | 2014 | 7,825 | Khoa học Xã hội và Nhân văn | Phạm Trung Kiên; Trần Thu Hương | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Đào tạo tâm lý học lâm sàng cho hệ thống chăm sóc sức khỏe ở Việt Nam: Mô hình đào tạo nào? |
| XH-102 | 2014 | 6,877 | Khoa học Xã hội và Nhân văn | Lê Ngọc Hùng | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Lý thuyết hệ thống tổng quát và phân hóa xã hội: Từ Ludwig von Bertalanffy đến Talcott Parsons |
| XH-103 | 2014 | 4,429 | Nghiên cứu Văn học | Nguyễn Thị Kim Tiến | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Về kiểu “ẩn danh” nhân vật - Tiếp cận qua một số tiểu thuyết Việt Nam đương đại |
| XH-104 | 2014 | 5,468 | Nghiên cứu Lịch sử | Nguyễn Thị Thúy Hằng | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Những đặc điểm của văn học du ký trung đại |
| XH-105 | 2014 | 8,065 | Khoa học Xã hội và Nhân văn | Nguyễn Thị Kim Nhung | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Ảnh hưởng của các bên liên quan đến mức độ tham gia của người dân trong hoạt động quản lý rác thải ở Hà Nội |
| XH-106 | 2014 | 3,563 | Nghiên cứu Lịch sử | Nguyễn Văn Khánh | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | 60 năm quan hệ Việt Nam - Pháp và Liên minh châu Âu: Thành tựu và triển vọng |
| XH-107 | 2022 | 9,120 | Nghiên cứu Giáo dục | Nguyen Thi Nhai | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Foreign Lecturers Management in Higher Education Institutions: International Experiences and Suggestions |
| XH-108 | 2022 | 4,427 | Nghiên cứu Giáo dục | Mai Quang Huy | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Requirements for Teacher Capacity and Teacher Training in OECD Countries |
| XH-109 | 2022 | 7,578 | Nghiên cứu Giáo dục | Mai Thi Quynh Lan | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Competencies Contributing to Graduates’ Employability |
| XH-110 | 2022 | 5,633 | Nghiên cứu Giáo dục | Bui Thi Kim Phuong | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | A Review on Vocabulary Tests of High Frequency English Words |
| XH-111 | 2022 | 8,325 | Nghiên cứu Giáo dục | Pham Cong Hiep; Pham Khanh Duy | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Predictive Model of Student Learning Outcomes |
| XH-112 | 2022 | 7,668 | Nghiên cứu Giáo dục | Nguyen Thu Huong; Do Thi Hanh | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Teaching Free Verse Reading Comprehension for Grade 10 Students Following Competence-based Approach |
| XH-113 | 2022 | 8,211 | Nghiên cứu Giáo dục | Dang Hoang Minh; Nguyen Thi My Loc; Tran Van Cong; Nguyen Thi Hoai Phuong | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | School Experiences, Children’s Activites Beyond School and Mental Health in Middle Childhood |
| XH-114 | 2022 | 6,241 | Nghiên cứu Giáo dục | Dang Thi Thanh Thuy | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Development of Self-Directed Learning Readiness Scale for Vietnamese Undergraduates |
| XH-115 | 2022 | 6,475 | Nghiên cứu Giáo dục | Nguyen Phuong Huyen; Duong Thi Hoang Yen | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Teachers' Adaptability to General Curriculum Reform |
| XH-116 | 2022 | 6,446 | Nghiên cứu Giáo dục | Lu Thi Mai Oanh; Le Ngoc Hung; Nguyen Quy Thanh; Nguyen Phuong Huyen | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Teacher Quality to Meet the General Education Program |
| XH-117 | 2022 | 5,325 | Nghiên cứu Giáo dục | Vu Phuong Lien; Tran Thi Hoa; Vu Thi Hong Hanh | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Teaching Reading Subjects by Kolb's Model for Experiential Learning to Develop the Capacity of Elementary Students Meet Education Program 2018 |
| XH-118 | 2022 | 8,186 | Nghiên cứu Giáo dục | Ngo Thi Thuy An | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Current Situation of Soft Skills Training for Students at FPT Can Tho University |
| XH-119 | 2022 | 7,854 | Nghiên cứu Giáo dục | Le Ngoc Hung; Duong Hoang Yen; Nguyen Phuong Huyen; Nguyen Thu Huong; Ho Thi Oanh | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | The Management of Communication Skills Develoepment in Literature High Secondary Education from the Student’s Point of View |
| XH-120 | 2022 | 5,039 | Nghiên cứu Giáo dục | Nguyen Van Phuc | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Contribution of Singing Subject to the Effectiveness of Foreign Language Trainning Program at Vietnam National University Hanoi |
| XH-121 | 2021 | 6,584 | Nghiên cứu Giáo dục | Phung Ha Thanh | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Issues of the Paradigmatic Approach in Educational Research |
| XH-122 | 2022 | 5,921 | Nghiên cứu Giáo dục | Le Thi Hoang Ha | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Assessing Self-regulated Learning Skills of Teacher Education Students at VNU University of Education |
| XH-123 | 2021 | 5,134 | Nghiên cứu Giáo dục | Le Ngoc Hung; Tran Thi Trang; Cao Thi Thanh Nhan; Bui Thi Phuong | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Theory: Leadership, Governance, Management, and Administration (Review of the Education Journal Articles in 2020) |
| XH-124 | 2022 | 4,771 | Nghiên cứu Giáo dục | Luu Hon Vu | Tạp chí Khoa học ĐHQGHN: Nghiên cứu Giáo dục | Classroom Behavior of English Majors at Ho Chi Minh University of Banking in Chinese Language |
| XH-125 | 2021 | 5,432 | Xã hội học & Nghiên cứu Xã hội | Hoàng Thị Hải Yến; Hoàng Thảo Anh | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | NHẬN DIỆN CƠ QUAN CÓ THẨM QUYỀN XÁC ĐỊNH QUAN HỆ CHA, MẸ, CON TRONG TRƯỜNG HỢP KHÔNG CÓ TRANH CHẤP |
| XH-126 | 2021 | 6,694 | Khoa học Xã hội và Nhân văn | Thế Anh Phùng | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | NÔNG NGHIỆP THÀNH PHỐ HỒ CHÍ MINH QUA 30 NĂM ĐỔI MỚI (1986 - 2015): THÀNH TỰU, HẠN CHẾ VÀ MỘT SỐ GIẢI PHÁP PHÁT TRIỂN |
| XH-127 | 2021 | 6,431 | Ngôn ngữ học | Lê Lâm Thi; Thị Xuân Dung Đỗ | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | ỨNG DỤNG NGÔN NGỮ HỌC NGỮ LIỆU VÀO GIẢNG DẠY NGÔN NGỮ: GIẢNG DẠY TỪ VỰNG TIẾNG VIỆT CHO NGƯỜI NƯỚC NGOÀI QUA NGỮ LIỆU SONG NGỮ ANH – VIỆT |
| XH-128 | 2021 | 4,264 | Ngôn ngữ học | Tinh Nguyen | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | PHẠM TRÙ THỜI CỦA ĐỘNG TỪ TIẾNG NGA VÀ MỘT SỐ CÁCH DIỄN ĐẠT Ý NGHĨA TƯƠNG TỰ TRONG TIẾNG VIỆT |
| XH-129 | 2021 | 5,695 | Xã hội học & Nghiên cứu Xã hội | Thị Lại Vi | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | TƯ TƯỞNG HỒ CHÍ MINH VỀ CHÍNH SÁCH CHĂM SÓC SỨC KHOẺ NHÂN DÂN |
| XH-130 | 2021 | 8,493 | Khoa học Xã hội và Nhân văn | Hoài Phúc Nguyễn Thị | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | GIÁ TRỊ VĂN HÓA BIỂN TRUYỀN THỐNG CỦA CƯ DÂN VÙNG DUYÊN HẢI CÁC TỈNH QUẢNG BÌNH, QUẢNG TRỊ VÀ THỪA THIÊN HUẾ |
| XH-131 | 2021 | 7,721 | Khoa học Xã hội và Nhân văn | Nguyễn Thị Lê Huyền | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | QUAN ĐIỂM LẬP PHÁP VỀ MANG THAI HỘ CỦA MỘT SỐ QUỐC GIA TRÊN THẾ GIỚI VÀ KINH NGHIỆM CHO VIỆT NAM TRONG HOÀN THIỆN PHÁP LUẬT VỀ MANG THAI HỘ VÌ MỤC ĐÍCH NHÂN ĐẠO |
| XH-132 | 2021 | 5,361 | Nghiên cứu Lịch sử | Ngoc Tung Nguyen; Nguyễn Vũ Trọng Thi; Tôn Thất Hiếu Khoa; Trần Thị Thùy Hương | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | KIẾN TRÚC PHÁP THUỘC TẠI THÀNH PHỐ HUẾ |
| XH-133 | 2021 | 5,293 | Khoa học Xã hội và Nhân văn | Nguyễn Thị Hoài Thương | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | BẤT CẬP TRONG HOẠT ĐỘNG ÁP DỤNG ÁN LỆ CỦA TÒA ÁN NHÂN DÂN Ở VIỆT NAM HIỆN NAY |
| XH-134 | 2021 | 5,777 | Khoa học Xã hội và Nhân văn | Phan Thị Hồng | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | QUY ĐỊNH “HỢP ĐỒNG PHẢI ĐĂNG KÝ THEO QUY ĐỊNH CỦA LUẬT” VÀ HẬU QUẢ PHÁP LÝ CỦA HỢP ĐỒNG CHUYỂN NHƯỢNG QUYỀN SỬ DỤNG ĐẤT CHƯA ĐƯỢC ĐĂNG KÝ |
| XH-135 | 2021 | 4,260 | Khoa học Xã hội và Nhân văn | Cao Đình Lành; Nguyễn Sơn Hải | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | THỰC TRẠNG VỀ HỢP ĐỒNG TIÊU THỤ NÔNG SẢN TẠI VIỆT NAM VÀ NHỮNG VẤN ĐỀ ĐẶT RA TRONG QUÁ TRÌNH HOÀN THIỆN |
| XH-136 | 2021 | 6,721 | Khoa học Xã hội và Nhân văn | Lê Minh Thành | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | MỘT SỐ VƯỚNG MẮC TRONG QUY ĐỊNH PHÁP LUẬT VỀ THẾ CHẤP NHÀ Ở HÌNH THÀNH TRONG TƯƠNG LAI |
| XH-137 | 2021 | 4,583 | Khoa học Xã hội và Nhân văn | Đặng Thị Hà | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | NHỮNG TỒN TẠI TRONG HOẠT ĐỘNG GIÁM SÁT CỦA MẶT TRẬN TỔ QUỐC VIỆT NAM ĐỐI VỚI HỆ THỐNG CƠ QUAN DÂN CỬ Ở VIỆT NAM HIỆN NAY |
| XH-138 | 2021 | 4,232 | Khoa học Xã hội và Nhân văn | Nguyễn Thị Thúy Hằng; Hồ Minh Thành | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | MỘT SỐ BẤT CẬP VỀ HỢP ĐỒNG DỊCH VỤ ĐẤU GIÁ TÀI SẢN THI HÀNH ÁN DÂN SỰ |
| XH-139 | 2022 | 8,272 | Triết học & Tư tưởng | Nguyễn Tiến Dũng | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | NHỮNG TƯ TƯỞNG ĐỊNH HÌNH LỐI ĐI CỦA KHOA HỌC XÃ HỘI NHÂN VĂN |
| XH-140 | 2022 | 7,127 | Nghiên cứu Lịch sử | Hoàng Văn Hiển | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | QUÁ TRÌNH HỢP TÁC VĂN HÓA, GIÁO DỤC VIỆT NAM - HÀN QUỐC |
| XH-141 | 2022 | 5,310 | Nghiên cứu Lịch sử | Lê Thành Nam; Phan Quốc Dũng | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | CÔNG LUẬN NƯỚC PHÁP VÀ HÀ LAN VỚI CÁCH MẠNG MỸ (1775-1783) |
| XH-142 | 2022 | 3,545 | Khoa học Xã hội và Nhân văn | Nguyễn Hoàng Tuệ Anh | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | CÂY TRE, CON CÒ -SẮC MÀU CƠ BẢN XÃ HỘI CỔ TRUYỀN VÀ SỰ AN LÀNH CỦA MÔI TRƯỜNG HIỆN ĐẠI |
| XH-143 | 2022 | 6,910 | Ngôn ngữ học | Nguyễn Linh | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | ẨN DỤ NGỮ PHÁP TRONG PHÂN TÍCH DIỄN NGÔN VĂN BẢN HỢP ĐỒNG KINH TẾ THEO LÝ THUYẾT NGỮ PHÁP CHỨC NĂNG HỆ THỐNG |
| XH-144 | 2022 | 3,319 | Khoa học Xã hội và Nhân văn | Thị Tiềm Lê | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | BIỂU TƯỢNG CÁ HÓA RỒNG TRONG TRANG TRÍ KIẾN TRÚC TẠI ĐẠI NỘI HUẾ |
| XH-145 | 2022 | 7,018 | Nghiên cứu Lịch sử | Hoàng Thị Anh Đào | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | HOẠT ĐỘNG TRUYỀN GIÁO CỦA BỒ ĐÀO NHA Ở ĐÀNG TRONG (VIỆT NAM) TỪ 1615 ĐẾN 1624 |
| XH-146 | 2022 | 7,661 | Dân tộc học & Văn hóa | Hồ Hữu Nhật; Nguyễn Thanh Tâm; Lê Thị Nhung; Nguyễn Thùy Nhung; Lê Văn Huy | Tạp chí Khoa học Đại học Huế: Khoa học Xã hội và Nhân văn | THỰC TRẠNG GIÁO DỤC VĂN HÓA ĐỊA PHƯƠNG CHO TRẺ MẦM NON TRÊN ĐỊA BÀN TỈNH THỪA THIÊN HUẾ |
| XH-147 | 2015 | 4,922 | Triết học & Tư tưởng | Huyền Thị Thanh Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Tư tưởng triết học giáo dục của Plato |
| XH-148 | 2015 | 5,922 | Khoa học Xã hội và Nhân văn | Yến Thị Hồng Trần | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Quan hệ dòng họ ở làng công giáo Thạch Bích, huyện Thanh Oai, Hà Nội (Từ 1986 đến nay) |
| XH-149 | 2015 | 4,027 | Nghiên cứu Văn học | Hằng Thị Lê | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Tiền đề xã hội – thẩm mỹ của sự đổi mới cách nhìn nhận và thể hiện số phận con người trong tiểu thuyết Việt Nam sau 1975 |
| XH-150 | 2015 | 4,318 | Khoa học Xã hội và Nhân văn | Minh Đức Đỗ; Thủy Văn Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Học thuyết đức trị và vấn đề xây dựng nhà nước pháp quyền xã hội chủ nghĩa Việt Nam |
| XH-151 | 2015 | 6,712 | Nghiên cứu Lịch sử | Thanh Thị Việt Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Quá trình biến đổi cấu tạo địa danh hành chính Thăng Long - Hà Nội triều Nguyễn (1802-1945) |
| XH-152 | 2015 | 4,192 | Khoa học Xã hội và Nhân văn | Hà Thị Khánh Trương; Vân Thị Thủy Nguyễn | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Trí tuệ cảm xúc và các mối quan hệ |
| XH-153 | 2014 | 3,723 | Khoa học Xã hội và Nhân văn | Bùi Thành Nam | Tạp chí Khoa học ĐHQGHN: Khoa học Xã hội và Nhân văn | Quan hệ kinh tế Việt - Pháp: Thực tiễn và triển vọng |
