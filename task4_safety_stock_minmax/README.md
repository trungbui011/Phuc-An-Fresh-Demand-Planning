# Task 4 – How much stock should each store keep?

*Mỗi cửa hàng nên giữ bao nhiêu hàng?*

## Result / Kết quả

The new Min–Max rules reduce lost sales by 35% over the first three months of 2026 and by 57% in the Tết weeks, while average stock goes up by about 10%, and the total of waste and lost sales goes down by 16%. The test is a day-by-day simulation of 48 stores and 3,890 store-product items from 01/01 to 31/03/2026, with the rules set on 01/12/2025 using only the data available at that time.

*Min–Max mới giảm 35% doanh số mất do hết hàng, riêng mùa Tết giảm 57%, trong khi tồn kho tăng khoảng 10%, và tổng hàng hủy cộng mất bán giảm 16%.*

| Policy | Fill rate | Days in stock | Avg stock (M VND) | Waste (M VND) | Lost sales (M VND) |
|---|---:|---:|---:|---:|---:|
| A. Old rule: Min 2 days, Max 3 days of average sales for every product | 95.8% | 93.5% | 3,740 | 31,208 | 15,784 |
| B. New rule: forecast and safety stock by ABC/XYZ | 97.1% | 94.8% | 4,087 | 29,425 | 10,333 |
| C. New rule with demand sensing | 97.2% | 95.0% | 4,126 | 29,237 | 10,210 |

Values are at cost price, using the assumed prices in the data. In the Tết period, from 21 days before to 7 days after Tết, the fill rate goes from 93.2% to 97.1% and lost sales go from 8,985 to 3,864 million VND.

![Policies](../images/task4_policies.png)

![Stock](../images/task4_stock.png)

The old rule uses the average sales of the past weeks and does not know that Tết is coming, so its stock falls before Tết when demand doubles and the shelves are empty in the peak, and then it rises after Tết when demand drops, which creates waste. The new rule builds stock before the peak and cuts it right after Tết. The old rule was set at 2 to 3 days of sales because a first test with 5 days gave a waste rate above 40%, which is not a fair comparison with what a real store would do. Fill rate by ABC class with policy C is 97.9% for A, 96.3% for B and 94.2% for C, which is close to the targets from Task 2.

## Decision / Đề xuất

Stores should replace the "same days for every product" rule with the Min–Max table in [min_max_tet_2027.xlsx](min_max_tet_2027.xlsx), using the normal settings until 29/01/2027, the peak settings from 30/01 to 05/02/2027 and very small orders on Tết days 1–3. Demand sensing adds only a little in this test, about 0.1 point of fill rate, because the plan was already close to actual demand, but it is still useful as protection when the plan is wrong. Waste is still about 10% of sales for fresh goods, mostly right after Tết when demand falls by about 75%, and this is the input for Task 6.

## How / Cách làm

Each evening the store checks its stock, and if stock is below Min it orders up to Max, with delivery at night so the goods are on the shelf the next morning. Min is the safety stock plus the forecast for tomorrow, and Max is Min plus the forecast for one more day. Safety stock is z × σ × the Tết factor, where z comes from the service level target in Task 2 (2.05 for 98% and 1.28 for 90%) and σ is how much daily demand moves around its normal weekday level. For fresh goods Max is limited to (shelf life − 1) days of sales but never below Min. The simulation keeps stock by age, customers buy the oldest goods first (FEFO), goods past their shelf life are thrown away and demand that cannot be served is counted as lost.

## Files

| File | |
|---|---|
| [task4_safety_stock_minmax.ipynb](task4_safety_stock_minmax.ipynb) | Notebook, about 1 minute |
| [min_max_tet_2027.xlsx](min_max_tet_2027.xlsx) | Min–Max for 59 stores and their products (4,850 rows), with normal and peak settings |

[← Back to main page](../README.md)
