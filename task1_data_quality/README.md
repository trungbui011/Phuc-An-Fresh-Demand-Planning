# Task 1 – Can we trust the sales data?

*Dữ liệu bán hàng có tin được không?*

## Result / Kết quả

**The data is usable after fixing, but sales hide 17% of real demand because of stockouts.**
*Dữ liệu dùng được sau khi sửa, nhưng số bán thấp hơn nhu cầu thật 17% vì hết hàng.*

| Problem | Rows | Fix |
|---|---:|---|
| Duplicate rows | 3,004 | keep the first row |
| Negative quantity | 1,502 | replace with 29-day median |
| Missing rows – single | 9,026 | add back, fill with 29-day median |
| Missing rows – whole store (PA043, 12–14/08/2025) | 219 | add back, fill with 29-day median |
| Far too big (> 3× normal high level) | 2,184 | keep, flag, send to stores to confirm ([list](outliers_to_check.csv)) |
| Province name changed after 01/07/2025 | all rows | group by fixed area code `khu_vuc` |
| Stockout days (shelf empty some hours) | 46% of rows | estimate real demand (below) |

![Problems found](../images/task1_problems.png)

**Stockouts:** on 46% of days a product was out of stock for some hours (7 of 16 hours on average).
We tested 3 ways to estimate real demand on those days, scored against the answer file:

| Method | Error (WMAPE) | Bias |
|---|---:|---:|
| Sales as demand (no fix) | 35.3% | −35.0% |
| A. Scale by open hours | 34.9% | +34.9% |
| B. Normal days nearby | 37.3% | +2.3% |
| **C. Measured loss per empty hour** | **6.5%** | **−6.0%** |

Method C measures from the data that one empty hour loses about 73% of an hour's sales, then corrects each day.
Across all data, the gap to real demand drops from **−16.6% to −2.9%**.

![Tết 2026](../images/task1_tet2026_demand.png)

## Decision / Đề xuất

- Use `nhu_cau_uoc_tinh` (estimated demand), **not** `sl_ban` (sales), as the input for forecasting in Task 3–4.
  Forecasting from sales would plan about 17% too low, and before Tết the gap is even bigger.
- Send the 2,184 flagged values to store managers to confirm.
- Ask IT to check store PA043: no data for 3 days in a row (12–14/08/2025).

## How / Cách làm

1. Load CSV files into SQLite. Use SQL to count duplicates, negative values, unknown codes, sales outside opening dates, and province names over time.
2. Build the full list of expected rows (each product a store carries × each open day, without Tết days 1–2 for stores that close) and compare with real rows to find missing ones.
3. Flag values above 3× the 95th percentile of the same store–product.
4. Fix: remove duplicates, fill negative and missing values with the 29-day median. Keep the original value in `sl_ban_goc`.
5. Estimate demand on stockout days with 3 methods. Score with the answer file, which is used only for scoring.

## Files

| File | |
|---|---|
| [task1_data_quality.ipynb](task1_data_quality.ipynb) | notebook, run top to bottom (about 2 minutes) |
| [outliers_to_check.csv](outliers_to_check.csv) | values to confirm with stores |
| `data/processed/ban_hang_sach.csv` | clean data for Task 2–7 (created by the notebook, not on GitHub) |

[← Back to main page](../README.md)
