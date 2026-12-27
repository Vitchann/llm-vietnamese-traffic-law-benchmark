# Nhật ký nghiên cứu: LLM và luật giao thông Việt Nam theo thời gian

## TN1: Closed-book baseline (26–27/12/2026)

Mô hình chỉ nhận câu hỏi và ngày đăng, không có điều luật.

### Đã làm được

- Viết tổng quan, chốt câu hỏi nghiên cứu CH1–CH3 (`LITERATURE_REVIEW.md`).
- Xây bộ 15 câu hỏi thật, 10 câu từ 2025 và 5 câu cũ hơn (`dataset/dataset.csv`).
- Viết notebook chạy từng mô hình, dùng chung một prompt (`notebook/01_pilots/`).
- Chốt cách chấm K, P, C và các độ đo (`EVALUATION.md`).
- Chạy xong 4 mô hình và chấm nháp (`results/`, `PILOT_01_RESULTS.md`).

### Chưa thành công

| Việc | Vấn đề | Xử lý |
|---|---|---|
| PhoGPT-4B-Chat | Sinh văn bản vô nghĩa | Tạm bỏ |
| Gemini 3.8 Flash | Máy chủ quá tải (lỗi 503) | Tạm bỏ |
| VNLegal-Qwen2.5-7B | 12/15 câu bị lặp; lần chạy đang dùng đã tắt chống lặp | Vẫn giữ kết quả, ghi rõ thiết lập |
| Cả 4 mô hình | Không câu nào trả lời đúng hoàn toàn | Làm TN2 để tìm nguyên nhân |

### Kết quả (cập nhật vào bảng này)

Điểm chấm nháp, chưa có người chấm độc lập.

| Mô hình | Trạng thái | K | P | C |
|---|---|---|---|---|
| gpt-oss-20b | Xong | 2/13 | 0/14 | 0/13 |
| Qwen3-4B-Legal | Xong | 1,5/13 | 1/14 | 0/13 |
| Ministral-3-8B | Xong | 1,5/13 | 0/14 | 0/13 |
| VNLegal-Qwen2.5-7B | Xong | 0/13 | 0/14 | 0/13 |
| Qwen3-4B | Chưa chạy | | | |
| Qwen2.5-7B-Instruct | Chưa chạy | | | |
| DeepSeek-R1-Distill-Qwen-7B | Chưa chạy | | | |
| Gemma 4 12B | Chưa chạy (cần GPU lớn hơn T4) | | | |

### Còn lại của TN1

- [ ] Chạy 4 mô hình chưa có kết quả.
- [ ] Người học luật duyệt đáp án, nhất là TT01, TT03, TT09.
- [ ] Ba người chấm độc lập, tính độ đồng thuận.
- [ ] Kiểm tra file VNLegal `_A1.csv` trên Drive có trùng bản `_norep` không.

## TN2: Oracle context (29–30/12/2026, đang chuẩn bị)

Giống TN1, chỉ thêm đúng điều luật vào prompt. Mục đích: biết mô hình sai vì **thiếu luật** hay vì **áp dụng sai**.

### Đã chuẩn bị

- Điều luật cho 5 câu TT02, TT05, TT11, TT13, TT15 (`dataset/law_context_D1.csv`).
- Notebook cho Qwen3-4B-Legal, Ministral-3-8B, gpt-oss-20b (`notebook/02_law_context/`).
- Chạy thử TT05 với Qwen3-4B-Legal: đúng mức phạt, sai số điểm bị trừ (02 thay vì 04).
- Bắt đầu soạn điều luật cho đủ 15 câu, mới được 6 câu (`dataset/law_context_D1_full.csv`).

### Kết quả 5 câu (cập nhật sau)

| Mô hình | K | P | C | So với TN1 |
|---|---|---|---|---|
| Qwen3-4B-Legal | | | | |
| Ministral-3-8B | | | | |
| gpt-oss-20b | | | | |

### Việc cần làm

- [ ] Đối chiếu `law_context_D1.md` với văn bản gốc.
- [ ] Chạy đủ 5 câu cho 3 mô hình.
- [ ] Chấm và so với TN1.
- [ ] Lấy văn bản luật cho 9 câu còn thiếu.

## Sau TN2

Thử D2 (thêm quy tắc trả lời kiểu luật sư), D3 (thêm điều khoản chuyển tiếp), rồi làm RAG.
