# Báo cáo cá nhân — Insight 2: Phân cụm khách hàng (RFM + K-Means)

- **Thành viên thực hiện:** Hoàng Đức Anh — MSSV: `1871020060` — GitHub: `HoangDucAnh21`
- **Nhóm:** Nhóm 01 — Lớp CNTT 18-03 (Định hướng HTTT) — FIT4112 *FIT-DNU CONQUER – K18*
- **Nhánh Git:** `feat/duc-anh-rfm`
- **Notebook minh chứng (đã chạy lưu output thật):** [`../notebooks/02_rfm_kmeans_insights.ipynb`](../notebooks/02_rfm_kmeans_insights.ipynb)
- **Dữ liệu nguồn:** `../data/transactions_rfm.csv` *(độc lập, không ghép với `transactions_apriori.csv`)*

---

## 1. Dữ liệu, làm sạch, công thức RFM & vai trò chuẩn hóa

### 1.1 Tổng quan dữ liệu & kiểm kê làm sạch (`In[2]`, `In[3]`)

- **Nguồn & bản chất:** Dữ liệu giả lập demo từ Lab 2 học phần FIT4112, gồm 8 cột (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`), không chứa thông tin cá nhân nhạy cảm.
- **Đơn vị phân tích:** Khách hàng (`CustomerID`).
- **Phạm vi thời gian:** `2025-12-08 10:00:00` → `2026-06-28 10:00:00` (tất cả giao dịch hợp lệ phát sinh lúc `10:00:00`).
- **Mốc thời gian cố định tính Recency:** **`2026-07-01`** (chuẩn hóa ngày giao dịch về `00:00:00` bằng `.dt.normalize()` để tính đúng số ngày lịch, đồng bộ 100% với Lab 2 gốc và nhánh `feat/tuan-anh-extended` của nhóm trưởng; tránh bị cắt cụt phần giờ `14 giờ` làm lệch `-1` ngày).
- **Đơn vị tiền tệ:** Tệp CSV không ghi mã tiền tệ tường minh. Toàn bộ giao dịch sạch thuộc `United Kingdom`, nên báo cáo giữ nguyên theo **đơn vị tiền tệ gốc** (tham chiếu ngữ cảnh UK là GBP, không tự quy đổi sang VND).

| Chỉ tiêu | Trước làm sạch | Sau làm sạch |
|---|---:|---:|
| Số dòng giao dịch | 933 | **928** *(giữ lại 99,46%)* |
| Số hóa đơn (`InvoiceNo` duy nhất) | 469 | **464** |
| Số khách hàng (`CustomerID` duy nhất) | 96 *(không kể dòng thiếu)* | **96** |
| Số sản phẩm (`StockCode` / `Description`) | 10 | **10** |
| Tổng doanh thu hợp lệ | — | **91.652,48** *(đơn vị tiền tệ gốc)* |
| Số dòng trùng lặp hoàn toàn | 0 | 0 |

**Chi tiết 5 dòng lỗi bị loại (`In[3]`):**

| `InvoiceNo` | Sản phẩm | `Quantity` | `UnitPrice` | `CustomerID` | `Country` | Lý do loại |
|---|---|---:|---:|---|---|---|
| `C799999` | `P001` — Premium Bundle | -1 | 49,00 | `10001` | United Kingdom | Hóa đơn hủy (bắt đầu bằng `C`) & `Quantity <= 0` |
| `799998` | `P002` — Office Essentials | -2 | 12,00 | `10001` | United Kingdom | `Quantity <= 0` |
| `799997` | `P003` — Gift Set | 2 | 0,00 | `10001` | United Kingdom | `UnitPrice <= 0` |
| `799996` | `P004` — Tea | 1 | 5,00 | `NaN` | United Kingdom | Thiếu `CustomerID` |
| `799995` | `P005` — Stationery | 1 | 3,00 | `10001` | France | Ngoài thị trường `United Kingdom` |

### 1.2 Câu hỏi khai phá (nêu trước khi phân tích)

1. Khách hàng chi tiêu cao nhất (*Monetary* cao) có đồng thời là nhóm mua thường xuyên nhất (*Frequency* cao) và mới quay lại gần đây nhất (*Recency* thấp) hay không?
2. Có nhóm khách hàng nào giá trị khá/cao nhưng đang có dấu hiệu rời bỏ (lâu không quay lại) hay không — và nếu chỉ được chọn **1 nhóm khách hàng** để triển khai chiến dịch chăm sóc chủ động trước tiên thì nên chọn ai và vì sao?

### 1.3 Công thức RFM & lý do dùng `nunique(InvoiceNo)` (`In[4]`)

- **Recency (`R`):** `(Timestamp("2026-07-01") - max(InvoiceDate).normalize()).days` — số ngày lịch từ lần mua gần nhất đến mốc `2026-07-01` (*càng nhỏ càng tốt*).
- **Frequency (`F`):** `nunique(InvoiceNo)` — số hóa đơn duy nhất của mỗi khách. **Không dùng `count(InvoiceNo)`** vì mỗi dòng trong CSV là một mặt hàng (*line item*) chứ không phải một lần mua. Kiểm chứng trực tiếp trên dữ liệu sạch: tỷ lệ `LineCount / Frequency = 2,0` cho **tất cả 96 khách hàng** (`928 / 464 = 2,0`) → dùng `count()` sẽ thổi phồng `F` gấp đôi thực tế! (Trên dữ liệu thật nhiều giỏ hàng lớn nhỏ khác nhau, sai lệch này còn nghiêm trọng hơn.)
- **Monetary (`M`):** `sum(Quantity * UnitPrice)` — tổng chi tiêu hợp lệ theo đơn vị tiền tệ gốc.

### 1.4 Vai trò chuẩn hóa `log1p + StandardScaler` (`In[4]`, `In[5]`)

K-Means sử dụng khoảng cách **Euclid** nên rất nhạy với thang đo và độ lệch phân bố:

| Biến | Min – Max (gốc) | Trung bình / Trung vị (gốc) | `std` gốc | `skew` gốc | `skew` sau `log1p` |
|---|---:|---:|---:|---:|---:|
| `Recency` (ngày) | **3 – 157** | **69,00 / 59,00** | 59,72 | 0,250 | **-0,230** |
| `Frequency` (đơn) | 2 – 9 | 4,83 / 4,50 | 2,65 | 0,211 | **0,004** |
| `Monetary` (tiền gốc) | 31,50 – 3.418,56 | 954,71 / 306,45 | 1.291,40 | 1,083 | **0,267** |

- `log1p(x) = ln(1 + x)` nén đuôi phải của `Monetary` (`skew: 1,083 → 0,267`) và đưa cả 3 chiều về thang tỷ lệ tương đối.
- `StandardScaler` đưa cả 3 biến đã log về trung bình `0`, độ lệch chuẩn `1`, ngăn `Monetary` (`std = 1.291,40`) áp đảo `Frequency` (`std = 2,65`) và `Recency` (`std = 59,72`).

![Phân bố RFM trước và sau log1p](../figures/02_rfm_preprocessing_skew.png)

---

## 2. Kết quả thử nghiệm `k`, hồ sơ cụm & biểu đồ

### 2.1 Khảo sát `k = 2, 3, 4` và đối chiếu `k = 5` (`random_state=42, n_init=10`, `In[6]`, `In[8]`)

| `k` | Inertia (SSE) | Silhouette (`log1p + StandardScaler`) | Min / Max cụm | Quy mô từng cụm (`n = 96`) | Nhận xét chọn mô hình |
|---:|---:|---:|---:|---|---|
| 2 | 108,767 | 0,5904 | 48 / 48 | `C0:48, C1:48` | Quá thô, gộp mất nhóm VIP và nhóm nguy cơ rời bỏ |
| 3 | 47,633 | 0,6938 | 24 / 48 | `C0:48, C1:24, C2:24` | **Gộp nhầm** 24 khách mới (`R=11–23`) với 24 khách ngủ đông (`R=145–157`) |
| **4** | **9,435** | **0,8227** | **24 / 24** | **`C0:24, C1:24, C2:24, C3:24`** | **Được chọn:** điểm gãy Elbow mạnh (giảm 80,2% từ `k=3`), Silhouette cao nhất, 4 cụm cân bằng & rõ hành động |
| 5 | 6,891 | 0,7588 | 12 / 24 | `C0:24, C1:24, C2:12, C3:24, C4:12` | Silhouette giảm `0,0639`; **chẻ đôi cụm VIP** thành 2 nửa đều (`12` KH `R=3–7` vs `12` KH `R=9–15`) dù `F` TB đều `8,33` và `M` TB gần giống hệt (`3.147,52` vs `3.128,32`) → phân mảnh thừa |

**Phép kiểm chứng tiền xử lý — Vì sao không chỉ nhìn Silhouette? (`In[6]`)**

| `k` | Silhouette thô (chưa chuẩn hóa) | Silhouette chỉ `StandardScaler` | Silhouette `log1p + StandardScaler` | `ARI(log1p+Std vs Raw)` | `ARI(log1p+Std vs Std)` |
|---:|---:|---:|---:|---:|---:|
| 2 | 0,9051 | 0,6403 | 0,5904 | 0,2440 | 0,2440 |
| 3 | 0,8944 | 0,7199 | 0,6938 | 1,0000 | 0,4571 |
| **4** | **0,8897** | **0,8833** | **0,8227** | **0,6304** | **1,0000** |
| 5 | **0,9135** | 0,8623 | 0,7588 | 0,9056 | 0,9056 |

Dù dữ liệu thô cho Silhouette cao hơn (`0,8897` tại `k=4`, `0,9135` tại `k=5`), phân hoạch tại `k=4` lại lệch hẳn (`ARI = 0,6304`, quy mô `{0:48, 1:16, 2:24, 3:8}`) vì `Monetary` nuốt chửng `R` và `F`, gộp chung khách mới với khách ngủ đông! Kết luận: **không được so sánh trực tiếp Silhouette giữa hai không gian đặc trưng khác nhau và không chọn `k` chỉ dựa trên điểm số cao nhất.**

![Khảo sát chọn số cụm k — Elbow, Silhouette và quy mô cụm](../figures/02_kmeans_k_selection.png)

### 2.2 Bảng hồ sơ cụm gốc (`k = 4`, sắp xếp theo doanh thu giảm dần, `In[9]`, `In[10]`, `In[13]`)

> **Lưu ý về nhãn số cụm:** Các nhãn `0, 1, 2, 3` do K-Means gán **tùy ý theo tâm khởi tạo**, **không có thứ bậc** (cụm `3` không tốt hơn cụm `0`). Ý nghĩa phải đọc từ hồ sơ RFM gốc dưới đây.

| Nhãn cụm | Persona | Số KH (% KH) | Số hóa đơn | Doanh thu (% DT) | AOV | R TB / TV (min–max, ngày) | F TB / TV (min–max, đơn) | M TB / TV (min–max, tiền gốc) | Silhouette TB |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **2** | **VIP / Trung thành giá trị cao** | 24 (25,0%) | 200 | **75.310,08 (82,17%)** | 376,55 | **8,5 / 8,0 (3–15)** | 8,33 / 8,0 (8–9) | 3.137,92 / 3.049,44 (2.970,24–3.418,56) | 0,7827 |
| **1** | **Giá trị khá — Nguy cơ rời bỏ** | 24 (25,0%) | 152 | **14.460,20 (15,78%)** | 95,13 | **100,5 / 100,0 (95–107)** | 6,33 / 6,0 (6–7) | 602,51 / 576,30 (561,00–674,56) | 0,9272 |
| **0** | **Khách mới — Chi tiêu thấp** | 24 (25,0%) | 56 | 941,10 (1,03%) | 16,81 | **16,5 / 16,0 (11–23)** | 2,33 / 2,0 (2–3) | 39,21 / 35,40 (31,50–51,90) | 0,7545 |
| **3** | **Ngủ đông — Chi tiêu thấp** | 24 (25,0%) | 56 | 941,10 (1,03%) | 16,81 | **150,5 / 150,0 (145–157)** | 2,33 / 2,0 (2–3) | 39,21 / 35,40 (31,50–51,90) | 0,8264 |
| **Tổng** | **Kiểm tra mẫu số** | **96 (100,0%)** | **464** | **91.652,48 (100,00%)** | — | — | — | — | **0,8227** |

**Nhóm sản phẩm đặc trưng từng persona (`In[10]`):**
- **Cụm 2 (VIP):** `Premium Bundle` (34,1% DT cụm), `Luxury Decor` (33,9%), `Gift Set` (32,0%).
- **Cụm 1 (Giá trị khá — Nguy cơ rời bỏ):** `Desk Organizer` (34,4%), `Gift Set` (34,3%), `Office Essentials` (31,2%). *(Giao thoa sản phẩm `Gift Set` với VIP → gợi ý cơ hội nâng hạng đơn hàng!)*
- **Cụm 0 (Khách mới — Chi tiêu thấp):** `Snacks` (35,9%), `Stationery` (35,2%), `Tea` (28,9%).
- **Cụm 3 (Ngủ đông — Chi tiêu thấp):** `Tea` (35,9%), `Budget Snacks` (35,2%), `Household Supplies` (28,9%).

### 2.3 Biểu đồ phân bố cụm, so sánh hồ sơ & Silhouette chi tiết

*(Lưu ý trên Hình 3a: **K-Means được huấn luyện trên không gian 3 chiều** `log_R, log_F, log_M` đã chuẩn hóa; **PCA 2D chỉ dùng để trực quan hóa**, giải thích **99,53%** phương sai: `PC1 = 74,19%`, `PC2 = 25,33%`.)*

![Phân bố 4 cụm trên PCA 2D và mặt phẳng gốc Recency vs Monetary](../figures/02_cluster_distribution_pca.png)

![Hồ sơ chi tiết 4 persona: tỷ trọng doanh thu và boxplot R, F, M gốc](../figures/02_cluster_profile_comparison.png)

![Biểu đồ Silhouette chi tiết từng khách hàng tại k = 4](../figures/02_silhouette_per_cluster.png)

---

## 3. Insight 2 — Phân tích đầy đủ 5 câu hỏi

### (a) Nhóm phát hiện được gì?
1. **Doanh thu tập trung cực đoan (vượt ngưỡng Pareto 80/20):** **Cụm 2 (VIP)** chỉ chiếm **25,0% số khách** (24/96) nhưng tạo ra **82,17% tổng doanh thu** (`75.310,08`), đồng thời dẫn đầu cả về tần suất (`F` TB `8,33`) lẫn độ mới (`R` TB `8,5` ngày, TV `8,0`) — tức trả lời **"CÓ"** cho câu hỏi *"khách chi tiêu cao nhất có trung thành nhất không?"*.
2. **Phát hiện rủi ro ẩn lớn nhất — Cụm 1 (Giá trị khá — Nguy cơ rời bỏ):** Dù từng mua khá thường xuyên (`F = 6–7` đơn) và đóng góp **15,78% doanh thu** (`14.460,20`, gấp **15,4 lần** mỗi cụm chi tiêu thấp), nhóm này đã **95–107 ngày (~3–3,5 tháng) không quay lại**.
3. **Phát hiện bất ngờ về cấu trúc dữ liệu:** **Cụm 0 (Khách mới)** và **Cụm 3 (Ngủ đông)** có phân bố `F` và `M` **giống hệt nhau 100%** (`F` TB `2,33`, `M` TB `39,21`, doanh thu `941,10`), chỉ khác nhau về `R` (`11–23` ngày vs `145–157` ngày) và danh mục sản phẩm. Nếu bỏ chuẩn hóa hoặc chọn `k = 3`, hai nhóm này bị gộp sai.

### (b) Bằng chứng số liệu ở đâu?
- Bảng làm sạch & mẫu số đối soát: notebook [`In[3]`, `In[4]`, `In[9]`](../notebooks/02_rfm_kmeans_insights.ipynb) (`933 → 928` dòng, `464` hóa đơn, `96` khách, `91.652,48`).
- Khảo sát `k = 2, 3, 4, 5` & đối chiếu tiền xử lý: `In[6]`, `In[8]`, Hình [`02_kmeans_k_selection.png`](../figures/02_kmeans_k_selection.png) (`k=4`: `Inertia = 9,435`, `Silhouette = 0,8227`, `ARI(log1p+Std vs Raw) = 0,6304`).
- Tương quan `F–M = 0,870`: `In[4]`.
- Hồ sơ cụm gốc, danh mục sản phẩm & `F/M` trùng hệt giữa Cụm 0 và Cụm 3: `In[9]`, `In[10]`, Hình [`02_cluster_distribution_pca.png`](../figures/02_cluster_distribution_pca.png), Hình [`02_cluster_profile_comparison.png`](../figures/02_cluster_profile_comparison.png).
- Độ đồng nhất từng điểm (0 khách có Silhouette âm, thấp nhất `0,6214`): `In[13]`, Hình [`02_silhouette_per_cluster.png`](../figures/02_silhouette_per_cluster.png).

### (c) Vì sao phát hiện này đáng quan tâm?
- **Chi phí của sự thờ ơ với nhóm VIP:** Mất **1 khách VIP** trung bình làm hụt `3.137,92` doanh thu — tương đương mất **`5,2` khách Cụm 1** hoặc **`80,0` khách Cụm 0/3**.
- **Rủi ro chảy máu doanh thu tại Cụm 1:** Cụm 2 + Cụm 1 nắm tới **97,95% tổng doanh thu** (`89.770,28`). Nếu để Cụm 1 trượt sang ngủ đông, doanh nghiệp mất gần **1/6 doanh thu** dù trước đó họ đã là khách quen (`6–7` đơn/người).
- **Tránh lãng phí ngân sách CRM:** Dồn khuyến mãi đại trà cho Cụm 3 (Ngủ đông, chỉ `1,03%` DT) hay đối xử giống nhau với Cụm 0 và Cụm 3 sẽ làm biên lợi nhuận chiến dịch rất thấp.

### (d) Hành động ưu tiên cụ thể, người dùng kết quả & KPI theo dõi

**Trả lời trực tiếp: Nếu chỉ được chọn 1 chiến dịch kích hoạt chủ động ngay lúc này?**  
→ **Ưu tiên triển khai chiến dịch "Win-back" cho Cụm 1 (Giá trị khá — Nguy cơ rời bỏ)** vì đây là nhóm đang *có nguy cơ mất thực tế* (im lặng 95–107 ngày) nhưng đã có nền tảng trung thành (`6–7` đơn) và giá trị đủ lớn (`15,78%` DT) để đem lại doanh thu gia tăng (*incremental lift*) rõ nhất. Song song đó, giữ cơ chế đặc quyền **chi phí thấp** cho Cụm 2 (VIP) để bảo vệ `82,17%` doanh thu lõi vì hiện họ vẫn đang quay lại đều đặn (`3–15` ngày).

| Persona (Nhãn cụm) | Hành động ưu tiên cụ thể (không sáo rỗng) | Người dùng kết quả | KPI theo dõi kiểm chứng |
|---|---|---|---|
| **Cụm 1 — Giá trị khá, Nguy cơ rời bỏ** *(Ưu tiên kích hoạt #1)* | Chạy chuỗi win-back 14 ngày (email/Zalo cá nhân hóa) nhắc lại nhóm hàng văn phòng đã mua (`Desk Organizer`, `Office Essentials`) kèm voucher theo ngưỡng đơn cho `Gift Set` (cầu nối sang danh mục VIP); khảo sát ngắn 1 câu lý do ngưng mua nếu không mở/đặt lại. | CRM / Marketing & CSKH | **Tỷ lệ quay lại trong 30 ngày** (% trên 24 KH), **tỷ lệ mở/click ưu đãi**, **doanh thu thu hồi** (mục tiêu ≥ 15–20% nhóm quay lại), **giảm `R` trung vị** từ `100` xuống `< 30` ngày |
| **Cụm 2 — VIP / Trung thành giá trị cao** *(Ưu tiên bảo vệ doanh thu lõi)* | Chăm sóc chủ động chi phí thấp: đặt trước bộ sưu tập mới (`Premium Bundle`, `Luxury Decor`), miễn phí vận chuyển / gói quà cho `Gift Set`, gán kênh hỗ trợ ưu tiên; **tránh giảm giá sâu** gây bào mòn biên lợi nhuận. | Quản lý khách hàng (Account/VIP Manager) & Kinh doanh | **Tỷ lệ giữ chân (Retention Rate)** sau 30/60 ngày (ngưỡng cảnh báo nếu `R > 21` ngày), **AOV duy trì ≥ 376**, **không sụt giảm tần suất `F`** |
| **Cụm 0 — Khách mới, Chi tiêu thấp** *(Nuôi dưỡng chọn lọc)* | Tự động hóa email gợi ý mua lặp sau 14 ngày với sản phẩm giá dễ tiếp cận (`Snacks`, `Stationery`, `Tea`); thử nghiệm combo tăng giá trị đơn (gợi ý thêm 1 món nhỏ để nâng AOV từ `16,81`). | Marketing Automation | **Tỷ lệ chuyển đổi sang đơn thứ 3–4 trong 45 ngày**, **mức tăng AOV** (`> 16,81`) |
| **Cụm 3 — Ngủ đông, Chi tiêu thấp** *(Tối ưu chi phí)* | **Cắt khỏi chiến dịch giảm giá tốn phí / gọi điện thủ công**; chỉ gửi 1 thông báo thanh lý/đánh thức chi phí gần bằng 0 mỗi quý cho `Budget Snacks`, `Household Supplies`, nếu không tương tác thì chuyển danh sách *low-touch*. | Vận hành CRM | **ROI / Chi phí trên mỗi đơn thu hồi**, **tỷ lệ hủy đăng ký email (unsubscribe)** |

### (e) Khi nào kết luận không còn đúng? / Giới hạn cần lưu ý
1. **Dữ liệu giả lập rất "sạch" (giới hạn lớn nhất):** 4 cụm đều đúng `24` khách (`25%`), mỗi hóa đơn đều đúng `2` dòng hàng, sản phẩm tách bạch hoàn toàn theo persona. Dữ liệu bán lẻ thực tế sẽ nhiễu hơn, có phân bố đuôi dài lệch mạnh hơn, khách vãng lai 1 đơn và nhiều sản phẩm chồng lấp — khi đó chưa chắc `k = 4` hay `Silhouette = 0,8227` còn đúng.
2. **Độ nhạy với mốc thời gian & cửa sổ quan sát:** Nếu dời mốc `2026-07-01` xa hơn (ví dụ 2 tháng sau mà không có dữ liệu mới), `R` của mọi khách đều tăng và có thể kéo Cụm 0 hoặc Cụm 2 vượt ngưỡng rời bỏ. Ngoài ra, 1 năm thật sẽ có **tính mùa vụ** (lễ, Tết) mà khoảng ~6,7 tháng giả lập chưa phản ánh.
3. **Thiếu biên lợi nhuận (profit margin):** `Monetary` đo **doanh thu gộp**, chưa phải lợi nhuận ròng. Nếu Cụm 2 chủ yếu mua hàng biên lợi nhuận thấp hoặc được chiết khấu lớn, thứ tự ưu tiên theo lợi nhuận có thể khác.
4. **Hạn chế phương pháp:** K-Means giả định cụm dạng cầu trong không gian đã chuẩn hóa; Silhouette **chỉ đo độ tách hình học**, không đo trực tiếp hiệu quả kinh doanh hay lợi ích của chiến dịch chăm sóc (cần kiểm chứng bằng A/B test thực tế).
5. **Đơn vị tiền tệ chưa ghi tường minh trong CSV:** cần xác nhận lại đơn vị chính thức từ nguồn hệ thống POS trước khi đưa vào báo cáo tài chính thực tế.

---

## 4. Link 2 repo Lab cá nhân của Hoàng Đức Anh

| STT | Nội dung | URL Repository GitHub cá nhân |
|---:|---|---|
| 1 | Lab 1 — Apriori (Luật kết hợp) | https://github.com/FIT-18-03/fit4112-lab01-1871020060 |
| 2 | Lab 2 — RFM / K-Means (Phân cụm khách hàng) | https://github.com/FIT-18-03/fit4112-lab02-1871020060 |

---

## 5. Khai báo sử dụng AI, checklist tự kiểm chứng & 4 câu hỏi vấn đáp

### 5.1 Khai báo sử dụng AI & cách tự kiểm chứng
- **Phần AI hỗ trợ:** Gợi ý cấu trúc notebook/báo cáo theo đề bài, viết khung code tiền xử lý RFM/K-Means/PCA và hàm vẽ biểu đồ `matplotlib`/`seaborn`, rà soát cách trình bày 5 câu hỏi của Insight 2 và câu hỏi phản biện.
- **Cách tự kiểm chứng độc lập:**
  - Chạy lại toàn bộ notebook từ đầu bằng `.venv` (`python -m nbconvert --to notebook --execute --inplace notebooks/02_rfm_kmeans_insights.ipynb`), xác nhận **13/13 code cell thực thi thành công, 0 lỗi**.
  - Kiểm tra đồng bộ mốc Recency `2026-07-01` (chuẩn hóa ngày `.normalize()`) khớp đúng với Lab 2 gốc và nhánh `feat/tuan-anh-extended` (`Silhouette = 0,8227`, `Inertia = 9,435`).
  - Kiểm tra đối soát tổng: `933 - 5 = 928` dòng sạch, `469 - 5 = 464` hóa đơn, `24+24+24+24 = 96` khách (`100,0%`), `75.310,08 + 14.460,20 + 941,10 + 941,10 = 91.652,48` (`100,00%`).
  - Tự đối chiếu trực tiếp 5 dòng lỗi gốc trong `data/transactions_rfm.csv` và mở từng biểu đồ PNG trong `figures/` để kiểm tra nhãn, trục và đơn vị.

### 5.2 Checklist tự kiểm chứng trước khi nộp / trình bày
- [x] Không ghép `transactions_rfm.csv` với `transactions_apriori.csv`.
- [x] Dùng đường dẫn tương đối (`../data/transactions_rfm.csv`, `../figures/`).
- [x] Mốc `Recency` cố định `2026-07-01` (chuẩn hóa ngày lịch `.normalize()`), khớp `Silhouette = 0,8227`.
- [x] Đúng tên file theo `docs/PROJECT_PLAN.md`: `reports/02_rfm_insight.md`.
- [x] Không commit `.venv/`, cache hay file ngoài phạm vi `02_*`.
- [x] Khảo sát đủ `k = 2, 3, 4` và kiểm tra thêm `k = 5` với cùng `random_state=42`, `n_init=10`.
- [x] Ghi rõ lý do dùng `nunique(InvoiceNo)`, vai trò `log1p + StandardScaler`, nhãn số cụm không có thứ bậc, và lưu ý K-Means chạy trên không gian 3D.
- [x] Đã cập nhật đủ 2 URL thật repo Lab 1 & Lab 2 của Hoàng Đức Anh ở mục 4.

### 5.3 Bốn câu hỏi vấn đáp nhanh (kèm trả lời ngắn theo đúng số liệu)

1. **Hỏi:** *Tại sao em dùng `nunique(InvoiceNo)` thay vì `count(InvoiceNo)` khi tính Frequency?*  
   **Đáp:** Vì mỗi dòng trong CSV là một sản phẩm trong hóa đơn (*line item*), không phải một lần mua. Trên `transactions_rfm.csv`, mọi hóa đơn sạch đều có đúng `2` dòng (`LineCount / Frequency = 2,0` cho cả `96` khách), nên dùng `count()` sẽ làm `Frequency` của tất cả khách bị nhân đôi sai thực tế.

2. **Hỏi:** *Nếu không chuẩn hóa dữ liệu thô, Silhouette tại `k = 4` là `0,8897` (thậm chí `k = 5` là `0,9135`) — cao hơn `0,8227` của `log1p + StandardScaler`. Tại sao em không chọn dữ liệu thô?*  
   **Đáp:** Vì Silhouette chỉ đo độ tách hình học **trong chính không gian đặc trưng đang xét**, không so sánh trực tiếp giữa hai thang đo khác nhau được. Ở dữ liệu thô, `Monetary` (`std = 1.291,40`) lấn át `Frequency` (`std = 2,65`) và `Recency` (`std = 59,72`), nên phân hoạch bị lệch (`ARI = 0,6304`), gộp nhầm khách mới (`R = 11–23`) với khách ngủ đông (`R = 145–157`).

3. **Hỏi:** *Trong kết quả `k = 4`, cụm 2 có doanh thu cao nhất và cụm 3 thấp nhất — có phải nhãn số càng nhỏ/lớn càng tốt không? Tại sao chọn `k = 4` thay vì `k = 3` hay `k = 5`?*  
   **Đáp:** Không — nhãn `0, 1, 2, 3` do K-Means gán tùy ý theo tâm khởi tạo, không có thứ bậc. Em chọn `k = 4` vì `k = 3` gộp mất khách mới với khách ngủ đông, `k = 5` giảm Silhouette (`0,8227 → 0,7588`) và chẻ đôi vô ích cụm VIP thành `12` và `12` khách có `F` TB đều `8,33` và `M` TB gần giống hệt; riêng `k = 4` đạt điểm gãy Elbow mạnh (`Inertia: 47,63 → 9,43`), Silhouette cao nhất (`0,8227`) và `4` cụm cân bằng `24` khách rõ hành động.

4. **Hỏi:** *Nếu công ty chỉ có ngân sách triển khai 1 chiến dịch chăm sóc chủ động ngay bây giờ, em chọn cụm nào và theo dõi KPI nào?*  
   **Đáp:** Em ưu tiên kích hoạt chiến dịch win-back cho **Cụm 1 (Giá trị khá — Nguy cơ rời bỏ)**: `24` khách (`25%`), từng mua `6–7` đơn, đóng góp `15,78%` doanh thu (`14.460,20`) nhưng đã im lặng `95–107` ngày, song song giữ chăm sóc chi phí thấp cho **Cụm 2 (VIP, `82,17%` DT)** vốn vẫn tự quay lại sau `3–15` ngày. KPI chính là **tỷ lệ quay lại sau 30 ngày**, **doanh thu thu hồi** và **giảm `R` trung vị từ `100` xuống `< 30` ngày**.
