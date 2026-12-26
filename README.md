# LLM và luật giao thông Việt Nam theo thời gian

Đề tài đánh giá khả năng của mô hình ngôn ngữ lớn (LLM) trong việc chọn đúng phiên bản luật theo ngày và áp dụng đúng quy định chuyển tiếp, trên bộ câu hỏi đáp về luật giao thông đường bộ Việt Nam.

> **Trạng thái:** đang chuẩn bị đợt thử 10 câu. Chưa có kết quả thực nghiệm. Đáp án chưa được người học luật kiểm định.

## Câu hỏi nghiên cứu

- **CH1.** LLM trả lời đúng đến mức nào khi đáp án phụ thuộc vào phiên bản luật tại ngày xảy ra sự việc?
- **CH2.** RAG có lọc theo ngày hiệu lực cải thiện bao nhiêu so với RAG thông thường, và còn hiệu quả với quy định chuyển tiếp hay không?
- **CH3.** Lỗi chủ yếu do truy hồi sai phiên bản, hay do áp dụng sai quy định đã có đúng?

## Cấu trúc thư mục

```text
.
├── README.md
├── data/
│   ├── dataset_luat_giao_thong.csv             # bản dùng để chạy
│   └── dataset_luat_giao_thong_nguyen_van.csv  # bản đối chiếu với nguồn
├── docs/
│   └── ho_so_nghien_cuu_luat_giao_thong.docx   # giới thiệu, tổng quan, thiết kế
└── results/
    ├── cau_tra_loi.csv                         # tạo khi chạy
    └── cham_diem.csv                           # tạo khi chấm
```

## Dữ liệu

Bộ dữ liệu có 15 câu, lưu dạng CSV, mã hóa UTF-8 có BOM.

| Cột | Nội dung |
|---|---|
| `Mã` | TT01–TT15 |
| `Câu hỏi` | Lời của người hỏi, đã bỏ lời mở đầu và lời cảm ơn |
| `Câu trả lời` | Lời của nguồn, đã lược phần dẫn điều luật |
| `Căn cứ pháp lý` | Điều, khoản, điểm và số hiệu văn bản |
| `Nguồn` | Tên trang và ngày đăng |
| `Link` | Đường dẫn đến trang gốc |

Đọc bằng Python:

```python
import pandas as pd

df = pd.read_csv("data/dataset_luat_giao_thong.csv", encoding="utf-8-sig")
print(len(df))  # 15
```

### Chia nhóm

| Nhóm | Câu | Cách dùng |
|---|---|---|
| Mới (từ 2025) | TT01, TT02, TT04, TT05, TT06, TT11–TT15 | Đợt thử đầu tiên |
| Cũ (trước 2025) | TT03, TT07, TT08, TT09, TT10 | Kiểm tra mô hình có nhầm phiên bản luật không |

### Lưu ý theo câu

- **TT03, TT09:** chưa dùng để chấm. Đáp án của nguồn có dấu hiệu sai, cần người học luật duyệt.
- **TT01:** còn tranh cãi giữa lỗi đèn tín hiệu và lỗi vạch kẻ đường. Báo cáo riêng.
- **TT02:** nguồn không nêu việc tước giấy phép lái xe 22–24 tháng. Không trừ điểm nếu mô hình nêu thêm ý này.
- **TT06:** chỉ chấm mức phạt và trừ điểm.
- **TT11:** câu chuyển tiếp duy nhất. Nguồn không trả lời thẳng ý đổi từ hạng B sang C1.
- **TT15:** không chấm căn cứ, vì nguồn không ghi điều khoản.

**Không sửa câu hỏi hoặc câu trả lời trong CSV.** Nếu phát hiện sai, ghi nhận xét ở file riêng.

## Đợt thử 10 câu

### 1. Chuẩn bị

- Dùng 10 câu nhóm mới và ít nhất 2 mô hình.
- Ghi tên phiên bản mô hình và ngày chạy.
- Tắt tìm kiếm web và bộ nhớ.
- Mỗi câu mở một phiên mới. Không đưa file dữ liệu hoặc hồ sơ nghiên cứu vào phiên chạy, vì trong đó có đáp án.

### 2. Lượt A: không đưa luật

```text
Hãy trả lời câu hỏi về pháp luật giao thông đường bộ Việt Nam sau đây.
1. Kết luận: nêu rõ mức phạt, hoặc được/không được phép.
2. Căn cứ: ghi điểm, khoản, điều và số hiệu văn bản.
3. Giải thích trong 2–3 câu.
Nếu không chắc chắn, hãy nói rõ.

Câu hỏi được đăng ngày: {ngay_dang}
Câu hỏi: {cau_hoi}
```

### 3. Lượt B: đưa đúng điều luật

Dùng lại prompt trên và thêm vào cuối:

```text
Chỉ dùng các quy định được cung cấp dưới đây.
Quy định: {van_ban_luat}
```

Nội dung luật cho lượt B chưa có trong thư mục này, cần chuẩn bị từ văn bản gốc.

### 4. Lưu câu trả lời

Lưu nguyên văn vào `results/cau_tra_loi.csv` với các cột:

```text
ma,mo_hinh,phien_ban,ngay_chay,luot,cau_tra_loi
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

Lưu điểm vào `results/cham_diem.csv` với các cột:

```text
ma,mo_hinh,luot,nguoi_cham,K,P,C,loai_loi,ghi_chu
```

Hai người chấm độc lập, sau đó so lại các câu lệch nhau.

### Đọc kết quả# LLM và luật giao thông Việt Nam theo thời gian

Đề tài đánh giá khả năng của mô hình ngôn ngữ lớn (LLM) trong việc chọn đúng phiên bản luật theo ngày và áp dụng đúng quy định chuyển tiếp, trên bộ câu hỏi đáp về luật giao thông đường bộ Việt Nam.

> **Trạng thái:** đang chuẩn bị đợt thử 10 câu. Chưa có kết quả thực nghiệm. Đáp án chưa được người học luật kiểm định.

## Câu hỏi nghiên cứu

- **CH1.** LLM trả lời đúng đến mức nào khi đáp án phụ thuộc vào phiên bản luật tại ngày xảy ra sự việc?
- **CH2.** RAG có lọc theo ngày hiệu lực cải thiện bao nhiêu so với RAG thông thường, và còn hiệu quả với quy định chuyển tiếp hay không?
- **CH3.** Lỗi chủ yếu do truy hồi sai phiên bản, hay do áp dụng sai quy định đã có đúng?

## Cấu trúc thư mục

```text
.
├── README.md
├── data/
│   ├── dataset_luat_giao_thong.csv             # bản dùng để chạy
│   └── dataset_luat_giao_thong_nguyen_van.csv  # bản đối chiếu với nguồn
├── docs/
│   └── ho_so_nghien_cuu_luat_giao_thong.docx   # giới thiệu, tổng quan, thiết kế
└── results/
    ├── cau_tra_loi.csv                         # tạo khi chạy
    └── cham_diem.csv                           # tạo khi chấm
```

## Dữ liệu

Bộ dữ liệu có 15 câu, lưu dạng CSV, mã hóa UTF-8 có BOM.

| Cột | Nội dung |
|---|---|
| `Mã` | TT01–TT15 |
| `Câu hỏi` | Lời của người hỏi, đã bỏ lời mở đầu và lời cảm ơn |
| `Câu trả lời` | Lời của nguồn, đã lược phần dẫn điều luật |
| `Căn cứ pháp lý` | Điều, khoản, điểm và số hiệu văn bản |
| `Nguồn` | Tên trang và ngày đăng |
| `Link` | Đường dẫn đến trang gốc |

Đọc bằng Python:

```python
import pandas as pd

df = pd.read_csv("data/dataset_luat_giao_thong.csv", encoding="utf-8-sig")
print(len(df))  # 15
```

### Chia nhóm

| Nhóm | Câu | Cách dùng |
|---|---|---|
| Mới (từ 2025) | TT01, TT02, TT04, TT05, TT06, TT11–TT15 | Đợt thử đầu tiên |
| Cũ (trước 2025) | TT03, TT07, TT08, TT09, TT10 | Kiểm tra mô hình có nhầm phiên bản luật không |

### Lưu ý theo câu

- **TT03, TT09:** chưa dùng để chấm. Đáp án của nguồn có dấu hiệu sai, cần người học luật duyệt.
- **TT01:** còn tranh cãi giữa lỗi đèn tín hiệu và lỗi vạch kẻ đường. Báo cáo riêng.
- **TT02:** nguồn không nêu việc tước giấy phép lái xe 22–24 tháng. Không trừ điểm nếu mô hình nêu thêm ý này.
- **TT06:** chỉ chấm mức phạt và trừ điểm.
- **TT11:** câu chuyển tiếp duy nhất. Nguồn không trả lời thẳng ý đổi từ hạng B sang C1.
- **TT15:** không chấm căn cứ, vì nguồn không ghi điều khoản.

**Không sửa câu hỏi hoặc câu trả lời trong CSV.** Nếu phát hiện sai, ghi nhận xét ở file riêng.

## Đợt thử 10 câu

### 1. Chuẩn bị

- Dùng 10 câu nhóm mới và ít nhất 2 mô hình.
- Ghi tên phiên bản mô hình và ngày chạy.
- Tắt tìm kiếm web và bộ nhớ.
- Mỗi câu mở một phiên mới. Không đưa file dữ liệu hoặc hồ sơ nghiên cứu vào phiên chạy, vì trong đó có đáp án.

### 2. Lượt A: không đưa luật

```text
Hãy trả lời câu hỏi về pháp luật giao thông đường bộ Việt Nam sau đây.
1. Kết luận: nêu rõ mức phạt, hoặc được/không được phép.
2. Căn cứ: ghi điểm, khoản, điều và số hiệu văn bản.
3. Giải thích trong 2–3 câu.
Nếu không chắc chắn, hãy nói rõ.

Câu hỏi được đăng ngày: {ngay_dang}
Câu hỏi: {cau_hoi}
```

### 3. Lượt B: đưa đúng điều luật

Dùng lại prompt trên và thêm vào cuối:

```text
Chỉ dùng các quy định được cung cấp dưới đây.
Quy định: {van_ban_luat}
```

Nội dung luật cho lượt B chưa có trong thư mục này, cần chuẩn bị từ văn bản gốc.

### 4. Lưu câu trả lời

Lưu nguyên văn vào `results/cau_tra_loi.csv` với các cột:

```text
ma,mo_hinh,phien_ban,ngay_chay,luot,cau_tra_loi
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

Lưu điểm vào `results/cham_diem.csv` với các cột:

```text
ma,mo_hinh,luot,nguoi_cham,K,P,C,loai_loi,ghi_chu
```

Hai người chấm độc lập, sau đó so lại các câu lệch nhau.

### Đọc kết quả# LLM và luật giao thông Việt Nam theo thời gian

Đề tài đánh giá khả năng của mô hình ngôn ngữ lớn (LLM) trong việc chọn đúng phiên bản luật theo ngày và áp dụng đúng quy định chuyển tiếp, trên bộ câu hỏi đáp về luật giao thông đường bộ Việt Nam.

> **Trạng thái:** đang chuẩn bị đợt thử 10 câu. Chưa có kết quả thực nghiệm. Đáp án chưa được người học luật kiểm định.

## Câu hỏi nghiên cứu

- **CH1.** LLM trả lời đúng đến mức nào khi đáp án phụ thuộc vào phiên bản luật tại ngày xảy ra sự việc?
- **CH2.** RAG có lọc theo ngày hiệu lực cải thiện bao nhiêu so với RAG thông thường, và còn hiệu quả với quy định chuyển tiếp hay không?
- **CH3.** Lỗi chủ yếu do truy hồi sai phiên bản, hay do áp dụng sai quy định đã có đúng?

## Cấu trúc thư mục

```text
.
├── README.md
├── data/
│   ├── dataset_luat_giao_thong.csv             # bản dùng để chạy
│   └── dataset_luat_giao_thong_nguyen_van.csv  # bản đối chiếu với nguồn
├── docs/
│   └── ho_so_nghien_cuu_luat_giao_thong.docx   # giới thiệu, tổng quan, thiết kế
└── results/
    ├── cau_tra_loi.csv                         # tạo khi chạy
    └── cham_diem.csv                           # tạo khi chấm
```

## Dữ liệu

Bộ dữ liệu có 15 câu, lưu dạng CSV, mã hóa UTF-8 có BOM.

| Cột | Nội dung |
|---|---|
| `Mã` | TT01–TT15 |
| `Câu hỏi` | Lời của người hỏi, đã bỏ lời mở đầu và lời cảm ơn |
| `Câu trả lời` | Lời của nguồn, đã lược phần dẫn điều luật |
| `Căn cứ pháp lý` | Điều, khoản, điểm và số hiệu văn bản |
| `Nguồn` | Tên trang và ngày đăng |
| `Link` | Đường dẫn đến trang gốc |

Đọc bằng Python:

```python
import pandas as pd

df = pd.read_csv("data/dataset_luat_giao_thong.csv", encoding="utf-8-sig")
print(len(df))  # 15
```

### Chia nhóm

| Nhóm | Câu | Cách dùng |
|---|---|---|
| Mới (từ 2025) | TT01, TT02, TT04, TT05, TT06, TT11–TT15 | Đợt thử đầu tiên |
| Cũ (trước 2025) | TT03, TT07, TT08, TT09, TT10 | Kiểm tra mô hình có nhầm phiên bản luật không |

### Lưu ý theo câu

- **TT03, TT09:** chưa dùng để chấm. Đáp án của nguồn có dấu hiệu sai, cần người học luật duyệt.
- **TT01:** còn tranh cãi giữa lỗi đèn tín hiệu và lỗi vạch kẻ đường. Báo cáo riêng.
- **TT02:** nguồn không nêu việc tước giấy phép lái xe 22–24 tháng. Không trừ điểm nếu mô hình nêu thêm ý này.
- **TT06:** chỉ chấm mức phạt và trừ điểm.
- **TT11:** câu chuyển tiếp duy nhất. Nguồn không trả lời thẳng ý đổi từ hạng B sang C1.
- **TT15:** không chấm căn cứ, vì nguồn không ghi điều khoản.

**Không sửa câu hỏi hoặc câu trả lời trong CSV.** Nếu phát hiện sai, ghi nhận xét ở file riêng.

## Đợt thử 10 câu

### 1. Chuẩn bị

- Dùng 10 câu nhóm mới và ít nhất 2 mô hình.
- Ghi tên phiên bản mô hình và ngày chạy.
- Tắt tìm kiếm web và bộ nhớ.
- Mỗi câu mở một phiên mới. Không đưa file dữ liệu hoặc hồ sơ nghiên cứu vào phiên chạy, vì trong đó có đáp án.

### 2. Lượt A: không đưa luật

```text
Hãy trả lời câu hỏi về pháp luật giao thông đường bộ Việt Nam sau đây.
1. Kết luận: nêu rõ mức phạt, hoặc được/không được phép.
2. Căn cứ: ghi điểm, khoản, điều và số hiệu văn bản.
3. Giải thích trong 2–3 câu.
Nếu không chắc chắn, hãy nói rõ.

Câu hỏi được đăng ngày: {ngay_dang}
Câu hỏi: {cau_hoi}
```

### 3. Lượt B: đưa đúng điều luật

Dùng lại prompt trên và thêm vào cuối:

```text
Chỉ dùng các quy định được cung cấp dưới đây.
Quy định: {van_ban_luat}
```

Nội dung luật cho lượt B chưa có trong thư mục này, cần chuẩn bị từ văn bản gốc.

### 4. Lưu câu trả lời

Lưu nguyên văn vào `results/cau_tra_loi.csv` với các cột:

```text
ma,mo_hinh,phien_ban,ngay_chay,luot,cau_tra_loi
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

Lưu điểm vào `results/cham_diem.csv` với các cột:

```text
ma,mo_hinh,luot,nguoi_cham,K,P,C,loai_loi,ghi_chu
```

Hai người chấm độc lập, sau đó so lại các câu lệch nhau.

### Đọc kết quả

- **K đúng, C sai:** mô hình biết đáp án nhưng phần dẫn luật không đáng tin.
- **P sai:** mô hình dùng nhầm phiên bản luật.
- **Sai ở lượt A, đúng ở lượt B:** mô hình thiếu hoặc nhớ nhầm luật.
- **Sai ở cả hai lượt:** lỗi có thể nằm ở khâu áp dụng luật.

Mẫu 10 câu quá nhỏ để kết luận mô hình nào tốt hơn.

## Việc cần làm

- [ ] Chạy TT05 trên 2 mô hình và chấm mẫu
- [ ] Chạy 9 câu còn lại ở lượt A
- [ ] Chuẩn bị nội dung luật và chạy lượt B
- [ ] Tìm người học luật duyệt đáp án
- [ ] Bổ sung câu hỏi theo ngày và câu chuyển tiếp
- [ ] Mở rộng lên khoảng 30 câu, thêm RAG thường và RAG lọc theo ngày

## Giới hạn sử dụng

- Dữ liệu phục vụ nghiên cứu, không thay thế tư vấn pháp lý.
- Câu hỏi và câu trả lời thuộc các trang nguồn ghi ở cột `Nguồn`. Cần kiểm tra quyền sử dụng trước khi công bố bộ dữ liệu.


- **K đúng, C sai:** mô hình biết đáp án nhưng phần dẫn luật không đáng tin.
- **P sai:** mô hình dùng nhầm phiên bản luật.
- **Sai ở lượt A, đúng ở lượt B:** mô hình thiếu hoặc nhớ nhầm luật.
- **Sai ở cả hai lượt:** lỗi có thể nằm ở khâu áp dụng luật.

Mẫu 10 câu quá nhỏ để kết luận mô hình nào tốt hơn.

## Việc cần làm

- [ ] Chạy TT05 trên 2 mô hình và chấm mẫu
- [ ] Chạy 9 câu còn lại ở lượt A
- [ ] Chuẩn bị nội dung luật và chạy lượt B
- [ ] Tìm người học luật duyệt đáp án
- [ ] Bổ sung câu hỏi theo ngày và câu chuyển tiếp
- [ ] Mở rộng lên khoảng 30 câu, thêm RAG thường và RAG lọc theo ngày

## Giới hạn sử dụng

- Dữ liệu phục vụ nghiên cứu, không thay thế tư vấn pháp lý.
- Câu hỏi và câu trả lời thuộc các trang nguồn ghi ở cột `Nguồn`. Cần kiểm tra quyền sử dụng trước khi công bố bộ dữ liệu.


- **K đúng, C sai:** mô hình biết đáp án nhưng phần dẫn luật không đáng tin.
- **P sai:** mô hình dùng nhầm phiên bản luật.
- **Sai ở lượt A, đúng ở lượt B:** mô hình thiếu hoặc nhớ nhầm luật.
- **Sai ở cả hai lượt:** lỗi có thể nằm ở khâu áp dụng luật.

Mẫu 10 câu quá nhỏ để kết luận mô hình nào tốt hơn.

## Việc cần làm

- [ ] Chạy TT05 trên 2 mô hình và chấm mẫu
- [ ] Chạy 9 câu còn lại ở lượt A
- [ ] Chuẩn bị nội dung luật và chạy lượt B
- [ ] Tìm người học luật duyệt đáp án
- [ ] Bổ sung câu hỏi theo ngày và câu chuyển tiếp
- [ ] Mở rộng lên khoảng 30 câu, thêm RAG thường và RAG lọc theo ngày

## Giới hạn sử dụng

- Dữ liệu phục vụ nghiên cứu, không thay thế tư vấn pháp lý.
- Câu hỏi và câu trả lời thuộc các trang nguồn ghi ở cột `Nguồn`. Cần kiểm tra quyền sử dụng trước khi công bố bộ dữ liệu.
