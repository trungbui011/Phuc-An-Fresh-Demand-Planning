# Task 1 – Can we trust the sales data?

*Dữ liệu bán hàng có tin được không?*

## Result / Kết quả

The sales data has a small number of input errors, about 0.5% of rows, and these were fixed or flagged in this step. The main issue is stockouts, because on about 46% of store-product days the product was out of stock for some hours, so recorded sales are 16.6% lower than real customer demand, and a forecast built on sales alone would lead to ordering too little. After estimating the lost demand, the gap to real demand goes down to 2.9%.

*Dữ liệu có ít lỗi nhập liệu, khoảng 0,5% số dòng, và đã được sửa hoặc đánh dấu. Vấn đề chính là hết hàng, vì gần một nửa số ngày có mã bị hết hàng vài giờ nên số bán thấp hơn nhu cầu thật 16,6%, và nếu dự báo theo số bán thì sẽ đặt hàng thiếu. Sau khi ước lượng lại phần nhu cầu bị mất, khoảng cách còn 2,9%.*

| Problem | Rows | How it was handled |
|---|---:|---|
| Duplicate rows | 3,004 | Kept the first row |
| Negative quantity | 1,502 | Replaced with the median of the 29 days around it |
| Missing rows, single | 9,026 | Added back and filled with the 29-day median |
| Missing rows, whole store (PA043, 12–14/08/2025) | 219 | Added back and filled with the 29-day median |
| Values above 3 times the normal high level | 2,184 | Kept as they are, flagged and listed for stores to confirm ([list](outliers_to_check.csv)) |
| Province names changed after 01/07/2025 | all rows | Grouped by the fixed area code `khu_vuc` |
| Stockout days | 46% of rows | Demand estimated with the method below |

![Problems found](../images/task1_problems.png)

The very large values were not changed, because a big day can be a typing error but it can also be a real promotion or a bulk order, and when these values were checked against the answer file most of them turned out to be real sales, so replacing them would have made the data worse.

For stockout days, three ways to estimate demand were compared with the answer file. Scaling sales by the open hours assumes every empty hour loses a full hour of sales, which gives a result that is too high, and using normal days nearby gives the right total but a large error day by day. The chosen method first measures from many days how much of an hour's sales is really lost when the shelf is empty, which is about 73%, and then corrects each day with this rate.

| Method | Error (WMAPE) | Bias |
|---|---:|---:|
| Sales as demand, no fix | 35.3% | −35.0% |
| A. Scale by open hours | 34.9% | +34.9% |
| B. Normal days nearby | 37.3% | +2.3% |
| C. Measured loss per empty hour | 6.5% | −6.0% |

![Tết 2026](../images/task1_tet2026_demand.png)

## Decision / Đề xuất

Task 3 and Task 4 should use the estimated demand column `nhu_cau_uoc_tinh` instead of recorded sales, because sales would make the plan about 17% too low and the gap is even larger before Tết. The 2,184 flagged values should be sent to store managers to confirm, and IT should check why store PA043 had no data for three days in August 2025.

## How / Cách làm

The CSV files were loaded into SQLite, and SQL was used to count duplicates, negative values, unknown codes, sales outside opening dates and province names over time. A full list of expected rows was built from the products each store carries and the days it was open, without Tết days 1–2 for stores that close, and it was compared with the real rows to find missing data. Values above 3 times the 95th percentile of the same store and product were flagged, and the original value is always kept in the column `sl_ban_goc`. The answer file with true demand was used only at the end to score the methods, not to fix the data.

## Files

| File | |
|---|---|
| [task1_data_quality.ipynb](task1_data_quality.ipynb) | Notebook, about 2 minutes from top to bottom |
| [outliers_to_check.csv](outliers_to_check.csv) | Values for stores to confirm |
| `data/processed/ban_hang_sach.csv` | Clean data for Task 2–7, created by the notebook and not stored on GitHub |

[← Back to main page](../README.md)
