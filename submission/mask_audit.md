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

- Ở row mẫu (task A-0002, quyết định 3/4) chỉ 37 / 1194 token (≈ 3,1%) được tính loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối của dòng (`assign_vehicle` LX-0260 → XL-89). System prompt, câu hỏi người dùng, các lượt gọi tool trước đó và mọi `<tool_response>` đều nằm trong phần context, không mang loss.
- Tool result bị loại khỏi loss vì đó là dữ liệu do thế giới (database SQLite) trả về chứ không phải thứ model quyết định; nếu tính loss lên nó, model sẽ học cách tự "bịa" observation (ví dụ tự viết ra danh sách xe rảnh) thay vì gọi tool và đọc kết quả thật. Bảng kiểm tra xác nhận "Tool result có bị tính loss không = False".
- Với mode `everything`, cả 1194 / 1194 token đều mang loss: model phải học thuộc lại system prompt, schema tool và tool result của từng dòng, nên tín hiệu cho quyết định thật chỉ còn ~3% gradient và dễ học sai thứ cần học. Mode `all-assistant` (106 token) vẫn lặp lại các quyết định trước đó nhiều lần qua các dòng của cùng một trajectory.
- Prompt lúc inference là prefix của text training (True), nên model được train đúng trên đúng định dạng nó sẽ thấy khi chạy. Dòng "Render cả trajectory: 1/4 lượt có prefix đúng" cho thấy vì sao phải tách mỗi quyết định thành một dòng: chat template của Qwen3 xử lý lại các lượt assistant cũ (khối `<think>`), nên render cả trajectory một lần thì 3/4 lượt không khớp với prompt lúc inference.
