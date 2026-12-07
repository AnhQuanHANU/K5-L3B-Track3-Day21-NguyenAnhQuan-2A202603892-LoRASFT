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

Trong mẫu `A-0002` (chế độ `decision`, lượt 3/4), chỉ có 37/1194 token ở lượt quyết định cuối của assistant (lời gọi `assign_vehicle` kèm `<|im_end|>`) được giữ lại để tính loss, còn toàn bộ system prompt, câu hỏi của user, các lượt assistant trước đó và các `<tool_response>` trả về từ môi trường đều bị gán nhãn `-100` để loại khỏi loss. Việc loại bỏ tool result là bắt buộc vì dữ liệu trong `<tool_response>` là phản hồi từ hệ thống/database bên ngoài chứ không phải hành vi mà model cần học để tự sinh ra. Nếu dùng mode `"everything"` (tính loss trên cả 1194 token), model sẽ học vẹt cả prompt đầu vào lẫn kết quả tool giả lập, dễ bị hallucinate tự bịa `<tool_response>` khi inference và làm loãng tín hiệu học ở phần ra quyết định. Với mask `decision`, kiểm tra `Prompt lúc inference là prefix của text training` đạt `True`, đảm bảo không bị lệch định dạng giữa lúc train và lúc chạy thực tế.
