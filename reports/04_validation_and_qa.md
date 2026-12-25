# 04 — Báo cáo Kiểm chứng độc lập, Chất lượng dữ liệu & QA

- **Thành viên thực hiện:** Hoàng Nhật Anh — MSSV: `1871020064` — GitHub: `ishoangnhatanh06-pixel`
- **Nhóm:** Nhóm 01 — Lớp CNTT 18-03 (Định hướng Hệ thống thông tin)
- **Học phần:** FIT4112 — Dữ liệu lớn và Khai phá dữ liệu (`FIT-DNU CONQUER – K18`)
- **Nhánh Git:** `feat/nhat-anh-report-slides`
- **Notebook minh chứng:** [`notebooks/04_validation_checks.ipynb`](../notebooks/04_validation_checks.ipynb) (đã chạy lại từ đầu qua `jupyter nbconvert --execute`, 12/12 code cell, 0 lỗi)
- **Biểu đồ xuất trực tiếp từ notebook:**
  - [`figures/04_data_quality_audit.png`](../figures/04_data_quality_audit.png)
  - [`figures/04_apriori_sensitivity.png`](../figures/04_apriori_sensitivity.png)
  - [`figures/04_kmeans_stability_rfm_skew.png`](../figures/04_kmeans_stability_rfm_skew.png)

> **Lưu ý phạm vi:** Báo cáo này trình bày kết quả kiểm chứng độc lập của nhánh Hoàng Nhật Anh trên 2 tệp dữ liệu gốc dùng chung (`data/transactions_apriori.csv`, `data/transactions_rfm.csv`), **không lặp lại** thí nghiệm `Raw RFM` và dịch mốc `Recency` của nhánh Tuấn Anh (`feat/tuan-anh-extended`), và **không tự điền** số liệu của nhánh Thành / Đức Anh / Tuấn Anh trước khi merge.

---

## 1. Bảng đối soát chất lượng dữ liệu gốc

| Tiêu chí | `transactions_apriori.csv` (Lab 1) | `transactions_rfm.csv` (Lab 2) |
|---|---:|---:|
| Số dòng gốc / hợp lệ / loại bỏ | `152` / `149` (`98,03%`) / `3` | `933` / `928` (`99,46%`) / `5` |
| Thiếu `CustomerID` | `0` | `1` (`799996`) |
| Hóa đơn hủy (bắt đầu bằng `C`) | `1` (`C600041`) | `1` (`C799999`) |
| `Quantity <= 0` | `1` (`C600041`, `-1`) | `2` (`C799999`, `-1`; `799998`, `-2`) |
| `UnitPrice <= 0` | `1` (`600042`, `0.0`) | `1` (`799997`, `0.0`) |
| Quốc gia ngoài `United Kingdom` | `1` (`600043`, `France`) | `1` (`799995`, `France`) |
| Trùng dòng tuyệt đối | `0` | `0` |
| Trùng cặp `(InvoiceNo, StockCode)` | **`2` dòng** (`600030`, `A001 - Apples`, Qty `1` & `2`) | `0` |
| Hóa đơn gốc / sạch | `43` / `40` | `469` / `464` |
| Khách hàng gốc / sạch | `12` / `12` | `96` / `96` |
| Sản phẩm sạch | `9` | `10` |
| Khoảng ngày gốc → sạch | `2026-01-01 → 2026-02-02` ⇒ `2026-01-01 → 2026-01-28` | `2025-12-08 → 2026-06-28` ⇒ không đổi |
| `StockCode` đa tên (`gốc → sạch`) | Không có (`[] → []`) | **`['P002', 'P003'] → []`** (chuẩn 1-1 sau lọc) |
| Ngoại lai IQR (`1.5 × IQR`) trên dữ liệu sạch | `4` dòng `LineTotal > 14,90` (`Rice` `18,0` ×2; `Coffee` `15,0` ×2 — hợp lệ) | `0` dòng ngoại lai ở `Quantity`, `UnitPrice`, `LineTotal` |

### Chi tiết từng dòng lỗi bị loại bỏ

**`transactions_apriori.csv` (3 dòng):**

| InvoiceNo | StockCode | Description | Quantity | UnitPrice | InvoiceDate | CustomerID | Country | Lý do loại |
|---|---|---|---:|---:|---|---:|---|---|
| `C600041` | `T001` | `Tea` | `-1` | `3.00` | `2026-02-01 10:00:00` | `1010` | `United Kingdom` | Hóa đơn hủy (`C`); `Quantity <= 0` |
| `600042` | `T001` | `Tea` | `1` | `0.00` | `2026-02-02 10:00:00` | `1010` | `United Kingdom` | `UnitPrice <= 0` |
| `600043` | `T001` | `Tea` | `1` | `3.00` | `2026-02-02 10:00:00` | `1010` | `France` | Ngoài UK (`France`) |

**`transactions_rfm.csv` (5 dòng):**

| InvoiceNo | StockCode | Description | Quantity | UnitPrice | LineTotal | InvoiceDate | CustomerID | Country | Lý do loại |
|---|---|---|---:|---:|---:|---|---:|---|---|
| `C799999` | `P001` | `Premium Bundle` | `-1` | `49.00` | `-49.00` | `2026-06-20 10:00:00` | `10001` | `United Kingdom` | Hóa đơn hủy (`C`); `Quantity <= 0` |
| `799998` | `P002` | `Office Essentials` | `-2` | `12.00` | `-24.00` | `2026-06-20 10:00:00` | `10001` | `United Kingdom` | `Quantity <= 0` |
| `799997` | `P003` | `Gift Set` | `2` | `0.00` | `0.00` | `2026-06-20 10:00:00` | `10001` | `United Kingdom` | `UnitPrice <= 0` |
| `799996` | `P004` | `Tea` | `1` | `5.00` | `5.00` | `2026-06-20 10:00:00` | `NaN` | `United Kingdom` | Thiếu `CustomerID` |
| `799995` | `P005` | `Stationery` | `1` | `3.00` | `3.00` | `2026-06-20 10:00:00` | `10001` | `France` | Ngoài UK (`France`) |

### Vì sao bỏ 5 dòng nhưng chỉ có 4 dòng ảnh hưởng tới gom nhóm RFM?
1. Dòng `799996` có `CustomerID = NaN`, nên `df.groupby("CustomerID")` (mặc định `dropna=True`) **tự động loại bỏ** dòng này — không thể tạo hồ sơ RFM cho khách hàng khuyết danh.
2. Toàn bộ **4 dòng lỗi còn lại** (`C799999`, `799998`, `799997`, `799995`) đều thuộc **duy nhất 1 khách hàng (`CustomerID = 10001`)**. Khi tính `Recency` chuẩn hóa theo ngày (`ref_date.normalize() - last_purchase.normalize()`, mốc **`2026-07-01`** khớp Lab 2 và nhánh `feat/tuan-anh-extended`):
   - `Recency`: giữ nguyên **`3` ngày** (`2026-07-01 − 2026-06-28`; ngày lỗi `2026-06-20` cũ hơn ngày mua hợp lệ mới nhất). *(Lưu ý QA: nếu quên `.normalize()`, phép trừ `00:00 − 10:00` sẽ bị cắt giờ thành `2` ngày, kéo `Silhouette` từ `0,8227` xuống `0,8159`.)*
   - `Frequency`: tăng khống từ **`9 → 13` hóa đơn** (**`+4` hóa đơn, `+44,4%`**).
   - `Monetary`: hụt từ **`3.381,12 → 3.311,12`** (**`−70,00`**, đúng bằng `−49,00 − 24,00 + 0,00 + 3,00`, tức **`−2,1%`**).
3. Ở cấp độ phân cụm K-Means (`k = 4`, `log1p + StandardScaler`), `ARI` giữa sạch và thô vẫn bằng **`1,0000`** (`Silhouette`: **`0,8227`** sạch vs **`0,8205`** thô) vì `10001` vẫn nằm trong khối VIP. Tuy vậy, lỗi làm sai lệch nghiêm trọng KPI tần suất và giá trị của khách hàng lớn nhất.

*(Xem minh họa trực quan tại [`figures/04_data_quality_audit.png`](../figures/04_data_quality_audit.png).)*

---

## 2. Xác minh 0% trùng khóa giữa 2 bộ dữ liệu

| Trường kiểm tra | Duy nhất (Apriori) | Duy nhất (RFM) | Số trùng | Tỷ lệ trùng | Ghi chú |
|---|---:|---:|---:|---:|---|
| `InvoiceNo` (gốc / sạch) | `43` / `40` | `469` / `464` | **`0`** | **`0,0%`** | Dải `600xxx` vs `700xxx` |
| `CustomerID` (gốc / sạch) | `12` / `12` | `96` / `96` | **`0`** | **`0,0%`** | Dải `1000–1011` vs `10001–10096` |
| `StockCode` (gốc) | `9` | `10` | **`0`** | **`0,0%`** | Dải chữ cái vs `P001–P010` |
| `Description` (sạch) | `9` | `10` | `1` | `11,1%` | Chỉ trùng tên `Tea`, nhưng khác mã & giá (`T001`: `3,00` vs `P004`: `5,00–6,20`) |

**Kết luận:** Tuyệt đối **không ghép giả tạo** hai tệp; Apriori và RFM phải được chạy độc lập.

---

## 3. Kiểm chứng độ nhạy Apriori (`transactions_apriori.csv`, 40 giỏ sạch)

| Cấu hình `(min_support, min_confidence)` | Giỏ tối thiểu | Số tập mục | Tổng số luật | Luật `lift > 1,0` | Luật `lift ≈ 1,0` | Luật `lift < 1,0` |
|---|---:|---:|---:|---:|---:|---:|
| `(0.15, 0.60)` | `6` | `58` | `181` | `160` | `15` | `6` |
| `(0.20, 0.60)` | `8` | `37` | `78` | `65` | `7` | `6` |
| `(0.25, 0.70)` | `10` | `20` | `21` | `16` | `3` | `2` |
| `(0.30, 0.70)` | `12` | `11` | `9` | `6` | `3` | `0` |
| `(0.35, 0.80)` | `14` | `9` | `6` | `5` | `1` | `0` |
| `(0.40, 0.80)` | `16` | `5` | `3` | `2` | `1` | `0` |

*(Số liệu đối chiếu trực tiếp từ cell 18 của [`notebooks/04_validation_checks.ipynb`](../notebooks/04_validation_checks.ipynb).)*

**Phân loại luật qua các ngưỡng (xem [`figures/04_apriori_sensitivity.png`](../figures/04_apriori_sensitivity.png)):**
- **Luật bền vững & bán kèm thực chất:** `Butter → Bread` (`14/40` giỏ, `sup = 0,35`, `conf = 1,00`, `lift = 2,00`) tồn tại tới `(0.35, 0.80)`; `Cookies → Tea` (`28/40` giỏ, `sup = 0,70`, `conf = 1,00`, `lift = 1,25`) và `Tea → Cookies` (`28/40` giỏ, `sup = 0,70`, `conf = 0,875`, `lift = 1,25`) tồn tại tới tận `(0.40, 0.80)`.
- **Luật bẫy (`confidence` cao nhưng `lift = 1,00`):** `Bread → Tea` (`16/40` giỏ, `sup = 0,40`, `conf = 0,80`, **`lift = 1,00`**). Nguyên nhân: `Tea` xuất hiện trong **`32/40 = 80%`** số giỏ nên mua `Bread` không làm tăng xác suất mua `Tea` (`P(Tea | Bread) = 16/20 = 0,80 = P(Tea)`).
- **Luật `lift` cao nhưng dễ biến mất:** `Eggs → Rice` (`8/40`, `lift = 4,00`) và `Eggs → Rice + Tea` (`8/40`, `lift = 5,00`) biến mất ngay khi `min_support > 0,20`; `Milk → Coffee` (`10/40`, `lift = 3,08`) biến mất ngay khi `min_support > 0,25`.

---

## 4. Kiểm chứng độ ổn định K-Means (`k = 4`) & Trung vị vs Trung bình RFM

### 4.1. Độ ổn định qua 10 `random_state` (`0, 1, 7, 13, 21, 42, 99, 123, 2026, 9999`)
- Bối cảnh chọn `k` (`log1p + StandardScaler`, mốc `2026-07-01` chuẩn hóa theo ngày): `k=2` (`Silhouette = 0,5904`, `Inertia = 108,7671`, `[48, 48]`), `k=3` (`0,6938`, `47,6332`, `[48, 24, 24]`), **`k=4` (`0,8227`, `9,4346`, `[24, 24, 24, 24]`)**, `k=5` (`0,7588`, `6,8909`, `[24, 24, 24, 12, 12]`).
- **Với `k = 4`, cả `n_init = 10` và `n_init = 1`:**
  - `45/45` cặp seed đạt **`ARI = 1,0000`** (`min = mean = max = 1,0000`).
  - `Inertia = 9,4346`, `Silhouette = 0,8227`, kích thước cụm luôn là `[24, 24, 24, 24]`.

### 4.2. Trung bình (`Mean`) vs Trung vị (`Median`) RFM (`n = 96`, mốc `2026-07-01` chuẩn hóa theo ngày)

| Phạm vi | Biến | Mean | Median | Tỷ lệ `Mean/Med` | Độ lệch `(Mean−Med)/Med` |
|---|---|---:|---:|---:|---:|
| Toàn tập (`n = 96`) | `Recency` | `69,00` | `59,00` | `1,17×` | `+16,9%` (`skew = +0,250`) |
| Toàn tập (`n = 96`) | `Frequency` | `4,83` | `4,50` | `1,07×` | `+7,4%` (`skew = +0,211`) |
| Toàn tập (`n = 96`) | **`Monetary`** | **`954,71`** | **`306,45`** | **`3,12×`** | **`+211,5%`** (`skew = +1,083`) |
| Nhóm #1 (`n = 24`, chi cao nhất) | `Recency` / `Monetary` | `8,50` / `3.137,92` | `8,00` / `3.049,44` | `1,06×` / `1,03×` | `+6,2%` / `+2,9%` |
| Nhóm #2 (`n = 24`) | `Recency` / `Monetary` | `100,50` / `602,51` | `100,00` / `576,30` | `1,00×` / `1,05×` | `+0,5%` / `+4,5%` |
| Nhóm #3 (`n = 24`) | `Recency` / `Monetary` | `16,50` / `39,21` | `16,00` / `35,40` | `1,03×` / `1,11×` | `+3,1%` / `+10,8%` |
| Nhóm #4 (`n = 24`) | `Recency` / `Monetary` | `150,50` / `39,21` | `150,00` / `35,40` | `1,00×` / `1,11×` | `+0,3%` / `+10,8%` |

- Trong **tất cả 12/12 chỉ tiêu theo từng cụm** (`Recency`, `Frequency`, `Monetary` × 4 cụm), `Mean > Median`.
- Toàn tập bị lệch phải rất mạnh ở `Monetary` (`skew = +1,083`), nên **ưu tiên trung vị** khi mô tả "khách hàng điển hình", còn **trung bình** chỉ nên dùng khi quy đổi tổng doanh thu (`n × mean`).

*(Xem [`figures/04_kmeans_stability_rfm_skew.png`](../figures/04_kmeans_stability_rfm_skew.png).)*

---

## 5. Giới hạn & các kết quả không như kỳ vọng
1. **Dữ liệu giả lập tách biệt quá rõ:** `ARI = 1,0000` qua 10 seed (kể cả `n_init = 1`) và `Silhouette = 0,8227` với 4 cụm đều đúng `24` khách hàng mỗi cụm (`std(Recency) = 4,10`) **không đại diện cho dữ liệu bán lẻ thực tế** (vốn nhiễu, lệch kích thước cụm và dễ rơi vào cực tiểu địa phương khi `n_init = 1`).
2. **Mẫu Apriori rất nhỏ (`n = 40` giỏ):** Chỉ cần thay đổi 1 hóa đơn là `support` nhảy `2,5%`. Do đó các luật `lift` cao như `Eggs → Rice` (`8` giỏ) có nguy cơ quá khớp mẫu nhỏ.
3. **Phát hiện dữ liệu bất thường ngoài dự kiến:** (i) cặp dòng trùng `(600030, A001)` trong Apriori; (ii) ngày hóa đơn `600028–600040` quay ngược về đầu tháng 1; (iii) `P002` và `P003` bị gán sai `Description` ở 2 dòng lỗi trong RFM.

---

## 6. Link 2 repo Lab cá nhân của Hoàng Nhật Anh (HTTT)

> **Trạng thái:** Đã cập nhật URL thật cho Lab 2 và ghi nhận trung thực tình trạng Lab 1 trên tổ chức `FIT-18-03` (không tự bịa URL hay gắn link fork trống).

| Thành viên | MSSV | Repo Lab 1 (Apriori) | Repo Lab 2 (RFM/K-Means) |
|---|---|---|---|
| Hoàng Nhật Anh | `1871020064` | Chưa có repo cá nhân trên FIT-18-03 (đang kiểm tra / chờ xác nhận lại từ giảng viên) | https://github.com/FIT-18-03/fit4112-lab02-1871020064 |

---

## 7. Khai báo sử dụng AI & Checklist tự kiểm chứng

### Khai báo sử dụng AI
- **Phần AI hỗ trợ:** Gợi ý cấu trúc notebook kiểm chứng `04_validation_checks.ipynb`, viết mã Python xuất 3 biểu đồ `figures/04_*.png`, soạn thảo khung báo cáo Markdown này và script tạo slide `slides/FIT4112_Nhom01_Conquer.pptx`.
- **Phần tự kiểm chứng của sinh viên:** Chạy lại toàn bộ notebook từ đầu bằng `.venv` (`jupyter nbconvert --to notebook --execute --inplace`), đối chiếu trực tiếp 3 dòng lỗi Apriori / 5 dòng lỗi RFM trên file CSV gốc, kiểm tra bằng mắt các biểu đồ PNG đảm bảo không chồng chữ và số liệu khớp output thật, xác nhận link 2 repo Lab cá nhân là link thật.

### Checklist tự kiểm chứng trước khi tạo PR
- [x] Chạy sạch `notebooks/04_validation_checks.ipynb` (12/12 cell, 0 lỗi, có output thật).
- [x] Dùng đường dẫn tương đối (`../data/...`, `../figures/...`), không hardcode đường dẫn máy cá nhân.
- [x] Kiểm tra không lặp lại thí nghiệm `Raw RFM` và dịch mốc `Recency` của nhánh Tuấn Anh.
- [x] Không commit `.venv/`, cache hay file tạm.
- [x] Không sửa file của 3 thành viên còn lại.
- [x] Đã cập nhật URL thật Lab 2 và ghi nhận trung thực trạng thái Lab 1 của Hoàng Nhật Anh ở mục 6.
- [x] Xác nhận `git config user.name` (`Hoàng Nhật Anh`) & `user.email` (`ishoangnhatanh06@gmail.com`).

---

## 8. Bốn câu hỏi vấn đáp nhanh (phần kiểm chứng & giới hạn)

1. **Hỏi:** *Vì sao `transactions_rfm.csv` loại 5 dòng lỗi nhưng chỉ có 4 dòng làm thay đổi bảng RFM?*  
   **Đáp:** Vì dòng `799996` bị thiếu `CustomerID` nên `groupby("CustomerID")` vốn tự động bỏ qua nó. Bốn dòng còn lại (`C799999`, `799998`, `799997`, `799995`) đều thuộc cùng `CustomerID = 10001`, làm tăng khống `Frequency` từ `9 → 13` (`+44,4%`) và giảm `Monetary` `−70,00` (`3.381,12 → 3.311,12`).

2. **Hỏi:** *Tại sao `Bread → Tea` có `confidence = 80%` và tồn tại đến tận `min_support = 0,40` nhưng vẫn không phải luật bán kèm tốt?*  
   **Đáp:** Vì `Tea` vốn xuất hiện trong `32/40 = 80%` tổng số giỏ hàng nên `lift = 0,80 / 0,80 = 1,00` — mua `Bread` không làm tăng xác suất mua `Tea`. Ngược lại, `Butter → Bread` (`14/40`, `conf = 1,00`, `lift = 2,00`) mới là liên kết thực chất và ổn định tới `sup = 0,35`.

3. **Hỏi:** *`ARI = 1,0000` qua 10 `random_state` có chứng minh K-Means luôn ổn định ngoài thực tế không?*  
   **Đáp:** Không. Kết quả `ARI = 1,0000` (kể cả với `n_init = 1`) là do dữ liệu demo được tạo sẵn 4 khối 24 khách hàng tách rời rõ (`Silhouette = 0,8227`). Trên dữ liệu bán lẻ thực tế nhiều nhiễu và biên mờ, vẫn cần đặt `n_init >= 10` và kiểm tra độ ổn định nhiều seed trước khi dùng để ra quyết định.

4. **Hỏi:** *Vì sao nhóm dùng trung vị (`median`) thay vì trung bình (`mean`) khi mô tả hồ sơ khách hàng RFM?*  
   **Đáp:** Vì `Monetary` toàn tập lệch phải mạnh (`skew = +1,083`), khiến trung bình (`954,71`) cao gấp **`3,12 lần`** trung vị (`306,45`). Trung vị phản ánh đúng hơn khách hàng điển hình mà không bị kéo lệch bởi nhóm chi tiêu cao, còn trung bình vẫn được giữ lại khi ước tính tổng doanh thu (`n × mean`).
