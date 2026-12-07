# LAB 21 · Nhóm

Tên nhóm: Dương Minh Chiến · Lớp: L3B · Repo: K5-L3B-Track3-Day21-DuongMinhChien-2A202603921-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Dương Minh Chiến (trưởng nhóm) | 2A202603921 | Cá nhân thực hiện toàn bộ (CP1–CP4) | có |

# Cá nhân

Mỗi thành viên có một mục, đặt tên theo mẫu `## HoVaTen-MSSV` (không dấu).

## DuongMinhChien-2A202603921

- Checkpoint đã làm: CP1, CP2, CP3, CP4
- Đã làm gì: Thực hiện kiểm toán loss mask (CP1) trên Qwen3-0.6B để xác minh chỉ quyết định cuối mang loss và tool result bị loại; huấn luyện LoRA SFT `r=16, alpha=32` all-linear trên dữ liệu trajectory LogiX-VN Contract A đã lọc theo verdict và tách theo `task_id` (CP2). Đánh giá công bằng base model (zero/few/many-shot) so với adapted model trên cùng 60 dev task IDs với `k = 3`, kiểm tra regression trên Contract B text-to-SQL (CP3), đồng thời merge và export sang GGUF (`f16`, `Q8_0`, `Q4_K_M`) để kiểm thử round-trip qua `llama-server --jinja` và hoàn thiện báo cáo (CP4).
- Đóng góp: 100%
