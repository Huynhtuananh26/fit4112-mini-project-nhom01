# Đề cương bộ Slide thuyết trình — Nhóm 01 (FIT4112, HTTT)

- **File PowerPoint:** [`slides/FIT4112_Nhom01_Conquer.pptx`](FIT4112_Nhom01_Conquer.pptx)
- **Số lượng:** 7 slide (khớp gợi ý 5–7 slide trong PDF mục 2.7)
- **Phân bổ thời lượng:** **7 phút trình bày + 5 phút demo & vấn đáp** (theo PDF mục 2.8)
- **Định hướng:** Gọn chữ, mỗi insight ưu tiên **1 bảng/hình + 1 kết luận ngắn**; không giải thích code.

> **Lưu ý trước khi thuyết trình cuối:** Slide 3 (Thành), Slide 4 (Đức Anh) và Slide 5 (Tuấn Anh) đang để khung chờ số liệu & hình thật sau khi 3 nhánh phân tích merge vào `main` (**tuyệt đối không tự bịa số**).

---

## Bảng phân bổ thời lượng, người trình bày & câu chuyển ý

| Slide | Tiêu đề | Thời lượng | Người thuyết trình | Nội dung chính | Câu chuyển ý sang slide kế |
|---:|---|---:|---|---|---|
| **1** | **FIT4112 — Nhóm 01: From Data to Insights** | `0:30` | Huỳnh Tuấn Anh *(Nhóm trưởng)* | Tên đề tài nhánh HTTT, lớp CNTT 18-03, danh sách 4 thành viên & mục tiêu chuyển dữ liệu bán lẻ thành tri thức hữu ích. | *"Để trả lời các câu hỏi kinh doanh một cách đáng tin cậy, bước đầu tiên nhóm tôi thực hiện là kiểm toán dữ liệu đầu vào."* |
| **2** | **Dữ liệu, Câu hỏi khai phá & Kiểm tra chất lượng** | `1:00` | Hoàng Nhật Anh | 2 tập CSV độc lập (`152 → 149` dòng Apriori; `933 → 928` dòng RFM), **0% trùng khóa**, giải thích 5 lỗi / 4 ảnh hưởng KH `10001` & hình `04_data_quality_audit.png`. | *"Sau khi xác nhận dữ liệu sạch và tách biệt nguồn, chúng tôi đi vào Insight đầu tiên về hành vi mua kèm trên tập Lab 1."* |
| **3** | **Insight 1 — Luật kết hợp Apriori** | `1:15` | Trần Văn Thành | *(Chờ merge từ `feat/van-thanh-apriori`)* Khung chèn bảng luật tiêu biểu (`support`, `confidence`, `lift`), hình `01_*.png`, kết luận luật bán kèm thực chất vs bẫy `lift ≈ 1`. | *"Biết sản phẩm nào nên bán kèm là chưa đủ; tiếp theo chúng tôi trả lời câu hỏi nên ưu tiên nhóm khách hàng nào."* |
| **4** | **Insight 2 — Phân cụm khách hàng RFM/K-Means** | `1:15` | Hoàng Đức Anh | *(Chờ merge từ `feat/duc-anh-rfm`)* Khung chèn Silhouette `k = 2, 3, 4`, bảng hồ sơ trung vị RFM gốc theo cụm, tên persona & hình `02_*.png`. | *"Từ hai phân tích độc lập, nhóm tự đặt câu hỏi phản chứng: liệu luật mua kèm có đúng giống nhau ở mọi cụm khách hàng?"* |
| **5** | **Insight 3 — Khai phá mở rộng & Phản chứng Simpson** | `1:00` | Huỳnh Tuấn Anh | *(Chờ merge từ `feat/tuan-anh-extended`)* Khung chèn đối chiếu luật toàn tập vs nội cụm trong cùng tệp RFM, độ nhạy tiền xử lý/mốc tham chiếu & hình `03_*.png`. | *"Trước khi đưa ra khuyến nghị hành động, nhóm luôn phải kiểm chứng độ ổn định và nhìn thẳng vào giới hạn dữ liệu."* |
| **6** | **Kiểm chứng độ nhạy, Kết quả bất ngờ & Giới hạn** | `1:00` | Hoàng Nhật Anh | Số liệu thật notebook 04 (mốc `2026-07-01` chuẩn hóa ngày): Apriori `181 → 6` luật (`Bread → Tea` bẫy `lift = 1,00`), K-Means `ARI = 1,0000` (`Silhouette = 0,8227`), `Recency` TB `69,00` vs trung vị `59,00`, `Monetary` Mean `3,12×` Median + hình `04_apriori_sensitivity.png` & `04_kmeans_stability_rfm_skew.png`. | *"Dựa trên bằng chứng đã được kiểm chứng và các giới hạn nêu trên, nhóm đề xuất lộ trình hành động và KPI theo dõi như sau."* |
| **7** | **Đề xuất hành động, KPI & Phân công Demo/Vấn đáp** | `1:00` | Huỳnh Tuấn Anh *(chốt)* | 3 hành động trọng tâm theo người dùng & KPI, cảnh báo khi nào không nên tin kết luận, và phân công demo/trả lời phản biện cho 4 thành viên. | *"Phần trình bày của Nhóm 01 xin kết thúc tại đây; nhóm sẵn sàng demo notebook và trả lời câu hỏi từ cô và các bạn."* |

**Tổng thời lượng trình bày:** `0:30 + 1:00 + 1:15 + 1:15 + 1:00 + 1:00 + 1:00 = 7:00` phút.  
**Phần Demo & Vấn đáp:** `5:00` phút (dự kiến mở trực tiếp notebook 01/02/03/04 theo yêu cầu giảng viên).

---

## Kế hoạch dự phòng cho 5 phút Demo & Vấn đáp
- **Hoàng Nhật Anh (`04_validation_checks.ipynb`):** Mở cell giải thích 5 dòng lỗi / 4 dòng thuộc `CustomerID = 10001`, heatmap độ nhạy Apriori và so sánh Mean vs Median.
- **Trần Văn Thành (`01_apriori_insights.ipynb`):** Demo bước tạo basket, phân biệt luật `confidence` cao nhưng `lift ≈ 1` với luật bán kèm thực chất.
- **Hoàng Đức Anh (`02_rfm_kmeans_insights.ipynb`):** Demo bước `log1p + StandardScaler`, chọn `k = 4` bằng Silhouette & quy mô cụm.
- **Huỳnh Tuấn Anh (`03_extended_cross_insight.ipynb`):** Demo đối chiếu toàn tập vs nội cụm và phản chứng Simpson / độ nhạy mốc tham chiếu.
