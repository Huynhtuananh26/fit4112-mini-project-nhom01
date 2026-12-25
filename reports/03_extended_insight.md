# Insight 3 (Tự mở rộng): Ảo giác Lift do phân tầng phân khúc RFM & kiểm chứng độ nhạy mô hình

- **Người thực hiện:** Huỳnh Tuấn Anh — MSSV `1871020057` (`Huynhtuananh26`, Nhóm trưởng — Nhóm 01, CNTT 18-03, HTTT)
- **Notebook minh chứng:** [`notebooks/03_extended_cross_insight.ipynb`](../notebooks/03_extended_cross_insight.ipynb)
- **Dữ liệu sử dụng:** [`data/transactions_rfm.csv`](../data/transactions_rfm.csv) (933 dòng gốc → 928 dòng hợp lệ, 464 hóa đơn, 96 khách hàng, 10 sản phẩm, tổng doanh thu £91.652,48 — đơn vị tiền tệ gốc, GBP/£ theo ngữ cảnh bán lẻ UK ở Lab 2; dữ liệu giả lập demo của Lab 2)
- **Minh chứng repo Lab cá nhân:**
  - Lab 1 (Apriori): https://github.com/FIT-18-03/fit4112-lab01-1871020057
  - Lab 2 (RFM/K-Means): https://github.com/FIT-18-03/fit4112-lab02-1871020057

> **Kiểm tra điều kiện ghép dữ liệu (cell `In [1]`):** Đối chiếu `data/transactions_apriori.csv` (Lab 1) và `data/transactions_rfm.csv` (Lab 2) cho thấy **0 trùng khớp `InvoiceNo`** và **0 trùng khớp `CustomerID`**. Vì vậy nhóm **không ghép hai tệp**, mà thực hiện phân tích chéo giữa hành vi mua sản phẩm / luật kết hợp và phân khúc RFM **nội bộ trên `data/transactions_rfm.csv`** (tệp có đủ đồng thời `InvoiceNo`, `CustomerID` và `Description`).

---

## 1. Câu hỏi khai phá trước khi phân tích
1. Sản phẩm nào thực sự là **đặc trưng riêng của từng cụm RFM** và sản phẩm nào chỉ là **sản phẩm bán chạy chung/cầu nối**?
2. Các luật kết hợp có `lift` rất cao trên toàn tập `transactions_rfm.csv` (ví dụ `Snacks → Stationery`, `lift = 6,96`) có còn phản ánh nhu cầu mua kèm khi kiểm chứng **trong từng cụm RFM**, hay chỉ là **hiệu ứng Simpson** do trộn 4 phân khúc?
3. Phân khúc RFM (`k = 4`, `log1p + StandardScaler`) nhạy cảm thế nào nếu **bỏ chuẩn hóa**, **bỏ `log1p`**, **dịch mốc `Recency`**, hoặc **quên lọc dữ liệu lỗi**?

---

## 2. Trả lời 5 câu hỏi của một insight có giá trị

### (1) Phát hiện gì?
1. **8/10 sản phẩm hoàn toàn độc quyền theo từng cụm RFM**, chỉ có **2 sản phẩm cầu nối** là `Gift Set` (chung giữa 2 cụm giá trị cao) và `Tea` (chung giữa 2 cụm giá trị thấp). Không có sản phẩm nào bán chạy đồng đều cho cả 4 phân khúc; trong khi đó, chỉ 2 cụm giá trị cao đã tạo **97,95% tổng doanh thu** (£89.770,28 / £91.652,48).
2. **Mọi luật kết hợp có `lift > 1` trên toàn tập đều là ảo giác do phân tầng phân khúc (Simpson's Paradox):** cả 14/14 luật toàn tập có `lift > 1` (cao nhất tới `6,96`) đều tụt xuống **`lift < 1,0` (`0,700`–`0,840`)** khi chạy Apriori bên trong đúng phân khúc mua chúng.
3. **Chọn cấu hình phân cụm máy móc theo Silhouette Score sẽ làm vỡ phân khúc:** `Raw RFM` (không chuẩn hóa) đạt Silhouette cao hơn baseline (`0,890` vs `0,823`) nhưng **ARI tụt xuống `0,630`**, gộp sai nhóm Khách mới và Ngủ đông thành 1 cụm 48 người và xé lẻ cụm VIP.

### (2) Bằng chứng ở đâu?

#### a. Phân biệt sản phẩm cầu nối vs độc quyền & độ lệch doanh thu (cell `In [2]`, `In [3]`, `In [4]`)

| Phân khúc RFM (`k = 4`, 24 KH/cụm) | Số HĐ (% HĐ) | Doanh thu (% DT) | Sản phẩm độc quyền cụm (`Tỷ lệ HĐ cụm`, `Specificity Lift`) | Sản phẩm cầu nối |
|---|---:|---:|---|---|
| **VIP trung thành** (`R=8, F=8, M=£3.049`) | 200 (43,10%) | £75.310,08 (**82,17%**) | `Premium Bundle` (68,0%, `2,32×`), `Luxury Decor` (68,0%, `2,32×`) | `Gift Set` (64,0%, `1,28×`) |
| **Giá trị cao nguy cơ rời bỏ** (`R=100, F=6, M=£576`) | 152 (32,76%) | £14.460,20 (**15,78%**) | `Desk Organizer` (68,4%, `3,05×`), `Office Essentials` (63,2%, `3,05×`) | `Gift Set` (68,4%, `1,37×`) |
| **Khách mới, giá trị thấp** (`R=16, F=2, M=£35`) | 56 (12,07%) | £941,10 (**1,03%**) | `Snacks` (71,4%, `8,29×`), `Stationery` (71,4%, `8,29×`) | `Tea` (57,1%, `3,68×`) |
| **Ngủ đông, giá trị thấp** (`R=150, F=2, M=£35`) | 56 (12,07%) | £941,10 (**1,03%**) | `Budget Snacks` (71,4%, `8,29×`), `Household Supplies` (57,1%, `8,29×`) | `Tea` (71,4%, `4,60×`) |

- `Gift Set` đứng #1 toàn cửa hàng (50,00% hóa đơn, 31,70% doanh thu = £29.057,80) nhưng **không xuất hiện lần nào (0%)** ở 2 cụm giá trị thấp.

![Đặc trưng sản phẩm theo cụm và độ lệch doanh thu](../figures/03_cluster_product_specificity.png)

#### b. Phản chứng luật kết hợp toàn tập vs nội cụm RFM (cell `In [5]`, `In [6]`)

| Phân khúc RFM | Luật đại diện | Support toàn tập | Lift toàn tập (464 HĐ) | Lift nội cụm | Hệ số thổi phồng (`Lift_all / Lift_cụm`) | Tỷ số quy mô (`464 / N_cụm`) |
|---|---|---:|---:|---:|---:|---:|
| Khách mới, giá trị thấp | `Snacks → Stationery` | 0,0517 | **6,960** | **0,840** | **8,286×** | 8,286 |
| Ngủ đông, giá trị thấp | `Household Supplies → Budget Snacks` | 0,0345 | **5,800** | **0,700** | **8,286×** | 8,286 |
| Ngủ đông, giá trị thấp | `Tea → Budget Snacks` | 0,0517 | **3,867** | **0,840** | **4,603×** | 8,286 |
| Giá trị cao nguy cơ rời bỏ | `Desk Organizer → Office Essentials` | 0,1034 | **2,231** | **0,731** | **3,053×** | 3,053 |
| VIP trung thành | `Luxury Decor → Premium Bundle` | 0,1552 | **1,806** | **0,779** | **2,320×** | 2,320 |
| Giá trị cao nguy cơ rời bỏ | `Desk Organizer → Gift Set` | 0,1207 | **1,077** | **0,787** | **1,368×** | 3,053 |

- Đối với mọi cặp sản phẩm độc quyền cụm, hệ số thổi phồng `Lift toàn tập / Lift nội cụm` **bằng chính xác `N_toàn_tập / N_cụm`** (`8,286×`, `3,053×`, `2,320×`).

![Hiệu ứng Simpson giữa Lift toàn tập và Lift nội cụm](../figures/03_simpson_lift_paradox.png)

#### c. Kiểm chứng độ nhạy phân cụm RFM (cell `In [7]`, `In [8]`)

| Kịch bản kiểm thử (`k = 4`) | Silhouette | ARI vs Baseline | Quy mô 4 cụm | Kết luận |
|---|---:|---:|---|---|
| Baseline (`log1p + StandardScaler`) | 0,8227 | 1,0000 | `[24, 24, 24, 24]` | Tách đúng cả trục Recency lẫn giá trị |
| Chỉ `StandardScaler` (bỏ `log1p`) | 0,8833 | 1,0000 | `[24, 24, 24, 24]` | Giữ nguyên phân cụm trên tập giả lập này |
| **`Raw RFM` (không chuẩn hóa)** | **0,8897** | **0,6304** | **`[8, 16, 24, 48]`** | **Vỡ phân cụm:** gộp 24 Khách mới + 24 Ngủ đông = 48; xé 24 VIP thành 16 + 8 |
| Dịch mốc `Recency` (`+30 / +90 / +180` ngày) | 0,8627–0,8732 | 1,0000 | `[24, 24, 24, 24]` | Ổn định do 4 cụm gốc tách biệt rất xa |
| Không lọc 4 dòng lỗi có `CustomerID` | 0,8205 | 1,0000 | `[24, 24, 24, 24]` | ARI không đổi, nhưng hồ sơ VIP `10001` lệch `F: 9→13` (+44,4%), `M: £3.381,12→£3.311,12` |

![Kiểm chứng độ nhạy RFM và ma trận vỡ cụm của Raw RFM](../figures/03_sensitivity_stress_test.png)

### (3) Vì sao đáng quan tâm?
- **Tránh bẫy phân bổ sai ngân sách khuyến mãi:** Nếu đội ngũ xếp hạng chiến dịch theo `lift` toàn tập, cặp đứng #1 (`Snacks → Stationery`, `lift = 6,96`) lại thuộc cụm chỉ đóng góp **1,03% doanh thu** (£941,10). Đẩy combo này toàn cửa hàng sẽ hiển thị lệch nhu cầu cho **87,9% hóa đơn** (408/464) và bỏ quên 2 cụm chiếm **97,95% doanh thu**.
- **Định vị đúng vai trò của thuật toán:** `lift` cao trên toàn tập không chứng minh hiệu ứng mua kèm nội tại; giá trị thực sự là **tín hiệu định danh phân khúc** để cá nhân hóa danh mục và kích hoạt luồng chăm sóc đúng đối tượng.
- **Bảo vệ quy trình kỹ thuật:** Chỉ dựa vào Silhouette Score để chọn mô hình (`Raw RFM = 0,890 > 0,823`) sẽ xóa sổ khả năng phân biệt Khách mới với Khách ngủ đông; tương tự, chỉ nhìn ARI ở mức tổng thể (`1,000`) sẽ bỏ lọt lỗi làm sai lệch hồ sơ khách hàng VIP cụ thể (`10001`).

### (4) Có thể làm gì? (Hành động cụ thể, người dùng & KPI)

| Hành động đề xuất | Người sử dụng kết quả | Quyết định được hỗ trợ | KPI theo dõi kiểm chứng |
|---|---|---|---|
| **1. Cá nhân hóa danh mục/trang đích theo cụm thay vì giảm giá combo đại trà:** ưu tiên 80–90% ngân sách giữ chân & tái kích hoạt vào 2 cụm cao (`VIP`: `Premium Bundle`, `Luxury Decor`, `Gift Set`; `Nguy cơ rời bỏ`: `Desk Organizer`, `Office Essentials`, `Gift Set`). | Marketing / CRM & Merchandising | Phân bổ ngân sách khuyến mãi theo phân khúc và sắp xếp kệ/banner mục tiêu | Tỷ lệ nhấp danh mục mục tiêu (CTR), tỷ lệ quay lại 30 ngày của Cụm 1 (Reactivation Rate), biên lợi nhuận gộp Cụm 2 |
| **2. Dùng 8 sản phẩm độc quyền làm tín hiệu gắn thẻ sớm khách hàng mới ngay từ đơn đầu tiên** (ví dụ: giỏ có `Luxury Decor`/`Premium Bundle` → đưa vào luồng chăm sóc VIP; giỏ có `Desk Organizer`/`Office Essentials` → đặt cảnh báo rời bỏ ở ngày 45–60 thay vì chờ tới ngày 100). | Bộ phận CRM & Vận hành dữ liệu | Tự động hóa kịch bản chăm sóc sớm trước khi đủ lịch sử RFM dài hạn | Tỷ lệ phân loại đúng cụm sau 90 ngày (Precision/Recall theo thẻ sớm), giảm tỷ lệ rơi vào trạng thái ngủ đông (>60 ngày không mua) |
| **3. Bắt buộc chuẩn hóa RFM + kiểm tra làm sạch cấp khách hàng trước mỗi chu kỳ phân cụm lại** (chặn hóa đơn hủy `C*`, `Quantity/UnitPrice ≤ 0`, ngoại vùng; không dùng `Silhouette` đơn lẻ để chọn tiền xử lý). | Chuyên viên dữ liệu / Hệ thống BI | Chuẩn hóa quy trình cập nhật phân khúc định kỳ hàng tháng/quý | 0 hóa đơn hủy/giá trị âm lọt vào bảng RFM; tỷ lệ khách hàng biến động bất thường về `F`/`M` sau lọc < 0,5% |

### (5) Khi nào không nên tin vào kết luận này? (Điều kiện & giới hạn)
- **Giới hạn dữ liệu giả lập:** Tập `transactions_rfm.csv` chỉ có 96 khách hàng được sinh đều 4 cụm × 24 khách tách biệt rất rõ, dẫn tới `Silhouette = 0,823` và `ARI = 1,000` (kể cả khi dịch mốc +180 ngày) cao hơn nhiều so với dữ liệu thực tế vốn nhiễu và chồng lấn. Không suy rộng con số cụ thể cho cửa hàng thực.
- **Cấu trúc giỏ hàng nhân tạo (2 SKU/hóa đơn):** 100% hóa đơn (`464/464`, cell `In [3]`) chứa đúng 2 sản phẩm khác nhau chọn từ 3 sản phẩm của cụm. Trên dữ liệu thực có giỏ hàng kích thước biến thiên (`1` đến `>10` sản phẩm) và danh mục hàng trăm SKU, luật nội cụm vẫn có thể đạt `lift > 1` thực sự — cần chạy lại quy trình phản chứng toàn tập vs nội cụm trên dữ liệu thật trước khi kết luận không có mua kèm.
- **Thiếu chi phí, biên lợi nhuận và thử nghiệm A/B:** Dữ liệu chưa có giá vốn và phản hồi chiến dịch, nên đề xuất ưu tiên theo doanh thu cần được kiểm chứng lại bằng biên lợi nhuận gộp và A/B test thực tế.

---

## 3. Kết quả bất ngờ nổi bật
1. **Đảo chiều toàn bộ `lift` nội cụm (`14/14` → `0/14` giữ được `lift > 1`):** Ban đầu kỳ vọng các cặp trong nhóm VIP (`Luxury Decor → Premium Bundle`) hoặc Văn phòng (`Desk Organizer → Office Essentials`) vẫn giữ `lift > 1` trong cụm. Thực tế tất cả đều tụt xuống `0,700–0,840`. Kiểm tra lại phân bố kích thước giỏ hàng (cell `In [3]`) mới giải mã được nguyên nhân gốc: 100% hóa đơn có đúng 2 SKU chọn không hoàn lại trong 3 SKU của cụm, khiến xác suất có điều kiện luôn nhỏ hơn xác suất biên (`P(B|A) < P(B)`), còn `lift` toàn tập bị thổi phồng đúng bằng tỷ số `464 / N_cụm`.
2. **Bẫy Silhouette của `Raw RFM` và điểm mù của ARI:** Không chuẩn hóa lại cho `Silhouette = 0,890` cao hơn `0,823` dù gộp sai 48 khách (ARI = `0,630`); ngược lại, giữ nguyên 4 dòng dữ liệu lỗi vẫn cho `ARI = 1,000` nhưng âm thầm làm sai `Frequency` (+44,4%) và `Monetary` (-£70) của khách VIP `10001`.

---

## 4. Minh bạch sử dụng AI và tự kiểm chứng
- **Phần AI hỗ trợ:** Gợi ý khung kiểm chứng phản chứng hiệu ứng Simpson, cấu trúc code vẽ 3 biểu đồ trực quan bằng `matplotlib`/`seaborn` và rà soát trình bày báo cáo theo 5 câu hỏi mục 2.6.
- **Phần tự kiểm chứng của Huỳnh Tuấn Anh:**
  1. Tự đối chiếu trực tiếp khóa `InvoiceNo` và `CustomerID` giữa `transactions_apriori.csv` và `transactions_rfm.csv` (xác nhận trùng `0` để không ghép sai dữ liệu).
  2. Chạy lại toàn bộ [`notebooks/03_extended_cross_insight.ipynb`](../notebooks/03_extended_cross_insight.ipynb) từ đầu bằng `.venv` (`jupyter nbconvert --to notebook --execute --inplace`), kiểm tra các câu lệnh `assert` bảo toàn số dòng (`928`), số hóa đơn (`464`), số khách (`96`), tỷ trọng doanh thu (`100%`) và kiểm chứng thủ công đẳng thức `Overall_Lift / Cluster_Lift = 464 / N_cụm` (`0,840 × 8,286 = 6,960`).
  3. Đối chiếu từng con số và hình ảnh trong báo cáo khớp hoàn toàn với cell output `In [1]`–`In [8]` của notebook.
