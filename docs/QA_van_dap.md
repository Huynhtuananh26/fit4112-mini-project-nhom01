# Tài liệu ôn Vấn đáp & Demo tại lớp — Nhóm 01 (FIT4112, HTTT)

Tài liệu tổng hợp **18 câu hỏi vấn đáp trọng tâm** (bám 100% số liệu thật từ 4 notebook `01`–`04`) và **bảng cell mở sẵn** cho 4 thành viên Nhóm 01 (`Huynhtuananh26`, `t18gaming1234ok-boop`, `HoangDucAnh21`, `ishoangnhatanh06-pixel`) trong phần 5 phút demo & vấn đáp.

---

## Phần A — 18 câu hỏi vấn đáp thường gặp & câu trả lời ngắn gọn

### I. Dữ liệu, Làm sạch & Kiểm tra khóa (3 câu)

1. **Vì sao nhóm không ghép `transactions_apriori.csv` (Lab 1) và `transactions_rfm.csv` (Lab 2) để phân tích chung?**  
   - Kiểm tra trực tiếp (`03`, `04`) cho thấy trùng **`0%`** trên cả `InvoiceNo` (`600xxx` vs `700xxx`), `CustomerID` (`1000–1011` vs `10001–10096`) và `StockCode`. Hai tệp chỉ trùng duy nhất tên `Tea` nhưng khác mã và giá (`T001`: `3,00` vs `P004`: `5,00–6,20`). Tuân thủ mục 2.3 đề bài, nhóm tuyệt đối không ghép giả tạo; riêng `transactions_rfm.csv` tự chứa đủ `InvoiceNo`, `CustomerID` và `Description` nên Insight 3 phân tích chéo nội bộ trên đúng tệp này.

2. **Tại sao `transactions_rfm.csv` loại `5` dòng lỗi nhưng chỉ có `4` dòng làm thay đổi bảng RFM? Tác động cụ thể thế nào?**  
   - Dòng `799996` (`Tea`, `Qty = 1`, `UnitPrice = 5,00`) bị thiếu `CustomerID = NaN`, nên `groupby("CustomerID")` vốn tự động bỏ qua nó.
   - Bốn dòng lỗi còn lại (`C799999` hủy/`Qty = −1`, `799998` `Qty = −2`, `799997` `UnitPrice = 0`, `799995` `France`) đều dính **duy nhất `CustomerID = 10001`** (khách VIP): làm tăng khống `Frequency` từ **`9 → 13`** (`+44,4%`), hụt `Monetary` từ **`3.381,12 → 3.311,12`** (`−70,00`, tức `−2,1%`), còn `Recency` giữ nguyên `3` ngày vì ngày lỗi `2026-06-20` cũ hơn giao dịch hợp lệ gần nhất `2026-06-28`.

3. **Hai dòng trùng `(600030, A001 - Apples)` và bất thường ngày `600028–600040` trong bộ Apriori được xử lý ra sao?**  
   - Hai dòng `Apples` ở hóa đơn `600030` (`Qty = 1` và `Qty = 2`, ngày `2026-01-03`) khi tạo ma trận giỏ hàng nhị phân `bool` (`Quantity.sum() > 0`) được gộp thành **1 ô `True` duy nhất** (`148` cặp `InvoiceNo–Description` trên `149` dòng sạch), không bị đếm đôi.
   - Thứ tự ngày của hóa đơn `600028–600040` quay ngược về đầu tháng 1 (`2026-01-01 → 2026-01-13`) không ảnh hưởng Apriori (vì chỉ xét đồng xuất hiện trong giỏ), nhưng là bằng chứng dữ liệu giả lập và **không được dùng để phân tích chuỗi thời gian**.

---

### II. Insight 1 — Luật kết hợp Apriori (4 câu)

4. **Vì sao chọn `min_support = 0,20` và `min_confidence = 0,60` làm cấu hình chính thay vì `0,15` hoặc `0,30`?**  
   - Trên `40` hóa đơn sạch, `min_support = 0,20` yêu cầu tối thiểu `8` giỏ, tạo **`37` tập mục / `78` luật**. Nếu hạ xuống `0,15` (`6` giỏ) sẽ sinh quá nhiều luật nhiễu (`181` luật); nếu tăng lên `0,30` (`12` giỏ) chỉ còn `9` luật, đánh mất hai cặp ngách `lift` cao là `Coffee ↔ Milk` (`10` giỏ) và `Eggs ↔ Rice` (`8` giỏ).

5. **Vì sao luật có `confidence` rất cao (`Bread → Tea` `80,0%`, `Milk → Tea` `84,6%`, `Butter → Tea` `78,6%`) lại không đáng bán kèm?**  
   - Vì `Tea` vốn xuất hiện trong **`32/40 = 80,0%`** tổng số hóa đơn. Do đó `lift(Bread → Tea) = 0,80 / 0,80 = 1,000` (độc lập tuyệt đối), `lift(Milk → Tea) = 1,058` (gần độc lập), thậm chí `lift(Butter → Tea) = 0,982 < 1` và `lift(Butter → Cookies) = 0,918 < 1` (liên hệ âm). Chạy khuyến mãi theo các luật này sẽ trợ giá cho món khách vốn tự mua, làm hao hụt biên lợi nhuận.

6. **`Eggs → Rice` (`lift = 4,000`) và `Coffee → Milk` (`lift = 3,077`) có `lift` cao hơn `Butter → Bread` (`lift = 2,000`), tại sao lại ưu tiên `Butter → Bread`?**  
   - `Butter → Bread` cân bằng nhất giữa tần suất (`14/40` giỏ, `sup = 0,350`), độ chắc chắn (`conf = 1,000`), độ bền (tồn tại tới `min_support = 0,35`) và dư địa upsell rõ (`6/20` giỏ mua `Bread` chưa có `Butter`). Ngược lại, `Eggs → Rice` (`8` giỏ) và `Coffee → Milk` (`10` giỏ) rụng ngay khi tăng ngưỡng và **chỉ đến từ `3` khách hàng lặp lại** (`1000, 1004, 1008` và `1003, 1006, 1009`) nên rủi ro quá khớp mẫu nhỏ.

7. **Kết quả kiểm chứng thang độ nhạy `181, 78, 21, 9, 6, 3` luật cho thấy điều gì?**  
   - Khi tăng dần cấu hình từ `(0,15; 0,60)` lên `(0,40; 0,80)`, số luật giảm `98,3%` (`181 → 3`). Ở ngưỡng cao nhất `(0,40; 0,80)`, chỉ còn `Cookies ↔ Tea` (`lift = 1,25`) và luật bẫy `Bread → Tea` (`lift = 1,00`) — khẳng định **độ bền theo ngưỡng support không đảm bảo luật có ý nghĩa bán kèm** nếu không kiểm tra `lift`.

---

### III. Insight 2 — Phân cụm RFM / K-Means (6 câu)

8. **Giải thích ý nghĩa RFM và tại sao tính `Frequency` bằng `nunique(InvoiceNo)` thay vì `count(InvoiceNo)`?**  
   - **R** (*Recency*): số ngày từ lần mua gần nhất đến mốc tham chiếu (càng nhỏ càng mới); **F** (*Frequency*): số lần mua hàng (số hóa đơn duy nhất); **M** (*Monetary*): tổng chi tiêu hợp lệ (`sum(Quantity × UnitPrice)`).
   - Mỗi dòng CSV là một mặt hàng (*line item*), không phải một lần mua. Trên dữ liệu sạch `transactions_rfm.csv`, tỷ lệ `LineCount / nunique(InvoiceNo) = 2,0` cho tất cả `96` khách (`928 / 464`), nên dùng `count()` sẽ thổi phồng `Frequency` gấp đôi thực tế.

9. **Vì sao phải cố định mốc `2026-07-01` và dùng `.dt.normalize()` khi tính `Recency`?**  
   - Cố định mốc giúp kết quả tái lập giống nhau giữa 4 thành viên và ở mọi thời điểm chạy lại (không dùng `today()`).
   - Mọi giao dịch đều ghi giờ `10:00:00`. Nếu trừ trực tiếp `Timestamp("2026-07-01 00:00") - 10:00` mà không `.dt.normalize()`, phần `14 giờ` bị cắt cụt làm `Recency` của cả `96` khách bị tụt `−1` ngày và kéo `Silhouette` từ `0,8227` xuống `0,8159`.

10. **Vì sao ưu tiên trung vị (`median`) thay vì trung bình (`mean`) khi mô tả hồ sơ khách hàng RFM?**  
    - Biến `Monetary` toàn tập (`n = 96`) lệch phải rất mạnh (`skew = +1,083`), khiến Trung bình (**`954,71`**) cao gấp **`3,12 lần`** Trung vị (**`306,45`**); `Recency` Trung bình (`69,00`) cũng cao hơn Trung vị (`59,00`, `+16,9%`). Trung vị phản ánh đúng khách hàng điển hình không bị nhóm VIP kéo lệch; còn trung bình vẫn dùng khi quy đổi tổng doanh thu (`n × Mean`).

11. **Vì sao phải dùng `log1p + StandardScaler` trước khi chạy K-Means?**  
    - K-Means dùng khoảng cách Euclid. Ở thang gốc, độ lệch chuẩn của `Monetary` (`1.291,40`) lớn gấp `487 lần` `Frequency` (`2,65`) và `21,6 lần` `Recency` (`59,72`) nên `Monetary` sẽ áp đảo hoàn toàn khoảng cách. `log1p` nén độ lệch phải (`skew` của `Monetary` giảm từ `1,083 → 0,267`), còn `StandardScaler` đưa 3 chiều về cùng `mean = 0, std = 1`.

12. **Vì sao chọn `k = 4` mà không chọn `k = 3`, `k = 5` (Inertia thấp hơn) hay `Raw RFM` (`Silhouette = 0,8897` cao hơn)?**  
    - `k = 3` (`Sil = 0,6938`, `Inertia = 47,633`) gộp sai `24` Khách mới (`R = 11–23`) với `24` Khách ngủ đông (`R = 145–157`).
    - `k = 5` tuy giảm `Inertia` (`9,435 → 6,891`) nhưng `Silhouette` giảm (`0,8227 → 0,7588`) và chẻ đôi vô ích cụm VIP thành `12` và `12` khách có `F` TB đều `8,33` và `M` TB gần giống hệt (`3.147,52` vs `3.128,32`).
    - `k = 4` đạt điểm gãy Elbow mạnh (giảm `80,2%` Inertia), `Silhouette` cao nhất (`0,8227`), chia đều `4` nhóm rõ hành động (`24/24/24/24`). Không chọn `Raw RFM` dù `Sil = 0,8897` vì Silhouette không so sánh trực tiếp giữa hai không gian đặc trưng khác nhau và `Raw RFM` làm vỡ phân khúc (`ARI = 0,6304`).

13. **Nhãn cụm `0, 1, 2, 3` có thứ bậc không? Nếu chỉ được chọn 1 nhóm để chăm sóc chủ động trước tiên thì chọn ai?**  
    - Nhãn số `0, 1, 2, 3` do K-Means gán tùy ý theo tâm khởi tạo, **không có thứ bậc** (`C2` là VIP, `C0` lại là khách mới giá trị thấp).
    - Ưu tiên kích hoạt chiến dịch **Win-back cho Cụm 1 (Giá trị khá — Nguy cơ rời bỏ)** vì họ chiếm `15,78%` doanh thu (`14.460,20`), từng mua `6–7` đơn nhưng đã im lặng `95–107` ngày — nguy cơ mất cao nhất và dễ tạo doanh thu gia tăng rõ nhất (KPI: tỷ lệ quay lại 30 ngày ≥ `15–20%`, giảm `R` TV `100 → < 30` ngày). Song song giữ đặc quyền chi phí thấp bảo vệ **Cụm 2 (VIP, `82,17%` DT)**.

---

### IV. Insight 3, Phản chứng & Giới hạn (5 câu)

14. **Phân biệt hai con số Silhouette `0,8205` và `0,8897` xuất hiện trong báo cáo?**  
    - **`0,8205`** (`ARI = 1,0000`): Dữ liệu **chưa lọc 4 dòng lỗi** có `CustomerID`, vẫn chuẩn hóa `log1p + StandardScaler`. Tuy không làm đổi phân cụm tổng thể nhưng âm thầm làm sai lệch hồ sơ khách VIP `10001` (`F: 9 → 13`, `M: −70,00`).
    - **`0,8897`** (`ARI = 0,6304`): Dữ liệu **đã làm sạch** nhưng **bỏ chuẩn hóa (`Raw RFM`)**. Điểm Silhouette cao hơn baseline (`0,8227`) là một cái bẫy vì `Monetary` áp đảo khiến `24` Khách mới + `24` Ngủ đông bị gộp thành `48` và `24` VIP bị xé thành `16 + 8`.

15. **Vì sao cả `14/14` luật có `lift > 1` trên toàn tập `transactions_rfm.csv` (như `Snacks → Stationery`, `lift = 6,960`) đều tụt xuống `< 1,0` (`0,700–0,840`) bên trong từng cụm?**  
    - Do **Hiệu ứng Simpson** kết hợp cấu trúc dữ liệu: mỗi cụm chỉ mua từ `3` sản phẩm riêng biệt và `100%` hóa đơn (`464/464`) chọn đúng `2` sản phẩm khác nhau không hoàn lại. Bên trong cụm, đã có A thì slot còn lại không thể là A nên về mặt toán học `P(B|A) < P(B)` (`lift < 1`). Khi gộp cả `464` hóa đơn, xác suất nền `P(B)` bị pha loãng bởi `3` cụm còn lại khiến `lift` toàn tập bị thổi phồng đúng bằng `464 / N_cụm` (với Cụm 0 là `464/56 = 8,286×`, `0,840 × 8,286 = 6,960`).

16. **Nếu `lift` nội cụm đều `< 1`, thông tin sản phẩm trong bộ RFM dùng để làm gì trong kinh doanh?**  
    - Dùng để **cá nhân hóa danh mục theo phân khúc** và **gắn thẻ sớm khách hàng ngay từ đơn đầu tiên** thay vì chạy khuyến mãi combo đại trà. Vì `8/10` sản phẩm độc quyền 100% theo từng cụm (chỉ `Gift Set` và `Tea` là cầu nối), nếu chạy combo theo `lift` toàn tập cao nhất (`Snacks → Stationery`, `6,960`) sẽ đánh trúng cụm chỉ tạo `1,03%` doanh thu và hiển thị sai nhu cầu tới `87,9%` hóa đơn (`408/464`).

17. **`ARI = 1,0000` qua `10` `random_state` (`45/45` cặp, kể cả `n_init = 1`) và khi dịch mốc `Recency` `+30/+90/+180` ngày có chứng minh mô hình luôn ổn định ngoài thực tế không?**  
    - **Không.** Độ ổn định tuyệt đối đó là đặc thù của dữ liệu giả lập demo (4 cụm `24` KH tách biệt rất xa, `std(Recency) = 4,10`). Trên dữ liệu bán lẻ thực tế nhiều nhiễu, nhiều khách 1 đơn, biên cụm mờ và có mùa vụ, bắt buộc phải giữ `n_init ≥ 10`, chạy kiểm tra đa seed, kết hợp biên lợi nhuận ròng và kiểm chứng bằng A/B test.

18. **Ở Insight 2, có phải nhóm chạy K-Means trên không gian 2 chiều PCA không?**  
    - **Không.** K-Means luôn được huấn luyện trên không gian **3 chiều** (`log_R`, `log_F`, `log_M` đã chuẩn hóa). PCA 2D chỉ dùng để trực quan hóa kết quả phân cụm trên mặt phẳng 2D (giải thích `99,53%` tổng phương sai: `PC1 = 74,19%`, `PC2 = 25,33%`).

---

## Phần B — Bảng cell mở sẵn cho 5 phút Demo tại lớp

Mỗi thành viên mở sẵn đúng notebook và các cell dưới đây trên Jupyter trước khi lên trình bày:

| Thành viên | Notebook mở sẵn | Cell ưu tiên chạy/giải thích nhanh khi cô hỏi |
|---|---|---|
| **Trần Văn Thành** (`t18gaming1234ok-boop`) | `notebooks/01_apriori_insights.ipynb` | **`In[3]`** (3 dòng lỗi + ngày `600028–600040`), **`In[4]`** (ma trận `bool` 40×9 & gộp trùng `600030/A001`), **`In[7]`** (Bảng A luật bán kèm vs Bảng B bẫy `lift ≤ 1,10`), **`In[9]`** (độ nhạy `min_support` & tập trung `3` KH lặp lại). |
| **Hoàng Đức Anh** (`HoangDucAnh21`) | `notebooks/02_rfm_kmeans_insights.ipynb` | **`In[4]`** (`nunique(InvoiceNo)` vs `count()` & `.dt.normalize()` mốc `2026-07-01`), **`In[6]`** (khảo sát `k = 2..5` & đối chiếu `Raw vs log1p+Std`), **`In[9]`** (bảng hồ sơ 4 cụm gốc), **`In[11]`** (giải thích PCA 2D chỉ để vẽ). |
| **Huỳnh Tuấn Anh** (`Huynhtuananh26`) | `notebooks/03_extended_cross_insight.ipynb` | **`In[1]`** (xác nhận `0%` trùng khóa), **`In[3]`** (8/10 SP độc quyền, `Gift Set`/`Tea` cầu nối, giỏ cố định `2` SKU), **`In[5]`** (bảng phản chứng Simpson `14/14 → 0` giữ `lift > 1`), **`In[7]`** (stress test `Raw RFM` `0,8897` vs `ARI = 0,6304` và KH `10001`). |
| **Hoàng Nhật Anh** (`ishoangnhatanh06-pixel`) | `notebooks/04_validation_checks.ipynb` | **`In[5]`** (5 lỗi / 4 dòng dính KH `10001`), **`In[7]`** (bảng `0%` trùng khóa), **`In[8]`** (thang 6 ngưỡng Apriori `181→3` luật), **`In[10]`** & **`In[11]`** (`ARI = 1,0000` qua 10 seed & `Monetary` Mean `3,12×` Median). |
