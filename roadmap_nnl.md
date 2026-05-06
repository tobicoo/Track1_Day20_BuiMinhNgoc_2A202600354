# Roadmap Now / Next / Later — Track1 Day 20

**Student:** Bùi Minh Ngọc — 2A202600354
**Sản phẩm:** Nền tảng OCR + AI số hóa hồ sơ giấy hành chính nhà nước Việt Nam
**Quy ước:** Không ngày tháng. Mỗi ô là *vấn đề*, không phải *tính năng*. Ngôn ngữ user-facing.

---

## NOW — Đang code (Quick Wins từ 2x2 + RICE score cao nhất)

> Pull from RICE: **F2 Search (35.6) + F1 OCR (26.7) + F3 Review UI (20.0)** — đây là 3 features có RICE score top + đều rơi vào quadrant Quick Win/Strategic Bet trong 2x2.

### Vấn đề 1
**Vấn đề:** Cán bộ văn thư UBND xã đang mất 30 phút đến nửa ngày để tra cứu 1 hồ sơ giấy khi công dân yêu cầu xác nhận — gây trễ TTHC, công dân phải quay lại nhiều lần, cán bộ chịu phàn nàn và áp lực kỷ luật.

**Đang code:** Giao diện tra cứu nhanh trên kho hồ sơ đã số hóa — gõ tên hoặc số CCCD ra hồ sơ gốc trong vài giây, kèm bản scan để cán bộ đối chiếu mắt.

### Vấn đề 2
**Vấn đề:** Nguồn lực số hóa quá mỏng (1-2 cán bộ kiêm nhiệm) so với deadline pháp lý (Thông tư 05/2025) — nếu nhập tay từng hồ sơ, 35.000 hồ sơ/xã sẽ mất 3 năm. Cán bộ làm thêm giờ mà vẫn không kịp.

**Đang code:** Pipeline AI tự động đọc giấy khai sinh/kết hôn scan và trích xuất sẵn các trường họ tên, ngày sinh, số đăng ký — cán bộ chỉ cần xác nhận thay vì gõ lại từ đầu.

### Vấn đề 3
**Vấn đề:** Cán bộ không tin kết quả AI tự động — sợ "AI đoán bậy" thì bị xử lý kỷ luật, nên có xu hướng nhập lại từ đầu cho an toàn, mất hết giá trị tự động hóa.

**Đang code:** Giao diện review-and-confirm hiển thị bản scan gốc bên cạnh kết quả AI, tô vàng các trường AI không chắc — cán bộ lướt mắt là biết chỗ nào cần sửa.

---

## NEXT — Sẽ làm khi NOW xong (Strategic Bets từ 2x2 + Fill-ins quan trọng)

> Pull from RICE: **F4 Dashboard (Fill-in)** + 3 vấn đề mở rộng pipeline & sales — củng cố moat sau khi pilot validate được core value.

### Vấn đề 4
**Vấn đề:** Lãnh đạo huyện/xã không biết tiến độ số hóa của từng đơn vị — phải đợi báo cáo Excel hàng tuần, không phản ứng kịp khi có xã chậm tiến độ Đề án 06.

**Sẽ làm:** Dashboard real-time hiển thị % hồ sơ đã số hóa theo xã/loại hồ sơ, có drill-down để xem cán bộ nào năng suất, hồ sơ nào bị tắc — buying trigger để lãnh đạo huyện ký mở rộng pilot.

### Vấn đề 5
**Vấn đề:** Tài liệu hộ tịch trước năm 2000 chủ yếu viết tay, mực nhòe, giấy ố — pipeline OCR hiện tại chỉ chạy tốt trên tài liệu in sau 2010, còn 30-40% kho hồ sơ chưa giải quyết được.

**Sẽ làm:** Pipeline phụ chuyên xử lý chữ viết tay (handwriting recognition) — accept accuracy thấp hơn (~75%) nhưng cán bộ ưu tiên review kỹ, vì các hồ sơ này có volume thấp hơn.

### Vấn đề 6
**Vấn đề:** Hệ thống đang đứng độc lập — cán bộ phải log vào 2 phần mềm (hệ thống số hóa + phần mềm một cửa VNPT iGate/Viettel) gây UX khó chịu, dễ quên đồng bộ.

**Sẽ làm:** Tích hợp API với phần mềm một cửa qua chuẩn dữ liệu LGSP — cán bộ tra cứu trên iGate là đã thấy hồ sơ số hóa của chúng tôi.

### Vấn đề 7
**Vấn đề:** Pilot 2 xã chứng minh được ROI nhưng chưa có proof point để lãnh đạo tỉnh quyết định mở rộng toàn tỉnh — đang stuck ở regional sales cycle quá dài (6-12 tháng).

**Sẽ làm:** Bộ case study + báo cáo tác động chuẩn để gửi Sở Nội vụ tỉnh và Bộ TT&TT — tạo thành reference selling cho các tỉnh khác.

---

## LATER — Tầm nhìn lớn, có thể chưa technically khả thi (có thể bỏ)

> Pull from RICE: **F5 Đất đai (Non-starter ở stage hiện tại)** + cổng công dân — vision lớn nhưng phụ thuộc nhiều yếu tố ngoài tầm kiểm soát.

### Vấn đề 8
**Vấn đề:** Hồ sơ đất đai (sổ đỏ, hợp đồng chuyển nhượng) có giá trị pháp lý cao hơn nhiều so với hộ tịch — TAM gấp 3-5x nếu mở rộng được, nhưng layout phức tạp (bản vẽ, dấu đỏ, nhiều phiên bản mẫu).

**Có thể làm:** Mở rộng pipeline OCR sang loại hồ sơ đất đai — *có thể bỏ* nếu sau pilot tỉnh chúng tôi pivot vào niche hộ tịch và phát triển theo chiều sâu (ví dụ: cấp lại giấy tự động cho công dân qua app).

### Vấn đề 9
**Vấn đề:** Công dân vẫn phải đến UBND xã để xin xác nhận/cấp lại giấy — trong khi data đã có trong hệ thống. Mất nguyên buổi sáng cho 1 tờ giấy.

**Có thể làm:** Cổng tra cứu cho công dân (sau khi xác thực CCCD VNeID) tự lấy bản trích lục online, hoặc API cho ngân hàng/bảo hiểm xác minh — *có thể bỏ* nếu ngại policy bảo mật dữ liệu cá nhân và preference của ngành.

---

## Quy tắc tự kiểm tra (theo hướng dẫn Workshop 2)

| Quy tắc trong hướng dẫn | Status |
|---|---|
| KHÔNG ghi ngày tháng | Pass — đã bỏ "1-3 tháng / 3-6 tháng / 6-18 tháng" |
| Mỗi ô viết là **vấn đề** cần giải, không phải tính năng | Pass — tất cả 9 ô đều bắt đầu bằng **Vấn đề** (pain), giải pháp chỉ là phụ ở dưới |
| NOW: 1-3 vấn đề | Pass — 3 vấn đề (focused, đúng sweet spot) |
| NEXT: 2-4 vấn đề | Pass — 4 vấn đề (chạm trần, có thể cắt bớt nếu cần focus) |
| LATER: 1-2 vấn đề lớn | Pass — 2 vấn đề lớn |
| Pull from RICE 2x2 | Pass — NOW=Quick Wins+top RICE, NEXT=Strategic Bets+Fill-ins, LATER=Non-starters+vision |
| Ngôn ngữ business, không tech jargon | Pass — không có "PaddleOCR", "GPT-4o-mini", "Elasticsearch" trong roadmap |
| Non-technical đọc được (Phó Chủ tịch UBND xã) | Pass — đã viết theo nỗi đau của cán bộ và lãnh đạo |

---

**Output Workshop 2 hoàn tất:** Roadmap Now/Next/Later 1 trang — tài liệu duy nhất nên gửi VC khi họ hỏi "Roadmap thế nào?"
