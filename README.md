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
| Forecast error, Tết 2026 back-test <br> *Sai số dự báo thử Tết 2026* | **6.7%** on Tết weeks (moving average: 21%); demand sensing cuts 7-day error to **5.3%**. Tết 2027 forecast: **+37%**, of which +23% from new stores ([Task 3](task3_forecast_tet2027/)) |
| New Min–Max vs old "same days for every product" rule, Tết 2026 simulation <br> *Min–Max mới so với cách cũ* | Lost sales **−35%** (Tết weeks: −57%), fill rate 95.8% → **97.2%**, waste + lost sales **−16%**, stock +10% ([Task 4](task4_safety_stock_minmax/)) |
| Waste of fresh goods, smart near-expiry rule <br> *Hàng hủy với quy tắc hàng cận date* | Waste **−29%** (9.4% → 6.8% of goods bought), gross profit **+4.7 billion VND** in 3 months; "always 30% off" loses 3.9 billion ([Task 6](task6_near_expiry/)) |
| Cần Thơ: own warehouse or cross-dock? <br> *Cần Thơ: mở kho riêng hay trung chuyển?* | **Keep the cross-dock**: own warehouse costs more at 6–30 stores. It only wins if waste stays low **and** ~30%+ of produce is bought locally ([Task 5](task5_cantho_network/)) |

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

| Folder | What it does / Làm gì | Needs / Cần chạy trước |
|---|---|---|
| [`data/`](data/) | Data notes, assumptions, small samples. Full data in Releases | – |
| [`task1_data_quality/`](task1_data_quality/) | Clean the sales data, estimate demand hidden by stockouts | raw data |
| [`task2_abc_xyz/`](task2_abc_xyz/) | Group products by value and stability, set service levels | Task 1 |
| [`task3_forecast_tet2027/`](task3_forecast_tet2027/) | Forecast Tết 2027 by area × product group | Task 1 |
| [`task4_safety_stock_minmax/`](task4_safety_stock_minmax/) | Safety stock and Min–Max per store | Task 1, 2, 3 |
| [`task5_cantho_network/`](task5_cantho_network/) | Cần Thơ: cross-dock or own warehouse | Task 1 |
| [`task6_near_expiry/`](task6_near_expiry/) | Rules for products close to expiry | Task 4 |
| [`task7_dashboard/`](task7_dashboard/) | Power BI dashboard | Task 1–6 |
| [`images/`](images/) | Charts used in the README files | – |

```
raw data → Task 1 (clean) ─┬→ Task 2 (ABC/XYZ) ─┐
                           ├→ Task 3 (forecast) ┴→ Task 4 (Min–Max) → Task 6 (near expiry)
                           └→ Task 5 (Cần Thơ)
                                      all outputs → Task 7 (dashboard)
```

## How to run / Cách chạy thử

1. Download the data zip from **Releases**, unzip into `data/raw/`.
2. Create the environment (Windows):
   ```
   py -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Run the notebooks **in order**: Task 1 → 2 → 3 → 4 → 5 → 6. Each notebook saves its output in `data/processed/` for the next one.
   In VS Code: open the `.ipynb` file → Select Kernel → `.venv` → Run All.

## Author / Tác giả

**Bùi Huỳnh Đức Trung** · [LinkedIn](https://www.linkedin.com/in/trungbui011/) · ductrung3300754@gmail.com
