# Kế hoạch thực hiện Mini Project FIT4112 — Nhóm 01 (HTTT)

## 1. Thông tin chung
- **Học phần:** FIT4112 — Dữ liệu lớn và Khai phá dữ liệu (`FIT-DNU CONQUER – K18`)
- **Đề tài (nhánh HTTT):** *Business Insights — Phân tích hành vi mua kèm (Apriori), phân khúc khách hàng (RFM/K-Means) và kiểm chứng chéo sản phẩm/luật kết hợp theo phân khúc bán lẻ*
- **Nhóm thực hiện:** Nhóm 01 — Lớp CNTT 18-03 (Đại học Đại Nam)
- **Đề bài gốc:** [`docs/FIT4112_K18_Mini_Project_CONQUER.pdf`](FIT4112_K18_Mini_Project_CONQUER.pdf)
- **Repository chung:** https://github.com/Huynhtuananh26/fit4112-mini-project-nhom01

## 2. Dữ liệu dùng chung (`data/`)

Cả hai tập dữ liệu đều là **dữ liệu giả lập demo** từ Lab 1 và Lab 2 của học phần, không chứa thông tin cá nhân nhạy cảm (chỉ có mã khách hàng dạng số nguyên giả lập), dung lượng nhỏ (~78 KB tổng cộng). Kết quả chỉ minh họa quy trình khai phá và hỗ trợ ra quyết định, không suy rộng trực tiếp cho doanh nghiệp thực tế.

| Tệp trong `data/` | Nguồn gốc | Kích thước | Số dòng gốc / hợp lệ | Hóa đơn / Khách / Sản phẩm | Phạm vi thời gian | Dòng bất hợp lệ cần lọc |
|---|---|---:|---:|---|---|---|
| `transactions_apriori.csv` | Lab 1 (`transactions_demo.csv`) | 9.8 KB | 152 / 149 | 43 gốc (40 sạch) / 12 KH / 9 SP | 2026-01-01 → 2026-02-02 | 3 dòng: 1 hóa đơn hủy (`C600041`, `Quantity=-1`), 1 `UnitPrice=0` (`600042`), 1 ngoài UK (`France`, `600043`) |
| `transactions_rfm.csv` | Lab 2 (`retail_transactions_demo.csv`) | 68.4 KB | 933 / 928 | 469 gốc (464 sạch) / 96 KH / 10 SP | 2025-12-08 → 2026-06-28 | 5 dòng: 1 hủy (`C799999`), 1 `Quantity=-2` (`799998`), 1 `UnitPrice=0` (`799997`), 1 thiếu `CustomerID` (`799996`), 1 ngoài UK (`France`, `799995`) |

Cả hai tệp có cùng 8 cột: `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`.

## 3. Kết quả kiểm tra khóa chung giữa Apriori và RFM

Kiểm tra trực tiếp bằng Python trên hai tệp gốc:
- **Trùng khớp `InvoiceNo`:** `0` hóa đơn (Lab 1 dùng dải `600001…`, Lab 2 dùng dải `700001…`).
- **Trùng khớp `CustomerID`:** `0` khách hàng (Lab 1 dùng `1000…`, Lab 2 dùng `10001…`).
- **Danh mục sản phẩm:** Khác nhau gần như hoàn toàn (chỉ trùng tên `Tea`).

**Quyết định kỹ thuật (tuân thủ mục 2.3 đề bài):**
1. **Tuyệt đối không ghép giả tạo** `transactions_apriori.csv` với `transactions_rfm.csv`. Insight 1 (Apriori) chạy trên `data/transactions_apriori.csv`; Insight 2 (RFM/K-Means) chạy trên `data/transactions_rfm.csv`.
2. **Riêng tệp `data/transactions_rfm.csv` có đầy đủ khóa nội bộ** (`InvoiceNo`, `CustomerID`, `Description`, `Quantity`, `UnitPrice`, `InvoiceDate`), nên **Insight 3 (mở rộng)** được phép chạy phân tích chéo sản phẩm/luật kết hợp theo từng cụm RFM và kiểm chứng độ nhạy **ngay trong cùng tệp `data/transactions_rfm.csv`** (không ghép giữa hai tập khác nguồn).

## 4. Phân công nhiệm vụ và quy ước tránh merge conflict

Mỗi thành viên làm việc trên một nhánh riêng tách từ `main` và **chỉ tạo/sửa các tệp trong phạm vi sở hữu của mình**.

| Thành viên | MSSV | GitHub | Vai trò & Nội dung chính | Nhánh Git | Tệp sở hữu riêng |
|---|---|---|---|---|---|
| **Huỳnh Tuấn Anh** *(Nhóm trưởng)* | 1871020057 | `Huynhtuananh26` | Khởi tạo khung repo & data; **Insight 3 (Tự mở rộng)**: kiểm chứng chéo luật kết hợp toàn tập vs nội cụm RFM (hiệu ứng Simpson), mức đặc trưng sản phẩm theo cụm và độ nhạy tiền xử lý/mốc tham chiếu; review & merge PR | `feat/tuan-anh-extended` | `notebooks/03_extended_cross_insight.ipynb`, `reports/03_extended_insight.md`, `figures/03_*.png` |
| **Trần Văn Thành** | 1871020535 | `tranvanthanh` | **Insight 1 (Lab 1 — Apriori)** trên `data/transactions_apriori.csv`: làm sạch giỏ hàng, bảng luật tiêu biểu (`support`, `confidence`, `lift`), phân biệt luật confidence cao nhưng lift ≈ 1 với luật bán kèm thực sự, khảo sát `min_support`, đề xuất bán kèm & KPI | `feat/van-thanh-apriori` | `notebooks/01_apriori_insights.ipynb`, `reports/01_apriori_insight.md`, `figures/01_*.png` |
| **Hoàng Đức Anh** | 1871020060 | `HoangDucAnh21` | **Insight 2 (Lab 2 — RFM/K-Means)** trên `data/transactions_rfm.csv`: tạo đặc trưng RFM (mốc `2026-07-01`), giải thích `log1p + StandardScaler`, khảo sát `k = 2, 3, 4` bằng Silhouette Score, profiling RFM gốc theo cụm, đặt tên persona, chiến lược ưu tiên chăm sóc & KPI | `feat/duc-anh-rfm` | `notebooks/02_rfm_kmeans_insights.ipynb`, `reports/02_rfm_insight.md`, `figures/02_*.png` |
| **Hoàng Nhật Anh** | 1871020064 | `ishoangnhatanh06-pixel` | **Tổng hợp & trình bày**: biên soạn báo cáo tổng hợp cuối kỳ từ 3 nhánh đã merge, thiết kế slide trình bày (5–7 slide), kiểm tra chéo tính nhất quán số liệu & link repo Lab của 4 thành viên, cập nhật tổng kết `README.md` | `feat/nhat-anh-report-slides` | `reports/FINAL_REPORT.md`, `slides/*` (và chốt `README.md` khi merge cuối) |

## 5. Quy ước Git và tiêu chuẩn nghiệm thu
1. Luôn đồng bộ `main` mới nhất trước khi tách nhánh: `git checkout main && git pull origin main && git checkout -b <ten-nhanh>`.
2. Đọc dữ liệu bằng **đường dẫn tương đối** (`../data/transactions_apriori.csv` hoặc `../data/transactions_rfm.csv`), không hardcode đường dẫn máy cá nhân.
3. Không commit `.venv/`, cache, file tạm hay dữ liệu cá nhân. Không sửa file thuộc quyền sở hữu của thành viên khác.
4. Trước khi push, chạy lại toàn bộ notebook từ đầu bằng `.venv` (`jupyter nbconvert --to notebook --execute --inplace <notebook>.ipynb`) để đảm bảo output thật, tái lập được.
5. Báo cáo từng insight bắt buộc trả lời đủ **5 câu hỏi của insight có giá trị** (phát hiện gì, bằng chứng ở đâu, vì sao đáng quan tâm, hành động cụ thể + người dùng + KPI, khi nào không nên tin kết luận), nêu ít nhất 1 kết quả bất ngờ hoặc giới hạn, và ghi rõ phần AI hỗ trợ + cách tự kiểm chứng.
6. Mở Pull Request vào `main` để nhóm trưởng kiểm tra chéo số liệu và merge.

## 6. Danh sách link repo Lab cá nhân (HTTT: Lab 1 & Lab 2)

| Thành viên | MSSV | Repo Lab 1 (Apriori) | Repo Lab 2 (RFM/K-Means) |
|---|---|---|---|
| Huỳnh Tuấn Anh | 1871020057 | https://github.com/FIT-18-03/fit4112-lab01-1871020057 | https://github.com/FIT-18-03/fit4112-lab02-1871020057 |
| Trần Văn Thành | 1871020535 | `[Thành viên tự điền link repo thật]` | `[Thành viên tự điền link repo thật]` |
| Hoàng Đức Anh | 1871020060 | `[Thành viên tự điền link repo thật]` | `[Thành viên tự điền link repo thật]` |
| Hoàng Nhật Anh | 1871020064 | `[Thành viên tự điền link repo thật]` | `[Thành viên tự điền link repo thật]` |
