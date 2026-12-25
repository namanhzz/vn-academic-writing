# vn-academic-writing (v2)

Skill hợp nhất toàn diện về **nghệ thuật viết học thuật, nghị luận và chính sách tiếng Việt** cho Claude / các agent lập trình & viết lách.

Khác với v1 vốn tập trung ở cấp từ vựng và 4 nhóm văn bản hẹp, **v2 bao phủ trọn vẹn cả 8 tầng của Lý thuyết Viết (Writing Theory)** — từ kiến trúc vĩ mô, mở–kết bài, sơ đồ lập luận & cầu chứng minh (*Warrant*), kiến trúc đoạn văn (5 mô hình & 10 kiểu đoạn), mạch liên kết ngầm & tiến triển Đề–Thuyết (Cao Xuân Hạo), tổng hợp liên văn bản & nghệ thuật dệt số liệu 3 nhịp, siêu diễn ngôn & ma trận thanh ghi 8 thể loại, cú pháp & tiết tấu câu tiếng Việt, cho đến bộ chẩn đoán khử "giọng AI / giọng dịch" ở 4 cấp độ.

**Nguyên tắc nhận thức luận tuyệt đối:**
- **0% bịa đặt:** Mọi định chuẩn, tần suất và quy tắc đều được đo đạc và trích dẫn nguyên văn từ văn bản thật — không phỏng đoán, không bê nguyên công thức viết tiếng Anh.
- **100% Tiền-2023 (`year <= 2022`):** Chỉ thu thập các văn bản công bố trước khi văn bản sinh bởi LLM phổ biến; mọi nguồn đều được kiểm định năm xuất bản hai lớp và đối khớp 100% trích dẫn nguyên văn bằng công cụ tự động.
- **Chuẩn "Bài hay" + Tập đối chứng Văn dịch:** 1.037 văn bản gốc tiếng Việt tinh tuyển (~8,7+ triệu tiếng) được đối chứng trực tiếp với 25 chương báo cáo quốc tế dịch sang tiếng Việt (`TR`, 460 nghìn tiếng) để tách bạch dấu vân tay tiếng Việt bản ngữ khỏi văn dịch *translationese*.

## Quy mô Ngữ liệu Thực chứng Tiền-2023

| Thể loại | Số đơn vị | Giai đoạn | Tổng tiếng | Nguồn tiêu biểu |
|---|---:|---|---:|---|
| **1. Báo chí tri thức & Bình luận (`BC`)** | 152 | 2005–2022 | 372.657 | *Tia Sáng* (93), *Nghiên cứu Quốc tế* nguyên tác Việt (32), *TBKTSG* (27) |
| **2. Bài báo Kinh tế – Chính sách (`KT`)** | 160 | 2016–2022 | 956.327 | VNU-EAB, VNU-PaM, JED-NEU, JABES-UEH, JFM-UFM, HUE-ED, CTU-ECON |
| **3. Bài báo Luật học – Thể chế (`LH`)** | 133 | 2018–2022 | 802.106 | VNU Luật học, Tạp chí Luật học (HLU), Dân chủ & Pháp luật, Lý luận CT, KHCT |
| **4. Bài báo KHXH & Nhân văn (`XH`)** | 153 | 2006–2022 | 863.130 | VNU-SSH, HUE-SSH, VNU-ER, 6 tạp chí Viện Hàn lâm KHXH (VASS), ngonngu.net |
| **5. Sách chuyên khảo & Báo cáo dài (`SK`)** | 141 *(27 sách)* | 2009–2021 | 1.390.857 | Đặng Phong, Trần Ngọc Thêm, Cao Xuân Hạo, Viện Sử học, CIEM, VEPR, VCCI, NEU, VAAS |
| **6. Luận án Tiến sĩ toàn văn (`LA`)** | 191 *(50 LA)* | 2020–2022 | 3.695.525 | NEU (23), HNUE (19), HLU (6), TMU (1), ĐH Huế (1) — 4 khối ngành |
| **7. Văn bản Hành chính – Chính sách (`HC`, v1)** | 68 | 2010–2022 | *(v1)* | Tờ trình, Báo cáo, Đề án, Thẩm tra Quốc hội, Công văn, Nghị quyết (NĐ 30/2020) |
| **8. Thuyết minh Đề tài & Đề xuất (`DX`, v1)** | 39 | 2010–2022 | *(v1)* | Biểu mẫu TT 08/2017, TT 11/2016, NAFOSTED, thuyết minh các cấp & báo cáo tư vấn |
| **Tổng cộng Bản ngữ Tiền-2023** | **1.037** | **2005–2022** | **~8,7M+** | *(930 đơn vị v2 đo máy 8 tầng: 8.080.602 tiếng, 60.269 đoạn, 196.887 câu)* |
| *Đối chứng Văn dịch (`TR`)* | *25* | *2007–2022* | *460.132* | *9 báo cáo WB, UNDP, ACIAR dịch từ tiếng Anh (12.346 câu)* |

## Cấu trúc Repository

```
SKILL.md                                       ← Bộ định tuyến trung tâm & 10 quy luật xuyên suốt
references/
  craft/                                       ← 5 Sổ tay Kỹ thuật Viết 8 Tầng (dùng chung)
    01-kien-truc-va-lap-luan.md                ← Tầng 1–2: Kiến trúc bài, Mở–Kết, Toulmin, Phản biện
    02-kien-truc-doan-van.md                   ← Tầng 3: 5 mô hình đoạn, 10 kiểu đoạn, nhịp đoạn
    03-lien-ket-va-de-thuyet.md                ← Tầng 4: Liên kết ngầm 82–90%, Khung đề, Đề–Thuyết
    04-dan-chung-va-du-lieu.md                 ← Tầng 5: Tổng hợp 4 trục, Phê bình mềm, Dệt dữ liệu 3 nhịp
    05-sieu-dien-ngon-cu-phap-nhip-dieu.md     ← Tầng 6–7: Ma trận 8 thanh ghi, Dấu câu, Nhịp câu
  genres/                                      ← 8 Hướng dẫn Văn phong theo Thể loại
    bao-chi-tri-thuc.md
    bai-bao-kinh-te-chinh-sach.md
    bai-bao-luat-the-che.md
    bai-bao-khxh-nhan-van.md
    sach-chuyen-khao.md
    luan-an-tien-si.md
    de-xuat-de-tai.md
    van-ban-hanh-chinh.md
  corpus/                                      ← Ma trận đối chiếu + 8 hồ sơ corpus tiền-2023
    cross-stream-matrix.md
    *-corpus.md
  anti-ai-patterns.md                          ← Bộ chẩn đoán & khử giọng AI / văn dịch ở 4 cấp độ
  genre-template.md                            ← Khung 8 tầng cho thể loại mới
  add-new-genre.md                             ← Quy trình mở rộng thêm thể loại mới
```

## Cài đặt & Sử dụng

### Claude Code / Antigravity / Agent Skills
Clone thư mục này vào `~/.claude/skills/vn-academic-writing` (hoặc thư mục skills của dự án):

```bash
git clone https://github.com/namanhzz/vn-academic-writing.git ~/.claude/skills/vn-academic-writing
```

### Ví dụ Gọi Skill
- *"Viết bài bình luận chính sách ~1.500 chữ theo giọng Thời báo Kinh tế Sài Gòn về nút thắt tín dụng xanh, mở bằng nghịch lý số liệu và chốt có điều kiện hóa."*
- *"Nâng cấp chương Tổng quan nghiên cứu của luận án tiến sĩ Kinh tế này từ kiểu liệt kê từng tác giả sang tổng hợp theo trục lý thuyết–thực nghiệm và phê bình mềm."*
- *"Soát và viết lại đoạn thảo luận kết quả hồi quy này cho hết giọng AI/văn dịch: bỏ chuỗi `Bên cạnh đó/Ngoài ra`, khôi phục Khung đề tiếng Việt, dệt số liệu đủ 3 nhịp và sửa nhịp câu."*
- *"Viết bài bình luận góp ý dự thảo Luật theo chuẩn Tạp chí Luật học, có khu biệt khái niệm và đối chuẩn luật so sánh có điều kiện hóa."*

## Giấy phép & Ghi chú
Skill chỉ trích xuất và hệ thống hóa **quy luật ngôn ngữ, cấu trúc diễn ngôn và kỹ thuật viết** kèm các đoạn trích dẫn học thuật ngắn có ghi rõ nguồn gốc; toàn bộ bản quyền tác phẩm gốc thuộc về các tác giả, tạp chí và nhà xuất bản tương ứng.
