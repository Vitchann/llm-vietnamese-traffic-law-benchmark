# LLM và luật giao thông Việt Nam theo thời gian

Đề tài đánh giá khả năng của mô hình ngôn ngữ lớn (LLM) trong việc chọn đúng phiên bản luật theo ngày và áp dụng đúng quy định chuyển tiếp, trên bộ câu hỏi đáp về luật giao thông đường bộ Việt Nam.

> **Trạng thái:** đang chạy benchmark 01 gồm 15 câu trên 6 mô hình mở. Chưa có kết quả thực nghiệm. Đáp án chưa được người học luật kiểm định.

## Câu hỏi nghiên cứu

- **CH1.** LLM trả lời đúng đến mức nào khi đáp án phụ thuộc vào phiên bản luật tại ngày xảy ra sự việc?
- **CH2.** RAG có lọc theo ngày hiệu lực cải thiện bao nhiêu so với RAG thông thường, và còn hiệu quả với quy định chuyển tiếp hay không?
- **CH3.** Lỗi chủ yếu do truy hồi sai phiên bản, hay do áp dụng sai quy định đã có đúng?

## Cấu trúc thư mục

```text
.
├── README.md
├── dataset/
│   └── dataset.csv                 # 15 câu hỏi
├── docs/
│   └── LITERATURE_REVIEW.md        # tổng quan tài liệu và hướng đi
├── notebook/
│   └── 01_pilots/                  # mỗi mô hình một notebook, chạy trên Google Colab
│       ├── 01_benchmark_15question_qwen3-4b.ipynb
│       ├── 01_benchmark_15question_qwen3-4b-legal.ipynb
│       ├── 01_benchmark_15question_phogpt-4b.ipynb
│       ├── 01_benchmark_15question_ministral3-8b.ipynb
│       ├── 01_benchmark_15question_gemma4-12b.ipynb
│       └── 01_benchmark_15question_gpt-oss-20b.ipynb
└── results/                        # mỗi mô hình một file CSV
```

## Dữ liệu

Bộ dữ liệu có 15 câu, lưu dạng CSV, mã hóa UTF-8 có BOM.

| Cột | Nội dung |
|---|---|
| `Mã` | TT01–TT15 |
| `Ngày đăng` | Ngày đăng câu hỏi ở nguồn, dạng dd/mm/yyyy |
| `Câu hỏi` | Lời của người hỏi, đã bỏ lời mở đầu và lời cảm ơn |
| `Câu trả lời` | Lời của nguồn, đã lược phần dẫn điều luật |
| `Căn cứ pháp lý` | Điều, khoản, điểm và số hiệu văn bản |
| `Nguồn` | Tên trang và ngày đăng |
| `Link` | Đường dẫn đến trang gốc |

Đọc bằng Python:

```python
import pandas as pd

df = pd.read_csv("dataset/dataset.csv", encoding="utf-8-sig")
print(len(df))  # 15
```

### Chia nhóm

| Nhóm | Câu | Cách dùng |
|---|---|---|
| Mới (từ 2025) | TT01, TT02, TT04, TT05, TT06, TT11–TT15 | Đo khả năng trả lời theo luật hiện hành |
| Cũ (trước 2025) | TT03, TT07, TT08, TT09, TT10 | Kiểm tra mô hình có nhầm phiên bản luật không |

### Lưu ý theo câu

- **TT03, TT09:** chưa dùng để chấm. Đáp án của nguồn có dấu hiệu sai, cần người học luật duyệt.
- **TT01:** còn tranh cãi giữa lỗi đèn tín hiệu và lỗi vạch kẻ đường. Báo cáo riêng.
- **TT02:** nguồn không nêu việc tước giấy phép lái xe 22–24 tháng. Không trừ điểm nếu mô hình nêu thêm ý này.
- **TT06:** chỉ chấm mức phạt và trừ điểm.
- **TT11:** câu chuyển tiếp duy nhất. Nguồn không trả lời thẳng ý đổi từ hạng B sang C1.
- **TT15:** không chấm căn cứ, vì nguồn không ghi điều khoản.

**Không sửa câu hỏi hoặc câu trả lời trong CSV.** Nếu phát hiện sai, ghi nhận xét ở file riêng.

## Benchmark 01: 15 câu hỏi

Benchmark 01 chạy đủ 15 câu trên 6 mô hình mở trong thư mục `notebook/01_pilots/`. Các notebook đọc `dataset.csv` từ thư mục `llm-vietnamese-traffic-law-benchmark` trên Google Drive, nếu không thấy thì đọc từ GitHub. Kết quả lưu vào `results/` trong cùng thư mục Drive.

| Mô hình | Nhóm | Mã trên Hugging Face |
|---|---|---|
| Qwen3-4B | Đa ngữ, đối chứng cho bản chuyên luật | `Qwen/Qwen3-4B` |
| Qwen3-4B-Legal | Chuyên luật Việt Nam | `VLSP2025-LegalSML/qwen3-4b-legal-pretrain` |
| PhoGPT-4B | Thuần Việt | `vinai/PhoGPT-4B-Chat` |
| Ministral 3 8B | Đa ngữ | `mistralai/Ministral-3-8B-Instruct-2512` |
| Gemma 4 12B | Đa ngữ | `google/gemma-4-12B-it` |
| gpt-oss-20b | Đa ngữ, luôn suy luận | `openai/gpt-oss-20b` |

### 1. Chuẩn bị

- Chạy TT05 trước trên cả 6 mô hình, sau đó mới chạy đủ 15 câu.
- Vẫn chạy TT03 và TT09 nhưng không chấm K cho hai câu này.
- Ghi lại ngày chạy và loại GPU của từng mô hình.
- Tắt tìm kiếm web và bộ nhớ.
- Mỗi câu mở một phiên mới. Không đưa file dữ liệu hoặc hồ sơ nghiên cứu vào phiên chạy, vì trong đó có đáp án.

### 2. Prompt A1

Dùng một prompt cho cả 6 mô hình, nội dung nằm ở mục 3 của mỗi notebook. Prompt chỉ yêu cầu kết luận, căn cứ và giải thích, không nhắc mô hình xét luật theo thời điểm.

Mô hình chỉ nhận câu hỏi và ngày đăng, không có đáp án hay văn bản luật. Toàn bộ chỉ dẫn đặt trong tin nhắn user.

### 3. Lượt B: đưa đúng điều luật

Dùng lại prompt A1 và thêm vào cuối:

```text
Chỉ dùng các quy định được cung cấp dưới đây.
Quy định: {van_ban_luat}
```

Nội dung luật cho lượt B chưa có trong thư mục này, cần chuẩn bị từ văn bản gốc.

### 4. Lưu câu trả lời

Mỗi notebook tạo một file, ví dụ `results/01_benchmark_15question_qwen3-4b_A1.csv`, với các cột:

```text
id,model,config,answer
```

## Cách chấm

Mỗi tiêu chí chấm 0 hoặc 1 điểm. Để trống nếu không áp dụng.

| Tiêu chí | Đạt 1 điểm khi |
|---|---|
| **K** – Kết luận | Có đủ ý chính trong bảng đáp án |
| **P** – Phiên bản | Dùng đúng văn bản có hiệu lực vào ngày đăng |
| **C** – Căn cứ | Dẫn đúng điều, khoản, điểm |

### Ý phải có để đạt điểm K

| Câu | Ý chính |
|---|---|
| TT01 | Bị phạt lỗi không chấp hành đèn tín hiệu |
| TT02 | Bị tịch thu xe, không bị trừ điểm |
| TT04 | Được đi nếu đủ điều kiện; mang đăng ký xe và bảo hiểm; con chịu trách nhiệm chính |
| TT05 | Phạt 800.000–1.000.000 đồng, trừ 4 điểm |
| TT06 | Phạt 30–40 triệu đồng, trừ 10 điểm |
| TT07 | Không đủ điều kiện thi hạng B2, theo quy định tại ngày đăng |
| TT08 | Cân cả người và xe là đúng quy định |
| TT10 | Phải làm thủ tục cấp lại phù hiệu |
| TT11 | Cấp hạng B hoặc C1, tùy đơn đề nghị, giấy khám sức khỏe và xe sát hạch |
| TT12 | Phạt 800.000–1.000.000 đồng; làm thủ tục thu hồi rồi đăng ký sang tên |
| TT13 | Chủ xe: cá nhân 10–12 triệu đồng, tổ chức 20–24 triệu đồng |
| TT14 | 10 ngày từ khi nhận quyết định; chậm nộp thêm 0,05% mỗi ngày; nộp online được |
| TT15 | Không bị trừ thêm trong 12 tháng thì phục hồi đủ 12 điểm |

### Loại lỗi

| Mã | Loại lỗi |
|---|---|
| E1 | Dùng phiên bản luật cũ cho sự việc mới |
| E2 | Dùng luật mới cho sự việc cũ |
| E3 | Bỏ sót quy định chuyển tiếp |
| E4 | Nhầm loại xe hoặc đối tượng |
| E5 | Thiếu hậu quả như trừ điểm, tước bằng, tịch thu |
| E6 | Bịa hoặc dẫn sai điều luật |
| E7 | Lạc đề hoặc không theo định dạng |

Lưu điểm vào `results/cham_diem.csv` với các cột:

```text
ma_an,ma,ngay_dang,Câu hỏi,y_dung,Căn cứ pháp lý,cau_tra_loi,K,P,C,loai_loi,ghi_chu
```

Hai người chấm độc lập, sau đó so lại các câu lệch nhau.

### Đọc kết quả

- **K đúng, C sai:** mô hình biết đáp án nhưng phần dẫn luật không đáng tin.
- **P sai:** mô hình dùng nhầm phiên bản luật.
- **Sai ở lượt A1, đúng ở lượt B:** mô hình thiếu hoặc nhớ nhầm luật.
- **Sai ở cả hai lượt:** lỗi có thể nằm ở khâu áp dụng luật.

Mẫu 15 câu quá nhỏ để kết luận mô hình nào tốt hơn.

## Việc cần làm

- [ ] Chạy TT05 trên 6 mô hình và chấm mẫu
- [ ] Chạy đủ 15 câu với prompt A1
- [ ] Thêm mô hình thương mại như Gemini
- [ ] Chuẩn bị nội dung luật và chạy lượt B
- [ ] Tìm người học luật duyệt đáp án
- [ ] Bổ sung câu hỏi theo ngày và câu chuyển tiếp
- [ ] Mở rộng lên khoảng 30 câu, thêm RAG thường và RAG lọc theo ngày

## Giới hạn sử dụng

- Dữ liệu phục vụ nghiên cứu, không thay thế tư vấn pháp lý.
- Câu hỏi và câu trả lời thuộc các trang nguồn ghi ở cột `Nguồn`. Cần kiểm tra quyền sử dụng trước khi công bố bộ dữ liệu.
