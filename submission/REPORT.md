# LAB 21 · Báo cáo (1 trang)

Nhóm: Dương Minh Chiến (2A202603921) · Máy: Kaggle Tesla T4 GPU (fp16) · Adapter: live do cá nhân train
Đường: LogiX (train Contract A tool-call, regression Contract B text-to-SQL) · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-DuongMinhChien-2A202603921-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://www.kaggle.com/datasets/chienduong147/lab21-lora-sft-artifacts · Công cụ AI đã dùng: Antigravity (hỗ trợ viết script chạy Kaggle/Colab, rà soát lệnh và đối chiếu kết quả)

## 1 · Mask audit
Ở mode `decision` trên dòng mẫu `A-0002` (quyết định 3/4), chỉ đúng 37/1,194 token (3.1%) thuộc quyết định cuối `<tool_call>…</tool_call><|im_end|>` mang loss; toàn bộ system prompt, câu người dùng, các lượt trước, `<tool_response>` và khối `<think>\n\n</think>\n\n` đều bị gán `-100`. Tool result bị loại hoàn toàn (`False`) vì đó là dữ liệu từ database (thế giới bên ngoài), tránh việc model học tự bịa observation; đồng thời kiểm tra `prompt_alignment` đạt `True` (prompt inference là prefix của text train).

## 2 · Train
Config: `r = 16`, `α = 32`, `target_modules = all-linear` (10,092,544 tham số train = 1.67%), `lr = 2e-4`, `epochs = 1.0`, `effective_batch = 8`, `seed = 21` · rows: 1,040 (từ pool 1,058 trajectory → 782 PASS → 727 sau dedupe, tách theo `task_id` không rò rỉ dev, 3.08% token supervised) · thời gian: 11.5 phút (`687.9s` trên Tesla T4).
Loss giảm đều từ `0.6453` (step 5) xuống `0.0046` (step 130), nhưng không dùng loss để kết luận vì loss thấp chỉ phản ánh mức khớp token trên tập train, chưa chứng minh model gọi đúng chuỗi tool và đạt end-state SQLite chính xác trên tập dev.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 20 dev tasks/contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.35 | 10407 |
| adapted | zero | 0.90 | 3178 |
| regression: contract còn lại (SQL) | base → adapted (`few`) | 0.15 → 0.20 | 1894 → 1542 |

Kết luận: LoRA SFT thắng vượt trội baseline prompt tốt nhất của base (`few`: `0.35`, `zero`: `0.15`) trên Contract A (`tool-call`), nâng `pass^k` từ `0.35` lên `0.90` (+0.55) đồng thời giảm chi phí token cho mỗi task giải được hơn 3.2× (`10,407 → 3,178` tokens/solved) do không phải gửi kèm 4 ví dụ few-shot ở mỗi lượt gọi. Trên Contract B (`sql` không được train), adapter không gây suy giảm mà còn tăng nhẹ (`0.15 → 0.20`, delta `+0.05`, format tăng `0.63 → 0.82`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF · cùng 10 task) | — | 0.90 |
| n21-f16.gguf | 1198.2 | 0.90 |
| n21-Q4_K_M.gguf | 396.7 | 0.80 |

Export sang `n21-f16.gguf` giữ nguyên hoàn toàn `pass^k = 0.90` (`pass^1 = 0.97`, `format = 1.00`), trong khi lượng tử hóa `n21-Q4_K_M.gguf` giảm kích thước ~3× (còn `396.7 MB`) nhưng làm `pass^k` giảm nhẹ xuống `0.80` (`pass^1 = 0.93`, `format = 1.00`). Chat template đã được nhúng đầy đủ trong GGUF (`template_in_gguf = true`) và server chạy với `enable_thinking=false` trên cùng 10 dev task IDs (`same_task_ids = true`).

## 5 · Điều chúng tôi chưa chắc
Phép đo bước 3 chạy trên 20/60 dev task mỗi contract (`--limit 20`) và bước 4 chạy trên 10/60 dev task (`--limit 10`) do giới hạn thời gian và hạn mức GPU phiên Colab/Kaggle, nên phương sai ước lượng `pass^k` cao hơn so với chạy đủ 60 task; ngoài ra thí nghiệm mới chạy 1 seed (`seed = 21`) và chưa chạy bản `many-shot` (12 ví dụ) cho base.
