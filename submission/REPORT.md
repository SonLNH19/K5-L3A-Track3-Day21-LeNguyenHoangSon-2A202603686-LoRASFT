# LAB 21 · Báo cáo (1 trang)

Nhóm: Lê Nguyễn Hoàng Sơn (cá nhân) · Máy: GPU (NVIDIA RTX 4050 Laptop 6 GB, Windows) · Adapter: live do nhóm train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-LeNguyenHoangSon-2A202603686-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1grtEpXNFYCjh9nsZ8-vXQMp5q-MW3CXp · Công cụ AI đã dùng: Claude Code (Claude, Anthropic): hỗ trợ viết code và lệnh chạy, đọc lỗi (triton/liger, encoding trên Windows), hỏi khái niệm; mọi con số lấy từ `results/`, AI không tạo hay sửa số liệu

## 1 · Mask audit
Chỉ quyết định cuối của mỗi dòng (`<tool_call>…</tool_call><|im_end|>`) mang loss: 37 / 1194 token (3.1%) ở dòng A-0002 decision 3/4 (`results/mask_audit.json`). System prompt, câu người dùng, các lượt assistant trước và tool result là context, không mang loss. Tool result bị loại vì đó là lời của database chứ không phải của model; train lên nó là dạy model tự bịa observation. Mode `everything` sẽ tính loss trên cả 1194 token.

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, target all-linear, lr 2e-4 (cosine, warmup 10), 1 epoch, effective batch 8, seed 21 · rows: 1040 (contract tool) · thời gian: 14.5 phút (RTX 4050 Laptop 6 GB, bf16, 130 step).
Dữ liệu: 1058 trajectory → 782 sau lọc verdict PASS → 727 sau khử trùng → 1040 dòng (mỗi quyết định một dòng); 34,400 / 1,118,648 token mang loss (3.08%). Split theo `task_id`: chỉ task train vào training (`assert_no_leak`), 60 task dev tool không bao giờ được train. 10,092,544 tham số train được (1.67%).
Loss train giảm từ 0.6775 (step 5) xuống 0.0074 (step 130) (`adapters/n21-lora/train_meta.json`). Loss thấp chỉ cho thấy model chép tốt 3% token quyết định trên chính dữ liệu train; nó không nói model có gọi đúng tool, đúng thứ tự và làm đúng state cuối trên task dev chưa thấy hay không, nên kết luận chỉ dựa vào pass^k ở §3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 task dev tool + 60 task dev SQL, mỗi task 3 lượt, temperature 0.7; mọi run đều `live` (`results/compare.json`, `results/summary.md`).

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13581 |
| adapted | zero | 0.93 | 3491 |
| regression: contract còn lại (SQL, few) | base → adapted | 0.10 → 0.35 | |

Base zero-shot chỉ đạt pass^k 0.07 (tokens / solved 16387), nên baseline cần thắng là base few-shot (0.27). pass^1: base few 0.29, adapted 0.95.

Kết luận: trên contract tool, adapter (prompt zero) thắng prompt tốt nhất của base (few-shot 4 ví dụ): pass^k 0.27 → 0.93, đồng thời tốn ít token hơn khoảng 3.9 lần cho mỗi lượt giải được (13581 → 3491), vì không phải mang 4 ví dụ trong prompt (prompt tok/call 1916 → 1052) và ít lượt hỏng. Lỗi còn lại của adapter chủ yếu là không đổi trạng thái xe (6 lượt) và không mở ticket (3 lượt). Regression trên SQL (contract không train) không giảm mà tăng 0.10 → 0.35 (delta +0.25). Base hỏng SQL phần lớn vì sai format (54 lượt "cần đúng một khối ```sql```", format 0.70), adapted có format 0.98. Đây là suy đoán của tôi: adapter có thể đã học cách trả lời gọn rồi dừng đúng lúc, từ đó giúp cả SQL; phép đo này chưa chứng minh nguyên nhân. Trong phép đo này không thấy adapter làm hỏng contract không được train.

## 4 · Export
30 task dev tool đầu tiên, k = 3, prompt zero, cùng task IDs (`results/export.json`, `same_task_ids: true`); GGUF chạy bằng `llama-server --jinja` (llama.cpp b12977, CPU).

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.93 |
| n21-f16.gguf | 1198.2 | 0.93 |
| n21-Q8_0.gguf | 639.4 | 0.93 |
| n21-Q4_K_M.gguf | 396.7 | 0.90 |

f16 và Q8_0 giữ nguyên điểm trước export (pass^k 0.9333, pass^1 0.9556); Q4_K_M nhỏ hơn ~3 lần nhưng mất một task ở pass^k (0.9333 → 0.90, pass^1 vẫn 0.9556), trên 30 task chênh lệch này chỉ là 1 task nên chưa đủ để nói quantize 4-bit chắc chắn làm hỏng. Chat template nằm trong GGUF (`template_in_gguf: true`, 4168 ký tự) và server áp dụng nó với `enable_thinking=false`, nên contract tool-call giữ nguyên (format 1.00 ở cả ba file).

## 5 · Điều chúng tôi chưa chắc
- Cỡ mẫu nhỏ: 60 task dev mỗi contract, k = 3, temperature 0.7; một thay đổi 1 task tương đương ~0.017 pass^k, nên chênh lệch nhỏ không đáng tin. Chênh lệch tool (0.27 → 0.93) đủ lớn, nhưng regression SQL (0.10 → 0.35) chỉ dựa trên 60 task.
- Một cấu hình, một seed train (21), một lần chạy; không có khoảng tin cậy hay lặp lại với seed khác.
- Dev task cùng phân phối với train (cùng thế giới LogiX synthetic, cùng 5 luật, cùng các họ task): đây là held-out theo `task_id`, không phải kiểm tra tổng quát hoá sang câu hỏi hoặc thế giới khác.
- Baseline chỉ gồm `zero` và `few` (4 ví dụ); chưa thử `--many`, nên base có thể còn mạnh hơn với prompt dài hơn.
- Checker là v3 và chấm theo state cuối của database; nó có thể còn lỗ mà lab chưa biết (data/README.md ghi các lỗ v1, v2 đã từng cho qua trajectory sai).
- Lý do SQL tăng sau khi train tool chưa được kiểm chứng (mới là giả thuyết ở §3).
- Chạy trên Windows: phải đặt `USE_HUB_KERNELS=NO` (kernel liger cần `triton`, không có trên Windows), và `PYTHONUTF8=1` cho bước 4 (script đọc JSON bằng encoding mặc định cp1252 của Windows), không sửa code; bước 4 dùng bản llama.cpp b12977 build sẵn cho Windows (CPU), trong khi script gốc chỉ tự tải cho Linux/macOS.

## 6 · Bonus (thí nghiệm thêm, kết quả trong `results/bonus/`)

Mỗi thí nghiệm đổi đúng một thứ so với cấu hình chính; cùng 60 task dev mỗi contract (export: 30 task), k = 3, mọi run `live`. Kết quả chính ở §3–§4 không bị ghi đè: file của từng thí nghiệm được chuyển vào thư mục con. Các run base cho ra đúng cùng số ở cả ba lần chạy bước 3 (tool few 0.2667, SQL few 0.1).

### 6.1 · Train cả hai contract (`--contracts tool sql`) · `results/bonus/both-contracts/`

| adapter | rows | tool pass^k (zero) | SQL pass^k (few) | tool tokens / solved |
|---|---|---|---|---|
| base (prompt tốt nhất) | — | 0.27 | 0.10 | 13581 |
| chỉ tool (chính) | 1040 | 0.93 | 0.35 | 3491 |
| tool + SQL | 1407 | 0.93 | 0.67 | 3510 |

Train thêm 367 dòng SQL giữ nguyên tool (0.9333) và đẩy SQL lên 0.6667 (format 1.00). Nhưng lúc này SQL đã là contract được train, nên dòng `regression` trong `compare.json` (0.10 → 0.67) không còn là regression check mà là điểm in-distribution: trong LogiX không còn contract nào chưa train để đo "adapter có làm hỏng thứ khác không". Muốn đo regression thật phải dùng một benchmark ngoài cả hai contract (ví dụ `--regress <benchmark>` của đường tự do), thí nghiệm này chưa làm.

### 6.2 · Attention-only `q_proj,v_proj` vs all-linear, số tham số tương đương · `results/bonus/qv-r70/`

| target | r / α | tham số train | thời gian train | tool pass^k | SQL pass^k | tool tokens / solved |
|---|---|---|---|---|---|---|
| all-linear (chính) | 16 / 32 | 10,092,544 | 14.5 phút | 0.93 | 0.35 | 3491 |
| q_proj, v_proj | 70 / 140 | 10,035,200 | 22.2 phút | 0.92 | 0.35 | 3523 |

r = 70 chọn để số tham số lệch all-linear r=16 chỉ 0.6% (Qwen3-0.6B: 28 layer, q 1024→2048, v 1024→1024). Attention-only đạt 0.9167 so với 0.9333, tức kém 1 task trên 60, nằm trong mức nhiễu của phép đo nên chưa thể nói bên nào tốt hơn; lỗi chính của nó là thiếu tin nhắn cho khách (7 lượt). "LoRA Without Regret" khuyên phủ cả MLP vì attention-only thường kém hơn ở cùng số tham số; trên bài này và cỡ mẫu này chênh lệch quá nhỏ để xác nhận hay bác bỏ. Thời gian train dài hơn có thể do máy (một lần chạy), không kết luận.

### 6.3 · Export với `--no-template-kwargs` · `results/bonus/no-template-kwargs/export.json`

| file | pass^k có `enable_thinking=false` (§4) | pass^k không gửi | format không gửi |
|---|---|---|---|
| trước export (HF) | 0.93 | 0.93 | 1.00 |
| n21-f16.gguf | 0.93 | 0.30 | 0.90 |
| n21-Q8_0.gguf | 0.93 | 0.30 | 0.87 |
| n21-Q4_K_M.gguf | 0.90 | 0.30 | 0.92 |

Cùng file GGUF, chỉ bỏ `chat_template_kwargs`, pass^k rơi từ 0.93 xuống 0.30 ở cả ba file; lỗi phổ biến nhất là "không có câu trả lời cuối" (38–40 lượt). Template trong GGUF chỉ chèn khối `<think>\n\n</think>` rỗng vào generation prompt khi `enable_thinking` là false; không gửi cờ này thì prompt lúc inference không còn là prefix của text lúc train (điều bước 1 đã kiểm tra), nên model gặp một prefix nó chưa từng thấy. Suy đoán (chưa kiểm chứng bằng log từng lượt): model bắt đầu "nghĩ" và tiêu hết giới hạn token trước khi đưa ra tool call hay câu trả lời cuối. Bài học: file đã export chỉ đúng contract khi cấu hình lúc serve khớp với lúc train.
