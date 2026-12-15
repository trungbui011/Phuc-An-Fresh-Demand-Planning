# Phuc An Fresh – Demand & Inventory Planning

Lập kế hoạch nhu cầu và tồn kho cho một chuỗi hàng tươi ở TP.HCM, chuẩn bị cho Tết 2027.

> In progress / Đang thực hiện: 12/2026 – 01/2027

<!-- Thêm ảnh dashboard sau Task 7: ![Dashboard](images/dashboard_overview.png) -->

## Summary / Tóm tắt

This project plans demand and stock for a fresh grocery chain with 60 stores in HCMC and nearby provinces, and the main question is how much each store should order for Tết 2027 so that shelves stay full while less fresh food is thrown away. The data is simulated daily sales for 2025 – 2026 based on FreshRetailNet-50K, with about 3 million rows and 150 products, and it was adjusted to the Vietnam market with the lunar calendar, local weather and market events, so the numbers are for practice and do not come from any real company (details in [data/README.md](data/README.md)). The work was done with SQL (SQLite), Python (pandas, numpy, matplotlib), Excel and Power BI.

*Project lập kế hoạch nhu cầu và tồn kho cho chuỗi 60 cửa hàng hàng tươi, câu hỏi chính là mỗi cửa hàng nên đặt bao nhiêu hàng cho Tết 2027 để không thiếu hàng và ít phải hủy. Dữ liệu là dữ liệu mô phỏng 2 năm dựa trên FreshRetailNet-50K và đã điều chỉnh theo thị trường Việt Nam, không phải dữ liệu của công ty nào.*

## Main results / Kết quả chính

| Topic | Result |
|---|---|
| Sales vs real demand ([Task 1](task1_data_quality/)) | Sales are 16.6% below real demand because of stockouts, and the gap is 2.9% after correction |
| Products to watch ([Task 2](task2_abc_xyz/)) | 23 AX products make 43% of revenue and get a 98% service level target |
| Tết forecast ([Task 3](task3_forecast_tet2027/)) | Error 6.7% when tested on Tết 2026, compared with 21% for a moving average, and the Tết 2027 forecast is +37%, of which +23% comes from new stores |
| New Min–Max ([Task 4](task4_safety_stock_minmax/)) | Lost sales go down 35% (57% in the Tết weeks) and fill rate goes from 95.8% to 97.2%, with 10% more stock |
| Cần Thơ warehouse ([Task 5](task5_cantho_network/)) | The cross-dock should stay, because an own warehouse costs more at every size from 6 to 30 stores unless waste stays low and about 30% of produce is bought locally |
| Near-expiry goods ([Task 6](task6_near_expiry/)) | Waste goes down 29% and gross profit goes up 4.7 billion VND in 3 months, while a flat 30% discount loses 3.9 billion VND |

## The 7 tasks / 7 việc

| # | Question | Output | Decision it supports |
|---|---|---|---|
| 1 | [Can we trust the sales data?](task1_data_quality/) | Data quality report and clean data | Which numbers to use for planning |
| 2 | [Which products need the closest watch?](task2_abc_xyz/) | ABC/XYZ table in Excel | Service level target for each group |
| 3 | [How much will we sell for Tết 2027?](task3_forecast_tet2027/) | Weekly forecast with 3 scenarios | How much to buy from suppliers |
| 4 | [How much stock should each store keep?](task4_safety_stock_minmax/) | Min–Max table in Excel | Daily order rules for stores |
| 5 | [Does Cần Thơ need its own warehouse?](task5_cantho_network/) | Cost model in Excel | Cross-dock now or warehouse later |
| 6 | [What to do with products close to expiry?](task6_near_expiry/) | Rule card for store managers | Move, discount or write off |
| 7 | [What should a manager check every morning?](task7_dashboard/) | Power BI dashboard | Where to act each day |

## Folders / Cấu trúc thư mục

| Folder | What it does | Run first |
|---|---|---|
| [`data/`](data/) | Data notes, main assumptions and small samples, with the full data in Releases | – |
| [`task1_data_quality/`](task1_data_quality/) | Cleans the sales data and estimates the demand hidden by stockouts | raw data |
| [`task2_abc_xyz/`](task2_abc_xyz/) | Groups products by value and stability and sets service levels | Task 1 |
| [`task3_forecast_tet2027/`](task3_forecast_tet2027/) | Forecasts Tết 2027 by area and product group, with demand sensing | Task 1 |
| [`task4_safety_stock_minmax/`](task4_safety_stock_minmax/) | Calculates safety stock and Min–Max for each store | Task 1, 2, 3 |
| [`task5_cantho_network/`](task5_cantho_network/) | Compares cross-dock and own warehouse for Cần Thơ | Task 1 |
| [`task6_near_expiry/`](task6_near_expiry/) | Tests rules for products close to expiry | Task 4 |
| [`task7_dashboard/`](task7_dashboard/) | Power BI dashboard | Task 1–6 |
| [`images/`](images/) | Charts used in the README files | – |

```
raw data → Task 1 (clean) ─┬→ Task 2 (ABC/XYZ) ─┐
                           ├→ Task 3 (forecast) ┴→ Task 4 (Min–Max) → Task 6 (near expiry)
                           └→ Task 5 (Cần Thơ)
                                      all outputs → Task 7 (dashboard)
```

## How to run / Cách chạy thử

1. Download the data zip from Releases and unzip it into `data/raw/`.
2. Create the Python environment on Windows:
   ```
   py -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Run the notebooks in order from Task 1 to Task 6, because each notebook saves its output in `data/processed/` for the next one. In VS Code, open the `.ipynb` file, choose the `.venv` kernel and click Run All.

## Author / Tác giả

Bùi Huỳnh Đức Trung · [LinkedIn](https://www.linkedin.com/in/trungbui011/) · ductrung3300754@gmail.com
