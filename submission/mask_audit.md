# Mask audit · đường tự do · examples/free/orders.jsonl · row ord-0000

## Phần được tính loss (37 / 122 token)

```text
{"san_pham": "giày chạy", "so_luong": 4, "tinh": "Hải Phòng", "giao_nhanh": false}<|im_end|>
```

## Phần chỉ là context (trích)

```text
<|im_start|>system
Trích đơn hàng từ tin nhắn thành đúng một JSON: {"san_pham": str, "so_luong": int, "tinh": str, "giao_nhanh": bool}. Không giải thích.<|im_end|>
<|im_start|>user
cho e đặt bốn cái giày chạy nha, địa chỉ Hải Phòng. giao thường là được<|im_end|>
<|im_start|>assistant
<think>

</think>



```

| Kiểm tra | Kết quả |
|---|---|
| examples → rows | 210 → 210 (mask last) |
| tokens per row (p50 / p95 / max) | 121 / 127 / 130 |
| supervised share of all tokens | 30.8% |
| rows skipped | 0 |
| this row: supervised tokens | 37 / 122 |
| tool results supervised? | False |
| benchmark | 30 items · scorer json |
| overlap train ↔ bench (exact / near / same group) | 0 / 0 / 0 |

## Nhận xét của bạn

Trong mẫu audit trên, phần tính loss chỉ rơi vào đúng quyết định đầu ra cuối của assistant (`37 / 122` token, tương ứng `30.8%` toàn tập), còn toàn bộ `system`, `user` và phần `<think>...</think>` rỗng phía trước chỉ làm context. Tương tự trên đường LogiX (`results/mask_audit.json`, task `A-0002`), chế độ `decision` chỉ tính loss trên `37 / 1194` token (`<tool_call>…</tool_call><|im_end|>`) trong khi toàn bộ `<tool_response>` (tool result) đều bị mask (`tool results supervised = False`). Việc không tính loss trên tool result rất quan trọng vì đó là dữ liệu phản hồi từ môi trường bên ngoài chứ không phải hành vi của model; nếu train lên nó, model sẽ học cách tự bịa observation thay vì gọi tool thật. Ngoài ra, tập benchmark hoàn toàn held-out với số overlap `exact / near / same group` đều là `0 / 0 / 0`.
