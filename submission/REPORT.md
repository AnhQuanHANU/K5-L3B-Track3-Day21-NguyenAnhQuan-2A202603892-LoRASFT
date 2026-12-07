# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyễn Anh Quân (2A202603892) · Máy: Colab T4 · Adapter: live do nhóm train (đã lưu trên Drive)
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-NguyenAnhQuan-2A202603892-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1jjHUEhrjV4buJq3JyZq2OZYNwBxmMP6b?usp=sharing · Công cụ AI đã dùng: Antigravity / AI Coding Assistant (hỗ trợ debug môi trường, viết nhận xét và tổng hợp báo cáo từ kết quả thực tế)

## 1 · Mask audit
Trong mẫu `A-0002` (chế độ `decision`, lượt 3/4), chỉ 37 / 1194 token ở quyết định cuối cùng của assistant (`<tool_call>...</tool_call><|im_end|>`) được giữ lại để tính loss, còn system prompt, câu hỏi của user, các lượt trước đó và toàn bộ `<tool_response>` từ môi trường đều bị gán `-100` để loại khỏi loss. Việc loại bỏ tool result là bắt buộc vì đó là phản hồi từ hệ thống/database bên ngoài chứ không phải hành vi model cần học sinh ra; đồng thời kiểm tra `Prompt lúc inference là prefix của text training` đạt `True`.

## 2 · Train
Config: r=16, α=32, target=all-linear, lr=2e-4, epochs=1.0 · rows: 1040 (supervised 3.1% of tokens, 10,092,544 trainable params) · thời gian: 11.7 phút (130/130 steps trên Colab T4).
`train_loss` giảm về 0.05825 (step cuối loss = 0.004123), cho thấy adapter khớp tốt với định dạng token decision trên tập train. Tuy nhiên loss giảm chưa kết luận được model có giải đúng task trên tập held-out dev hay không vì cần đánh giá thực thi end-to-end (pass^k) ở Bước 3.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, n_tasks = 60)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (zero-shot, phần đã chạy xong) | zero | 0.0833 (pass@1 = 0.1222) | 14425 |
| base (few-shot) | few | chưa hoàn thành (hết runtime Colab) | — |
| adapted | zero | chưa hoàn thành (hết runtime Colab) | — |
| regression: sql | base → adapted | chưa hoàn thành (hết runtime Colab) | |

Kết luận: Chưa thể kết luận mức cải thiện của adapter so với baseline mạnh nhất và mức regression trên SQL vì Colab T4 bị ngắt/hết runtime GPU trong lúc chạy `steps/3_compare.py` (sau khi hoàn tất `results/base-tool-zero.json`), nên chưa sinh được `results/compare.json`, `results/base-tool-few.json`, `results/adapted-tool-zero.json` và các file `sql`.

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | chưa hoàn thành (thiếu Bước 3) |
| GGUF (export trên dev) | — | chưa hoàn thành (không chạy được Bước 4 khi thiếu `adapted-tool-zero.json`) |

Phần `steps/4_export.py` chưa thực hiện được trên dev slice vì phụ thuộc `results/adapted-tool-zero.json` từ Bước 3 và Colab T4 hết runtime GPU trước deadline.

## 5 · Điều chúng tôi chưa chắc
- Giới hạn phép đo hiện có: `results/base-tool-zero.json` mới phản ánh baseline zero-shot của `Qwen/Qwen3-0.6B` trên 60 dev task (`k = 3`, `temperature = 0.7`, nhãn `live`), chưa đủ để so sánh với `base-tool-few` và `adapted-tool-zero`.
- Do giới hạn thời gian và quota/runtime Colab T4 sát deadline (23h59 GMT+7), toàn bộ quá trình train LoRA (`adapters/n21-lora` trên Drive) và Bước 1 đã hoàn tất, nhưng Bước 3 (phần còn lại sau `base-tool-zero.json`) và Bước 4 chưa kịp chạy hoàn chỉnh nên báo cáo giữ nguyên trạng thái thực tế, không điền số ước lượng.
