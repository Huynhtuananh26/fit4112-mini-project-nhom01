# Báo cáo cá nhân — Insight 1: Khai phá luật kết hợp (Apriori)

- **Thành viên thực hiện:** Trần Văn Thành — MSSV: `1871020535` — GitHub: `t18gaming1234ok-boop`
- **Nhóm:** Nhóm 01 — Lớp CNTT 18-03 (Định hướng HTTT) — FIT4112 *FIT-DNU CONQUER – K18*
- **Nhánh Git:** `feat/van-thanh-apriori`
- **Notebook minh chứng (đã chạy lưu output thật):** [`../notebooks/01_apriori_insights.ipynb`](../notebooks/01_apriori_insights.ipynb)
- **Dữ liệu nguồn:** `../data/transactions_apriori.csv` *(dữ liệu giả lập demo từ Lab 1 — độc lập hoàn toàn, KHÔNG ghép với `transactions_rfm.csv`)*

---

## 1. Dữ liệu, phương pháp & lý do chọn tham số

### 1.1 Tổng quan dữ liệu & kiểm kê chất lượng (`In[2]`, `In[3]`, `In[4]`)

- **Nguồn & phạm vi:** Dữ liệu giả lập demo Lab 1 gồm 8 cột (`InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`), không chứa thông tin cá nhân nhạy cảm.
- **Đơn vị phân tích:** Hóa đơn (`InvoiceNo`).
- **Tính độc lập với RFM:** `0%` trùng `InvoiceNo`, `CustomerID`, `StockCode` với `data/transactions_rfm.csv`, nên Apriori được thực hiện hoàn toàn độc lập.

| Chỉ tiêu | Trước làm sạch | Sau làm sạch |
|---|---:|---:|
| Số dòng giao dịch | 152 | **149** *(giữ lại 98,03%)* |
| Số hóa đơn (`InvoiceNo` duy nhất) | 43 | **40** (`600001`–`600040`) |
| Số khách hàng (`CustomerID` duy nhất) | 12 | **12** (`1000`–`1011`) |
| Số sản phẩm (`StockCode` / `Description`) | 9 | **9** |
| Khoảng thời gian | `2026-01-01 → 2026-02-02` | `2026-01-01 → 2026-01-28` |
| Tổng số lượng / doanh thu hợp lệ | — | `301` SP / **`906,80`** *(đơn vị tiền tệ gốc, ngữ cảnh UK)* |
| Số dòng trùng tuyệt đối | 0 | 0 |
| Cặp `(InvoiceNo, StockCode)` trùng | 2 dòng (`600030`, `A001 - Apples`) | Đã gộp nhị phân thành **1** ô `True` (`148` cặp duy nhất) |

**Chi tiết 3 dòng lỗi bị loại (`In[3]`):**

| `InvoiceNo` | `StockCode` / Sản phẩm | `Quantity` | `UnitPrice` | `CustomerID` | `Country` | Lý do loại |
|---|---|---:|---:|---:|---|---|
| `C600041` | `T001` — `Tea` | -1 | 3,00 | `1010` | United Kingdom | Hóa đơn hủy (bắt đầu bằng `C`); `Quantity <= 0` |
| `600042` | `T001` — `Tea` | 1 | 0,00 | `1010` | United Kingdom | `UnitPrice <= 0` |
| `600043` | `T001` — `Tea` | 1 | 3,00 | `1010` | France | Ngoài thị trường `United Kingdom` |

**Hai bất thường nội bộ đã kiểm tra & xử lý:**
1. **Trùng `(InvoiceNo, StockCode)` ở hóa đơn `600030`:** Có 2 dòng `A001 - Apples` (`Qty = 1` và `Qty = 2`, ngày `2026-01-03`, `CustomerID = 1006`). Khi tạo ma trận giỏ hàng nhị phân `bool` (`Quantity.sum() > 0`), 2 dòng gộp thành `1` lần xuất hiện duy nhất (`True`), đảm bảo **148 cặp `(InvoiceNo, Description)`** không bị đếm đôi.
2. **Thứ tự ngày không đơn điệu:** Các hóa đơn `600001`–`600027` chạy từ `2026-01-02 → 2026-01-28`, nhưng `600028`–`600040` quay ngược về `2026-01-01 → 2026-01-13`. Bất thường này không làm sai lệch Apriori (thuật toán xét đồng xuất hiện độc lập với thứ tự thời gian), nhưng cho thấy đây là dữ liệu giả lập và **không được dùng để phân tích chuỗi thời gian**.

### 1.2 Câu hỏi khai phá (đặt trước khi chạy)

1. Những cặp/nhóm sản phẩm nào thực sự có liên hệ mua kèm đáng chú ý (đủ tần suất và `lift >= 1,20`), thay vì chỉ có `confidence` cao do sản phẩm vế phải vốn quá phổ biến (`lift ≈ 1` hoặc `< 1`)?
2. Khi tăng ngưỡng `min_support` từ `0,15` lên `0,40`, những luật nào vẫn bền vững và những luật `lift` cao nào dễ biến mất do mẫu nhỏ (`40` hóa đơn, `12` khách hàng)?

### 1.3 Ma trận giỏ hàng & lý do chọn ngưỡng tham số (`In[4]`, `In[6]`, `In[9]`)

- **Ma trận đầu vào:** `40 hóa đơn × 9 sản phẩm`, ép kiểu **`bool` (`True`/`False`)** tương thích sạch cảnh báo với `mlxtend 0.25.0`. Kích thước giỏ hàng: trung bình **`3,70` SP/đơn**, trung vị **`4,0` SP/đơn** (min `1`, max `7`).
- **Tỷ lệ sản phẩm nổi bật:** `Tea` (`32/40 = 80,0%`) và `Cookies` (`28/40 = 70,0%`) là 2 sản phẩm quá phổ biến; `Bread` (`20/40 = 50,0%`); các sản phẩm còn lại từ `20,0%` (`Eggs`, `8/40`) đến `35,0%` (`Butter`, `14/40`).
- **Lý do chọn cấu hình chính:**
  - **`min_support = 0,20` (`≥ 8/40` hóa đơn):** Cân bằng giữa độ tin cậy mẫu nhỏ và độ bao phủ. Đặt `0,15` (≥6 giỏ) sinh quá nhiều luật nhiễu (`181` luật); đặt `0,30` (≥12 giỏ) làm mất `Coffee ↔ Milk` (`10` giỏ) và `Eggs ↔ Rice` (`8` giỏ).
  - **`min_confidence = 0,60` (`≥ 60%`):** Lọc các luật đủ mạnh về xác suất điều kiện để kiểm chứng trực diện bẫy `confidence` cao nhưng `lift` thấp.
  - **Phân loại theo `lift`:** Dùng **`lift >= 1,20`** làm ngưỡng tối thiểu cho hành động bán kèm (tăng ít nhất 20% so với xác suất nền); `lift ≈ 1,00` coi là độc lập; `lift < 1,00` là liên hệ âm.

**Bảng kiểm chứng độ nhạy `min_support` (`min_confidence = 0,60`, `In[9]`):**

| `min_support` | Giỏ tối thiểu | Số tập mục | Tổng số luật | `Lift ≥ 1,20` | `1,00 < Lift < 1,20` | `Lift = 1,00` | `Lift < 1,00` |
|---:|---:|---:|---:|---:|---:|---:|---:|
| `0,15` | 6 | 58 | 181 | 155 | 5 | 15 | 6 |
| **`0,20`** *(chính)* | **8** | **37** | **78** | **60** | **5** | **7** | **6** |
| `0,25` | 10 | 20 | 22 | 14 | 3 | 3 | 2 |
| `0,30` | 12 | 11 | 9 | 6 | 0 | 3 | 0 |
| `0,35` | 14 | 9 | 9 | 6 | 0 | 3 | 0 |
| `0,40` | 16 | 5 | 3 | 2 | 0 | 1 | 0 |

*(Khi chạy đúng thang `(min_support, min_confidence)` của nhánh kiểm chứng QA `04` — `(0.15, 0.60), (0.20, 0.60), (0.25, 0.70), (0.30, 0.70), (0.35, 0.80), (0.40, 0.80)` — kết quả khớp tuyệt đối: **`181, 78, 21, 9, 6, 3` luật**.)*

![Tổng quan cấu trúc giỏ hàng](../figures/01_item_frequency_and_basket_size.png)

---

## 2. Bảng luật tiêu biểu & Biểu đồ minh chứng

Ở cấu hình chính (`min_support = 0,20`, `min_confidence = 0,60`), Apriori sinh **`37` tập mục phổ biến** và **`78` luật** (`65` luật `lift > 1`, `7` luật `lift = 1,00`, `6` luật `lift < 1,00`), trong đó có **`20` luật `1 → 1`**.

### 2.1 Nhóm A — Các luật bán kèm thực chất tiêu biểu (`lift >= 1,20`, `In[7]`)

| Antecedents | Consequents | Support | Confidence | Lift | Số hóa đơn hỗ trợ | Số KH duy nhất | Đánh giá ứng dụng |
|---|---|---:|---:|---:|---:|---:|---|
| `Butter` | `Bread` | **0,350** | **1,000** | **2,000** | **14 / 40** | 4 / 12 | **Ưu tiên #1:** cân bằng nhất giữa tần suất, `lift` và độ bền (tới `sup = 0,35`) |
| `Bread` | `Butter` | **0,350** | 0,700 | **2,000** | **14 / 40** | 4 / 12 | **Dư địa upsell rõ:** còn `6/20` giỏ mua `Bread` chưa có `Butter` |
| `Coffee` | `Milk` | 0,250 | 1,000 | **3,077** | 10 / 40 | 3 / 12 | Ngách `lift` rất cao, biến mất khi `min_support > 0,25` |
| `Milk` | `Coffee` | 0,250 | 0,769 | **3,077** | 10 / 40 | 3 / 12 | Dư địa upsell `3/13` giỏ mua `Milk` chưa có `Coffee` (cần thử nghiệm nhỏ) |
| `Eggs` | `Rice` | 0,200 | 1,000 | **4,000** | 8 / 40 | 3 / 12 | Ngách `lift` cao nhất (1→1), nhưng sát ngưỡng (`8` giỏ, `3` KH lặp lại) |
| `Rice` | `Eggs` | 0,200 | 0,800 | **4,000** | 8 / 40 | 3 / 12 | Dư địa upsell `2/10` giỏ mua `Rice` chưa có `Eggs` |
| `Apples` | `Bread` | 0,225 | 0,692 | 1,385 | 9 / 40 | 5 / 12 | Bổ trợ nhẹ, phân bố rộng hơn (`5` KH) |
| `Cookies` | `Tea` | 0,700 | 1,000 | 1,250 | **28 / 40** | **12 / 12** | Phủ toàn bộ khách hàng; không cần giảm giá sâu |
| `Tea` | `Cookies` | 0,700 | 0,875 | 1,250 | **28 / 40** | **12 / 12** | Còn `4/32` giỏ mua `Tea` chưa có `Cookies` |
| `Eggs` | `Rice, Tea` | 0,200 | 1,000 | **5,000** | 8 / 40 | 3 / 12 | Luật đa SP `lift` cao nhất — **cảnh báo quá khớp mẫu nhỏ** (biến mất khi `sup > 0,20`) |

### 2.2 Nhóm B — Các luật "bẫy" `confidence` cao nhưng `lift ≤ 1,10` (`In[7]`)

| Antecedents | Consequents | Support | Confidence | Lift | Support vế phải | Số hóa đơn hỗ trợ | Vì sao không nên bán kèm theo luật này? |
|---|---|---:|---:|---:|---:|---:|---|
| `Milk` | `Tea` | 0,275 | **0,846** | **1,058** | 0,800 | 11 / 40 | Gần như độc lập; `Tea` vốn đã có trong `80%` số giỏ |
| `Bread` | `Tea` | 0,400 | **0,800** | **1,000** | 0,800 | 16 / 40 | Độc lập tuyệt đối: `P(Tea \| Bread) = 16/20 = 0,80 = P(Tea)` |
| `Coffee` | `Tea` | 0,200 | **0,800** | **1,000** | 0,800 | 8 / 40 | Độc lập tuyệt đối do `Tea` quá phổ biến |
| `Rice` | `Tea` | 0,200 | **0,800** | **1,000** | 0,800 | 8 / 40 | Độc lập tuyệt đối do `Tea` quá phổ biến |
| `Butter` | `Tea` | 0,275 | **0,786** | **0,982** | 0,800 | 11 / 40 | **Bất ngờ:** liên hệ **âm nhẹ** (`< 1,00`) |
| `Milk` | `Cookies` | 0,250 | **0,769** | **1,099** | 0,700 | 10 / 40 | Gần như độc lập; `Cookies` vốn có trong `70%` số giỏ |
| `Bread` | `Cookies` | 0,350 | 0,700 | **1,000** | 0,700 | 14 / 40 | Độc lập tuyệt đối: `P(Cookies \| Bread) = 14/20 = 0,70 = P(Cookies)` |
| `Butter` | `Cookies` | 0,225 | 0,643 | **0,918** | 0,700 | 9 / 40 | **Bất ngờ:** liên hệ **âm** rõ (`-8,2%` so với nền) |

![So sánh Confidence vs Lift](../figures/01_rules_confidence_vs_lift.png)

![Độ nhạy min_support và độ bền luật](../figures/01_min_support_sensitivity.png)

---

## 3. Insight 1 — Đầy đủ 5 câu hỏi của một insight có giá trị

- **(a) Phát hiện gì?**  
  **`Confidence` cao KHÔNG đồng nghĩa với cơ hội bán kèm tốt.** Trên tập 40 hóa đơn, `8/20` luật `1 → 1` đạt `confidence ≥ 64%` thực chất là bẫy tần suất do `Tea` (`80%`) và `Cookies` (`70%`) vốn quá phổ biến — thậm chí `Butter → Tea` (`lift = 0,982`) và `Butter → Cookies` (`lift = 0,918`) có liên hệ **âm**. Khi xét đồng thời **`lift` + `support` + độ bền + số KH**, cặp bán kèm cân bằng và đáng ưu tiên nhất là **`Butter ↔ Bread`**, tiếp theo là 2 cặp ngách `lift` cao **`Coffee ↔ Milk`** và **`Eggs ↔ Rice`**, cùng cặp lưu lượng rộng **`Cookies ↔ Tea`**.

- **(b) Bằng chứng ở đâu?**  
  - Đối chiếu trực tiếp từ `notebooks/01_apriori_insights.ipynb`: bảng luật `In[7]`, kiểm tra tính tay `P(Tea|Bread) = 16/20 = 0,80 = P(Tea)` (`lift = 1,000`) so với `P(Bread|Butter) = 14/14 = 1,00` vs `P(Bread) = 0,50` (`lift = 2,000`), và phân tích độ nhạy/tập trung khách hàng `In[9]`.
  - Ba biểu đồ minh chứng: [`01_item_frequency_and_basket_size.png`](../figures/01_item_frequency_and_basket_size.png), [`01_rules_confidence_vs_lift.png`](../figures/01_rules_confidence_vs_lift.png), [`01_min_support_sensitivity.png`](../figures/01_min_support_sensitivity.png).

- **(c) Vì sao đáng quan tâm?**  
  Nếu quản lý dựa vào `confidence` để chọn khuyến mãi (ví dụ `Bread → Tea` `80%`, `Milk → Tea` `84,6%`), cửa hàng sẽ **tài trợ giảm giá cho những khách vốn dĩ đã mua `Tea`**, làm hao hụt biên lợi nhuận mà không tạo doanh thu tăng thêm (*incremental sales*). Ngược lại, tập trung vào cặp có `lift ≥ 2,0` và còn dư địa upsell thật (`Bread → Butter` còn `30%` giỏ chưa mua kèm) giúp tối ưu hiệu quả ngân sách khuyến mãi và không gian trưng bày.

- **(d) Hành động cụ thể, người dùng kết quả & KPI theo dõi?**  
  - **Người dùng kết quả:** Quản lý cửa hàng bán lẻ / Bộ phận Merchandising & Khuyến mãi (Trade Marketing).
  - **Hành động đề xuất (chạy A/B test 2–4 tuần trước khi áp dụng rộng):**
    1. **Ưu tiên 1 — Combo bữa sáng cốt lõi (`Butter ↔ Bread`):** Đặt kệ `Butter` liền kề `Bread`, bật gợi ý mua kèm `Butter` khi giỏ có `Bread` (nhắm vào dư địa `6/20` giỏ chưa có `Butter`).
    2. **Ưu tiên 2 — Combo ngách giá trị cao (`Coffee ↔ Milk`, `Eggs ↔ Rice`):** Thử nghiệm quy mô nhỏ tại quầy/giỏ hàng online (`Milk → Coffee`: dư địa `3/13` giỏ; `Rice → Eggs`: dư địa `2/10` giỏ) để kiểm chứng xem liên hệ có lặp lại ở khách hàng mới không.
    3. **Ưu tiên 3 — Combo dẫn lưu lượng (`Tea → Cookies`):** Không giảm giá sâu cho `Cookies → Tea` (`conf = 100%`), chỉ gợi ý nhẹ `Cookies` cho `4/32` giỏ (`12,5%`) mua `Tea` chưa có `Cookies`. **Tránh chạy combo giảm giá** cho `Bread → Tea`, `Butter → Tea`, `Butter → Cookies`.
  - **KPI theo dõi:** (1) **Tỷ lệ gắn kèm (Attach Rate)** của `Butter` trên hóa đơn có `Bread` (mức nền `70%`, mục tiêu tăng `+5–10` điểm %); (2) **Giá trị đơn hàng trung bình (AOV)**; (3) **Doanh thu tăng thêm ròng (Incremental Revenue)** và (4) **Biên lợi nhuận ròng sau chiết khấu (Net Margin)** so với nhóm đối chứng.

- **(e) Điều kiện khiến kết luận không còn đúng & các giới hạn đáng chú ý?**  
  - **Mẫu nhỏ & tập trung khách hàng cao:** `40` hóa đơn chỉ cần thay đổi `1` hóa đơn là `support` nhảy `2,5%`. Đặc biệt, `Eggs + Rice` (`8` giỏ) và `Coffee + Milk` (`10` giỏ) **chỉ đến từ `3` khách hàng lặp lại** (`1000, 1004, 1008` và `1003, 1006, 1009`); `Butter + Bread` (`14` giỏ) đến từ **`4` khách hàng** (`1002, 1004, 1008, 1010`). Nếu 1–2 khách đổi thói quen, thứ hạng luật sẽ đảo mạnh.
  - **Trường hợp không như kỳ vọng:** `Butter → Tea` (`conf = 78,6%`, `lift = 0,982`) và `Butter → Cookies` (`conf = 64,3%`, `lift = 0,918`) cho thấy ngay cả khi gần 4/5 giỏ `Butter` có `Tea`, khách mua `Butter` vẫn ít mua `Tea`/`Cookies` hơn mức trung bình toàn cửa hàng.
  - **Liên hệ thống kê ≠ quan hệ nhân quả:** `lift > 1` chỉ phản ánh xu hướng xuất hiện cùng nhau, chưa chứng minh mua sản phẩm A gây ra mua B (có thể do cùng nhu cầu bữa sáng hoặc thói quen tích trữ).
  - **Dữ liệu giả lập & biến động thực tế:** Dữ liệu demo có bất thường thứ tự ngày (`600028–600040`). Kết luận sẽ không còn đúng khi danh mục mở rộng vượt 9 SKU, thay đổi giá/khuyến mãi làm méo hành vi tự nhiên, hoặc vào mùa vụ khác.

---

## 4. Link 2 repo Lab cá nhân của Trần Văn Thành (HTTT)

> **Trạng thái:** Ghi nhận trung thực tình trạng thực tế trên tổ chức `FIT-18-03` (không tự bịa URL hay gắn link fork trống).

| Thành viên | MSSV | Repo Lab 1 (Apriori) | Repo Lab 2 (RFM/K-Means) |
|---|---|---|---|
| Trần Văn Thành | `1871020535` | Chưa có repo cá nhân trên FIT-18-03 (lỡ hạn xác nhận lời mời Gmail / chờ giảng viên hỗ trợ) | Chưa có repo cá nhân trên FIT-18-03 (lỡ hạn xác nhận lời mời Gmail / chờ giảng viên hỗ trợ) |

---

## 5. Khai báo sử dụng AI, checklist tự kiểm chứng & 4 câu hỏi vấn đáp nhanh

### 5.1 Khai báo sử dụng AI
- **Phần AI hỗ trợ:** Gợi ý cấu trúc notebook `01_apriori_insights.ipynb`, viết mã vẽ 3 biểu đồ PNG (`figures/01_*.png`) với bố cục chống chồng chữ, và biên soạn khung báo cáo Markdown theo chuẩn 5 câu hỏi của insight.
- **Phần tự kiểm chứng của sinh viên:** Chạy lại toàn bộ notebook từ đầu qua `jupyter nbconvert --to notebook --execute --inplace` trong `.venv` (`pandas 3.1.2`, `mlxtend 0.25.0`), kiểm chứng tay `3` dòng lỗi (`C600041`, `600042`, `600043`), `2` dòng trùng `(600030, A001)` và công thức `lift` cho `Bread → Tea` / `Butter → Bread`, đối chiếu khớp thang độ nhạy với nhánh `04`, kiểm tra bằng mắt cả 3 ảnh PNG đảm bảo không chồng chữ.

### 5.2 Checklist tự kiểm chứng
- [x] Chạy sạch `notebooks/01_apriori_insights.ipynb` (10/10 code cell, 0 lỗi, có output thật).
- [x] Đọc dữ liệu bằng đường dẫn tương đối (`../data/transactions_apriori.csv`), không hardcode máy cá nhân.
- [x] Ép ma trận giỏ hàng sang `bool`, không ghép với `transactions_rfm.csv`.
- [x] Xử lý đúng 3 dòng lỗi + 2 dòng trùng `600030` + ghi chú bất thường ngày `600028–600040`.
- [x] Đối chiếu khớp thang `(min_support, min_confidence)` của nhánh kiểm chứng QA `04` (`181, 78, 21, 9, 6, 3` luật).
- [x] Cả 3 biểu đồ PNG sắc nét, không chồng chữ.
- [x] Không sửa file ngoài phạm vi (`notebooks/01_*`, `reports/01_*`, `figures/01_*`), không commit `.venv/` hay cache.
- [x] Ghi nhận minh bạch trạng thái 2 repo Lab cá nhân trên FIT-18-03 (chờ giảng viên hỗ trợ cấp lại lời mời).

### 5.3 Bốn câu hỏi vấn đáp nhanh (trả lời ngắn theo số liệu thật)

1. **Hỏi:** *Tại sao `Bread → Tea` có `confidence = 80%` và bền tới `min_support = 0,40` nhưng nhóm không khuyến nghị bán kèm, trong khi `Butter → Bread` thì có?*  
   **Đáp:** Vì `Tea` vốn xuất hiện trong `32/40 = 80%` tổng số hóa đơn, nên `lift(Bread → Tea) = 0,80 / 0,80 = 1,00` (độc lập thống kê — mua `Bread` không làm tăng xác suất mua `Tea`). Ngược lại, `Butter → Bread` có `14/40` giỏ, `conf = 1,00`, `lift = 2,00` (tăng gấp đôi so với nền `Bread = 50%`) và bền tới `min_support = 0,35`.

2. **Hỏi:** *Vì sao chọn `min_support = 0,20` làm cấu hình chính thay vì `0,15` hoặc `0,30`?*  
   **Đáp:** Với `40` hóa đơn, `min_support = 0,20` yêu cầu tối thiểu `8` hóa đơn, tạo `37` tập mục / `78` luật — vừa lọc bớt nhiễu so với `0,15` (`181` luật), vừa không bỏ mất các cặp chuyên biệt có `lift` cao như `Coffee ↔ Milk` (`10` giỏ) và `Eggs ↔ Rice` (`8` giỏ) mà `0,30` (`9` luật) sẽ loại mất.

3. **Hỏi:** *Hai dòng trùng `(600030, A001 - Apples)` và 3 dòng lỗi `C600041`, `600042`, `600043` được xử lý thế nào?*  
   **Đáp:** Loại 3 dòng lỗi (`C600041` hủy/`Qty=-1`, `600042` `UnitPrice=0`, `600043` `France`) còn `149` dòng sạch (`40` hóa đơn). Hai dòng `Apples` ở `600030` (`Qty=1` và `Qty=2`) được gộp nhị phân thành `1` ô `True` trong ma trận `bool` (`148` cặp `InvoiceNo–Description` duy nhất), đảm bảo không đếm đôi tần suất sản phẩm.

4. **Hỏi:** *`Eggs → Rice` có `lift = 4,00` (cao nhất nhóm 1→1), vì sao chưa nên chọn làm chiến dịch khuyến mãi chủ lực toàn cửa hàng?*  
   **Đáp:** Vì cặp này chỉ đạt `8/40` giỏ (sát ngưỡng `min_support = 0,20`, biến mất ngay khi tăng lên `0,25`) và **chỉ đến từ `3` khách hàng lặp lại** (`1000, 1004, 1008`). Do rủi ro quá khớp mẫu nhỏ, chỉ nên thử nghiệm quy mô nhỏ trước khi mở rộng.
