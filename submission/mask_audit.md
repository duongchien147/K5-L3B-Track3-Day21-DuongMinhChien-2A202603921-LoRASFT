# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong mode `decision` (được dùng để train), toàn bộ phần context bao gồm system prompt (5 luật vận hành và 6 tool schema), câu hỏi của người dùng, các lượt gọi tool trước đó, toàn bộ kết quả trả về từ tool (`<tool_response>…</tool_response>`) và khối `<think>\n\n</think>\n\n` ở generation prompt đều bị loại khỏi loss (`labels = -100`); chỉ duy nhất quyết định cuối cùng của dòng (`<tool_call>…</tool_call><|im_end|>`, chiếm 37/1194 token ≈ 3.1%) được tính loss. Tool result tuyệt đối không được tính loss vì đó là phản hồi từ môi trường (database SQLite), không phải hành động do model sinh ra — nếu tính loss lên phần này, model sẽ bị dạy cách tự bịa observation (hallucinated tool output) thay vì chờ kết quả thật. Nếu dùng mode `everything` (tính loss trên cả 1,194/1,194 token), gradient sẽ bị chi phối bởi phần system prompt và tool response lặp đi lặp lại, khiến model lãng phí dung lượng học việc ghi nhớ prompt và tự sinh `<tool_response>` giả. Ngoài ra, việc tách mỗi quyết định thành một dòng đảm bảo prompt lúc inference luôn là prefix chính xác của text lúc train (`True`), khắc phục việc render cả trajectory một lần khiến 3/4 lượt bị lệch khối `<think>` rỗng trên template Qwen3.
