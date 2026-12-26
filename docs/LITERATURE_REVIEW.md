# Literature review: LLM và luật giao thông theo thời gian

Hỏi đáp luật Việt Nam, chatbot giao thông và đánh giá luật theo thời gian đều đã có người làm. Phần còn thiếu là một bộ dữ liệu luật Việt Nam được người học luật kiểm định, đo riêng khả năng chọn đúng phiên bản luật và áp dụng đúng quy định chuyển tiếp.

## 1. Bức tranh chung

Các công trình được chọn chia thành ba nhóm: dữ liệu và cách đánh giá, luật giao thông Việt Nam, và luật theo thời gian. Nhóm thứ ba gần nhất với đề tài về phương pháp, nhóm thứ hai gần nhất về lĩnh vực.

| Công trình | Hướng làm | Quy mô | Nhiều phiên bản luật | Quy định chuyển tiếp |
| --- | --- | --- | --- | --- |
| VLQA (2025) | Dataset hỏi đáp luật Việt Nam | 3.129 bộ ba | Không | Không nêu |
| VLegal-Bench (2026) | Benchmark 22 tác vụ luật Việt Nam | 10.450 mẫu | Chỉ quan hệ giữa văn bản | Không nêu |
| SearchFireSafety (2026) | Truy hồi theo dẫn chiếu, khả năng từ chối | 876 câu thật, 3.395 câu tổng hợp | Không | Không nêu |
| ViLegalLM (2026) | Mô hình ngôn ngữ cho luật Việt Nam | Kho 16 GB, 10 benchmark | Không | Không nêu |
| ViLegalNLI (2026) | Suy diễn trên văn bản luật | 42.012 cặp | Không | Không nêu |
| Bui và Tran (2026) | Truy vết trích dẫn bằng đồ thị | 109.543 hỏi đáp | Có, ở mức trích dẫn | Không nêu |
| Nghiem và cs. (2026) | RAG luật giao thông | 100 truy vấn | Chỉ chọn luật hiện hành | Bỏ sót ở ví dụ bằng A1 |
| Đồ án CS217 (2026) | Luật suy diễn, tra mức phạt theo ngày | 300 trường hợp, 61 câu | 4 trường hợp | Theo ngày vi phạm |
| vietnam-traffic-rag (2026) | Truy hồi luật giao thông theo ngày | 76 câu | 21 câu, từ 2025 | 2 câu cùng một ý |
| Prior và cs. (2026) | Lỗi thời gian, luật Đức | 312 câu | Có | Không nêu |
| Yao và cs. (2026) | Truy hồi luật đang có hiệu lực, Hoa Kỳ | 805 cặp, 3.220 câu | Có | Chủ động loại trừ |
| TALD-Bench (2026) | Chọn phiên bản luật áp dụng, Trung Quốc | 51.956 bản án | Có | 8 câu kiến thức về áp dụng chuyển tiếp |
| NitiBench+ (2026) | Hỏi đáp theo ngày phán quyết, Thái Lan | 1.670 mục | Có | Không nêu |
| Cymbler và cs. (2026) | Trích dẫn sai phiên bản, luật thuế Pháp | 221 câu | Có | Không nêu |

“Không nêu” nghĩa là phần đã đọc không đề cập, không khẳng định công trình chắc chắn không làm.

## 2. Dữ liệu và cách đánh giá hỏi đáp luật

Nhóm này cho thấy cách xây dữ liệu đáng tin và cách chấm điểm. Hầu hết đều coi luật là một ảnh chụp tại một thời điểm.

### 2.1. VLQA: dataset hỏi đáp luật Việt Nam

[Nguyen T.-M. và cs., 2025](https://arxiv.org/abs/2507.19995)

- **Hướng làm:** thu thập 427.310 câu hỏi từ trang tư vấn luật, lọc còn 15.842. Năm sinh viên luật gán nhãn 3.180 mẫu, mỗi mẫu hai người làm độc lập, một chuyên gia duyệt. Kết quả là 3.129 bộ ba câu hỏi – điều luật – câu trả lời, trên kho 59.636 điều.
- **Thực nghiệm:** chia train, validation, test theo tỷ lệ 7:1:2. Truy hồi so BM25, SBERT, BGE-M3 và mBERT tinh chỉnh. Hỏi đáp so mô hình trích xuất, mô hình sinh tinh chỉnh, và LLM có hoặc không có ví dụ mẫu (Qwen2.5, Llama 3, GPT-4o, GPT-4o-mini, DeepSeek-V3).
- **Đánh giá:** Recall@k, F2, MRR, nDCG cho truy hồi; ROUGE, BERTScore và người có chuyên môn luật cho câu trả lời.
- **Kết quả:** BGE-M3 đạt Recall@10 là 0,7814, BM25 đạt 0,6139. GPT-4o-mini với hai ví dụ dẫn đầu, BERTScore 0,8339. Qwen2.5-14B có ROUGE cao hơn PhoBERT nhưng nhiều lỗi hơn, 52 so với 45 trên 100 mẫu.
- **Hạn chế:** không báo cáo hệ số κ. Mẫu dẫn luật hết hiệu lực bị loại hoặc cập nhật.
- **Điều học được:** chuyên gia phải sửa 25,82% mẫu thô, nên không thể dùng thẳng câu trả lời trên web làm đáp án chuẩn. Không nên chấm chỉ bằng ROUGE.
- **Gap còn lại:** không kiểm tra được câu hỏi về luật ở thời điểm trước đây.

### 2.2. VLegal-Bench: đánh giá kiến thức luật Việt Nam

[Dong N. T. và cs., NeurIPS 2026](https://arxiv.org/abs/2512.14554)

- **Hướng làm:** 22 tác vụ theo năm cấp độ nhận thức, 10.450 mẫu. Đội gán nhãn gồm 3 chuyên gia cấp cao và 8 chuyên gia trẻ, phải khớp ít nhất 85% với bộ mẫu thử trước khi làm.
- **Thực nghiệm:** 23 mô hình, chạy không ví dụ và một ví dụ mẫu, có và không có chuỗi suy luận, nhiệt độ bằng 0. Bài cũng thử RAG.
- **Đánh giá:** Accuracy, F1, ROUGE-L, BERTScore và đối chiếu với chuyên gia.
- **Kết quả:** đồng thuận gán nhãn 92,39%, κ = 0,89. Dự đoán điều, khoản tốt nhất đạt 59,83%. Quan hệ sửa đổi, thay thế giữa văn bản: mọi mô hình dưới 28%, trong khi đoán ngẫu nhiên khoảng 25%.
- **Hạn chế:** tác giả thừa nhận benchmark là tĩnh, một số mẫu có thể lỗi thời khi luật đổi. Phần lớn là trắc nghiệm hoặc phân loại.
- **Điều học được:** quy trình thử nhãn, đo κ rồi mới gán chính thức. Điểm tự động chỉ tương quan 0,44–0,66 với chuyên gia.
- **Gap còn lại:** hỏi về quan hệ giữa văn bản, chưa hỏi một tình huống cụ thể phải áp dụng văn bản nào.

### 2.3. SearchFireSafety: thiếu căn cứ thì phải biết từ chối

[Chae K. và cs., ACL 2026](https://aclanthology.org/2026.acl-long.2112/)

- **Hướng làm:** 876 câu hỏi thật về phòng cháy của Hàn Quốc và 3.395 câu tổng hợp, mỗi câu tổng hợp cần hai văn bản A và B.
- **Thực nghiệm truy hồi:** BM25, Qwen3-Emb, BGE-M3, thêm các bước xếp hạng lại, gồm cách dùng liên kết dẫn chiếu của tác giả.
- **Thực nghiệm sinh câu trả lời:** năm mô hình ở ba điều kiện: không có tài liệu, đủ A và B, chỉ có A. Ở điều kiện cuối, đáp án đúng là “không thể xác định”.
- **Kết quả:** GPT-4o đạt 66,60% khi không có tài liệu, 85,24% khi đủ căn cứ. Khi thiếu căn cứ, GPT-4o từ chối đúng 72,10%, bốn mô hình mở chỉ đạt 42,97–54,38%. Dẫn chiếu nâng Recall@10 của Qwen3-Emb từ 48,70 lên 53,26, nhưng với BGE-M3 chỉ từ 53,77 lên 54,70.
- **Hạn chế:** ảnh chụp luật ngày 30/4/2025, không theo dõi sửa đổi về sau.
- **Điều học được:** so điều kiện không luật, đủ luật và thiếu luật để biết lỗi đến từ đâu. Nên có câu hỏi thiếu ngày hoặc thiếu loại xe.
- **Gap còn lại:** thiếu căn cứ được xét, nhưng căn cứ sai phiên bản thì chưa.

### 2.4. ViLegalLM: mô hình ngôn ngữ cho luật Việt Nam

[Nguyen T.-P. và cs., Findings of ACL 2026](https://github.com/ntphuc149/ViLegalLM)

- **Hướng làm:** huấn luyện tiếp ViLegalBERT và hai mô hình ViLegalQwen trên kho luật 16 GB.
- **Thực nghiệm:** tinh chỉnh trên mười benchmark thuộc bốn nhóm tác vụ, so với PhoBERT, VNLawBERT và họ Qwen. GPT-4o-mini không ví dụ mẫu làm mốc tham chiếu.
- **Đánh giá:** nDCG, F1, ROUGE. Với lập luận pháp lý, GPT-4.1 chấm bốn tiêu chí đạt hoặc không đạt: đúng câu hỏi, trích dẫn, lập luận, kết luận.
- **Kết quả:** ViLegalBERT đạt nDCG@10 là 0,6786 trên ALQAC và 0,6300 trên Zalo. Trong phân tích lỗi, 139 trên 144 câu trả lời dẫn sai hoặc thiếu căn cứ. Lập luận đúng 60% khi dẫn đúng, chỉ 15,11% khi dẫn sai.
- **Hạn chế:** chỉ thử mô hình tối đa 1,7 tỷ tham số, không kiểm định thống kê, không có người chấm phần sinh.
- **Điều học được:** phải chấm trích dẫn thành tiêu chí riêng. Thang đạt hoặc không đạt dễ dùng và gần với cách chấm K-P-C của đề tài.
- **Gap còn lại:** không xét điều luật được dẫn có còn hiệu lực vào ngày của sự việc hay không.

### 2.5. ViLegalNLI: sinh dữ liệu bằng LLM có kiểm soát

[Duong N. T.-H. và cs., 2026](https://arxiv.org/abs/2605.00116)

- **Hướng làm:** lấy 168 văn bản còn hiệu lực trong 514 văn bản, để Gemini 2.5 Flash sinh phát biểu, rồi ba mô hình khác gán nhãn lại mà không xem nhãn gốc.
- **Thực nghiệm:** so mBERT, XLM-R, PhoBERT, CafeBERT, DeBERTa, Gemma và Qwen2.5; thử thêm trên lĩnh vực luật khác với lúc huấn luyện. Đo Accuracy và macro-F1.
- **Kết quả:** 42.012 cặp. Qwen2.5 có ví dụ mẫu đạt 90,72%, không có ví dụ đạt 79,62%. Lỗi nhiều nhất là không nhận ra hệ quả pháp lý ngầm.
- **Hạn chế:** κ là đồng thuận giữa các mô hình, không phải giữa chuyên gia. Tổng theo lĩnh vực trong Bảng 11 là 49.086, không khớp 42.012.
- **Điều học được:** có thể dùng LLM sinh câu biến thể trước và sau khi luật đổi, nhưng tập kiểm thử phải do người duyệt. Các câu cùng gốc phải nằm chung một tập.
- **Gap còn lại:** văn bản hết hiệu lực bị loại ngay từ đầu.

### 2.6. Bui và Tran: câu trả lời trên web dẫn luật nào

[Bui K.-H. N. và Tran Q. M., 2026](https://arxiv.org/abs/2611.11426)

- **Hướng làm:** nối 109.543 cặp hỏi đáp với 573.851 văn bản bằng đồ thị tri thức, để biết mỗi câu trả lời dựa trên điều nào, phiên bản nào.
- **Thực nghiệm:** đo mức trùng cụm năm từ giữa câu trả lời và điều luật, ngưỡng xác nhận là 0,5. Không đánh giá LLM trả lời.
- **Kết quả:** trong 78.361 câu trả lời có trích dẫn xác định được, 28.540 câu (36%) dẫn ít nhất một văn bản nay hết hiệu lực. Có 8.116 câu dẫn văn bản đã hết hiệu lực ngay khi đăng.
- **Hạn chế:** chỉ xác nhận việc trích nguyên văn, không xác nhận hiểu đúng. Trạng thái hiệu lực lấy từ siêu dữ liệu, không đối chiếu Công báo.
- **Điều học được:** mỗi mẫu phải lưu ngày đăng và trạng thái hiệu lực của căn cứ.
- **Gap còn lại:** cho thấy dữ liệu có vấn đề về thời gian, chưa đo LLM bị ảnh hưởng ra sao.

## 3. Luật giao thông Việt Nam

Ba công trình gần lĩnh vực nhất đều đã nghĩ đến hiệu lực văn bản. Phần kiểm chứng của cả ba còn mỏng: đáp án chưa có chuyên gia luật xác nhận, hoặc chưa chạy LLM.

### 3.1. Nghiem và cs.: RAG có đồ thị tri thức

[Nghiem L. H. và cs., ICIIT 2026](https://doi.org/10.1145/3805862.3805889)

- **Hướng làm:** kết hợp RAG với siêu dữ liệu hiệu lực, đồ thị tri thức và luật suy diễn. Hệ thống loại điều khoản hết hiệu lực trước, LLaMA 3.2 chỉ viết câu trả lời.
- **Thực nghiệm:** khoảng 35 văn bản; đồ thị dựng từ Luật Giao thông đường bộ 2008 và Luật Trật tự, an toàn giao thông đường bộ 2024. So với tìm từ khóa và RAG chuẩn trên 100 truy vấn, có khảo sát 40 người dùng.
- **Kết quả:** độ chính xác 92,3%, so với 85,6% của RAG chuẩn và 62,4% của tìm từ khóa.
- **Hạn chế:** không mô tả cách lập đáp án chuẩn. Không đánh giá vi phạm xảy ra trong quá khứ. Hình 2 trả lời người có bằng A1 không được lái xe 150 cc, bỏ sót điểm a khoản 2 Điều 89 về bằng cấp trước ngày 01/01/2025.
- **Điều học được:** lọc bỏ luật cũ chưa đủ. Văn bản còn hiệu lực vẫn có thể bị áp dụng sai nếu bỏ qua điều khoản chuyển tiếp.
- **Gap còn lại:** thiếu bộ câu hỏi đo riêng tình huống chuyển tiếp.

### 3.2. Đồ án CS217: tra mức phạt theo ngày vi phạm

[Mã nguồn trên GitHub, 2026](https://github.com/sleepyhead701/CS217-Project4-GiaoThong)

- **Hướng làm:** 300 trường hợp xử phạt từ Điều 6 đến Điều 19 Nghị định 168/2024. Luật IF–THEN chọn mức phạt theo ngày vi phạm, thiếu dữ kiện thì hỏi lại.
- **Thực nghiệm:** 61 câu đánh giá, gồm 9 câu về mốc đổi luật và 10 câu thiếu dữ kiện.
- **Kết quả:** 61/61, đạt được sau khi sửa lỗi trên chính bộ này; lượt trước là 55/61.
- **Hạn chế:** chỉ 4 trong 300 trường hợp có phiên bản lịch sử. Chưa chạy cấu hình có LLM, chưa có người thẩm định pháp lý. Không thấy giấy phép sử dụng.
- **Điều học được:** tách đáp án thành mức tiền, điểm trừ, tước bằng và căn cứ để chấm bằng so khớp. Không sửa hệ thống trên bộ dùng để báo cáo.
- **Gap còn lại:** chưa biết LLM làm được đến đâu trên cùng loại câu hỏi.

### 3.3. vietnam-traffic-rag: truy hồi có xét ngày

[Mã nguồn trên GitHub, 2026](https://github.com/anhvinh205/vietnam-traffic-rag)

- **Hướng làm:** tách bốn văn bản (Luật 36/2024, Nghị định 168/2024, Nghị định 238/2026, Luật 118/2025) đến từng điểm, gắn ngày hiệu lực.
- **Thực nghiệm:** 76 câu, mỗi câu có ngày áp dụng; so BM25, truy hồi vector và kết hợp, có và không có xử lý thời gian. Đo hit@k, recall@k, MRR.
- **Kết quả:** trên 29 câu kiểm thử, thêm xử lý thời gian đưa MRR mức điều của BM25 từ 0,684 lên 0,716, p = 0,188. Chưa thể nói là khác biệt thật.
- **Hạn chế:** chưa có bước sinh câu trả lời. Có 62 câu ghi nguồn là bản nháp của trợ lý AI. Kho luật không có Nghị định 100/2019 và 123/2021. Không thấy giấy phép sử dụng.
- **Điều học được:** giữ câu dẫn của khoản và tên điều trong từng đoạn, nếu không sẽ mất mức phạt hoặc nhầm loại xe. Mẫu quá nhỏ thì không kết luận được.
- **Gap còn lại:** chưa có LLM, chưa có giai đoạn trước 2025, phần chuyển tiếp chỉ có hai câu cùng một ý.

### 3.4. LexGraph-VN: câu hỏi trước và sau khi luật đổi

[Mã nguồn trên GitHub, 2026](https://github.com/Savoxism/Web-Mining-2026.1)

Đây là đồ án về luật Việt Nam nói chung, không riêng giao thông. Dự án có 1.752 câu hỏi đặt trước và sau một lần đổi luật, chấm bằng LLM, đồng thuận giữa hai giám khảo là κ = 0,58 về tính đúng. Trang dự án không nhắc đến chuyên gia luật. Bài học là cần người chấm, vì hai LLM giám khảo chưa đủ thống nhất.

## 4. Hỏi đáp pháp luật theo thời gian

Năm công trình đều công bố năm 2026 và là nền phương pháp trực tiếp của đề tài. Cả năm cho thấy LLM có thể sai vì dùng nhầm phiên bản, nhưng chưa thống nhất việc đưa đúng luật có đủ để sửa lỗi hay không.

### 4.1. Prior và cs.: luật Đức

[Prior M. và cs., ICAIL 2026](https://arxiv.org/abs/2605.23497)

- **Hướng làm:** tách hai kiểu lỗi: dùng luật cũ vì luật đổi sau khi mô hình được huấn luyện, và ưu tiên luật mới dù sự việc thuộc luật cũ.
- **Dữ liệu:** Gemini sinh 697 cặp từ sáu bộ luật, giữ lại 312. Hai sinh viên luật và một luật sư kiểm định. Có 115 câu về sửa đổi mới, 113 câu cần luật cũ, 84 câu cần nhiều điều luật cũ.
- **Thực nghiệm:** bốn cấu hình: chỉ LLM, LLM tìm web, và hai kiểu RAG đều lọc theo ngày. Mô hình thuộc họ ChatGPT, Claude và DeepSeek.
- **Đánh giá:** LLM chấm bốn tiêu chí: kết luận, lập luận, căn cứ, phiên bản. Chuyên gia chấm lại 192 câu trả lời, κ = 0,751.
- **Kết quả:** với sửa đổi mới, Claude Sonnet 3.7 tăng từ 24,35% khi không truy hồi lên 86,96% khi dùng RAG lọc ngày. Với câu cần luật cũ, Claude Opus 4.5 tăng từ 35,40% lên 81,42%. Câu nhiều điều luật vẫn khó: ChatGPT-5.2 chỉ đạt 57,14–61,90%.
- **Hạn chế:** dữ liệu do LLM sinh; nhiều câu có hai lựa chọn nên đoán bừa cũng được khoảng 50%.
- **Điều học được:** bốn tiêu chí chấm gần trùng với K-P-C. Phải kiểm tra LLM giám khảo bằng người.
- **Gap còn lại:** phần đã đọc không có RAG không lọc ngày với số liệu cụ thể, nên chưa tách được lợi ích của bộ lọc khỏi lợi ích của việc có văn bản luật.

### 4.2. Yao và cs.: quy định liên bang Hoa Kỳ

[Yao Y. và cs., IJCNLP-AACL 2026](https://aclanthology.org/2026.aacl-long.42/)

- **Hướng làm:** 805 cặp bản cũ – bản mới của cùng một quy định có ngưỡng số thay đổi, tạo thành 3.220 câu có/không. Tình tiết giữ nguyên, chỉ quy định đổi, nên đáp án đảo chiều.
- **Dữ liệu:** hai người kiểm tra độc lập, đồng thuận 95,28%, người thứ ba phân xử.
- **Thực nghiệm:** so BM25, BM25 lọc ngày, ColBERT, truy hồi theo số điều và một quy trình dựa trên luật. Có cấu hình cung cấp đúng căn cứ. Mô hình chỉ nhận đoạn đứng đầu.
- **Kết quả:** trên 644 câu kiểm thử, lọc ngày nâng Recall@10 của BM25 từ 0,0264 lên 0,2096. Khi được cấp đúng căn cứ, độ chính xác trung bình vẫn chỉ 53,8%, và 91,1% lỗi là áp dụng sai quy tắc.
- **Hạn chế:** chỉ xét ngưỡng số. Số mẫu khác nhau giữa các mô hình, phần lớn là mô hình mở cỡ nhỏ và vừa. Loại quy định chuyển tiếp, hồi tố và ngoại lệ.
- **Điều học được:** dùng cặp câu trước – sau với tình tiết giữ nguyên. Có cấu hình đúng căn cứ để tách lỗi áp dụng.
- **Gap còn lại:** chính phần bị loại trừ, tức quy định chuyển tiếp, là trọng tâm của đề tài.

### 4.3. TALD-Bench: biết luật nhưng áp dụng sai phiên bản

[Huang Y. và cs., 2026](https://arxiv.org/abs/2608.14610)

- **Hướng làm:** từ tình tiết của 51.956 bản án dân sự Trung Quốc, yêu cầu mô hình chọn điều luật và phiên bản áp dụng. Hai nhóm luật cũ và luật mới có số lượng bằng nhau.
- **Thực nghiệm:** chín mô hình, ba mức prompt: không gợi ý, gợi ý chú ý thời điểm, gợi ý kèm nguyên tắc không hồi tố. Mỗi lượt lấy 100 vụ mỗi nhóm, lặp bốn lần. Có thêm câu hỏi kiểm tra kiến thức.
- **Kết quả:** mọi mô hình trên 0,70 ở luật mới nhưng dưới 0,25 ở luật cũ. Lỗi áp luật mới cho việc cũ chiếm 69–94%. Trong khi đó, câu kiểm tra kiến thức về phiên bản đạt 0,88–1,00. Gợi ý mạnh đưa Qwen3-30B có suy luận từ 0,020 lên 0,450.
- **Hạn chế:** chỉ có luật dân sự Trung Quốc; người kiểm tra khoảng 1% dữ liệu.
- **Điều học được:** biết quy tắc và áp dụng quy tắc là hai năng lực khác nhau. Chỉ thêm lời nhắc về thời gian cũng đổi kết quả, nên phải đưa cách viết prompt thành biến thực nghiệm.
- **Gap còn lại:** kiến thức về áp dụng chuyển tiếp chỉ có 8 câu. Đầu ra là điều luật, không phải câu trả lời cho người dân.

### 4.4. NitiBench+: luật Thái Lan theo ngày phán quyết

[Akarajaradwong P. và cs., 2026](https://arxiv.org/abs/2611.03576)

- **Hướng làm:** 1.670 mục từ án của ba tòa cấp cao, thuộc 17 lĩnh vực. Mỗi điều luật được gắn cả bản có hiệu lực vào ngày phán quyết và bản hiện hành.
- **Thực nghiệm:** năm cấu hình: không có luật; đưa đúng điều luật bản hiện hành hoặc bản đúng ngày; RAG trên kho hiện hành hoặc kho đúng ngày. Nhóm chuẩn gồm 13 mô hình mở.
- **Đánh giá:** ba LLM chấm trên thang 10, lấy trung vị, kèm F1 của trích dẫn.
- **Kết quả:** đọc bản hiện hành làm giảm 0,25 điểm ở mục bị sửa đổi và 0,79 điểm ở mục bị bãi bỏ. Ở mục không đổi, chênh lệch gần bằng 0. Thay đổi về từ ngữ không ảnh hưởng, thay đổi về nội dung quy phạm mới ảnh hưởng.
- **Hạn chế:** dùng LLM chấm lập luận; tác giả nhận xét tác động của phiên bản khá khiêm tốn so với việc có hay không có văn bản luật.
- **Điều học được:** cần nhóm đối chứng gồm câu có quy định không đổi. So cùng điều luật ở hai phiên bản là cách sạch nhất để đo tác động của phiên bản.
- **Gap còn lại:** phiên bản được chọn theo ngày phán quyết; phần đã đọc không bàn riêng về quy định chuyển tiếp.

### 4.5. Cymbler và cs.: luật thuế Pháp

[Cymbler R. và cs., workshop AI4Law, ICML 2026](https://arxiv.org/abs/2608.09393)

- **Hướng làm:** gọi tên lỗi hệ thống dẫn bản hiện hành thay cho bản áp dụng vào thời điểm được hỏi. Kho có 32.436 phiên bản điều luật.
- **Thực nghiệm:** 209 câu được chấm, 11 mô hình, bốn cấu hình: không truy hồi, kho hiện hành, cấp đúng phiên bản, và truy hồi thực tế có xét ngày.
- **Đánh giá:** so khớp số điều và giá trị bằng quy tắc cố định, không dùng LLM giám khảo.
- **Kết quả:** đúng hoàn toàn 3,0% khi không truy hồi, 2,7% với kho hiện hành, 99,1% khi cấp đúng phiên bản và 98,3% với truy hồi có xét ngày.
- **Hạn chế:** kho hiện hành thua một phần do cách chọn câu hỏi. Bộ câu hỏi nhỏ. Hệ thống truy hồi là độc quyền nên không tái lập được.
- **Điều học được:** đáp án là con số thì nên chấm bằng so khớp. Cách này hợp với mức phạt giao thông.
- **Gap còn lại:** chọn phiên bản chỉ theo khoảng ngày hiệu lực, nên chưa trả lời được trường hợp luật cũ hết hiệu lực mà quyền cũ vẫn được giữ.

## 5. Tổng hợp

### Các công trình thống nhất ở đâu

- **Kiến thức sẵn có của LLM không đủ khi luật đổi.** Kết quả ở Đức, Pháp và Trung Quốc đều cho thấy điều này. VLegal-Bench cho tín hiệu tương tự ở Việt Nam.
- **Điểm tự động như ROUGE không thay được người chấm.** VLQA và VLegal-Bench đều ghi nhận.
- **Dữ liệu thô cần kiểm định.** VLQA phải sửa hơn một phần tư số mẫu; Bui và Tran tìm thấy hàng nghìn câu dẫn luật đã hết hiệu lực khi đăng.

### Các công trình khác nhau ở đâu

**Có đúng luật thì mô hình có trả lời đúng không?** Cymbler và cs. đạt 99,1% khi cấp đúng phiên bản, còn Yao và cs. chỉ đạt 53,8%. Hai bài khác nhau về loại câu hỏi và cỡ mô hình: một bên tìm giá trị trong điều luật, một bên phải so sánh ngưỡng. Vì vậy chưa thể đoán trước kết quả với luật giao thông.

**Mô hình thiên về luật cũ hay luật mới?** VLegal-Bench ghi nhận mô hình chọn văn bản cũ thay cho văn bản 2024–2025. TALD-Bench lại thấy mô hình áp luật mới cho vụ việc cũ. Một cách hiểu hợp lý là hướng lệch tùy vào việc luật mới đã có trong dữ liệu huấn luyện hay chưa. Đề tài cần đo cả hai chiều.

### Bài học đưa vào đề tài

| Bài học | Từ công trình | Áp dụng |
| --- | --- | --- |
| Hai người gán nhãn, một người phân xử, báo cáo κ | VLegal-Bench, Yao | Quy trình kiểm định đáp án |
| Cặp câu trước – sau, giữ nguyên tình tiết | Yao | Cách tạo câu theo ngày |
| Nhóm đối chứng có luật không đổi | NitiBench+ | Biết chênh lệch có do phiên bản không |
| Cấu hình cấp đúng căn cứ | Yao, Cymbler, SearchFireSafety | Tách lỗi truy hồi và lỗi áp dụng |
| Prompt có và không nhắc về thời gian | TALD-Bench | Thêm một biến thực nghiệm |
| Chấm bằng so khớp số | Cymbler, CS217 | Mức phạt, điểm trừ, căn cứ |
| Chấm riêng phiên bản và trích dẫn | Prior, ViLegalLM | Tiêu chí P và C |

## 6. Khoảng trống nghiên cứu

> ℹ️ Trong phạm vi tài liệu đã khảo sát, chưa có bộ dữ liệu hỏi đáp luật Việt Nam nào vừa được người học luật kiểm định, vừa đánh giá có hệ thống khả năng chọn đúng phiên bản luật theo ngày và áp dụng đúng quy định chuyển tiếp của LLM.

Phát biểu này dựa trên ba khoảng trống:

1. **Dữ liệu.** VLQA và VLegal-Bench có chuyên gia nhưng phản ánh luật tại một thời điểm. CS217, vietnam-traffic-rag và LexGraph-VN có yếu tố thời gian nhưng chưa cho thấy có chuyên gia luật kiểm định.
2. **Quy định chuyển tiếp.** Yao và cs. loại trừ, TALD-Bench chỉ có 8 câu kiến thức về phần áp dụng, các bài còn lại không bàn riêng. Lỗi bằng A1 của Nghiem và cs. cho thấy vấn đề này có thật trong luật giao thông Việt Nam.
3. **Nguồn gốc lỗi.** Các nghiên cứu giao thông Việt Nam chưa tách lỗi tìm sai phiên bản khỏi lỗi áp dụng sai quy định đúng.

Khoảng trống thứ nhất chỉ đứng vững nếu đề tài thực sự có người học luật kiểm định. Đề tài không nên nhận là nghiên cứu đầu tiên về thời gian hoặc về luật giao thông.

## 7. Hướng đi của đề tài

Đề tài xây bộ câu hỏi đáp về luật giao thông đường bộ Việt Nam gắn với ngày áp dụng, rồi dùng bộ này để đo LLM sai ở khâu nào khi luật thay đổi. Trọng tâm là quy định chuyển tiếp.

### Câu hỏi nghiên cứu

- **CH1.** LLM trả lời đúng đến mức nào khi đáp án phụ thuộc vào phiên bản luật tại ngày xảy ra sự việc?
- **CH2.** RAG có lọc theo ngày hiệu lực cải thiện bao nhiêu so với RAG thông thường, và còn hiệu quả với quy định chuyển tiếp hay không?
- **CH3.** Lỗi chủ yếu do truy hồi sai phiên bản, hay do áp dụng sai quy định đã có đúng?

### Dữ liệu

Mỗi mẫu gồm câu hỏi, câu trả lời, căn cứ pháp lý, nguồn, ngày áp dụng và mức khó.

| Mức | Nội dung | Ví dụ |
| --- | --- | --- |
| Hiện hành | Sự việc thuộc luật đang có hiệu lực | Dùng tai nghe khi lái xe máy năm 2026 |
| Theo ngày | Sự việc thuộc phiên bản luật cũ | Vượt đèn đỏ ngày 31/12/2021 |
| Chuyển tiếp | Đáp án phụ thuộc điều khoản chuyển tiếp | Bằng A1 cấp năm 2020, lái xe 150 cc năm 2026 |

Hiện có 15 câu hỏi thật: 10 câu đăng từ năm 2025, 5 câu cũ hơn. Mới có một câu chuyển tiếp (TT11). Hai câu TT03 và TT09 chưa dùng làm đáp án chuẩn vì câu trả lời của nguồn có dấu hiệu sai.

### Thực nghiệm

| Cấu hình | Mô hình nhận được | Trả lời cho |
| --- | --- | --- |
| A1 | Câu hỏi và ngày | CH1 |
| A2 | Như A1, thêm lời nhắc xét luật theo thời điểm | CH1 |
| B | Đoạn luật tìm được từ mọi phiên bản | CH2 |
| C | Đoạn luật có hiệu lực vào ngày sự việc | CH2 |
| C+ | Như C, thêm điều khoản chuyển tiếp | CH2 |
| D | Đúng căn cứ chuẩn | CH3 |

A2 là phần thêm so với thiết kế trước, dựa trên kết quả của TALD-Bench. Nhóm câu có quy định không đổi được dùng làm đối chứng.

### Đánh giá

- **K – Kết luận:** đúng mức phạt, điểm trừ hoặc được/không được phép.
- **P – Phiên bản:** đúng văn bản có hiệu lực áp dụng cho sự việc.
- **C – Căn cứ:** đúng điểm, khoản, điều.

Hai người chấm độc lập và báo cáo κ. Con số được so khớp trước, người chỉ xét phần diễn giải. Với cặp trước – sau, báo cáo thêm tỷ lệ đúng cả hai câu.

### Các bước

1. Chạy 10 câu mới trên hai mô hình ở cấu hình A1 để thử quy trình.
2. Tìm người học luật duyệt đáp án.
3. Mở rộng lên khoảng 30 câu, đủ ba mức, chạy các cấu hình còn lại.
4. Nếu thấy khác biệt giữa các mức, mở rộng lên khoảng 500–1.000 câu tùy nhân lực.

### Đóng góp dự kiến

- Bộ dữ liệu luật giao thông Việt Nam có ngày áp dụng và ba mức khó, được người học luật kiểm định.
- Đánh giá cho biết lọc theo ngày giúp được đến đâu và còn thiếu gì với quy định chuyển tiếp.
- Bảng phân loại lỗi: dùng luật cũ, dùng luật mới, bỏ sót chuyển tiếp, nhầm đối tượng, thiếu hậu quả, bịa căn cứ.

Đề tài chưa chạy thực nghiệm nào, nên các đóng góp trên mới là dự kiến.

## 8. Mức độ đã đọc và tài liệu tham khảo

- **Đọc từ tệp PDF gốc:** VLQA, VLegal-Bench, SearchFireSafety, ViLegalLM, ViLegalNLI, Nghiem và cs.
- **Đọc từ mã nguồn và tài liệu đi kèm:** CS217, vietnam-traffic-rag. LexGraph-VN mới đọc trang giới thiệu. Đây là dự án, không phải bài báo bình duyệt.
- **Đọc qua bản trích nội dung tự động từ toàn văn:** Prior, Yao, TALD-Bench, NitiBench+ (chỉ phần đầu, hơn một nửa bài), Cymbler, Bui và Tran. Cần đối chiếu số liệu với bản PDF trước khi trích dẫn chính thức.

### Tài liệu tham khảo

- Akarajaradwong, P., Nutanong, S., Chaksangchaichot, C. (2026). [NitiBench+: A Temporal Thai Legal Question Answering Benchmark Across 17 Domains](https://arxiv.org/abs/2611.03576). arXiv:2611.03576.
- Bui, K.-H. N., Tran, Q. M. (2026). [Vietnamese Legal Ontology: Every legal answer, traced to the article that grounds it](https://arxiv.org/abs/2611.11426). arXiv:2611.11426.
- Chae, K. và cs. (2026). [Beyond Case Law: Evaluating Structure-Aware Retrieval and Safety in Statute-Centric Legal QA](https://aclanthology.org/2026.acl-long.2112/). ACL 2026.
- Cymbler, R., Guez, D., Fabre, L. (2026). [Temporal Misgrounding in Legal RAG: A Versioned-Corpus Benchmark for French Tax Law](https://arxiv.org/abs/2608.09393). AI4Law, ICML 2026.
- Dong, N. T. và cs. (2026). [Benchmarking Vietnamese Legal Knowledge of Large Language Models](https://arxiv.org/abs/2512.14554). NeurIPS 2026.
- Duong, N. T.-H. và cs. (2026). [ViLegalNLI: Natural Language Inference for Vietnamese Legal Texts](https://arxiv.org/abs/2605.00116). arXiv:2605.00116.
- Huang, Y. và cs. (2026). [When Do LLMs Apply the Wrong Law? Diagnosing LLM Failures in Temporal Legal Reasoning](https://arxiv.org/abs/2608.14610). arXiv:2608.14610.
- Nghiem, L. H. và cs. (2026). [Vietnamese Traffic Law Documents Query Application Based on Large Language Models and Retrieval-Augmented Generation](https://doi.org/10.1145/3805862.3805889). ICIIT 2026.
- Nguyen, T.-M. và cs. (2025). [VLQA: The First Comprehensive, Large, and High-Quality Vietnamese Dataset for Legal Question Answering](https://arxiv.org/abs/2507.19995). arXiv:2507.19995.
- Nguyen, T.-P., Nguyen, Q.-N., Nguyen, M.-T. (2026). [ViLegalLM: Language Models for Vietnamese Legal Text](https://github.com/ntphuc149/ViLegalLM). Findings of ACL 2026.
- Prior, M., Schultz, A., Grabmair, M. (2026). [Asking For An Old Friend: Diagnosing and Mitigating Temporal Failure Modes in LLM-based Statutory Question Answering](https://arxiv.org/abs/2605.23497). ICAIL 2026.
- Yao, Y. và cs. (2026). [When the Correct Law Still Fails: A Diagnostic Benchmark for Law-in-Force Retrieval in Versioned Legal RAG](https://aclanthology.org/2026.aacl-long.42/). IJCNLP-AACL 2026.
- [Đồ án CS217 – hỏi đáp vi phạm giao thông](https://github.com/sleepyhead701/CS217-Project4-GiaoThong) (2026). GitHub.
- [vietnam-traffic-rag](https://github.com/anhvinh205/vietnam-traffic-rag) (2026). GitHub.
- [LexGraph-VN](https://github.com/Savoxism/Web-Mining-2026.1) (2026). GitHub.
