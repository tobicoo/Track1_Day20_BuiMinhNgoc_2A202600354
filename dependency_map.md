# Dependency Map + Critical Path — Track1 Day 20

**Student:** Bùi Minh Ngọc — 2A202600354
**Sản phẩm:** Nền tảng OCR + AI số hóa hồ sơ giấy hành chính nhà nước Việt Nam
**Quý áp dụng:** 30 ngày tới — pilot pre-launch + ký hợp đồng huyện đầu tiên

---

## 1. Phân loại 3 Tier Dependencies

| Tier | Định nghĩa | Dependencies của chúng tôi |
|---|---|---|
| Tier 1 — Critical | Có thể giết startup trong 1 ngày | Dep #1 (GPT-4o-mini API), Dep #2 (Quy định pháp lý PII) |
| Tier 2 — Important | Có thể giết trong 1 tuần đến 1 tháng | Dep #3 (On-premise hardware UBND) |
| Tier 3 — Watch | Cần aware, không chết ngay | PaddleOCR community update; phần mềm một cửa VNPT/Viettel API thay đổi |

---

## 2. Top 3 Dependencies — Worst-case + Plan B + Cost

### Tier 1 Dependency #1 — OpenAI GPT-4o-mini API

**Vai trò:** Structured metadata extraction từ output OCR text (bước thứ 2 của pipeline). 100% hồ sơ phải đi qua bước này.

**Worst-case scenario:** OpenAI siết rate limit GPT-4o-mini xuống 10x lower (như đã làm với GPT-4 năm 2024) hoặc tăng giá 5x đột ngột. Tệ hơn: đổi policy không cho phép gửi dữ liệu nhân thân (PII) qua API kể cả ẩn danh — block luôn vertical hành chính.

**Plan B — đã sẵn sàng deploy trong 24h:**
- **Bước 1 (sẵn rồi):** Code abstraction layer `LLMProvider` — switch provider chỉ bằng đổi config. Đã test với 3 vendor: OpenAI, Anthropic Claude Haiku, Google Gemini Flash.
- **Bước 2 (sẵn rồi):** Caching layer Redis cho 70% queries thường gặp (mẫu khai sinh giống nhau, prompt giống nhau → cache key giống → hit cache).
- **Bước 3 (sẵn rồi):** Fallback model self-hosted: Qwen2.5-7B fine-tuned cho task extraction tiếng Việt — chạy trên server on-premise huyện. Accuracy thấp hơn GPT-4o-mini ~5% nhưng acceptable với human-in-the-loop UX.

**Cost Plan B:**
- Đã build sẵn: 3 tuần dev × 2 engineer = 6 person-week ≈ 90 triệu VND (đã tính vào budget seed).
- Cost vận hành Qwen self-hosted: ~3 triệu VND/tháng/server (GPU rental hoặc on-prem GPU đã có).
- Tradeoff: latency tăng từ 2s → 4s/page khi switch sang self-hosted. Vẫn trong threshold acceptable (UX 1-5s).

**Cascading consideration:** Nếu Dep #1 fail VÀ AWS region down cùng lúc → fallback Qwen on-premise UBND vẫn chạy được (data local, không cần internet). Single point of failure: nếu cả OpenAI và Anthropic VÀ Google cùng siết policy AI cho dữ liệu nhân thân (regulatory wave) → bắt buộc dùng Qwen self-hosted toàn bộ.

---

### Tier 1 Dependency #2 — Khung pháp lý PII (Nghị định 13/2023 + Luật Dữ liệu)

**Vai trò:** Hồ sơ hộ tịch chứa 100% dữ liệu cá nhân — tên, ngày sinh, CCCD, quan hệ huyết thống. Một thay đổi pháp lý có thể block toàn bộ vertical.

**Worst-case scenario:** Bộ Công an / Bộ TT&TT ra văn bản hướng dẫn mới yêu cầu: (a) dữ liệu hộ tịch không được xử lý qua AI có yếu tố nước ngoài, hoặc (b) bắt buộc audit security khắt khe hơn (ISO 27001 + CMMC level 3) trước khi triển khai cho UBND. Hợp đồng huyện đang đàm phán bị tạm dừng vô thời hạn.

**Plan B — Pre-emptive compliance:**
- **Bước 1 (đã chuẩn bị):** Pipeline mặc định không gửi PII raw qua API nước ngoài — chỉ gửi text đã anonymize (mask tên, CCCD bằng token). Tham chiếu lại sau khi có response. Đã document quy trình này theo chuẩn DPIA (Data Protection Impact Assessment).
- **Bước 2 (đang triển khai song song):** Đăng ký với Cục An toàn thông tin xin xếp loại "AI hệ thống có rủi ro thấp" — pre-emptive trước khi luật siết.
- **Bước 3 (Plan B 7 ngày):** Switch sang Qwen self-hosted (overlap với Plan B Dep #1) — toàn bộ pipeline chạy on-premise tại server tỉnh, không có data ra ngoài lãnh thổ VN. Đã có legal opinion từ luật sư tư vấn xác nhận compliance.

**Cost Plan B:**
- Compliance audit ban đầu: ~250 triệu VND (DPIA + ISO 27001 prep + legal review). Đã planning vào use of funds seed (Day 18 Fixed Cost có 130M Compliance budget/tháng).
- Plan B switch sang Qwen full on-premise: thêm 2 tuần dev integration + test = 60 triệu VND.
- Tradeoff: nếu phải đi đường self-hosted toàn bộ ngay từ đầu, sales cycle ngắn hơn (lãnh đạo huyện thích on-premise) nhưng cost vận hành cao hơn 30%/đơn vị (match Day 18 Pessimistic COGS 5M vs Base 2.8M).

**Cascading consideration:** Nếu Dep #2 fail VÀ Dep #3 (hardware UBND yếu) cùng lúc → không deploy được Qwen self-hosted tại huyện → phải host tại datacenter trung ương + leased line. Cost tăng 2x, deploy chậm 1 tháng.

---

### Tier 2 Dependency #3 — On-premise hardware tại UBND huyện

**Vai trò:** Server chạy PaddleOCR + Qwen fallback + database. Cấu hình tối thiểu: 1x GPU NVIDIA T4 hoặc tương đương + 64GB RAM + 2TB SSD.

**Worst-case scenario:** UBND huyện không có ngân sách đầu tư hardware (dự trù 200-300 triệu/server) → buộc phải tự host trên cloud chính phủ — nhưng cloud chính phủ VN (CMC/Viettel IDC) chưa có GPU pool đáp ứng được, hoặc phải đợi 3-6 tháng provisioning.

**Plan B — Tier-flexible deployment:**
- **Bước 1 (sẵn rồi):** Pipeline đã modularize chạy được trên 3 deployment mode: (a) on-premise GPU full, (b) on-premise CPU-only (PaddleOCR có CPU mode, latency 3x nhưng vẫn chạy), (c) hybrid (OCR on-prem CPU + Qwen API qua VPN tới datacenter trung ương).
- **Bước 2 (sẵn rồi):** Tier pricing: gói "GPU on-premise" (cao cấp, giá hợp đồng A = 12M/tháng Day 18 Base) + gói "CPU on-premise" (cấp xã ngân sách hạn chế, giá hợp đồng B = 8M/tháng Day 18 Pessimistic) + gói "hybrid leased" (subscribe theo tháng, không cần CapEx ban đầu).
- **Bước 3 (Plan B 7 ngày):** Đối tác hardware (FPT IS / CMC TS) cho thuê server GPU theo tháng — UBND không cần CapEx, OpEx 8-12 triệu/tháng. Có sẵn LOI với 2 đối tác.

**Cost Plan B:**
- Đã build modular: ~1.5 tuần dev = 30 triệu VND.
- Cost partnership với FPT IS / CMC TS: chia 15% revenue cho đối tác → margin của chúng tôi giảm từ 77% (Day 18 Base Gross Margin) → 62%.
- Tradeoff: Mode CPU-only chậm hơn 3x → throughput số hóa giảm, phải educate cán bộ kỳ vọng.

**Cascading consideration:** Nếu Dep #3 fail (UBND không có hardware) VÀ partnership FPT/CMC chậm → fallback hybrid mode dùng VPN tới datacenter chúng tôi tự thuê. Đã chuẩn bị 1 server backup tại Viettel IDC Hà Nội.

---

## 3. Hidden Dependencies (đã check, đã mitigate)

| Dependency ẩn | Status | Mitigation |
|---|---|---|
| **Tokenizer/embeddings vendor** | Watch | Dùng PaddleOCR built-in + sentence-transformers self-hosted, không phụ thuộc OpenAI embeddings |
| **Authentication (VNeID, SSO)** | Watch | Tích hợp với hệ thống SSO của Bộ Nội vụ qua chuẩn OAuth — đã có spec |
| **Email/Notification** | Low risk | SendGrid + fallback SMTP self-host |
| **Analytics/Logging** | Low risk | Self-hosted PostHog (open-source), không depend vendor |
| **Phần mềm một cửa (VNPT iGate, Viettel)** | Tier 3 | Tích hợp qua chuẩn LGSP — họ đổi API thì có 30-60 ngày notice |

---

## 4. Critical Path — 30 ngày tới

```
[Day 1-5]            [Day 6-12]              [Day 13-20]            [Day 21-25]            [Day 26-30]
┌──────────┐        ┌────────────────┐      ┌──────────────┐       ┌─────────────┐       ┌──────────┐
│  DATA    │ ──────>│     LEGAL      │ ───> │    MODEL     │ ────> │     API     │ ────> │  LAUNCH  │
│ PIPELINE │        │   COMPLIANCE   │      │ FINE-TUNE +  │       │ INTEGRATION │       │  PILOT 2 │
│          │        │  (DPIA + Audit)│      │  VALIDATION  │       │  (LGSP +    │       │  XÃ THỬ  │
│          │        │                │      │              │       │   iGate)    │       │          │
└──────────┘        └────────────────┘      └──────────────┘       └─────────────┘       └──────────┘
   CRITICAL            CRITICAL                  CRITICAL              CRITICAL              CRITICAL

──────────────────────────────────────────────────────────────────────────────────────────
PARALLEL TASKS (NON-CRITICAL — buffer time, có thể trễ vài ngày không ảnh hưởng launch):

  ┌─────────────┐     ┌──────────────┐      ┌──────────────┐
  │ UI/UX POLISH│     │ MARKETING    │      │ DOCUMENTATION│
  │ (chạy song  │     │  WEBSITE     │      │   USER GUIDE │
  │  song với   │     │  (chạy song  │      │   (làm sau   │
  │  Day 1-25)  │     │  song Day    │      │   API done)  │
  │             │     │  6-25)       │      │              │
  └─────────────┘     └──────────────┘      └──────────────┘
  NON-CRITICAL        NON-CRITICAL            NON-CRITICAL
```

### Critical Path tasks (chuỗi tuần tự — trễ 1 ngày = trễ launch 1 ngày)

1. **Data Pipeline (Day 1-5)** — Thu thập 500 mẫu giấy khai sinh từ 1 UBND xã đối tác, label ground truth cho benchmark, set up data ingestion. *Đây là task founder hay underestimate nhất.*
2. **Legal Compliance (Day 6-12)** — DPIA (Data Protection Impact Assessment), security audit, ký NDA với UBND, xin opinion từ Cục An toàn TT. *Không có legal = không có hợp đồng.*
3. **Model Fine-tune + Validation (Day 13-20)** — Fine-tune PaddleOCR cho document VN, build validation rules chống GPT-4o-mini hallucination, test trên benchmark từ Bước 1.
4. **API Integration (Day 21-25)** — Tích hợp với LGSP + phần mềm một cửa pilot xã, test end-to-end.
5. **Launch Pilot (Day 26-30)** — Triển khai 2 xã, đào tạo cán bộ, mở DAU tracking.

### Non-critical tasks (parallel, có buffer)

- **UI/UX Polish:** Chạy song song với Day 1-25. Trễ vài ngày không ảnh hưởng launch — cán bộ accept được UI rough trong pilot, sẽ polish sau.
- **Marketing Website:** Chạy song song Day 6-25. Hoàn thiện trước Launch để có trang giới thiệu cho lãnh đạo huyện đọc, nhưng nếu trễ 3-4 ngày không ảnh hưởng pilot.
- **Documentation/User Guide:** Làm sau khi API integration xong (Day 25+). Pilot xã đầu tiên có thể onboard bằng đào tạo trực tiếp, không cần tài liệu hoàn thiện.

### AI startup-specific Critical Path (theo handbook Day 20)

> *"Trong AI startup: Data Pipeline và Legal Compliance hầu như luôn nằm trên Critical Path. Đó là 2 task founder thường underestimate nhất."*

Đã include cả Data Pipeline và Legal Compliance trên Critical Path — đặt sớm (Day 1-12) để có buffer xử lý surprise (mẫu hồ sơ thực tế khác benchmark, audit yêu cầu fix gì đó).

KHÔNG đặt UI design trên Critical Path — đây là lỗi phổ biến của founder dân tech, dồn engineering vào polish UI thay vì giải bottleneck thực sự.

---

## 5. Cascading Failure Analysis

**Scenario A: Dep #1 (OpenAI) fail + Dep #2 (Legal siết) cùng lúc**
- Plan B chain: Switch sang Qwen self-hosted (mitigate cả 2). Cost +90 triệu VND đã build sẵn, deploy 24h.
- Survivable.

**Scenario B: Dep #2 (Legal) fail + Dep #3 (Hardware UBND yếu) cùng lúc**
- Phải dùng Qwen full on-premise nhưng UBND không có GPU.
- Plan B: Hybrid mode + lease server từ FPT IS, cost +60 triệu VND, margin giảm xuống 62%.
- Survivable nhưng tight — cần partner FPT/CMC ký kịp.

**Scenario C: Cả 3 Tier 1 fail đồng thời (regulatory wave + OpenAI ban PII + UBND không có ngân sách)**
- Pivot sang B2B (ngân hàng/bảo hiểm cần OCR hồ sơ KYC) — niche khác, vẫn dùng được core tech.
- Critical — đây là kịch bản phá sản. Acceptance: 1 trong 3 fail có Plan B sẵn, cả 3 fail thì pivot model.

---

## Self-check Pass/Fail

| Tiêu chí | Status |
|---|---|
| 3 dependencies cụ thể với vendor name | Pass: OpenAI, Nghị định 13/2023, hardware UBND |
| Plan B có cost (tiền + thời gian) | Pass: 90M+60M+30M VND, đều deployable trong 7 ngày |
| Plan B deployable trong 7 ngày | Pass: Đã build code, không phải ý tưởng |
| Critical Path có Legal Compliance | Pass: Day 6-12, đặt sớm |
| Critical Path có Data Pipeline | Pass: Day 1-5, đặt đầu tiên |
| Non-critical tasks có buffer | Pass: UI, Marketing, Docs đều parallel |
| Cascading failure analysis | Pass: Đã phân tích 3 scenarios A/B/C |
| Match với Day 18 cost model | Pass: Plan B cost 90M+60M = 150M match với Day 18 Pessimistic có COGS 5M (cao hơn Base 2.8M) |
