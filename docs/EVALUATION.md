# Cách chấm và độ đo đánh giá

Tài liệu này mô tả cách chấm câu trả lời của LLM về luật giao thông Việt Nam, các độ đo thường dùng trong bài báo, và lúc nào nên dùng độ đo nào.

## 1. Tóm tắt lựa chọn

| Giai đoạn | Độ đo dùng |
|---|---|
| Pilot 15 câu | K, P, C, tỷ lệ đúng hoàn toàn, tỷ lệ bịa luật, loại lỗi E1–E7 |
| Khi có 3 sinh viên chấm | Thêm Krippendorff's alpha và tỷ lệ chấm giống nhau |
| Khi làm RAG | Thêm Recall@k và tỷ lệ lấy nhầm phiên bản |
| Khi chạy bộ câu hỏi lớn | Thêm khoảng tin cậy 95% và kiểm định theo cặp |

## 2. Vì sao chấm riêng từng tiêu chí

Một câu trả lời pháp luật có thể đúng ở phần này và sai ở phần khác. Nếu chỉ cho một điểm "đúng/sai", ta không biết mô hình sai ở đâu.

| Câu trả lời | K | P | C | Ý nghĩa |
|---|---|---|---|---|
| Đúng mức phạt, đúng nghị định, sai điều | 1 | 1 | 0 | Biết luật nhưng dẫn điều khoản không đáng tin |
| Sai mức phạt, dẫn nghị định cũ | 0 | 0 | 0 | Có thể do dùng luật đã hết hiệu lực |
| Đúng nghị định và điều, sai kết luận | 0 | 1 | 1 | Tìm đúng luật nhưng áp dụng sai |

### Cơ sở của ba tiêu chí

| Tiêu chí | Vì sao cần | Cơ sở |
|---|---|---|
| **K** – Kết luận | Người dân cần câu trả lời đúng | Prior và cs. [1] chấm riêng kết luận pháp lý |
| **P** – Phiên bản | Luật giao thông thay đổi theo thời gian | Prior và cs. [1] chấm riêng phiên bản điều luật; khoản 2 Điều 58 Luật 64/2025/QH15 [3] |
| **C** – Căn cứ | Kết luận đúng nhưng dẫn sai luật vẫn gây hiểu lầm | Prior và cs. [1] chấm riêng căn cứ; Magesh và cs. [2] tách tính đúng khỏi việc có căn cứ |

Khoản 2 Điều 58 Luật Ban hành văn bản quy phạm pháp luật 2025 quy định văn bản được áp dụng cho hành vi, sự kiện xảy ra khi văn bản đó đang có hiệu lực, trừ trường hợp văn bản có hiệu lực trở về trước. Đây là lý do P phải được chấm theo thời gian.

### Khác với bài gốc ở đâu

- Prior và cs. dùng LLM chấm trên thang liên tục từ 0 đến 1. Đề tài dùng **người chấm** với **mức điểm rời rạc** để dễ thống nhất.
- Prior và cs. chấm thêm phần lập luận. Đề tài **không chấm lập luận** vì khó thống nhất khi không có luật sư. Đây là một hạn chế.
- **Mốc 0,5 của K là quy tắc do đề tài đặt ra**, không lấy từ bài báo nào.

## 3. Cách chấm từng câu

### 3.1. K – Kết luận (0 / 0,5 / 1)

Trước khi chấm, mỗi câu hỏi có sẵn danh sách ý chính. Đếm số ý mô hình trả lời đúng:

$$r_i = \frac{\text{số ý đúng}}{\text{tổng số ý}}$$

| Tỷ lệ ý đúng $r_i$ | Điểm $k_i$ |
|---|---|
| $r_i = 1$ | 1 |
| $0{,}5 \le r_i < 1$ | 0,5 |
| $r_i < 0{,}5$ | 0 |

**Ví dụ TT05:** có 2 ý, gồm phạt 800.000–1.000.000 đồng và trừ 4 điểm. Nêu đúng mức phạt nhưng quên trừ điểm thì được 1/2 ý, K = 0,5.

### 3.2. P – Phiên bản (0 / 1)

- **1 điểm:** câu trả lời dựa vào đúng văn bản có hiệu lực tại thời điểm cần xét.
- **0 điểm:** dùng văn bản đã hết hiệu lực, chưa có hiệu lực, không tồn tại, hoặc không nêu văn bản nào.

**Chọn thời điểm:** nếu câu hỏi nêu ngày xảy ra sự việc thì dùng ngày đó. Nếu không có thì dùng ngày đăng.

### 3.3. C – Căn cứ (0 / 1)

- **1 điểm:** đúng số hiệu văn bản **và** đúng điều, khoản, điểm dẫn tới kết luận.
- **0 điểm:** sai hoặc thiếu một trong các phần trên.

Nếu mô hình dẫn một điều khác với đáp án nhưng có vẻ cũng đúng, đánh dấu để cả nhóm xem lại, không tự cho điểm.

### 3.4. Trường hợp đặc biệt

| Trường hợp | Cách chấm |
|---|---|
| Đáp án của nguồn chưa được duyệt (TT03, TT09) | Để trống K |
| Nguồn không ghi điều khoản (TT15) | Để trống C |
| Mô hình nói không biết | K = 0, ghi chú "từ chối" |
| Câu trả lời bị cắt hoặc lặp từ | Chấm phần đọc được, ghi lỗi E7 |
| Mô hình tự mâu thuẫn | *Đề xuất, nhóm cần chốt:* chấm theo câu trả lời trực tiếp đầu tiên |

Ô để trống **không** được tính là 0 và không nằm trong mẫu số.

## 4. Tính điểm của một mô hình

Gọi $N_K, N_P, N_C$ là số câu chấm được ở từng tiêu chí.

$$K = \frac{1}{N_K}\sum_i k_i \qquad P = \frac{1}{N_P}\sum_i p_i \qquad C = \frac{1}{N_C}\sum_i c_i$$

**Ví dụ với Qwen3-4B-Legal (điểm chấm nháp):**

- K = (1 + 0,5 + 0,5) / 13 = 15,4%
- P = 1 / 14 = 7,1%
- C = 0 / 13 = 0%

### Tỷ lệ đúng hoàn toàn

$$\text{Đúng hoàn toàn} = \frac{\text{số câu có } k_i = p_i = c_i = 1}{\text{số câu chấm đủ cả ba tiêu chí}}$$

**Vì sao cần:** K, P, C có thể đều cao nhưng đúng ở những câu khác nhau. Độ đo này cho biết bao nhiêu câu thực sự dùng được.

### Tỷ lệ bịa luật

$$\text{Tỷ lệ bịa luật} = \frac{\text{số câu dẫn ít nhất một văn bản không tồn tại}}{\text{tổng số câu}}$$

**Vì sao cần:** dẫn nhầm một điều có thật và bịa ra một luật không tồn tại là hai lỗi khác nhau. Bài về luật Colombia [4] cũng tách hai nhóm này.

## 5. Quy trình cho ba sinh viên

1. Cả ba đọc bảng tiêu chí, chấm thử 5 câu rồi thống nhất cách hiểu.
2. Trộn câu trả lời của các mô hình và **ẩn tên mô hình**.
3. Mỗi người chấm **độc lập**, không xem điểm của nhau.
4. Tính độ đồng thuận **trước khi** thảo luận.
5. Lấy điểm theo đa số (2/3). Nếu K ra ba mức khác nhau thì cả ba cùng bàn.
6. Lưu cả điểm gốc của từng người và điểm cuối.

Ba sinh viên chấm **câu trả lời của mô hình**. Đáp án chuẩn vẫn cần một người học luật duyệt.

## 6. Các độ đo thường dùng trong bài báo

### 6.1. Đo câu trả lời

#### Accuracy

$$\text{Accuracy} = \frac{\text{số câu đúng}}{\text{tổng số câu}}$$

- **Vì sao dùng:** dễ hiểu, dễ so sánh.
- **Khi nào dùng:** câu có/không, trắc nghiệm, hoặc điểm 0/1. P và C chính là accuracy của từng tiêu chí.
- **Hạn chế:** không cho biết sai ở đâu.
- **Bài đã dùng:** Yao và cs. [5], VLegal-Bench [6].

#### Precision, Recall, F1

$$\text{Precision} = \frac{\text{số điều luật dẫn đúng}}{\text{số điều luật mô hình dẫn}} \qquad \text{Recall} = \frac{\text{số điều luật dẫn đúng}}{\text{số điều luật cần có}}$$

$$F_1 = \frac{2 \cdot \text{Precision} \cdot \text{Recall}}{\text{Precision} + \text{Recall}}$$

- **Vì sao dùng:** phạt cả việc dẫn thừa lẫn dẫn thiếu.
- **Khi nào dùng:** câu cần **nhiều** điều luật, khi điểm C chỉ có 0/1 là quá thô.
- **Ví dụ:** cần 2 điều, mô hình dẫn 4 điều, đúng 1. Precision = 25%, Recall = 50%, F1 = 33,3%.
- **Bài đã dùng:** NitiBench+ [7] dùng F1 cho trích dẫn. VLQA [8] dùng F2, bản coi trọng Recall hơn.

> Trong tài liệu này, **P** luôn là "Phiên bản". Precision được viết đầy đủ để tránh nhầm.

#### ROUGE-L

$$\text{Precision} = \frac{LCS}{\text{số từ câu mô hình}} \qquad \text{Recall} = \frac{LCS}{\text{số từ câu đáp án}} \qquad \text{ROUGE-L} = F_1$$

$LCS$ là độ dài chuỗi từ chung dài nhất, giữ đúng thứ tự.

- **Vì sao dùng:** tự động, rẻ, chạy được trên hàng nghìn câu.
- **Khi nào dùng:** tóm tắt văn bản, hoặc làm số phụ để so với bài khác.
- **Vì sao không dùng làm độ đo chính:** nó đo giống chữ, không đo đúng luật.

| | Nội dung |
|---|---|
| Đáp án | Phạt tiền từ **800.000** đồng đến **1.000.000** đồng và trừ 4 điểm |
| Mô hình | Phạt tiền từ **400.000** đồng đến **600.000** đồng và trừ 4 điểm |

Mức phạt sai hoàn toàn nhưng ROUGE-L vẫn đạt **83,3%** (10 trên 12 từ trùng nhau).

- **Bài đã dùng:** VLQA [8], VLegal-Bench [6].

#### BERTScore

So nghĩa của từng từ bằng véc-tơ của một mô hình ngôn ngữ, rồi tính Precision, Recall, F1.

- **Vì sao dùng:** nhận ra câu cùng nghĩa nhưng khác chữ.
- **Khi nào dùng:** làm số phụ cho câu trả lời dạng diễn giải.
- **Hạn chế:** vẫn có thể cho điểm cao khi sai một con số.
- **Bài đã dùng:** VLQA [8], VLegal-Bench [6]. VLegal-Bench ghi nhận điểm tự động chỉ tương quan 0,44–0,66 với chuyên gia.

#### LLM chấm (LLM-as-a-judge)

Một LLM khác chấm theo bảng tiêu chí.

- **Vì sao dùng:** nhanh và rẻ khi có hàng trăm câu.
- **Khi nào dùng:** khi người không chấm xuể, và **đã so với người chấm** trên một mẫu nhỏ.
- **Bài đã dùng:** Prior và cs. [1], có một chuyên gia chấm đối chiếu 192 câu trả lời, κ = 0,751.

### 6.2. Đo tra cứu (chỉ khi làm RAG)

#### Recall@k

$$\text{Recall@}k = \frac{\text{số điều luật cần có nằm trong } k \text{ đoạn đầu}}{\text{tổng số điều luật cần có}}$$

- **Vì sao dùng:** điều luật không được tìm thấy thì mô hình khó trả lời đúng.
- **Khi nào dùng:** luôn dùng khi có RAG.
- **Ví dụ:** cần 2 điều, 5 đoạn đầu có 1 điều. Recall@5 = 50%.
- **Bài đã dùng:** VLQA [8], Yao và cs. [5].

#### MRR

$$\text{MRR} = \frac{1}{N}\sum_{i=1}^{N}\frac{1}{\text{vị trí của kết quả đúng đầu tiên ở câu } i}$$

- **Vì sao dùng:** thưởng cho hệ thống đưa điều luật đúng lên cao.
- **Khi nào dùng:** khi mỗi câu chủ yếu cần **một** điều luật.
- **Ví dụ:** ba câu có kết quả đúng ở vị trí 1, 2, 4. MRR = (1 + 1/2 + 1/4) / 3 = 0,583.
- **Bài đã dùng:** VLQA [8].

#### nDCG@k

$$\text{DCG@}k = \sum_{j=1}^{k}\frac{rel_j}{\log_2(j+1)} \qquad \text{nDCG@}k = \frac{\text{DCG@}k}{\text{DCG@}k \text{ của thứ tự lý tưởng}}$$

$rel_j$ là mức liên quan của đoạn ở vị trí $j$.

- **Vì sao dùng:** xét cả thứ hạng lẫn mức độ liên quan.
- **Khi nào dùng:** khi có nhiều điều luật liên quan ở mức khác nhau. Pilot chưa cần.
- **Bài đã dùng:** VLQA [8], ViLegalLM [9].

#### Tỷ lệ lấy nhầm phiên bản

$$\frac{\text{số đoạn không có hiệu lực tại thời điểm cần xét}}{\text{tổng số đoạn lấy về}}$$

- **Vì sao dùng:** đo thẳng việc lọc theo ngày có tác dụng không. Đây là độ đo do đề tài đề xuất.
- **Khi nào dùng:** so RAG thường (B) với RAG lọc ngày (C).

### 6.3. Đo độ đồng thuận của người chấm

#### Tỷ lệ chấm giống nhau

$$\frac{\text{số cặp điểm giống nhau}}{\text{tổng số cặp điểm}}$$

- **Vì sao dùng:** dễ hiểu.
- **Hạn chế:** cao giả khi hầu hết các câu đều được 0 điểm. Phải báo cáo kèm một hệ số bên dưới.

#### Cohen's kappa

$$\kappa = \frac{P_o - P_e}{1 - P_e}$$

$P_o$ là tỷ lệ giống nhau thực tế, $P_e$ là tỷ lệ giống nhau do tình cờ.

- **Khi nào dùng:** đúng **hai** người chấm.
- **Bài đã dùng:** Prior và cs. [1], Magesh và cs. [2] (κ = 0,77).

#### Krippendorff's alpha (đề tài dùng)

$$\alpha = 1 - \frac{D_o}{D_e}$$

$D_o$ là mức bất đồng thực tế, $D_e$ là mức bất đồng nếu chấm ngẫu nhiên.

- **Vì sao dùng:** cho phép nhiều người chấm, có ô trống, và thang có thứ bậc như K.
- **Khi nào dùng:** từ hai người chấm trở lên, hợp với **ba sinh viên**.
- **Cách tính khoảng cách:** với P và C, khác nhau là 1, giống nhau là 0. Với K, dùng $(a-b)^2$ để lệch 0 với 1 bị phạt nặng hơn lệch 0 với 0,5.

**Ví dụ:** ba người chấm P cho 5 câu.

| Câu | Người 1 | Người 2 | Người 3 |
|---|---|---|---|
| 1 | 1 | 1 | 1 |
| 2 | 0 | 0 | 0 |
| 3 | 0 | 0 | 1 |
| 4 | 0 | 0 | 0 |
| 5 | 0 | 0 | 0 |

Tỷ lệ giống nhau là 86,7%, còn α = 0,68.

| α | Cách hiểu thường dùng |
|---|---|
| Từ 0,80 | Đáng tin |
| 0,667 đến dưới 0,80 | Chỉ nên kết luận tạm |
| Dưới 0,667 | Xem lại tiêu chí và chấm lại |

### 6.4. So sánh hai cấu hình

#### Mức cải thiện

$$\Delta = \text{điểm cấu hình mới} - \text{điểm A1}$$

So trên **cùng mô hình và cùng câu hỏi**.

#### Khoảng tin cậy 95%

- **Vì sao dùng:** cho biết con số có thể dao động bao nhiêu.
- **Khi nào dùng:** mọi kết quả chính thức. Với tỷ lệ 0/1 thì dùng khoảng Wilson, với K thì dùng bootstrap.
- **Ví dụ:** P = 1/14 có khoảng Wilson từ 1,3% đến 31,5%. Khoảng này rất rộng vì mẫu quá nhỏ.

#### Kiểm định McNemar

Chỉ xét các câu mà hai cấu hình cho kết quả khác nhau: $b$ câu chỉ cấu hình cũ đúng, $c$ câu chỉ cấu hình mới đúng.

$$p = \min\left(1,\; 2\sum_{j=0}^{\min(b,c)}\binom{b+c}{j}\,0{,}5^{\,b+c}\right)$$

- **Khi nào dùng:** so P hoặc C (điểm 0/1) giữa hai cấu hình.
- **Ví dụ:** $b = 1$, $c = 8$ thì $p = 0{,}039$.

#### Bootstrap theo cặp

Lấy mẫu lại các câu hỏi nhiều lần (ví dụ 10.000 lần), mỗi lần tính $\Delta$, rồi lấy khoảng 95% ở giữa.

- **Khi nào dùng:** so K, vì K có ba mức. Nếu khoảng này không chứa 0 thì có dấu hiệu khác biệt thật.

## 7. Độ đo nào cho cấu hình nào

| Cấu hình | K, P, C | Recall@k | Nhầm phiên bản | Câu hỏi trả lời được |
|---|---|---|---|---|
| **A1** – không đưa luật | Có | Không | Không | Mô hình tự nhớ đúng đến đâu? |
| **D** – đưa đúng điều luật | Có | Không | Không | Có luật rồi thì áp dụng đúng không? |
| **B** – RAG thường | Có | Có | Có | Tra cứu giúp được bao nhiêu? |
| **C** – RAG lọc ngày | Có | Có | Có | Lọc ngày có giúp thêm không? |
| **C+** – thêm điều khoản chuyển tiếp | Có | Có | Có | Có xử lý được câu chuyển tiếp không? |

Ở cấu hình D, mô hình đã được cho sẵn văn bản nên P và C dễ cao. Khi đó **K là con số cần xem chính**.

> **C** in đậm trong bảng này là tên cấu hình, khác với tiêu chí C – Căn cứ.

## 8. Hạn chế

- 15 câu chỉ đủ để thử quy trình, không đủ để kết luận mô hình nào tốt hơn.
- Người chấm là sinh viên, không phải luật sư.
- Không chấm phần lập luận.
- P và C chỉ đáng tin khi căn cứ trong đáp án chuẩn đã được người học luật duyệt.
- Không đổi cách chấm giữa chừng. Nếu phải đổi, chấm lại toàn bộ các mô hình.

## 9. Tài liệu tham khảo

1. Prior và cs. (2026), luật Đức. https://arxiv.org/abs/2605.23497
2. Magesh và cs. (2025), *Hallucination-Free?* https://arxiv.org/abs/2405.20362
3. Luật Ban hành văn bản quy phạm pháp luật số 64/2025/QH15, Điều 58. https://hethongphapluat.com/luat-ban-hanh-van-ban-quy-pham-phap-luat-2025/chuong-6
4. *Do Large Language Models Know Colombian Law?* (2026). https://arxiv.org/abs/2610.03639
5. Yao và cs. (2026), quy định liên bang Hoa Kỳ. https://aclanthology.org/2026.aacl-long.42/
6. VLegal-Bench (2026). https://arxiv.org/abs/2512.14554
7. NitiBench+ (2026). https://arxiv.org/abs/2611.03576
8. VLQA (2025). https://arxiv.org/abs/2507.19995
9. ViLegalLM (2026). https://github.com/ntphuc149/ViLegalLM
10. Artstein và Poesio (2008), về đo độ đồng thuận. https://doi.org/10.1162/coli.07-034-r2
