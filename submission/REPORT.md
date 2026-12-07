# LAB 21 · Báo cáo (1 trang)

Nhóm: Lý Hà Trân Trân (cá nhân) · Máy: Kaggle GPU T4 (chạy 1 GPU, `CUDA_VISIBLE_DEVICES=0`) · Adapter: live, tự train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3B-Track3-Day21-LyHaTranTran-2A202603968-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://huggingface.co/tranha16105/lab21-n21-lora (thư mục `adapter/` · file `n21-Q4_K_M.gguf`; f16 và Q8_0 không upload vì nặng) · Công cụ AI đã dùng: Claude Code (hướng dẫn chạy trên Kaggle, sửa lỗi môi trường, soạn nhận xét và báo cáo từ file trong `results/`)

## 1 · Mask audit
Ở row mẫu (A-0002, quyết định 3/4), chỉ 37 / 1194 token (3,1%) mang loss: đúng một khối `<tool_call>…</tool_call><|im_end|>` là quyết định cuối. System prompt, câu hỏi, các lượt gọi tool trước và mọi `<tool_response>` bị loại, vì tool result là lời của database chứ không phải của model; train lên đó sẽ dạy model tự bịa observation. Prompt lúc inference là prefix của text train (True); render cả trajectory thì chỉ 1/4 lượt khớp prefix, nên dữ liệu được tách mỗi quyết định một dòng.

## 2 · Train
Config: LoRA r=16, α=32, dropout 0.05, all-linear, lr 2e-4, 1 epoch, effective batch 8, max_length 1536, seed 21, fp16 trên T4 (10,1 M / 606 M tham số train được) · rows: 1040 (1058 trajectory → 782 sau lọc verdict → 727 sau khử trùng → 1040 dòng quyết định; 360 task train tool, tách theo `task_id`, dev không vào train) · thời gian: 11,8 phút (130 step). Chi tiết: `results/train_meta.json`.
Loss giảm từ 0.65 (step 5) xuống ~0.005 (step 130), nhưng chỉ đo việc chép lại đúng token trên 3,1% token được supervise của dữ liệu train; nó không nói model có gọi tool đúng thứ tự và làm đúng state cuối trên task dev mới hay không, nên không dùng loss để kết luận. Bước 3 mới trả lời câu đó.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3)

60 dev task mỗi contract, temperature 0.7, tất cả run đều live.

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 | 13700 |
| adapted | zero | 0.88 | 3540 |
| regression: contract còn lại | base → adapted | 0.15 → 0.22 | |

(base zero: pass^k 0.07, 17387 tok/solved. Regression = SQL, cùng prompt few-shot, chỉ khác adapter; format hợp lệ 0.65 → 0.96.)

Kết luận: trên contract A (tool-call), adapter zero-shot thắng rõ prompt mạnh nhất của base (few-shot): pass^3 0.27 → 0.88, và tốn ít token hơn ~3,9 lần cho mỗi task giải được (prompt ngắn hơn vì không cần ví dụ, ít lượt hỏng hơn). Contract B (SQL, không train) không bị hỏng: pass^3 0.15 → 0.22 (+0.07), chủ yếu do tỉ lệ trả lời đúng định dạng tăng; với 60 task và k = 3, mức tăng này nằm trong sai số nên chỉ kết luận được là "không thấy regression", không kết luận adapter làm SQL tốt hơn.

## 4 · Export
Dev slice 30 task đầu, k = 3, llama-server `--jinja` chạy trên GPU (`-ngl 99`).

| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.93 |
| n21-f16.gguf | 1198 | 0.97 |
| n21-Q8_0.gguf | 639 | 0.90 |
| n21-Q4_K_M.gguf | 397 | 0.87 |

(pass^1: HF 0.97 · f16 0.98 · Q8_0 0.97 · Q4_K_M 0.92; format hợp lệ 1.00 ở cả bốn; cùng task IDs.)

Export sang f16 không làm mất điểm (0.93 → 0.97, chênh 1 task). Quantize có xu hướng làm giảm nhẹ: Q8_0 0.90 (−1 task so với HF), Q4_K_M 0.87 (−2 task, pass^1 giảm 0.97 → 0.92) trong khi file nhỏ hơn 3 lần so với f16; với 30 task, k = 3 thì mức giảm này chưa vượt khỏi nhiễu, nhưng chiều giảm theo mức nén là nhất quán. Chat template nằm trong GGUF (4168 ký tự, `template_in_gguf: true`) và được llama-server dùng qua `--jinja`, nên định dạng tool-call vẫn đúng 100%.

## 5 · Điều chúng tôi chưa chắc
- Một seed train (21), một lần chạy đánh giá; 60 dev task / contract, k = 3, temperature 0.7: chênh lệch vài phần trăm (ví dụ SQL +0.07, f16 0.93 → 0.97 = 1 task) có thể chỉ là nhiễu lấy mẫu.
- Bước 3 chạy với `--batch 2` (thay vì 16) để tránh hết VRAM trên T4; batch chỉ đổi cách gom prompt khi sinh, nhưng seed sinh theo batch nên kết quả từng lượt không tái lập y hệt với batch khác.
- Export chỉ đo 30/60 task dev. Bản llama.cpp CUDA trên Kaggle lúc đầu không nhận GPU (thiếu đường dẫn thư viện CUDA, đã sửa bằng `LD_LIBRARY_PATH`): lần chạy đầu trên CPU, f16 mất 991 s; sau khi sửa, cả ba file chạy lại trên GPU (~40 s/file) và `results/export.json` là lần chạy GPU đó. Môi trường Kaggle bị restart nhiều lần nên các bước được chạy ở các session khác nhau (cùng adapter, cùng task IDs).
- Dev task cùng phân phối với task train (cùng thế giới LogiX, cùng 5 luật), nên điểm cao ở đây chưa nói model tổng quát ra tình huống ngoài phân phối.
