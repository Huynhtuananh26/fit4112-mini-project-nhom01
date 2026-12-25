# Kế hoạch thực hiện Mini Project FIT4112 — Nhóm 01 (HTTT)

## 1. Thông tin chung
- **Học phần:** FIT4112 — Dữ liệu lớn và Khai phá dữ liệu (`FIT-DNU CONQUER – K18`)
- **Đề tài (nhánh HTTT):** *Business Insights — Phân tích hành vi mua kèm (Apriori), phân khúc khách hàng (RFM/K-Means) và kiểm chứng chéo sản phẩm/luật kết hợp theo phân khúc bán lẻ*
- **Nhóm thực hiện:** Nhóm 01 — Lớp CNTT 18-03 (Đại học Đại Nam)
- **Đề bài gốc:** [`docs/FIT4112_K18_Mini_Project_CONQUER.pdf`](FIT4112_K18_Mini_Project_CONQUER.pdf)
- **Tài liệu ôn vấn đáp:** [`docs/QA_van_dap.md`](QA_van_dap.md)
- **Repository chung:** https://github.com/Huynhtuananh26/fit4112-mini-project-nhom01

## 2. Dữ liệu dùng chung (`data/`)

Cả hai tập dữ liệu đều là **dữ liệu giả lập demo** từ Lab 1 và Lab 2 của học phần, không chứa thông tin cá nhân nhạy cảm (chỉ có mã khách hàng dạng số nguyên giả lập), tổng dung lượng ~78 KB. Kết quả chỉ minh họa quy trình khai phá và hỗ trợ ra quyết định, không suy rộng trực tiếp cho doanh nghiệp thực tế.

> **Quy ước hiển thị số & tiền tệ thống nhất toàn bài:** Dùng dấu `.` phân tách hàng nghìn và dấu `,` phân tách thập phân (ví dụ `91.652,48`, `0,8227`, `906,80`). Bộ RFM tính theo **đơn vị tiền tệ gốc (GBP/£ theo ngữ cảnh bán lẻ UK ở Lab 2)**; bộ Apriori tính theo **đơn vị tiền tệ gốc**.

| Tệp trong `data/` | Nguồn gốc | Kích thước | Số dòng gốc / hợp lệ | Hóa đơn / Khách / Sản phẩm | Tổng doanh thu sạch | Dòng bất hợp lệ cần lọc |
|---|---|---:|---:|---|---:|---|
| `transactions_apriori.csv` | Lab 1 (`transactions_demo.csv`) | 9,8 KB | `152` / `149` (`98,03%`) | `43` gốc (`40` sạch) / `12` KH / `9` SP | `906,80` *(đơn vị tiền tệ gốc)* | 3 dòng: `C600041` (hủy, `Qty=-1`), `600042` (`UnitPrice=0`), `600043` (`France`). Ghi nhận thêm 2 dòng trùng `(600030, A001 - Apples)` gộp nhị phân thành 1 ô `True` (`148` cặp) và thứ tự ngày `600028–600040` quay ngược. |
| `transactions_rfm.csv` | Lab 2 (`retail_transactions_demo.csv`) | 68,4 KB | `933` / `928` (`99,46%`) | `469` gốc (`464` sạch) / `96` KH / `10` SP | `91.652,48` *(đơn vị tiền tệ gốc, GBP/£ theo ngữ cảnh UK)* | 5 dòng: `C799999` (hủy, `Qty=-1`), `799998` (`Qty=-2`), `799997` (`UnitPrice=0`), `799996` (thiếu `CustomerID`), `799995` (`France`). Mốc tính `Recency`: **`2026-07-01`** chuẩn hóa ngày lịch (`.dt.normalize()`). |

Cả hai tệp có cùng 8 cột: `InvoiceNo`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `UnitPrice`, `CustomerID`, `Country`.

## 3. Kết quả kiểm tra khóa chung giữa Apriori và RFM

Kiểm tra trực tiếp bằng Python trên hai tệp gốc (`notebooks/03_extended_cross_insight.ipynb` & `notebooks/04_validation_checks.ipynb`):
- **Trùng khớp `InvoiceNo`:** `0` (`0,0%`; dải `600xxx` vs `700xxx`).
- **Trùng khớp `CustomerID`:** `0` (`0,0%`; dải `1000–1011` vs `10001–10096`).
- **Trùng khớp `StockCode`:** `0` (`0,0%`; chỉ trùng duy nhất 1 tên `Tea` nhưng khác mã và giá: `T001` `3,00` vs `P004` `5,00–6,20`).

**Quyết định kỹ thuật (tuân thủ mục 2.3 đề bài):**
1. **Tuyệt đối không ghép giả tạo** `transactions_apriori.csv` với `transactions_rfm.csv`. Insight 1 (Apriori) chạy độc lập trên `data/transactions_apriori.csv`; Insight 2 (RFM/K-Means) chạy độc lập trên `data/transactions_rfm.csv`.
2. **Riêng tệp `data/transactions_rfm.csv` có đầy đủ khóa nội bộ** (`InvoiceNo`, `CustomerID`, `Description`, `Quantity`, `UnitPrice`, `InvoiceDate`), nên **Insight 3 (mở rộng)** chạy phân tích chéo sản phẩm/luật kết hợp theo từng cụm RFM và kiểm chứng độ nhạy **ngay trong cùng tệp `data/transactions_rfm.csv`**.

## 4. Phân công nhiệm vụ, phạm vi tệp & trạng thái hoàn thành (4/4 nhánh)

Mỗi thành viên làm việc trên nhánh riêng tách từ `main` và chỉ tạo/sửa các tệp trong phạm vi sở hữu, đảm bảo merge `--no-ff` sạch **0 conflict**.

| Thành viên | MSSV | GitHub | Vai trò & Nội dung chính | Nhánh Git (`commit` nguồn) | Tệp thực tế đã bàn giao | Trạng thái |
|---|---|---|---|---|---|---|
| **Huỳnh Tuấn Anh** *(Nhóm trưởng)* | `1871020057` | `Huynhtuananh26` | Khởi tạo khung repo & data; **Insight 3 (Tự mở rộng)**: phân tích chéo đặc trưng sản phẩm, phản chứng hiệu ứng Simpson và độ nhạy tiền xử lý/mốc tham chiếu; merge 4 nhánh, hoàn thiện `README.md`, slide cuối & `QA_van_dap.md` | `feat/tuan-anh-extended` (`852c56a`) | `notebooks/03_extended_cross_insight.ipynb`, `reports/03_extended_insight.md`, `figures/03_*.png` (3 ảnh); `README.md`, `docs/QA_van_dap.md` | Đã merge vào `main` |
| **Trần Văn Thành** | `1871020535` | `t18gaming1234ok-boop` | **Insight 1 (Lab 1 — Apriori)** trên `data/transactions_apriori.csv`: làm sạch giỏ hàng, bảng luật tiêu biểu (`support`, `confidence`, `lift`), phân biệt bẫy `confidence` cao / `lift ≈ 1`, khảo sát `min_support`, đề xuất bán kèm & KPI | `feat/van-thanh-apriori` (`8f7f9ae`) | `notebooks/01_apriori_insights.ipynb`, `reports/01_apriori_insight.md`, `figures/01_*.png` (3 ảnh) | Đã merge vào `main` |
| **Hoàng Đức Anh** | `1871020060` | `HoangDucAnh21` | **Insight 2 (Lab 2 — RFM/K-Means)** trên `data/transactions_rfm.csv`: tạo đặc trưng RFM (mốc `2026-07-01` `.dt.normalize()`), vai trò `log1p + StandardScaler`, khảo sát `k = 2..5` với Silhouette/Elbow, profiling 4 persona & chiến lược ưu tiên | `feat/duc-anh-rfm` (`b1f280c`) | `notebooks/02_rfm_kmeans_insights.ipynb`, `reports/02_rfm_insight.md`, `figures/02_*.png` (5 ảnh) | Đã merge vào `main` |
| **Hoàng Nhật Anh** | `1871020064` | `ishoangnhatanh06-pixel` | **Kiểm chứng độc lập (QA), độ nhạy & khung Slide**: kiểm toán 3/5 dòng lỗi (tác động 4 dòng lên KH `10001`), đối chiếu 0% trùng khóa, độ nhạy Apriori, độ ổn định K-Means 10 seed (`ARI = 1,0000`), `Mean vs Median` RFM và thiết kế bộ 7 slide | `feat/nhat-anh-report-slides` (`d642f70`) | `notebooks/04_validation_checks.ipynb`, `reports/04_validation_and_qa.md`, `figures/04_*.png` (3 ảnh), `slides/slide_outline.md`, `slides/FIT4112_Nhom01_Conquer.pptx` | Đã merge vào `main` |

## 5. Quy ước Git và tiêu chuẩn nghiệm thu
1. Đồng bộ `main` trước khi tách nhánh; merge về `main` bằng `git merge --no-ff` để lưu rõ lịch sử đóng góp 4 thành viên.
2. Đọc dữ liệu bằng **đường dẫn tương đối** (`../data/transactions_apriori.csv`, `../data/transactions_rfm.csv`), không hardcode máy cá nhân.
3. Không commit `.venv/`, `__pycache__/`, `.ipynb_checkpoints/`, ảnh preview tạm hay script rác.
4. Tất cả 4 notebook (`01`–`04`) đều đã thực thi sạch (tổng `43/43` code cell, `0` lỗi) kèm output thật truy vết được.
5. Mỗi insight trả lời đủ **5 câu hỏi của insight có giá trị** (PDF mục 2.6), nêu rõ kết quả bất ngờ/giới hạn và khai báo minh bạch phần AI hỗ trợ + cách tự kiểm chứng.

## 6. Danh sách link repo Lab cá nhân (HTTT: Lab 1 & Lab 2)

| Thành viên | MSSV | GitHub | Repo Lab 1 (Apriori) | Repo Lab 2 (RFM/K-Means) |
|---|---|---|---|---|
| Huỳnh Tuấn Anh | `1871020057` | `Huynhtuananh26` | https://github.com/FIT-18-03/fit4112-lab01-1871020057 | https://github.com/FIT-18-03/fit4112-lab02-1871020057 |
| Hoàng Đức Anh | `1871020060` | `HoangDucAnh21` | https://github.com/FIT-18-03/fit4112-lab01-1871020060 | https://github.com/FIT-18-03/fit4112-lab02-1871020060 |
| Hoàng Nhật Anh | `1871020064` | `ishoangnhatanh06-pixel` | Chưa có repo cá nhân trên FIT-18-03 (đang kiểm tra / chờ xác nhận lại từ giảng viên) | https://github.com/FIT-18-03/fit4112-lab02-1871020064 |
| Trần Văn Thành | `1871020535` | `t18gaming1234ok-boop` | Chưa có repo cá nhân trên FIT-18-03 (lỡ hạn xác nhận lời mời Gmail / chờ giảng viên hỗ trợ) | Chưa có repo cá nhân trên FIT-18-03 (lỡ hạn xác nhận lời mời Gmail / chờ giảng viên hỗ trợ) |
