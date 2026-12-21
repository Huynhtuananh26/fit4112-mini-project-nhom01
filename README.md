# FIT4112 Mini Project — Nhóm 01 (HTTT, CNTT 18-03)

**Hoạt động:** FIT-DNU CONQUER – K18 (Đánh giá giữa kỳ học phần Dữ liệu lớn và Khai phá dữ liệu, Đại học Đại Nam)  
**Định hướng:** Hệ thống thông tin (HTTT) — *Business Insights: Khai phá luật kết hợp (Lab 1 Apriori), Phân khúc khách hàng (Lab 2 RFM/K-Means) và Phân tích mở rộng kiểm chứng chéo*

## Thành viên Nhóm 01

| STT | Họ và tên | MSSV | GitHub | Vai trò |
|---:|---|---|---|---|
| 1 | Huỳnh Tuấn Anh | 1871020057 | `Huynhtuananh26` | Nhóm trưởng — Setup khung & Insight 3 (mở rộng) |
| 2 | Trần Văn Thành | 1871020535 | `tranvanthanh` | Insight 1 — Luật kết hợp (Apriori) |
| 3 | Hoàng Đức Anh | 1871020060 | `HoangDucAnh21` | Insight 2 — Phân cụm khách hàng (RFM/K-Means) |
| 4 | Hoàng Nhật Anh | 1871020064 | `ishoangnhatanh06-pixel` | Báo cáo tổng hợp & Slide trình bày |

## Cấu trúc thư mục

```text
fit4112-mini-project-nhom01/
├── data/               # Dữ liệu gốc dùng chung (transactions_apriori.csv, transactions_rfm.csv)
├── docs/               # Đề bài PDF và kế hoạch phân công (PROJECT_PLAN.md)
├── notebooks/          # Notebook khai phá đã chạy kèm output thật
├── reports/            # Báo cáo từng insight và báo cáo tổng hợp
├── figures/            # Biểu đồ PNG xuất trực tiếp từ notebook
├── slides/             # Slide trình bày (5–7 slide)
├── requirements.txt    # Danh sách thư viện Python cần thiết
└── README.md
```

## Thiết lập môi trường & chạy lại notebook

```bash
python -m venv .venv
# Windows PowerShell: .\.venv\Scripts\Activate.ps1
# macOS / Linux:      source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Hoặc chạy lại một notebook không cần mở giao diện để kiểm chứng output:

```bash
jupyter nbconvert --to notebook --execute --inplace notebooks/<ten_notebook>.ipynb
```

> **Lưu ý dữ liệu:** Cả `data/transactions_apriori.csv` và `data/transactions_rfm.csv` là dữ liệu giả lập demo của học phần, không chứa thông tin cá nhân nhạy cảm và không có khóa chung giữa hai tệp. Chi tiết kiểm tra khóa và phân công xem tại [`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md).

## Trạng thái triển khai các nhánh

| Nhánh | Phụ trách | Sản phẩm dự kiến | Trạng thái |
|---|---|---|---|
| `main` | Huỳnh Tuấn Anh | Khung repo chung, dữ liệu chuẩn hóa, `PROJECT_PLAN.md` | Đã hoàn thành |
| `feat/van-thanh-apriori` | Trần Văn Thành | `notebooks/01_apriori_insights.ipynb`, `reports/01_apriori_insight.md`, `figures/01_*.png` | Đang chờ thực hiện & merge |
| `feat/duc-anh-rfm` | Hoàng Đức Anh | `notebooks/02_rfm_kmeans_insights.ipynb`, `reports/02_rfm_insight.md`, `figures/02_*.png` | Đang chờ thực hiện & merge |
| `feat/tuan-anh-extended` | Huỳnh Tuấn Anh | `notebooks/03_extended_cross_insight.ipynb`, `reports/03_extended_insight.md`, `figures/03_*.png` | Đang triển khai |
| `feat/nhat-anh-report-slides` | Hoàng Nhật Anh | `reports/FINAL_REPORT.md`, `slides/` | Chờ 3 nhánh phân tích hoàn thiện |

## Tài liệu tham chiếu
- Đề bài chính thức: [`docs/FIT4112_K18_Mini_Project_CONQUER.pdf`](docs/FIT4112_K18_Mini_Project_CONQUER.pdf)
- Kế hoạch, phân công & link repo Lab cá nhân: [`docs/PROJECT_PLAN.md`](docs/PROJECT_PLAN.md)
