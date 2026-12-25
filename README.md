# FIT4112 Mini Project — Nhóm 01 (CNTT 18-03, HTTT)

**Hoạt động giữa kỳ:** *FIT-DNU CONQUER – K18: Từ dữ liệu đến Insight* (Học phần Dữ liệu lớn và Khai phá dữ liệu — Đại học Đại Nam)  
**Định hướng HTTT — Business Insights:** Khai phá hành vi mua kèm (Lab 1 Apriori), phân khúc khách hàng (Lab 2 RFM/K-Means), phản chứng luật theo phân khúc (mở rộng) và kiểm chứng độ nhạy độc lập.

> **Mục lục nhanh:** [1. Thành viên & Phân công](#1-thành-viên--phân-công) · [2. Dữ liệu & Kiểm tra khóa](#2-dữ-liệu-phạm-vi--kiểm-tra-khóa-giữa-2-lab-httt) · [3. Câu hỏi & 3 Insight trọng tâm](#3-câu-hỏi-khai-phá--3-insight-trọng-tâm) · [4. Kiểm chứng độ nhạy & Giới hạn](#4-kiểm-chứng-độ-nhạy-kết-quả-bất-ngờ--giới-hạn) · [5. Bảng link minh chứng](#5-bảng-link-minh-chứng--repo-lab-cá-nhân) · [6. Khai báo AI & Tự kiểm chứng](#6-khai-báo-sử-dụng-ai--cách-nhóm-tự-kiểm-chứng) · [7. Hướng dẫn chạy lại](#7-hướng-dẫn-chạy-lại-dự-án)

---

## 1. Thành viên & Phân công

Mục tiêu của nhóm không chỉ là chạy đúng thuật toán, mà là **chuyển dữ liệu giao dịch bán lẻ thành 3 insight có bằng chứng kiểm chứng được, chỉ rõ người dùng kết quả, hành động cụ thể, KPI theo dõi và điều kiện khiến kết luận không còn đúng**.

| STT | Họ và tên | MSSV | GitHub | Phần việc định danh | Nhánh Git |
|---:|---|---|---|---|---|
| 1 | **Huỳnh Tuấn Anh** *(Nhóm trưởng)* | `1871020057` | `Huynhtuananh26` | Setup khung repo & data; **Insight 3** (phân tích chéo sản phẩm, phản chứng Simpson & độ nhạy tiền xử lý/mốc tham chiếu); merge 4 nhánh, chốt `README.md`, slide cuối & tài liệu QA | `feat/tuan-anh-extended` |
| 2 | **Trần Văn Thành** | `1871020535` | `t18gaming1234ok-boop` | **Insight 1 (Lab 1 — Apriori)**: làm sạch giỏ hàng, bảng luật tiêu biểu, phân biệt bẫy `confidence` cao vs `lift` thực chất, độ nhạy `min_support` & đề xuất bán kèm | `feat/van-thanh-apriori` |
| 3 | **Hoàng Đức Anh** | `1871020060` | `HoangDucAnh21` | **Insight 2 (Lab 2 — RFM/K-Means)**: đặc trưng RFM (mốc `2026-07-01`), chuẩn hóa `log1p + StandardScaler`, khảo sát `k = 2..5`, hồ sơ 4 persona & chiến lược ưu tiên | `feat/duc-anh-rfm` |
| 4 | **Hoàng Nhật Anh** | `1871020064` | `ishoangnhatanh06-pixel` | **Kiểm chứng độc lập (QA) & Slide**: kiểm toán dòng lỗi & 0% trùng khóa, độ nhạy Apriori, độ ổn định K-Means 10 seed, `Mean vs Median` RFM & khung 7 slide thuyết trình | `feat/nhat-anh-report-slides` |

---

## 2. Dữ liệu, phạm vi & kiểm tra khóa giữa 2 Lab HTTT

> **Quy ước định dạng thống nhất toàn bài:** Dùng dấu `.` phân tách hàng nghìn, dấu `,` thập phân (`91.652,48`, `0,8227`, `906,80`). Doanh thu bộ RFM thể hiện theo **đơn vị tiền tệ gốc (GBP/£ theo ngữ cảnh bán lẻ UK ở Lab 2)**; bộ Apriori thể hiện theo **đơn vị tiền tệ gốc**. Cả hai tệp đều là **dữ liệu giả lập demo**, không chứa PII và không suy rộng trực tiếp ra doanh nghiệp ngoài thực tế.

| Chỉ tiêu kiểm toán | `data/transactions_apriori.csv` (Lab 1) | `data/transactions_rfm.csv` (Lab 2) |
|---|---:|---:|
| Dòng gốc → dòng sạch (tỷ lệ giữ) | `152` → **`149`** (`98,03%`) | `933` → **`928`** (`99,46%`) |
| Hóa đơn (`InvoiceNo`) gốc → sạch | `43` → **`40`** (`600001`–`600040`) | `469` → **`464`** |
| Khách hàng (`CustomerID`) / Sản phẩm | **`12`** KH / **`9`** SP | **`96`** KH / **`10`** SP |
| Phạm vi thời gian sạch | `2026-01-01` → `2026-01-28` | `2025-12-08` → `2026-06-28` |
| Tổng doanh thu hợp lệ | **`906,80`** *(đơn vị tiền tệ gốc)* | **`91.652,48`** *(đơn vị tiền tệ gốc, GBP/£ ngữ cảnh UK)* |
| Dòng lỗi đã loại bỏ | **3 dòng:** `C600041` (hủy, `Qty = −1`), `600042` (`UnitPrice = 0`), `600043` (`France`) | **5 dòng:** `C799999` (hủy, `Qty = −1`), `799998` (`Qty = −2`), `799997` (`UnitPrice = 0`), `799996` (thiếu `CustomerID`), `799995` (`France`) |
| Bất thường & quy ước xử lý | Gộp nhị phân 2 dòng trùng `(600030, A001 - Apples)` thành **1** ô `True` (`148` cặp duy nhất); ghi chú thứ tự ngày hóa đơn `600028`–`600040` quay ngược đầu tháng 1 (không dùng cho chuỗi thời gian) | Mốc tính `Recency`: **`2026-07-01`** chuẩn hóa ngày lịch (`.dt.normalize()`). Trong `5` dòng lỗi, dòng `799996` thiếu ID bị `groupby` tự bỏ; chỉ **`4` dòng** dính duy nhất **`CustomerID = 10001`** (nếu quên lọc sẽ đẩy `F: 9 → 13`, `+44,4%`, và hụt `M: 3.381,12 → 3.311,12`, `−70,00`) |

- **Kiểm tra khóa chung giữa 2 bộ dữ liệu (`03_extended_cross_insight.ipynb`, `04_validation_checks.ipynb`):** Trùng **`0%`** trên cả `InvoiceNo` (`0`), `CustomerID` (`0`) và `StockCode` (`0`); chỉ trùng 1 tên sản phẩm `Tea` nhưng khác mã và giá (`T001`: `3,00` vs `P004`: `5,00–6,20`).
- **Nguyên tắc phân tích:** **Không ghép giả tạo hai tệp.** Insight 1 chạy độc lập trên `transactions_apriori.csv`; Insight 2 chạy trên `transactions_rfm.csv`; Insight 3 phân tích chéo nội bộ ngay trên `transactions_rfm.csv` (vì tệp này có đủ đồng thời `InvoiceNo`, `CustomerID` và `Description`).

---

## 3. Câu hỏi khai phá & 3 Insight trọng tâm

### Câu hỏi khai phá nhóm đặt ra trước khi phân tích
1. **(Apriori):** Cặp sản phẩm nào thực sự có liên hệ bán kèm đáng chú ý (đủ tần suất và `lift ≥ 1,20`), thay vì chỉ có `confidence` cao do sản phẩm vế phải vốn quá phổ biến (`lift ≈ 1`)?
2. **(RFM/K-Means):** Khách chi tiêu cao nhất có phải là khách trung thành nhất không? Có nhóm nào giá trị cao nhưng lâu chưa quay lại — và nếu chỉ ưu tiên 1 chiến dịch chăm sóc thì nên chọn ai?
3. **(Mở rộng & Phản chứng):** Trong cùng bộ giao dịch RFM, các luật kết hợp có `lift` rất cao trên toàn tập có giữ được sức mạnh mua kèm bên trong từng cụm khách hàng không, hay chỉ là ảo giác do phân tầng phân khúc (hiệu ứng Simpson)?

---

### Insight 1 — `Confidence` cao không đồng nghĩa bán kèm tốt: chọn cặp bán kèm thực chất theo `Support + Lift + Độ bền` *(Trần Văn Thành)*

- **Phát hiện:** Với cấu hình chính `min_support = 0,20` (≥ `8/40` giỏ) và `min_confidence = 0,60`, Apriori tạo **`37` tập mục** và **`78` luật** (`65` luật `lift > 1`, `7` luật `lift = 1,00`, `6` luật `lift < 1,00`; `20` luật `1 → 1`). Có tới **`8/20` luật `1 → 1`** đạt `confidence ≥ 64%` nhưng là **bẫy tần suất** do `Tea` (`80%` giỏ) và `Cookies` (`70%` giỏ) quá phổ biến — thậm chí `Butter → Tea` (`lift = 0,982`) và `Butter → Cookies` (`lift = 0,918`) có liên hệ **âm**. Cặp bán kèm cân bằng và bền vững nhất là **`Butter ↔ Bread`**.
- **Bằng chứng (`notebooks/01_apriori_insights.ipynb`, `In[6]`–`In[9]`):**

| Nhóm luật | Luật đại diện (`A → B`) | Support | Confidence | Lift | Số giỏ / 40 | Số KH / 12 | Ý nghĩa |
|---|---|---:|---:|---:|---:|---:|---|
| Bán kèm ưu tiên #1 | `Butter → Bread` / `Bread → Butter` | `0,350` | `1,000` / `0,700` | **`2,000`** | `14` | `4` | Cân bằng nhất, bền tới `min_support = 0,35`; còn dư địa `6/20` giỏ `Bread` chưa có `Butter` |
| Ngách `lift` rất cao | `Coffee → Milk` / `Eggs → Rice` | `0,250` / `0,200` | `1,000` / `1,000` | **`3,077`** / **`4,000`** | `10` / `8` | **`3`** / **`3`** | Tín hiệu mạnh nhưng **chỉ lặp lại ở `3` khách hàng**, biến mất sớm khi tăng ngưỡng |
| Dẫn lưu lượng rộng | `Cookies → Tea` / `Tea → Cookies` | `0,700` | `1,000` / `0,875` | `1,250` | `28` | `12` | Phủ `12/12` khách hàng; dư địa nhẹ ở `4/32` giỏ `Tea` chưa có `Cookies` |
| Bẫy `confidence` cao | `Milk → Tea` / `Bread → Tea` / `Butter → Tea` | `0,275` / `0,400` / `0,275` | `0,846` / `0,800` / `0,786` | **`1,058` / `1,000` / `0,982`** | `11` / `16` / `11` | — | Độc lập hoặc âm nhẹ do `Tea` đã có trong `80%` số giỏ (`P(Tea\|Bread) = 16/20 = 0,80`) |

![So sánh Confidence vs Lift trên 20 luật 1→1](figures/01_rules_confidence_vs_lift.png)

- **Vì sao đáng quan tâm:** Dùng `confidence` để chạy khuyến mãi (`Bread → Tea`, `Milk → Tea`) sẽ trợ giá cho sản phẩm khách vốn đã tự mua, làm bào mòn biên lợi nhuận mà không tạo doanh thu tăng thêm.
- **Hành động, người dùng & KPI:** **Merchandising / Quản lý cửa hàng** đặt `Butter` cạnh `Bread`, bật gợi ý upsell `Butter` cho giỏ có `Bread` (A/B test 2–4 tuần); thử nghiệm quy mô nhỏ `Coffee ↔ Milk` và `Eggs ↔ Rice`; tránh giảm giá sâu cho các luật bẫy `Tea`. **KPI:** Tỷ lệ gắn kèm (*Attach Rate*) `Butter` trên đơn có `Bread` (nền `70%`, mục tiêu `+5–10` điểm %), AOV, doanh thu tăng thêm ròng và biên lợi nhuận ròng sau chiết khấu.
- **Khi nào không nên tin / giới hạn:** Mẫu nhỏ (`40` giỏ, `1` giỏ = `2,5%` support); `Coffee + Milk` và `Eggs + Rice` phụ thuộc vào chỉ `3` khách lặp lại nên dễ quá khớp; đồng xuất hiện thống kê không đồng nghĩa quan hệ nhân quả; thứ tự ngày `600028`–`600040` bất thường nên không phân tích xu hướng thời gian.

---

### Insight 2 — Doanh thu tập trung 97,95% ở 2 cụm cao; ưu tiên Win-back Cụm 1 và bảo vệ Cụm 2 *(Hoàng Đức Anh)*

- **Phát hiện:** Khảo sát K-Means (`log1p + StandardScaler`, `random_state = 42`, `n_init = 10`) với `k = 2..5` cho thấy **`k = 4`** tối ưu cả về kỹ thuật lẫn hành động (`Silhouette = 0,8227`, `Inertia = 9,435`, giảm `80,2%` từ `k = 3`; chia đều `24/24/24/24` khách). **Cụm 2 (VIP)** chỉ chiếm `25,0%` số khách nhưng tạo **`82,17%` tổng doanh thu** (`75.310,08`) và mua gần nhất (`R` TV `8,0` ngày) — khẳng định khách chi tiêu cao nhất cũng trung thành nhất. **Cụm 1 (Giá trị khá — Nguy cơ rời bỏ)** từng mua đều (`F` TV `6,0`, `15,78%` DT) nhưng đã im lặng **`95–107` ngày**. Đáng chú ý, **Cụm 0 (Mới)** và **Cụm 3 (Ngủ đông)** có `F` và `M` giống hệt nhau (`F` TB `2,33`, `M` TV `35,40`, cùng `1,03%` DT), chỉ khác nhau ở `Recency` (`16,0` vs `150,0` ngày).
- **Bằng chứng (`notebooks/02_rfm_kmeans_insights.ipynb`, `In[6]`–`In[13]`):**
  - *Lưu ý nhãn cụm:* Số cụm `0, 1, 2, 3` do K-Means gán tùy ý theo tâm khởi tạo, **không có thứ bậc**.

| Cụm | Persona | Số KH (% KH) | Số HĐ | Doanh thu (% DT) *(GBP/£ gốc)* | AOV | `R` TB / TV (ngày) | `F` TB / TV (đơn) | `M` TB / TV *(GBP/£ gốc)* |
|---:|---|---:|---:|---:|---:|---:|---:|---:|
| **C2** | **VIP / Trung thành giá trị cao** | `24` (`25,0%`) | `200` | **`75.310,08`** (**`82,17%`**) | `376,55` | `8,5` / **`8,0`** | `8,33` / **`8,0`** | `3.137,92` / **`3.049,44`** |
| **C1** | **Giá trị khá — Nguy cơ rời bỏ** | `24` (`25,0%`) | `152` | **`14.460,20`** (**`15,78%`**) | `95,13` | `100,5` / **`100,0`** | `6,33` / **`6,0`** | `602,51` / **`576,30`** |
| **C0** | **Khách mới — Chi tiêu thấp** | `24` (`25,0%`) | `56` | `941,10` (`1,03%`) | `16,81` | `16,5` / **`16,0`** | `2,33` / **`2,0`** | `39,21` / **`35,40`** |
| **C3** | **Ngủ đông — Chi tiêu thấp** | `24` (`25,0%`) | `56` | `941,10` (`1,03%`) | `16,81` | `150,5` / **`150,0`** | `2,33` / **`2,0`** | `39,21` / **`35,40`** |

![Hồ sơ chi tiết 4 persona RFM](figures/02_cluster_profile_comparison.png)

- **Vì sao đáng quan tâm:** Mất `1` khách VIP tương đương mất `5,2` khách Cụm 1 hoặc `80,0` khách Cụm 0/3. Hai cụm cao nắm **`97,95%` doanh thu** (`89.770,28`); nếu để Cụm 1 rời bỏ hoàn toàn, doanh nghiệp mất gần `1/6` tổng doanh thu, trong khi dồn ngân sách cứu Cụm 3 (`1,03%` DT) gây lãng phí.
- **Hành động, người dùng & KPI:** **Bộ phận CRM / Marketing** ưu tiên triển khai chiến dịch **Win-back 14 ngày cho Cụm 1** (nhắc lại `Desk Organizer`, `Office Essentials`, ưu đãi theo ngưỡng đơn với `Gift Set` — cầu nối lên nhóm VIP), song song giữ đặc quyền **chi phí thấp không giảm giá sâu** để bảo vệ **Cụm 2** (`Premium Bundle`, `Luxury Decor`); nuôi dưỡng tự động Cụm 0 và chuyển Cụm 3 sang kênh *low-touch*. **KPI:** Tỷ lệ quay lại sau 30 ngày của Cụm 1 (mục tiêu ≥ `15–20%`), doanh thu thu hồi, giảm `R` trung vị Cụm 1 từ `100` xuống `< 30` ngày, tỷ lệ giữ chân Cụm 2 (cảnh báo khi `R > 21` ngày) và duy trì AOV ≥ `376`.
- **Khi nào không nên tin / giới hạn:** Dữ liệu giả lập sạch bất thường (`24/24/24/24`, mỗi hóa đơn đúng `2` dòng, không có mùa vụ năm); `Monetary` là doanh thu gộp chứ chưa phải biên lợi nhuận ròng; K-Means nhạy với mốc thời gian và không đo trực tiếp ROI chiến dịch nếu chưa A/B test.

---

### Insight 3 — Ảo giác `Lift` toàn tập (Hiệu ứng Simpson) & Bẫy Silhouette khi bỏ chuẩn hóa *(Huỳnh Tuấn Anh)*

- **Phát hiện:** Phân tích chéo nội bộ trên `transactions_rfm.csv` cho thấy **`8/10` sản phẩm độc quyền 100% theo từng cụm RFM**; chỉ có **`Gift Set`** (`50,00%` HĐ, `31,70%` DT — chung Cụm 1 & Cụm 2) và **`Tea`** (`15,52%` HĐ, `0,67%` DT — chung Cụm 0 & Cụm 3) là sản phẩm cầu nối. Bất ngờ lớn nhất: **toàn bộ `14/14` luật có `lift > 1` trên toàn tập đều tụt sạch xuống `lift < 1,0` (`0,700`–`0,840`) khi kiểm chứng bên trong từng cụm RFM** (**Hiệu ứng Simpson**). Đồng thời, kiểm chứng độ nhạy chứng minh **`Raw RFM` (chưa chuẩn hóa) có `Silhouette = 0,8897` cao hơn `0,8227` của baseline nhưng làm vỡ phân khúc (`ARI = 0,6304`)**, gộp 24 Khách mới + 24 Ngủ đông thành 48 người và xé lẻ 24 VIP thành `16 + 8`.
- **Bằng chứng (`notebooks/03_extended_cross_insight.ipynb`, `In[3]`–`In[8]`):**

| Cụm RFM | Luật đại diện | Lift toàn tập (`464` HĐ) | Lift nội cụm | Hệ số thổi phồng | Tỷ số `464 / N_cụm` |
|---|---|---:|---:|---:|---:|
| Khách mới (`C0`, `56` HĐ, `1,03%` DT) | `Snacks → Stationery` | **`6,960`** | **`0,840`** | **`8,286×`** | `8,286` |
| Ngủ đông (`C3`, `56` HĐ, `1,03%` DT) | `Household Supplies → Budget Snacks` | **`5,800`** | **`0,700`** | **`8,286×`** | `8,286` |
| Giá trị khá — Nguy cơ rời bỏ (`C1`, `152` HĐ) | `Desk Organizer → Office Essentials` | **`2,231`** | **`0,731`** | **`3,053×`** | `3,053` |
| VIP (`C2`, `200` HĐ, `82,17%` DT) | `Luxury Decor → Premium Bundle` | **`1,806`** | **`0,779`** | **`2,320×`** | `2,320` |

- *Giải mã cơ chế:* `100%` hóa đơn (`464/464`) gồm đúng `2` SKU khác nhau chọn không hoàn lại từ `3` SKU của mỗi cụm ⇒ trong nội cụm luôn có `P(B|A) < P(B)` (`lift < 1`), còn `lift` toàn tập bị thổi phồng đúng bằng tỷ số `464 / N_cụm`.

![Hiệu ứng Simpson giữa Lift toàn tập và Lift nội cụm](figures/03_simpson_lift_paradox.png)

- **Vì sao đáng quan tâm:** Xếp hạng khuyến mãi theo `lift` toàn tập sẽ đổ ngân sách vào `Snacks → Stationery` (`lift = 6,960`) — cặp thuộc cụm chỉ tạo **`1,03%` doanh thu** và hiển thị sai nhu cầu tới **`87,9%` hóa đơn** (`408/464`). Chọn tiền xử lý máy móc theo Silhouette (`Raw RFM = 0,8897 > 0,8227`) lại xóa sổ khả năng tách Khách mới với Khách ngủ đông.
- **Hành động, người dùng & KPI:** **Marketing/CRM & Merchandising** cá nhân hóa danh mục/banner theo cụm thay vì giảm giá combo đại trà (tập trung 80–90% ngân sách vào Cụm 2 & Cụm 1 chiếm `97,95%` DT); dùng `8` sản phẩm độc quyền làm **tín hiệu gắn thẻ sớm** khách hàng mới ngay từ đơn đầu (ví dụ đơn đầu có `Desk Organizer`/`Office Essentials` → đặt cảnh báo rời bỏ ở ngày 45–60); **nhóm Dữ liệu/BI** bắt buộc chuẩn hóa RFM và kiểm toán dòng lỗi cấp khách hàng trước mỗi lần chạy lại. **KPI:** CTR danh mục mục tiêu, tỷ lệ phân loại đúng cụm sau 90 ngày (Precision/Recall thẻ sớm), `0` hóa đơn hủy/giá trị âm lọt vào bảng RFM.
- **Khi nào không nên tin / giới hạn:** Cấu trúc giỏ cố định `2` SKU/đơn và danh mục tách bạch tuyệt đối là đặc thù dữ liệu giả lập; trên dữ liệu thật (giỏ hàng đa kích thước, nhiều SKU chồng lấn), luật nội cụm vẫn có thể đạt `lift > 1` thực sự — cần lặp lại kiểm chứng toàn tập vs nội cụm trước khi kết luận.

---

## 4. Kiểm chứng độ nhạy, kết quả bất ngờ & giới hạn

Kiểm chứng độc lập từ [`notebooks/04_validation_checks.ipynb`](notebooks/04_validation_checks.ipynb) (`12/12` code cell, `0` lỗi):

### 4.1 Thang độ nhạy Apriori (`40` hóa đơn sạch)

| Cấu hình `(min_support; min_confidence)` | Giỏ tối thiểu | Số tập mục | Tổng số luật | `Lift > 1,0` | `Lift ≈ 1,0` | `Lift < 1,0` |
|---|---:|---:|---:|---:|---:|---:|
| `(0,15; 0,60)` | `6` | `58` | **`181`** | `160` | `15` | `6` |
| `(0,20; 0,60)` *(chính)* | `8` | `37` | **`78`** | `65` | `7` | `6` |
| `(0,25; 0,70)` | `10` | `20` | **`21`** | `16` | `3` | `2` |
| `(0,30; 0,70)` | `12` | `11` | **`9`** | `6` | `3` | `0` |
| `(0,35; 0,80)` | `14` | `9` | **`6`** | `5` | `1` | `0` |
| `(0,40; 0,80)` | `16` | `5` | **`3`** | `2` | `1` | `0` |

![Độ nhạy Apriori qua các ngưỡng](figures/04_apriori_sensitivity.png)

### 4.2 Độ ổn định K-Means, `Mean vs Median` & phân biệt các chỉ số Silhouette

- **Ổn định đa seed (`k = 4`):** Chạy qua `10` `random_state` (`0, 1, 7, 13, 21, 42, 99, 123, 2026, 9999`) ở cả `n_init = 10` và `n_init = 1` đều đạt **`ARI = 1,0000` trên `45/45` cặp seed** (`Inertia = 9,4346`, `Silhouette = 0,8227`). **Lưu ý phản biện:** Kết quả tuyệt đối này là hệ quả của dữ liệu demo có 4 khối `24` khách tách biệt quá rõ (`std(Recency) = 4,10`), **không đồng nghĩa** K-Means ngoài thực tế luôn ổn định khi `n_init = 1`.
- **`Mean vs Median` RFM (`n = 96`):** `Monetary` lệch phải mạnh (`skew = +1,083`), khiến Trung bình (**`954,71`**) cao gấp **`3,12×`** Trung vị (**`306,45`**); `Recency` Trung bình (`69,00`) cao hơn Trung vị (`59,00`, `+16,9%`). Vì vậy nhóm ưu tiên **trung vị** khi mô tả khách hàng điển hình và chỉ dùng **trung bình** khi quy đổi tổng doanh thu (`n × Mean`).
- **Phân biệt rõ 2 con số Silhouette dễ nhầm lẫn:**
  - **`0,8205` (`ARI = 1,0000`):** Dữ liệu **chưa lọc 4 dòng lỗi** (`C799999`, `799998`, `799997`, `799995`), vẫn chuẩn hóa `log1p + StandardScaler` — tổng chỉ số cụm gần như không đổi (`0,8227 → 0,8205`), nhưng làm sai lệch nghiêm trọng hồ sơ khách VIP `10001` (`F: 9 → 13`, `M: −70,00`).
  - **`0,8897` (`ARI = 0,6304`):** Dữ liệu **sạch** nhưng **chưa chuẩn hóa (`Raw RFM`)** — Silhouette cao hơn baseline vì đo trong không gian bị `Monetary` lấn át, làm vỡ phân khúc (`[8, 16, 24, 48]`).

![Độ ổn định K-Means và so sánh Mean vs Median RFM](figures/04_kmeans_stability_rfm_skew.png)

---

## 5. Bảng link minh chứng & Repo Lab cá nhân

### 5.1 Sản phẩm của Nhóm 01 trong repository này

| Loại tài liệu | Tệp minh chứng | Phụ trách |
|---|---|---|
| Đề bài & Kế hoạch | [`docs/FIT4112_K18_Mini_Project_CONQUER.pdf`](docs/FIT4112_K18_Mini_Project_CONQUER.pdf) · [`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md) | Nhóm 01 |
| Notebook & Báo cáo Insight 1 | [`notebooks/01_apriori_insights.ipynb`](notebooks/01_apriori_insights.ipynb) · [`reports/01_apriori_insight.md`](reports/01_apriori_insight.md) | Trần Văn Thành |
| Notebook & Báo cáo Insight 2 | [`notebooks/02_rfm_kmeans_insights.ipynb`](notebooks/02_rfm_kmeans_insights.ipynb) · [`reports/02_rfm_insight.md`](reports/02_rfm_insight.md) | Hoàng Đức Anh |
| Notebook & Báo cáo Insight 3 | [`notebooks/03_extended_cross_insight.ipynb`](notebooks/03_extended_cross_insight.ipynb) · [`reports/03_extended_insight.md`](reports/03_extended_insight.md) | Huỳnh Tuấn Anh |
| Notebook & Báo cáo Kiểm chứng QA | [`notebooks/04_validation_checks.ipynb`](notebooks/04_validation_checks.ipynb) · [`reports/04_validation_and_qa.md`](reports/04_validation_and_qa.md) | Hoàng Nhật Anh |
| Bộ Slide & Đề cương (7 slide) | [`slides/FIT4112_Nhom01_Conquer.pptx`](slides/FIT4112_Nhom01_Conquer.pptx) · [`slides/slide_outline.md`](slides/slide_outline.md) | Hoàng Nhật Anh & Huỳnh Tuấn Anh |
| Tài liệu ôn Vấn đáp (18 câu) | [`docs/QA_van_dap.md`](docs/QA_van_dap.md) | Cả 4 thành viên |

### 5.2 Link repo Lab cá nhân (HTTT: Lab 1 Apriori & Lab 2 RFM/K-Means)

| Thành viên | MSSV | GitHub | Repo Lab 1 (Apriori) | Repo Lab 2 (RFM/K-Means) |
|---|---|---|---|---|
| Huỳnh Tuấn Anh | `1871020057` | `Huynhtuananh26` | https://github.com/FIT-18-03/fit4112-lab01-1871020057 | https://github.com/FIT-18-03/fit4112-lab02-1871020057 |
| Hoàng Đức Anh | `1871020060` | `HoangDucAnh21` | https://github.com/FIT-18-03/fit4112-lab01-1871020060 | https://github.com/FIT-18-03/fit4112-lab02-1871020060 |
| Hoàng Nhật Anh | `1871020064` | `ishoangnhatanh06-pixel` | Chưa có repo cá nhân trên FIT-18-03 (đang kiểm tra / chờ xác nhận lại từ giảng viên) | https://github.com/FIT-18-03/fit4112-lab02-1871020064 |
| Trần Văn Thành | `1871020535` | `t18gaming1234ok-boop` | Chưa có repo cá nhân trên FIT-18-03 (lỡ hạn xác nhận lời mời Gmail / chờ giảng viên hỗ trợ) | Chưa có repo cá nhân trên FIT-18-03 (lỡ hạn xác nhận lời mời Gmail / chờ giảng viên hỗ trợ) |

---

## 6. Khai báo sử dụng AI & cách nhóm tự kiểm chứng

- **Phần AI (Antigravity) hỗ trợ:** Gợi ý cấu trúc thư mục repo chung, khung notebook khai phá/kiểm chứng, mã nguồn trực quan hóa biểu đồ PNG, kiểm tra chéo định dạng và script dựng bộ slide PowerPoint (`python-pptx`).
- **Phần Nhóm 01 tự kiểm chứng & chịu trách nhiệm:**
  1. Tự đọc và đối chiếu từng yêu cầu trong đề bài [`FIT4112_K18_Mini_Project_CONQUER.pdf`](docs/FIT4112_K18_Mini_Project_CONQUER.pdf), thống nhất quy ước mốc `Recency = 2026-07-01` (`.dt.normalize()`), quy ước lọc `3`/`5` dòng lỗi và tuyệt đối không ghép 2 tệp dữ liệu có `0%` trùng khóa.
  2. Mỗi thành viên tự chạy lại toàn bộ notebook của mình từ đầu bằng `.venv` (`jupyter nbconvert --to notebook --execute --inplace`), kiểm tra `43/43` code cell chạy sạch không lỗi và đối soát khớp 100% số liệu giữa 4 nhánh (`181, 78, 21, 9, 6, 3` luật; `Silhouette = 0,8227`; `91.652,48`; `906,80`).
  3. Kiểm tra bằng mắt tất cả biểu đồ PNG và 7 slide PowerPoint (xuất ảnh từng slide kiểm tra không tràn chữ/đè hình), đồng thời chuẩn bị sẵn [`docs/QA_van_dap.md`](docs/QA_van_dap.md) để từng thành viên chủ động chạy lại cell và giải trình tại lớp.

---

## 7. Hướng dẫn chạy lại dự án

Tất cả notebook đều sử dụng **đường dẫn tương đối** (`../data/...`, `../figures/...`), không hardcode đường dẫn máy cá nhân:

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS / Linux:      source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Hoặc chạy lại không cần giao diện để kiểm chứng output từng notebook:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/01_apriori_insights.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/02_rfm_kmeans_insights.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/03_extended_cross_insight.ipynb
jupyter nbconvert --to notebook --execute --inplace notebooks/04_validation_checks.ipynb
```
