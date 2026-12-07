# LAB 21 · Báo cáo (1 trang)

Cá nhân: Bùi Lê Công Tuấn · Máy: Colab L4 GPU · Adapter: live tự train (`adapters/n21-lora`)
Đường: LogiX · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-BuiLeCongTuan-2A202603610-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/16zYKJfP8pIJjEKsYRx4FS9bVImCHRWSK?usp=sharing · Công cụ AI đã dùng: Antigravity (hỗ trợ kiểm tra môi trường và tổng hợp báo cáo từ số liệu đo trong `results/`)

## 1 · Mask audit
Loss chỉ được tính trên quyết định đầu ra cuối của lượt assistant (một `<tool_call>…</tool_call><|im_end|>`, chiếm `37 / 1194` token ≈ `3.1%` ở task mẫu `A-0002` trong `results/mask_audit.json`). Toàn bộ `system` prompt, câu hỏi `user`, các lượt gọi tool trung gian và đặc biệt là `<tool_response>` (tool result) đều bị mask khỏi loss (`tool results supervised = False`). Lý do là tool result đến từ môi trường/database bên ngoài; nếu tính loss lên phần này, model sẽ học cách tự bịa kết quả trả về thay vì gọi tool thật.

## 2 · Train
Config: `r=16`, `α=32`, `target=all-linear`, `lr=2e-4`, `epochs=1.0`, contract `tool` (`max_length=1536`) · pool sau lọc & khử trùng: `727` trajectories (từ `1058` đọc vào → `782` qua verdict filter → `727` sau dedupe, tách theo `task_id` để dev không rò rỉ vào train) · chạy live trên Colab L4 GPU.
Training loss giảm dần cho thấy model khớp tốt định dạng `<tool_call>` trên tập train, nhưng chưa chứng minh được model tổng quát hóa hay làm đúng quy tắc nghiệp vụ trên dữ liệu chưa thấy. Vì vậy không dùng loss để chọn model mà phải đo trực tiếp bằng `pass^k` trên tập dev ở Bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 60 tasks)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 (0.2667) | 13245 |
| adapted | zero | 0.98 (0.9833) | 3454 |
| regression: contract còn lại (`sql`, `few`) | base → adapted | 0.17 (0.1667) → 0.28 (0.2833) | |

Kết luận: LoRA SFT thắng vượt trội so với prompt tốt nhất của base (`few`-shot) trên contract `tool` (`pass^3` tăng từ `0.27` lên `0.98`), đồng thời giảm lượng token tiêu tốn mỗi task giải được gần 4 lần (`13245` xuống `3454`) vì không cần nhồi ví dụ few-shot vào prompt. Trên contract không train (`sql`), model không bị thoái hóa mà còn tăng nhẹ (`0.17` → `0.28`, `delta = +0.1166`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 (1.0) |
| `n21-f16.gguf` | 1198.2 | 1.00 (1.0) |
| `n21-Q8_0.gguf` | 639.4 | 1.00 (1.0) |
| `n21-Q4_K_M.gguf` | 396.7 | 0.97 (0.9667) |

Export sang GGUF giữ nguyên `pass^k = 1.00` ở `f16` và `Q8_0` trên dev slice 30 tasks, chỉ giảm nhẹ xuống `0.97` (`0.9667`) ở bản nén `Q4_K_M`. Chat template được nhúng trực tiếp vào file GGUF (`template_in_gguf = true`) và chạy khớp trên `llama-server` với `template_kwargs_sent = true`.

## 5 · Điều chúng tôi chưa chắc
Phép đo mới thực hiện trên 60 dev tasks của LogiX-VN (và 30 tasks ở bước export) với `k = 3`, `temperature = 0.7` và 1 seed/lần train duy nhất trên Colab L4. Dữ liệu LogiX-VN là dữ liệu tổng hợp (synthetic), nên kết quả cao trên dev chưa chắc phản ánh đầy đủ độ ổn định khi gặp prompt nhiễu hoặc schema phức tạp hơn ngoài thực tế.
