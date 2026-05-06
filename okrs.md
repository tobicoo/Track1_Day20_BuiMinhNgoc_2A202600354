# OKRs Quý 1 sau Seed — Track1 Day 20

**Student:** Bùi Minh Ngọc — 2A202600354
**Sản phẩm:** Nền tảng OCR + AI số hóa hồ sơ giấy hành chính nhà nước Việt Nam
**Quý áp dụng:** 3 tháng đầu sau khi gọi vốn seed (6 tỷ VND)
**Pull-from:** Cột NOW của Roadmap (Workshop 2) + SOM Day 16 ($500K-1.5M / 12-24 tháng) + P&L Day 18 (Base: 10 đơn vị mới/tháng)

---

## Objective

> **Trở thành công cụ số hóa hồ sơ không thể thiếu của cán bộ văn thư UBND huyện/xã — biến deadline Thông tư 05/2025 và Đề án 06 từ áp lực kỷ luật thành chiến thắng.**

*Định tính, không có số. Truyền cảm hứng — đủ để founder đọc to mỗi sáng. Match với cột NOW (giải bài toán tra cứu chậm + số hóa thủ công + cán bộ không tin AI).*

---

## Key Results

### KR1 — Leading (User behavior, dự báo PMF)

> **90 cán bộ văn thư-lưu trữ tại 4 UBND huyện và 8 UBND xã chủ động sử dụng hệ thống ≥5 ngày/tuần liên tiếp trong tháng cuối quý.**

**Vì sao Leading:** Đo hành vi sử dụng lặp lại (sticky usage) — chỉ báo cho retention và PMF. Nếu cán bộ chỉ login 1-2 lần/tuần thì biết ngay có vấn đề về adoption trước khi MRR sụp.

**Cách đo:** Log Daily Active User (DAU) từ hệ thống, đếm cán bộ có ≥5 phiên/tuần × 4 tuần liên tiếp trong tháng 3.

**Aspirational:** 
- Baseline pilot Day 17: 2 xã = ~25 cán bộ active. 
- Mục tiêu 90 = 3.6x baseline. 
- Sweet spot 70% ≈ 63 cán bộ.
- Tương đương ~30 đơn vị active (match P&L Day 18 tháng 3: 30 active customers).

**Tránh trap:** KHÔNG đo "tổng số lần đăng nhập" hay "tổng trang đã OCR" — đó là vanity metric, có thể bị inflate bằng batch processing không ai review.

---

### KR2 — Lagging (Business outcome, đã monetize)

> **Doanh thu hợp đồng đã ký đạt 360 triệu VND, từ 4 huyện/xã đã ký, với LTV trung bình ≥100 triệu VND/đơn vị/năm — match SOM range $50-150K/đơn vị từ Day 16.**

**Vì sao Lagging:** Đo dòng tiền thực vào — confirm value đã được monetize. Trong B2G (Business-to-Government), hợp đồng đã ký (có dấu UBND, có mã ngân sách) là milestone tin được, không phải LOI/MOU.

**Cách đo:**
- Tổng giá trị hợp đồng đã ký (đã bao gồm VAT) trong quý.
- Đếm số đơn vị buyer (huyện/xã đã ký riêng).
- LTV = giá trị hợp đồng ÷ buyer × tỷ lệ tái ký năm 2 (giả định 90% theo benchmark B2G Day 18).

**Aspirational:** 
- Hiện tại: 0 hợp đồng đã ký (đang pilot miễn phí). 
- Mục tiêu 360M = 4 đơn vị × 90M trung bình (một số gói nhỏ 8M/tháng = 96M/năm, một số gói huyện 12M/tháng = 144M/năm).
- Sweet spot 70% ≈ 252M VND, 3 huyện ký.
- Match Day 18 P&L tháng 3: Revenue ~359M (từ 30 active customer, một số là pilot chuyển sang trả phí).

**Tránh trap:** KHÔNG đếm LOI/MOU — chỉ tính hợp đồng đã có dấu UBND và mã ngân sách. Không đếm pipeline opportunities.

---

### KR3 — Quality (Bảo vệ growth bền vững, chống vanity)

> **Tỷ lệ hồ sơ cần sửa lại sau khi cán bộ đã confirm ≤10% (đo bằng spot-check ngẫu nhiên 5% mẫu mỗi tuần) — VÀ NPS từ cán bộ end-user ≥40.**

**Vì sao Quality:** Đo *chất lượng* của output, không chỉ usage. Nếu cán bộ rubber-stamp confirm bừa để chạy nhanh KPI nội bộ → KR1 tăng nhưng correction rate sẽ vạch trần. Nếu adoption hỏng dần thì sẽ churn tỉnh trong năm 2 — KR3 chống được điều đó.

**Cách đo:**
- **Correction rate** = (hồ sơ phải sửa lại sau khi cán bộ đã confirm) ÷ (mẫu spot-check ngẫu nhiên 5%) — đo hàng tuần, gửi email lên dashboard founder.
- **NPS** qua khảo sát ngắn cuối tháng cho cán bộ active (Likert 0-10, NPS = % promoter - % detractor).

**Aspirational:** 
- Hiện tại pilot Day 17: ước tính ~15% correction rate (chưa tối ưu validation rules chống GPT-4o-mini hallucination). 
- Mục tiêu ≤10% = giảm 1/3. 
- NPS ngành GovTech VN trung bình ~20-25 — mục tiêu 40 là aspirational nhưng achievable nếu UX review-and-confirm tốt và pipeline PaddleOCR + Qwen self-host (Plan B Day 20) đủ stable.

**Tránh trap:** KHÔNG đo "model accuracy" hay "OCR character accuracy" — đó là tech metric. Cán bộ không quan tâm mô hình bao nhiêu phần trăm, họ quan tâm có sửa lại không và có bị xử lý kỷ luật vì AI đoán sai không.

---

## Self-check Pass/Fail

| Tiêu chí | Status | Phân tích |
|---|---|---|
| Objective truyền cảm hứng, không số | Pass | "Không thể thiếu", "biến áp lực thành chiến thắng" |
| Mỗi KR có số cụ thể | Pass | 90 cán bộ, 360M VND, ≤10%, NPS ≥40 |
| Đủ Leading + Lagging + Quality | Pass | KR1=Leading (DAU), KR2=Lagging (revenue), KR3=Quality (correction + NPS) |
| Aspirational ~70% sweet spot | Pass | Mọi KR đều 1.5-3.6x baseline, hoàn thành 100% = set lần sau cao hơn |
| Ngôn ngữ business, không tech jargon | Pass | Không có "model accuracy", "API latency", "PaddleOCR", "GPT-4o-mini" |
| 8-second VC test | Pass | Sequoia partner đọc 4 dòng đoán được: B2G AI tool cho cán bộ huyện/xã, mô hình hợp đồng/đơn vị, có moat về quality |
| Match SOM Day 16 + P&L Day 18 | Pass | KR2 target 360M/quý ≈ $14K/quý nằm trong SOM $500K-1.5M cho 12-24 tháng; KR1 90 cán bộ ≈ 30 đơn vị match P&L tháng 3 |

---

## Anti-patterns đã tránh

**Output-focused (BAD):** "Đạt OCR accuracy 95%" / "Ship 12 features trong quý" / "Code coverage 90%"
- Lý do tránh: Cán bộ KHÔNG quan tâm accuracy — họ quan tâm có tiết kiệm thời gian không, có tin được kết quả không.

**Vanity metric (BAD):** "Tổng số trang đã OCR đạt 1 triệu" / "Số lần đăng nhập 10.000 lượt"
- Lý do tránh: Đăng nhập không bằng thực sự dùng. Tổng trang OCR có thể bị inflate bởi batch processing không ai review.

**3 KR cùng loại (BAD):** "MRR 360M + LTV 100M + ARR 1.4 tỷ" (tất cả đều Lagging revenue)
- Lý do tránh: Mất tầm nhìn về user behavior và quality — sẽ không phát hiện được nếu adoption sụp ngầm.

**Quá an toàn (BAD):** "6 huyện active" (đã có sẵn 4 huyện pilot)
- Lý do tránh: OKR phải aspirational — nếu hoàn thành 100% thì set lần sau cao hơn, không phải khen.

---

## Reference

- **OKR Quy tắc 70%:** Hoàn thành 100% = set lần sau cao hơn, không phải khen. Sweet spot = 60-70%.
- **Pull from:** Roadmap NOW (tra cứu nhanh + auto extract + review UI) → 3 KR đo cả 3 vấn đề này gián tiếp qua DAU + revenue + quality.
- **Pull from Day 16:** SOM range $500K-1.5M cho 12-24 tháng → KR2 mục tiêu quý 1 = ~$14K conservative.
- **Pull from Day 18:** P&L Base tháng 3 có 30 active customers, Revenue 359M → KR2 mục tiêu 360M là achievable.
- **Outcome over Output:** Mỗi KR đo *giá trị user nhận được* (giảm thời gian, tăng năng suất, tin tưởng), không đo số features ship hay code lines.
