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

Chỉ quyết định cuối của dòng được tính loss: tool call `assign_vehicle` kèm `<|im_end|>`, tức 37 / 1194 token (3.1%), để model học cả nội dung lẫn lúc dừng. System prompt, câu người dùng, hai lượt assistant trước và hai tool result (`get_shipment`, `find_vehicles`) đều là context: model đọc nhưng không bị tính loss, và bảng trên xác nhận tool result không mang loss. Tool result bị loại vì đó là dữ liệu database trả về, không phải lời model nói; nếu train lên nó, model sẽ học cách tự bịa observation thay vì gọi tool và đợi kết quả thật. Với mode `everything`, cả 1194 token đều mang loss, nên tín hiệu của 37 token quyết định bị phần context chép lại lấn át, và model bị dạy viết lại system prompt lẫn tool result. Prompt lúc inference là prefix của text train (True), còn khi render cả trajectory một lần thì chỉ 1/4 lượt có prefix đúng, nên lab tách mỗi quyết định thành một dòng riêng.
