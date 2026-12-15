# Phuc An Fresh – Demand & Inventory Planning

**Lập kế hoạch nhu cầu và tồn kho cho một chuỗi hàng tươi ở TP.HCM, chuẩn bị cho Tết 2027.**

> 🚧 In progress / Đang thực hiện: 12/2026 – 01/2027

<!-- Thêm ảnh dashboard sau Task 7: ![Dashboard](images/dashboard_overview.png) -->

## At a glance / Tóm tắt

| | |
|---|---|
| **Question** | How much fresh food should each store order for Tết 2027, so shelves stay full and less food is thrown away? <br> *Tết 2027 mỗi cửa hàng nên đặt bao nhiêu hàng tươi để không thiếu hàng và ít phải hủy?* |
| **Data** | Simulated daily sales of a fresh grocery chain in HCMC and nearby provinces, 01/2025 – 12/2026, based on FreshRetailNet-50K. About 3 million rows, 60 stores, 150 products. Details: [data/README.md](data/README.md) <br> *Dữ liệu mô phỏng, 2 năm, khoảng 3 triệu dòng.* |
| **Tools** | SQL (SQLite), Python (pandas, statsmodels), Excel, Power BI |
| **Time** | 12/2026 – 01/2027 |

## Key results / Kết quả chính

| | Result / Kết quả |
|---|---|
| Sales vs real demand (stockouts hide demand) <br> *Số bán so với nhu cầu thật* | Sales are **16.6% below** real demand → after correction **2.9% below** ([Task 1](task1_data_quality/)) |
| Products that matter most <br> *Mã quan trọng nhất* | **23 AX products = 43% of revenue**, target 98% on shelf ([Task 2](task2_abc_xyz/)) |
| Forecast error, Tết 2026 back-test <br> *Sai số dự báo thử Tết 2026* | _after Task 3_ |
| Inventory change with new Min–Max <br> *Tồn kho thay đổi khi áp dụng Min–Max mới* | _after Task 4_ |
| Waste (expired goods) change <br> *Hàng hủy thay đổi* | _after Task 6_ |
| Cần Thơ: stores needed before a local warehouse pays off <br> *Cần Thơ: bao nhiêu cửa hàng thì nên mở kho riêng* | _after Task 5_ |

## The 7 tasks / 7 việc

| # | Question / Câu hỏi | Output / Sản phẩm | Decision / Quyết định |
|---|---|---|---|
| 1 | [Can we trust the sales data?](task1_data_quality/) <br> *Dữ liệu bán hàng có tin được không?* | Data quality report | Which data to use for planning |
| 2 | [Which products need the closest watch?](task2_abc_xyz/) <br> *Mã nào cần theo dõi kỹ nhất?* | ABC/XYZ table (Excel) | Service level for each group |
| 3 | [How much will we sell for Tết 2027?](task3_forecast_tet2027/) <br> *Tết 2027 sẽ bán bao nhiêu?* | Weekly forecast, 3 scenarios | How much to buy from suppliers |
| 4 | [How much stock should each store keep?](task4_safety_stock_minmax/) <br> *Mỗi cửa hàng nên giữ bao nhiêu hàng?* | Min–Max table (Excel) | Daily order rules |
| 5 | [Does Cần Thơ need its own warehouse?](task5_cantho_network/) <br> *Cần Thơ nên mở kho riêng chưa?* | Cost model (Excel) | Cross-dock now or warehouse later |
| 6 | [What to do with products close to expiry?](task6_near_expiry/) <br> *Hàng sắp hết hạn xử lý sao?* | Markdown / transfer rules | Discount, move, or write off |
| 7 | [What should a manager check every morning?](task7_dashboard/) <br> *Manager xem gì mỗi sáng?* | Power BI dashboard | Where to act today |

## Repository / Cấu trúc

```
├── data/            data notes, sample files (full data in Releases)
├── task1_ ... task7_  one folder per task: README, notebook, outputs
└── images/          charts and screenshots
```

## How to run / Cách chạy

1. Download the data zip from **Releases**, unzip into `data/raw/`.
2. Create the environment:
   ```
   py -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Open the notebook in each task folder, run from top to bottom.

## Author / Tác giả

**Bùi Huỳnh Đức Trung** · [LinkedIn](https://www.linkedin.com/in/trungbui011/) · ductrung3300754@gmail.com
