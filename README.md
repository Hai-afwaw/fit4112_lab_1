# FIT4112 – Lab 1: Khai phá luật kết hợp (Apriori)

Bài thực hành khai phá luật kết hợp từ dữ liệu giỏ hàng bằng `pandas` và `mlxtend`.

## Cấu trúc
```
fit4112_lab_1/
├── README.md
├── requirements.txt
├── .gitignore
├── data/raw/transactions_demo.csv     # dữ liệu giả lập
├── notebooks/
│   ├── 01_preprocessing_and_eda.ipynb  # đọc, làm sạch, khám phá
│   ├── 02_basket_preparation.ipynb     # giao dịch -> basket 0/1
│   └── 03_apriori_rules.ipynb          # Apriori -> luật -> phân tích
└── docs/
    ├── LAB01_STUDENT.md                # đề bài, rubric
    ├── REPORT_TEMPLATE.md              # mẫu báo cáo
    └── BAO_CAO.md                      # báo cáo đã hoàn thành
```
`data/processed/` được notebook tự tạo khi chạy (không sửa tay, không commit).

## Cài đặt (Python 3.11 hoặc 3.12)
```bash
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# macOS/Linux:        source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```
Chạy lần lượt notebook **01 → 02 → 03** (Run All). Notebook dùng đường dẫn tương đối `../data/...` nên cần mở từ thư mục `notebooks/`.

## Dữ liệu
Mặc định dùng `data/raw/transactions_demo.csv` (dữ liệu giả lập, 26 hóa đơn, có vài dòng lỗi để thực hành làm sạch). Không dùng kết quả để kết luận hành vi mua sắm thực tế.

Mở rộng (tùy chọn): đặt `online_retail.csv` vào `data/raw/`, đổi `DATA_FILE = "online_retail.csv"` ở notebook 01 và giảm `MIN_SUPPORT` ở notebook 03.

## Kết quả chính (dữ liệu demo)
| Luật | Support | Confidence | Lift |
|---|---|---|---|
| Cà phê → Đường | 0.192 | 1.00 | 5.20 |
| Mì gói → Xúc xích | 0.192 | 1.00 | 5.20 |
| Bơ → Bánh mì | 0.154 | 1.00 | 2.17 |
| Trứng → Sữa | 0.269 | 0.875 | 1.52 |
| Bánh mì → Sữa | 0.346 | 0.75 | 1.30 |

Chi tiết xem `docs/BAO_CAO.md`.
