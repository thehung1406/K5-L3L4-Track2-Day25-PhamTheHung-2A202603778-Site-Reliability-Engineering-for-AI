# Báo cáo Day 25: SRE cho dịch vụ LLM

Họ tên: Phạm Thế Hùng · MSSV: 2A202603778 · Máy đo (CPU, số lõi, OS, Python): AMD Ryzen 5 5625U with Radeon Graphics, 12 lõi logic (6 lõi vật lý), Windows 11 (Windows-10-10.0.26300-SP0), Python 3.11.9

Mọi số liệu dẫn kèm đường dẫn tệp trong `results/`.

## Phần A: SLI, SLO và baseline

**A1.** SLI đã chọn và lý do tách TTFT/TPOT:
- **SLI khả dụng (Availability):** tỉ lệ request hoàn tất thành công (`status == 200`) trên tổng số request hợp lệ (`success_rate`), kèm `good_rate` (tỉ lệ request vừa trả `200` vừa có `ttft_ms <= 800`). Trong `submission/slo.json`, SLO giữ nguyên mức cam kết `availability >= 0.99` trên cửa sổ `window_days = 30` (`results/baseline.json`: `success_rate = 1.0`, `good_rate = 1.0`, `meets_slo = true`).
- **SLI độ trễ (Latency):** lấy `ttft_ms` phân vị p95 (`gen_ai.server.time_to_first_token`, đo từ lúc gateway nhận request đến token SSE đầu tiên, bao gồm cả thời gian chờ slot, retry và backoff; SLO `ttft_p95_ms <= 800`), và theo dõi tách biệt `tpot_ms` p50/p95 (`results/baseline.json`: TTFT p50 = `125.0 ms`, p95 = `172.0 ms`, p99 = `265.0 ms`; TPOT p50 = `8.55 ms`, p95 = `8.58 ms`).
- **Lý do không gộp TTFT và TPOT:** Với giao diện streaming, trải nghiệm người dùng phụ thuộc trực tiếp vào thời gian chờ chữ đầu tiên (TTFT), trong khi tốc độ chữ chạy tiếp (TPOT) quyết định tổng thời gian giữ decode slot (`total_ms`). Hai chỉ số đại diện cho hai nút thắt khác nhau: TTFT phản ánh thời gian prefill, xếp hàng chờ slot và chi phí retry/backoff; TPOT phản ánh tốc độ giải mã từng token. Nếu gộp thành một con số "total latency", một thay đổi làm TTFT vọt quá 800 ms nhưng giảm TPOT sẽ che khuất lỗi trải nghiệm thực tế và làm mất dấu nguyên nhân nghẽn.

**A2.** p95 TTFT tự tính và so với `results/baseline.json`:
- Tự đọc 137 dòng log từ `results/baseline.requests.jsonl` (cả 137 dòng có `status == 200`), sắp xếp tăng dần trường `ttft_ms` và tính phân vị theo công thức nearest-rank `sorted(ttft)[min(n - 1, int(0.95 * n))]` (phần tử thứ `int(0.95 * 137) = 130`): kết quả thu được là **`172.0 ms`** (cùng với `mean_ttft_ms = 129.0 ms`, `mean_tpot_ms = 8.41 ms`, `mean_total_ms = 389.71 ms`).
- Kết quả **khớp tuyệt đối** (`0.0 ms` sai lệch) với `ttft_ms.p95 = 172.0` trong `results/baseline.json`. Nếu dùng phương pháp nội suy tuyến tính thay cho nearest-rank thì giá trị có thể chênh vài mili-giây do đặc thù công thức `pct()` trong `vlab/gateway.py`.

**A3.** Error budget 30 ngày (phút, số request lỗi ở 300 req/phút):
- Với SLO `availability = 0.99` (`submission/slo.json`), tỉ lệ lỗi cho phép (error budget) là `1 - 0.99 = 0.01` (`1%`).
- **Theo thời gian:** 30 ngày có `30 × 24 × 60 = 43.200` phút ⇒ error budget = `43.200 × 0.01 = 432 phút` (~7,2 giờ downtime tương đương).
- **Theo số request ở 300 req/phút:** tổng lưu lượng 30 ngày là `300 × 43.200 = 12.960.000` request ⇒ error budget = `12.960.000 × 0.01 = 129.600` request lỗi.

## Phần B: Resilience dưới chaos

**B1.** Bảng trước/sau theo từng hook (định dạng `success_rate / p95 TTFT / amplification`):

| Thay đổi | errors: success / p95 / amp | outage: success / p95 / amp | ratelimit: success / p95 / amp |
|---|---|---|---|
| starter (`results/before/chaos.json`) | 0.7681 / 157.0 ms / 1.000 | 0.0000 / None / 1.000 | 0.8519 / 187.0 ms / 1.000 |
| `+ is_retryable + max_attempts=3` (`results/before/b1_retry/chaos.json`) | 0.9855 / 156.0 ms / 1.275 | 0.0000 / None / 3.000 | 0.8519 / 188.0 ms / 1.296 |
| `+ backoff_delay` full jitter, `retry-after` không trần (`results/before/b2_backoff_uncapped/chaos.json`) | 1.0000 / 218.0 ms / 1.290 | 0.0000 / None / 3.000 | 0.9136 / 2094.0 ms / 1.309 |
| `+ backoff_delay` trần `retry-after <= 0.5 s` (`results/before/b2_backoff_capped/chaos.json`) | 1.0000 / 218.0 ms / 1.290 | 0.0000 / None / 3.000 | 0.8889 / 1110.0 ms / 1.407 |
| `+ CircuitBreaker(5, 5.0 s)` (`results/before/b3_breaker/chaos.json`) | 1.0000 / 218.0 ms / 1.290 | 0.0000 / None / 0.174 | 0.8765 / 1094.0 ms / 1.370 |
| `+ fallback_model="fallback-small"` (`results/before/b4_fallback/chaos.json`) | 1.0000 / 203.0 ms / 1.290 | 1.0000 / 78.0 ms / 1.130 | 0.8765 / 1093.0 ms / 1.506 |
| Bản cuối cùng sau Part C (`results/chaos.json`) | **1.0000 / 203.0 ms / 1.290** | **1.0000 / 78.0 ms / 1.130** | **0.8889 / 1156.0 ms / 1.420** |

- Nhận xét cơ chế: Thêm retry cứu `errors` từ `0.7681` lên `0.9855` nhưng khiến `outage` khuếch đại tải lên `3.000x` vào model đã chết. Backoff + full jitter đưa `errors` lên `1.0000` (`p95 = 218.0 ms`). `CircuitBreaker` (ngắt sang `open` sau 5 lỗi liên tiếp, chờ `5.0 s` mới cho 1 probe qua `half_open`) hạ `outage.amplification` từ `3.000` xuống `0.174`. Cuối cùng, bật `fallback-small` chuyển ngay lưu lượng khi breaker mở, đưa `outage.success_rate` từ `0.0000` lên `1.0000` (`fallback_share = 1.0`, `p95 = 78.0 ms`, `amplification = 1.130`).

**B2.** Status được retry và lý do:
- `is_retryable(status)` chỉ retry các lỗi tạm thời phía provider/hạ tầng: `429` (rate limit tạm thời, chờ refill), `500`, `502`, `503`, `504` (lỗi server, bad gateway, quá tải hoặc timeout tạm thời).
- Không retry các mã lỗi `4xx` khác như `400` (payload sai cấu trúc), `401` (API key sai), `403` (thiếu quyền), `404` (sai endpoint/model). Retry `400` hay `401` chắc chắn thất bại lặp lại ở mọi lần thử, vô ích làm tăng `amplification`, tiêu hao kết nối/thread xử lý và kéo dài thời gian chờ trước khi client nhận lỗi thật.

**B3.** Đánh đổi `retry-after` với TTFT ở `ratelimit`:
- Khi ITPM bị cắt xuống `15.000 tokens/phút` (~`250 tokens/s`, tương đương ~`3,5 req/s` với ~`72 tokens/req`), provider trả `429` kèm `retry-after >= 1 s`.
- Nếu chờ đúng `retry-after` không trần (`results/before/b2_backoff_uncapped/chaos.json`), `success_rate` tăng từ `0.8519` lên `0.9136` (`amp = 1.309`), nhưng việc ngủ `>= 1 s` khiến **mọi request retry ngay lần đầu đều vượt SLO TTFT 800 ms**: `p95 TTFT` nhảy từ `188.0 ms` lên `2094.0 ms` và `good_rate` tụt xuống `0.8272`.
- Tôi chọn **tôn trọng `retry-after` nhưng giới hạn trần `min(max(0.0, retry_after_s), 0.5)`** để một lần retry đơn lẻ (`≤ 500 ms + ~125 ms TTFT`) vẫn có cơ hội đạt SLO `800 ms` và tránh treo slot thread quá lâu. Kết quả tức thời tại `results/before/b2_backoff_capped/chaos.json` giảm gần một nửa `p95 TTFT` xuống `1110.0 ms` với cùng `good_rate = 0.8272` (`success_rate = 0.8889`, `amp = 1.407`); ở bản cuối (`results/chaos.json`), `ratelimit` đạt `success_rate = 0.8889`, `good_rate = 0.8148`, `p95 TTFT = 1156.0 ms`, `amp = 1.420`, `fallback_share = 0.0278`. Khi tải bền vững (8 req/s) vượt quá công suất ITPM (~3,5 req/s), retry chỉ giúp làm mượt burst ngắn hạn chứ không thể giữ cả `success_rate` lẫn `TTFT <= 800 ms` cùng lúc.

## Phần C: Công bằng giữa tenant và load shedding

**C1.** Cách chọn `tenant_rate_per_s`, `tenant_burst`:
- Theo `vlab/provider.py` và thời gian phục vụ trung bình đo từ `results/baseline.requests.jsonl` (`mean_total_ms = 389.71 ms ≈ 0.3897 s`), provider `main-large` có `6` decode slot nên công suất bền vững là `6 / 0.3897 ≈ 15.40 req/s`.
- Chọn `tenant_rate_per_s = 10.0 req/s`: cao hơn tải bình thường của một tenant (`8 req/s` ở `baseline`/`chaos`) để không bóp nhầm lưu lượng hợp lệ; đồng thời trong `fairness` (`shop` gửi `5 req/s`, `noisy` spam `30 req/s`), tổng tải tối đa vào gateway chỉ còn `5 + 10 = 15.0 req/s`, vừa khớp giới hạn ~`15.40 req/s` của provider.
- Chọn `tenant_burst = 12`: đủ hấp thụ cụm burst ngắn của tiến trình Poisson ở `8 req/s` (thử nghiệm với `tenant_burst = 10` làm 2/137 request ở `baseline` dính `429` khiến `success_rate = 0.9854 < 0.99`; tăng lên `12` giữ `baseline` ở `1.0000`), nhưng đủ nhỏ để `noisy` không dồn được lượng lớn token tràn hàng đợi.
- Chọn `max_inflight = 10` kết hợp shed theo độ trễ (`recent_p95_ttft_ms > 650.0` khi `inflight >= 6`): 6 slot đang decode + tối đa 4 request chờ giữ thời gian xếp hàng dưới ~260 ms (tổng TTFT ~380–453 ms ≤ 800 ms). Ngưỡng sàn `inflight >= 6` tránh deadlock vì `gateway.py` chỉ cập nhật `recent_ttft` khi có request hoàn tất `200`.

**C2.** 503 sớm so với xếp hàng, số `shop`/`noisy` trước và sau:
- Để request xếp hàng vô hạn khi vượt công suất khiến độ dài hàng đợi tăng vọt theo định luật Little: toàn bộ request đến sau đều chờ vài giây trước khi được decode nên tuy HTTP vẫn trả `200` nhưng **100% trễ SLO TTFT 800 ms**. Từ chối nhanh (`429` tại `TokenBucket` / `503` tại `should_shed`) giải phóng worker ngay lập tức, giữ cho các request được nhận luôn nằm dưới ngưỡng SLO.
- Số đo trước/sau (`results/before/fairness.json` → `results/fairness.json`):
  - **Trước (starter):** `shop` có `success_rate = 1.0`, nhưng bị kẹt hàng đợi sau `noisy` nên `shop.good_rate = 0.1111`, `p95 TTFT = 9938.0 ms` (`p99 = 10000.0 ms`); `noisy` có `good_rate = 0.0557`, `p95 TTFT = 9891.0 ms` (và 2 request timeout `504`).
  - **Sau (policy mới):** `shop.good_rate` tăng lên **`0.9444`** (34/36 đạt SLO, 2 request bị shed `503`), `p95 TTFT` giảm **37,5 lần** còn **`265.0 ms`**; `noisy` bị giới hạn sớm `194` request (`429`) và `6` request (`503`), 105 request còn lại đều đạt SLO giúp `noisy.good_rate` tăng từ `0.0557` lên **`0.3443`** (`p95 TTFT = 328.0 ms`).

**C3.** Token bucket khi có nhiều replica và bản production:
- Nếu chạy 3 replica gateway độc lập với `TokenBucket` trong RAM, mỗi replica giữ một bộ đếm riêng (`10 req/s`, `burst 12`) ⇒ hạn mức hiệu dụng của một tenant tăng gấp 3 (`30 req/s`, `burst 36`) và khi traffic phân phối lệch có thể từ chối không đồng đều.
- Bản production cần:
  1. **Redis + Lua script nguyên tử:** lưu trạng thái `(tokens, last_ts)` tập trung trên Redis và chạy thao tác tính refill + trừ token trong một `EVAL`/`EVALSHA` duy nhất để tránh race condition giữa nhiều replica.
  2. **Giới hạn theo token (ITPM/OTPM) thay vì đếm request:** một prompt dài 4.000 token hoặc `max_tokens=2048` chiếm decode slot và GPU memory gấp hàng chục lần request 72 token; cần trừ ước lượng token đầu vào trước khi gọi provider và điều chỉnh bù theo `gen_ai.usage` trả về.
  3. **Tách pool / ưu tiên theo tier tenant** để một tenant `batch` không chiếm chung `max_inflight` với `shop`/`bank` thời gian thực.

## Phần D: Capacity, đầu gối, Little's law

**D1.** Đầu gối trước và sau, goodput theo offered:

| `offered_rps` | Trước: goodput / good_rate / p95 TTFT (`results/before/ramp.csv`) | Sau: goodput / good_rate / p95 TTFT (`results/ramp.csv`) |
|---|---|---|
| 4 req/s | 3.50 req/s / 1.0000 / 156.0 ms | 3.50 req/s / 1.0000 / 156.0 ms |
| 8 req/s | 6.33 req/s / 1.0000 / 188.0 ms | 6.33 req/s / 1.0000 / 188.0 ms |
| 12 req/s | 11.83 req/s / 1.0000 / 391.0 ms | 11.50 req/s / 0.9718 / 312.0 ms |
| 16 req/s | **17.50 req/s** / 1.0000 / 718.0 ms | 16.17 req/s / 0.9238 / 360.0 ms |
| 20 req/s | 7.33 req/s / 0.3793 / 1562.0 ms | 15.67 req/s / 0.8103 / 375.0 ms |
| 24 req/s | 8.33 req/s / 0.3448 / 2969.0 ms | 16.33 req/s / 0.6759 / 438.0 ms |
| 28 req/s | **3.17 req/s** / 0.1073 / 5000.0 ms | **16.50 req/s** / 0.5593 / 438.0 ms |

- **Đầu gối trước khi sửa (`results/before/ramp_meta.json`):** nằm ngay giữa `16` và `20 req/s` (`max_goodput_rps = 17.5`, `first_step_below_slo_rps = 20`). Ngay khi vượt đầu gối, hàng đợi mở vô hạn làm `p95 TTFT` vọt lên `1562.0 ms` (20 req/s) rồi `5000.0 ms` (28 req/s), khiến goodput sụp từ `17.5` xuống chỉ còn `3.17 req/s` (mất 82% công suất hữu ích).
- **Sau khi sửa (`results/ramp_meta.json`):** điểm bão hòa (đầu gối công suất) vẫn quanh `16 req/s`, nhưng nhờ `TokenBucket` và `should_shed` (`max_inflight = 10`), goodput không bị sụp mà đi ngang ở vùng đỉnh **`15.67–16.50 req/s`**; tại bậc `28 req/s`, goodput đạt **`16.50 req/s` = 100% `max_goodput_rps`** (vượt xa ngưỡng 80%) và `p95 TTFT` giữ ổn định ở `438.0 ms` (dưới 800 ms). Lưu ý `first_step_below_slo_rps = 12` là do một cụm Poisson tức thời ở bậc 12 req/s khiến 2/71 request bị giới hạn sớm (`good_rate = 0.9718 < 0.99`), đánh đổi để bảo vệ TTFT khi quá tải.

**D2.** Kiểm Little's law:
- Định luật Little: `L = λ · W` (số request đang xử lý trong hệ thống = thông lượng × thời gian phục vụ trung bình).
- `main-large` có `S = 6` decode slot (`vlab/provider.py`). Từ `results/baseline.requests.jsonl` (137 request không xếp hàng), thời gian phục vụ trung bình đo được là `W = mean_total_ms = 389.71 ms = 0.38971 s` (khớp với thông số mô phỏng: `~120 ms` TTFT + `31 × 8 ms = 248 ms` decode + ~22 ms overhead).
- Thông lượng tối đa lý thuyết khi `L = S = 6`: `λ_max = 6 / 0.38971 ≈ 15.40 req/s`.
- Đối chiếu với `max_goodput_rps`: bản khởi đầu đạt `17.5 req/s` (`results/before/ramp_meta.json`), bản sửa đạt `16.5 req/s` (`results/ramp_meta.json`). Con số thực đo cao hơn lý thuyết ~7% vì mỗi bậc ramp chỉ dài `6 s` và `lab.py` tính `goodput_rps = good_rate * requests / 6` trên số request phát thực tế của tiến trình Poisson ngẫu nhiên (ví dụ bậc 16 req/s phát `105` request trong 6 s ≈ `17.5 req/s`, và ở 28 req/s `ok = 99` trong 6 s ≈ `16.5 req/s` nhờ một phần request vừa kết thúc sát mốc 6 s hoặc lệch pha nhẹ). Về bản chất, vùng trần `~15.5–16.5 req/s` khớp chặt chẽ với `λ_max ≈ 15.40 req/s` từ định luật Little.

**D3.** Số replica cho 60 req/s và giả định:
- **Giả định:** Tải mục tiêu `60 req/s` có phân phối kích thước prompt/output tương tự baseline (`72` input token, `32` output token, `W ≈ 0.39 s`), phân bố đến theo Poisson, SLO giữ TTFT p95 ≤ 800 ms và khả dụng ≥ 99% (cần dự phòng **N+1** và giữ hiệu suất vận hành tối đa **~75%** công suất slot, tức `~11.5 req/s` mỗi replica `main-large` để không chạm đầu gối khi có burst).
- **Provider replicas:** Theo lý thuyết thuần cần `ceil(60 / 15.40) = 4` replica, nhưng mức tải 98% sẽ sụp TTFT khi có cụm Poisson. Với mức an toàn `11.5 req/s` mỗi replica cần `ceil(60 / 11.5) = 6` replica (hoặc `5` replica chịu tải + `1` replica dự phòng N+1 = **6 replica provider**).
- **Gateway replicas:** Gateway chỉ chuyển tiếp I/O SSE và kiểm bucket/breaker (nhẹ CPU). Với tải `60 req/s`, triển khai tối thiểu **3 replica gateway** phía sau load balancer (mỗi replica chịu ~20–30 req/s khi mất 1 replica, dùng Redis Lua cho `TokenBucket` dùng chung).

## Phần E: Cảnh báo, runbook, postmortem

**E1.** Ngưỡng và % budget mỗi rule (`submission/alerts.json` → `results/alerts.json`):
- Với SLO `99%` / 30 ngày (`720 giờ`, budget `1%`), phần trăm budget tiêu thụ trong cửa sổ dài `W_long` ở burn rate `B` là `B × (W_long / 720h) × 100%`:
  1. `page-fast` (`severity: page`, `long_window_min = 60` = 1h, `short_window_min = 5`, `burn_rate = 14.4`): tỷ lệ lỗi ngưỡng `14.4%`, tiêu **`2.0%`** budget tháng trong 1 giờ. Bắt `fast_burn` (25% lỗi trong 60 phút) với `page_delay_min = 34` phút (`budget_consumed = 0.0466`).
  2. `page-slow` (`severity: page`, `long_window_min = 360` = 6h, `short_window_min = 30`, `burn_rate = 6.0`): tỷ lệ lỗi ngưỡng `6.0%`, tiêu **`5.0%`** budget tháng trong 6 giờ. Bắt `slow_burn` (8% lỗi trong 6 giờ) với `page_delay_min = 273` phút (`budget_consumed = 0.024`).
  3. `ticket-chronic` (`severity: ticket`, `long_window_min = 4320` = 72h, `short_window_min = 360` = 6h, `burn_rate = 1.0`): tỷ lệ lỗi ngưỡng `1.0%`, tiêu **`10.0%`** budget tháng trong 3 ngày. Bắt `chronic` (2% lỗi trong 3 ngày) bằng ticket sau `ticket_delay_min = 2200` phút (`budget_consumed = 0.1913`), không tạo page (`chronic_paged = false`).
- **Tác dụng cửa sổ ngắn (`short ≈ long / 12`):** Yêu cầu cả hai cửa sổ đồng thời vượt `burn_rate` giúp lọc nhiễu (các spike 1 phút 5% và sự cố `blip` 3 phút 30% không kéo `long_window` lên đủ ngưỡng ⇒ `blip_paged = false`, `noise_pages = 0`) và giúp cảnh báo tự tắt nhanh ngay khi sự cố được khắc phục.

**E2.** Runbook cảnh báo page nhanh (`page-fast`):
- **Triệu chứng:** Alert `page-fast` kích hoạt khi burn rate vượt `14.4×` (tỉ lệ lỗi > `14.4%`) ở cả cửa sổ 1h và 5m; người dùng CSKH thấy lỗi `503`/`502`/`429` hoặc TTFT p95 tăng vượt 800 ms.
- **Dashboard & Log cần kiểm tra:**
  - Lọc log JSON gateway (`results/*.requests.jsonl` / stdout) theo: `status`, `reason` (`provider_503`, `provider_429`, `breaker_open`, `shed`, `tenant_rate_limit`), `model`, `fallback`, `attempts`, `ttft_ms`, `tpot_ms`, `tenant`, `correlation_id`.
  - Kiểm tra OTel GenAI spans (`gen_ai.request.model`, `gen_ai.response.model`, `http.response.status_code`, `app.tenant`, `app.attempts`) và `/readyz`, `/healthz` của gateway & provider.
- **Các bước giảm thiểu theo thứ tự:**
  1. **Xác định nguyên nhân qua `reason` và `status`:**
     - Nếu nhiều `provider_503` / `provider_504` trên `main-large`: kiểm tra sức khoẻ provider. Nếu `CircuitBreaker` chưa mở hoặc chập chờn (`attempts = 3`), hạ tạm `breaker_failure_threshold` / tăng `breaker_reset_s` hoặc **ép định tuyến sang `fallback-small`** (`fallback = true`) để cắt `503` ngay.
     - Nếu nhiều `provider_429` trên `model`: kiểm tra `itpm` của API key; xác nhận `fallback-small` có tách key/quota không, hoặc tạm bật giới hạn token chặt hơn ở gateway.
     - Nếu nhiều `shed` (`503`) hoặc `tenant_rate_limit` (`429`) tập trung ở một `tenant` (ví dụ `noisy` hoặc `batch`): **siết `tenant_rate_per_s` và `tenant_burst`** riêng cho tenant đó (hoặc chặn tạm tenant `batch`), giữ tài nguyên cho `shop` và `bank`.
     - Nếu `ttft_ms` p95 vọt cao dù ít lỗi provider: hạ `max_inflight` xuống gần số decode slot (`6–8`) để đẩy fast-fail và khôi phục TTFT cho phần lưu lượng còn lại.
  2. **Kiểm chứng hồi phục:** Quan sát `short_window_min = 5m` của burn rate hạ xuống dưới `14.4×`, `status = 200` > `99%`, và `ttft_ms` p95 < `800 ms`.
- **Khi nào Escalate:** Sau 15 phút xử lý nếu lỗi nằm ở tầng provider ngoài tầm kiểm soát (cả `main-large` và `fallback-small` đều sập hoặc cạn quota toàn cục) ⇒ escalate lên Tech Lead / nhà cung cấp LLM và bật chế độ trả lời rút gọn / hàng đợi bất đồng bộ.
- **Khi nào Đóng:** Khi cửa sổ ngắn 5m và cửa sổ dài 1h đều trở về dưới ngưỡng, `success_rate >= 99%` và TTFT p95 ≤ 800 ms ổn định tối thiểu 30 phút liên tục; mở ticket theo dõi hậu kiểm.

**E3.** Postmortem sự cố `fast_burn` (≤ 1 trang):
- **Tóm tắt:** Lúc `t = 7800` phút (ngày thứ 6, 10:00), dịch vụ gateway ghi nhận tỷ lệ lỗi tăng đột biến lên `25%` liên tục trong `60 phút` (đến `t = 7860`). Cảnh báo `page-fast` phát tín hiệu sau `34 phút`. Không có mất mát dữ liệu; trải nghiệm CSKH bị gián đoạn một phần trong 1 giờ.
- **Tác động:** Tiêu thụ `4.66%` tổng error budget 30 ngày (`budget_consumed = 0.0466` trong `results/alerts.json`), tương đương ~20 phút error budget chuẩn; khoảng 25% phiên hội thoại trong cửa sổ 60 phút gặp lỗi hoặc phải thử lại.
- **Timeline:**
  - `T+0m` (`min 7800`): Tỉ lệ lỗi provider tăng vọt lên `25%` (vào khung giờ cao điểm ban ngày `~300 req/phút`).
  - `T+5m` (`min 7805`): Cửa sổ ngắn `5m` vượt burn rate `14.4×`, nhưng cửa sổ dài `60m` chưa tích luỹ đủ nên chưa page (hệ thống tiếp tục tích hợp dữ liệu).
  - `T+34m` (`min 7834`): Cửa sổ dài `60m` vượt ngưỡng `14.4×` cùng cửa sổ ngắn `5m` ⇒ `page-fast` bắn tới SRE trực (`page_delay_min = 34`).
  - `T+40m`: SRE kiểm tra log JSON thấy `reason = provider_503` tập trung ở `main-large`, kiểm chứng `CircuitBreaker` và kích hoạt điều hướng bổ sung sang `fallback-small`.
  - `T+60m` (`min 7860`): Sự cố phía provider chấm dứt, tỉ lệ lỗi trở về mức nền `0.1%`; `short_window` hạ nhiệt sau 5 phút.
- **Nguyên nhân gốc giả định:** Lỗi gián đoạn từng phần (`25%` 503) trên model chính `main-large` nhưng chưa đạt ngưỡng `failure_threshold = 5` lỗi *liên tiếp* một cách ổn định để giữ circuit breaker mở hoàn toàn sang `fallback-small` (tỉ lệ `25%` khiến xác suất 5 lỗi liên tiếp chỉ là `0.25^5 ≈ 0.001`), dẫn tới request vẫn đi qua `main-large` và làm cạn dần retry/budget.
- **Điều làm tốt:** Quy tắc `page-fast` nhiều cửa sổ (`60m/5m @ 14.4×`) phát hiện đúng sự cố thực tế trong 34 phút mà không gây nhiễu ở các spike 1 phút hay `blip` 3 phút (`noise_pages = 0`); dữ liệu log/span có đủ `correlation_id`, `reason`, `attempts` giúp khoanh vùng ngay lập tức.
- **Điều cần cải thiện:** Circuit breaker đếm lỗi liên tiếp chưa nhạy với lỗi gián đoạn 20–30%; thời gian phát hiện `34 phút` cho thấy cần bổ sung metric tỷ lệ lỗi theo cửa sổ trượt cho breaker và theo dõi `fallback_share` trên dashboard.
- **Action items:**
  1. `[Owner: SRE Platform · Hạn: +7 ngày]` Nâng cấp `CircuitBreaker` sang đếm tỉ lệ lỗi theo cửa sổ trượt (ví dụ > 20% trong 20 request gần nhất) thay vì chỉ đếm 5 lỗi liên tiếp.
  2. `[Owner: SRE On-call · Hạn: +3 ngày]` Bổ sung panel Grafana hiển thị `reason` và `fallback_share` theo từng phút từ OTel spans.
  3. `[Owner: Backend Lead · Hạn: +14 ngày]` Thiết lập hợp đồng quota dự phòng đa vùng/đa nhà cung cấp cho model `fallback-small`.

## Ghi chú dùng AI

- Đã sử dụng trợ lý AI (Antigravity / Gemini / Codex) để hỗ trợ triển khai các hook trong `submission/policy.py`, cấu hình rule cảnh báo trong `submission/alerts.json`, chạy các kịch bản đo lường, đối chiếu số liệu.
