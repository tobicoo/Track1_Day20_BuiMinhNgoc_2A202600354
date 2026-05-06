# RICE Matrix — Track1 Day 20

**Student:** Bùi Minh Ngọc — 2A202600354
**Sản phẩm:** Nền tảng OCR + AI số hóa hồ sơ giấy hành chính nhà nước Việt Nam
**Pull-from:** PRD Day 17 — In-Scope #1, #2, #3 + 2 features mở rộng từ Out-of-Scope

---

## 1. Bảng RICE — 5 features

| # | Feature | R (user/quý) | I | C | E (person-month) | Score |
|---|---|---:|---:|---:|---:|---:|
| F1 | **OCR + Metadata Extraction** (in-scope #1) — pipeline PaddleOCR + GPT-4o-mini cho giấy khai sinh/kết hôn | 80 | 3.0 | 0.5 | 4.5 | **26.7** |
| F2 | **Full-text Search UI** (in-scope #2) — search hồ sơ đã số hóa, hiển thị scan + metadata | 80 | 2.0 | 0.5 | 2.25 | **35.6** |
| F3 | **Human-in-the-loop Review UI** (in-scope #3) — form review, highlight confidence thấp, preview scan | 60 | 2.0 | 0.5 | 3.0 | **20.0** |
| F4 | **Dashboard tiến độ số hóa** (out-of-scope, lãnh đạo huyện/tỉnh muốn) — biểu đồ % hoàn thành theo xã | 40 | 0.5 | 0.8 | 1.5 | **10.7** |
| F5 | **Mở rộng đa loại hồ sơ — đất đai (sổ đỏ)** (out-of-scope, team muốn làm) — fine-tune OCR cho format mới | 30 | 3.0 | 0.5 | 9.0 | **5.0** |

### Đơn vị & quy ước

- **Reach:** số cán bộ văn thư-lưu trữ chạm tính năng/quý. Pilot scope: 2 UBND xã + 1 huyện ≈ 80 cán bộ. Đã discount 50% so với optimistic estimate (160 → 80).
- **Impact:** 0.25 / 0.5 / 1 / 2 / 3.
- **Confidence:** chưa có data thực tế = 50% MAX. F4 có confidence 80% vì ngôn ngữ "dashboard tiến độ" đã được lãnh đạo huyện đề cập trực tiếp trong workshop.
- **Effort:** person-month, đã multiply 1.5x estimate ban đầu (cộng QA, integration, on-premise deployment testing).

### Reasoning từng feature

**F1 — OCR + Metadata Extraction**
- Reach 80: tất cả cán bộ pilot đều đụng tính năng này (đây là core).
- Impact 3.0 (massive): đây là tính năng duy nhất biến giấy thành data, không có F1 thì không có sản phẩm.
- Confidence 50%: PRD đã ghi rõ riskiest assumption — accuracy >90% trên tài liệu cũ chưa benchmark thực tế. Chưa có pilot data.
- Effort 4.5: 3 PM ban đầu × 1.5 (PaddleOCR fine-tune + GPT-4o-mini integration + on-premise deployment + validation rules chống hallucination).

**F2 — Full-text Search UI**
- Reach 80: 100% cán bộ pilot dùng search (đây là Aha Moment trong PMF Scorecard Day 17).
- Impact 2.0 (high): search giảm thời gian tra cứu từ 30 phút xuống dưới 30 giây — tác động trực tiếp đến TTHC công dân, nhưng cần F1 đã có data để search.
- Confidence 50%: có baseline 30 phút từ báo cáo Đề án 06 nhưng chưa shadow thực tế UBND xã.
- Effort 2.25: 1.5 PM × 1.5 (Elasticsearch setup + UI tra cứu + filter theo loại hồ sơ).

**F3 — Human-in-the-loop Review UI**
- Reach 60: chỉ cán bộ làm số hóa batch (~75% tổng cán bộ pilot) — cán bộ một cửa chủ yếu chỉ search, không review.
- Impact 2.0 (high): trigger adoption, nhưng nếu OCR accuracy quá thấp thì review UI cũng không cứu được.
- Confidence 50%: chưa usability test — Day 17 ghi rõ riskiest assumption là cán bộ có chịu review hay không.
- Effort 3.0: 2 PM × 1.5 (form review + crop scan preview + correction logging cho retraining).

**F4 — Dashboard tiến độ số hóa**
- Reach 40: chỉ lãnh đạo huyện/xã + 1-2 cán bộ phụ trách báo cáo (không phải all cán bộ).
- Impact 0.5 (low): nice-to-have cho buyer (lãnh đạo), không trực tiếp giúp end-user (cán bộ văn thư).
- Confidence 80%: đã được lãnh đạo huyện đề cập là "muốn báo cáo Đề án 06" — đây là buying trigger.
- Effort 1.5: 1 PM × 1.5 (chart + export Excel + filter theo xã/loại hồ sơ).

**F5 — Mở rộng đa loại hồ sơ (đất đai)**
- Reach 30: cán bộ địa chính, không phải văn thư hộ tịch (khác segment).
- Impact 3.0 (massive): TAM gấp 3-5x nếu mở được sang đất đai (giá trị hồ sơ cao hơn).
- Confidence 50%: format sổ đỏ phức tạp hơn nhiều (bản vẽ, dấu đỏ, nhiều version mẫu).
- Effort 9.0: 6 PM × 1.5 (fine-tune OCR layout mới + xử lý bản vẽ + redesign extraction schema + pilot mới với segment khác).

---

## 2. 2x2 Value-Effort Matrix

```
                           EFFORT
                  Low (≤3)              High (>3)
              +---------------------+---------------------+
              | QUICK WINS          | STRATEGIC BETS      |
              |                     |                     |
       High   | F2 — Full-text      | F1 — OCR + Metadata |
       (≥2.0) |      Search UI      |      Extraction     |
              |  (Score 35.6)       |  (Score 26.7)       |
              |                     |                     |
              | F3 — Review UI      |                     |
              |  (Score 20.0)       |                     |
   VALUE      |                     |                     |
   (Impact)   +---------------------+---------------------+
              | FILL-INS            | NON-STARTERS        |
              |                     |                     |
       Low    | F4 — Dashboard      | F5 — Đất đai expand |
       (<2.0) |      tiến độ        |      (Score 5.0)    |
              |  (Score 10.7)       |                     |
              |                     |                     |
              +---------------------+---------------------+
```

### Phân loại & Quyết định

| Quadrant | Feature | Quyết định |
|---|---|---|
| Quick Win | F2 — Full-text Search UI | **Làm trước** — score cao nhất, lấy đà adoption nhanh, demo VC ngay được |
| Strategic Bet | F1 — OCR + Metadata Extraction | **Đầu tư dài hạn** — đây là moat (OCR fine-tune cho document VN), nhưng phụ thuộc Plan B GPT-4o-mini |
| Quick Win | F3 — Human-in-the-loop Review UI | **Làm song song với F1** — cần để cán bộ tin và adopt F1 |
| Fill-in | F4 — Dashboard tiến độ | **Làm sau khi NOW xong** — buying trigger cho lãnh đạo, không phải core value |
| Non-starter | F5 — Mở rộng đất đai | **Bỏ thẳng** — score 5.0, effort 9 PM, segment khác. Để Series A tính sau |

---

## 3. Đọc kết quả & Bài học

**Top 2 ưu tiên RICE:** F2 (35.6) và F1 (26.7) — đây là cặp "Search + OCR" tạo nên core product.

**Insight quan trọng:**

- F1 score thấp hơn F2 *dù Impact cao hơn* — vì Effort 4.5 PM. Đây là điển hình của Strategic Bet: làm chậm hơn nhưng build moat.
- F5 (Đất đai) có Impact 3.0 nhưng score chỉ 5.0 — *tính năng cool không nhất thiết là tính năng đáng làm trước*. Effort 9 PM + Confidence 50% = quá rủi ro cho seed stage.
- F4 (Dashboard) Confidence 80% (cao nhất) — nhưng Impact thấp. Đây là feature *làm để bán*, không phải *làm để dùng*. Nếu skip F4, có thể mất lãnh đạo huyện không buy.

**Honest disclosure (high-confidence trap):**

- 4/5 features Confidence 50% — chưa từng test với real user. Pre-pilot stage = phải honest, không inflate.
- Nếu sau pilot 8 tuần có data thực tế, F1 và F2 sẽ jump lên 80% — score sẽ tăng 1.6x.

**Bài học rút ra cho roadmap:**

1. **NOW** = F2 + F3 (Quick Wins, lấy adoption nhanh) + F1 (Strategic Bet, làm song song vì là core).
2. **NEXT** = F4 (Fill-in, làm khi có lãnh đạo huyện ký pilot tiếp).
3. **LATER** = F5 (Non-starter ở seed, có thể bỏ hoàn toàn nếu pivot sang B2B fintech sau).
