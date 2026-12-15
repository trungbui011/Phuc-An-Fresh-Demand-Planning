# Task 4 – How much stock should each store keep?

*Mỗi cửa hàng nên giữ bao nhiêu hàng?*

## Result / Kết quả

**New Min–Max rules cut lost sales by 35% (57% in the Tết weeks) with 10% more stock. Waste + lost sales together: −16%.**
*Min–Max mới giảm 35% doanh số mất do hết hàng (mùa Tết giảm 57%), tồn kho chỉ tăng 10%. Tổng hàng hủy + mất bán giảm 16%.*

Simulation: 48 stores × 3,890 store–product series, every day from 01/01 to 31/03/2026 (Tết 2026 inside). Rules set on 01/12/2025.

| Policy | Fill rate | Days in stock | Avg stock (M VND) | Waste (M VND) | Lost sales (M VND) |
|---|---:|---:|---:|---:|---:|
| A. Old rule: Min 2 / Max 3 days of average sales, every product | 95.8% | 93.5% | 3,740 | 31,208 | 15,784 |
| B. New rule: forecast + safety stock by ABC/XYZ | 97.1% | 94.8% | 4,087 | 29,425 | 10,333 |
| **C. B + demand sensing** | **97.2%** | **95.0%** | 4,126 | **29,237** | **10,210** |

*Values at cost price (assumed prices).*

**Tết period only (21 days before to 7 days after Tết):** fill rate 93.2% → **97.1%**, lost sales 8,985 → **3,864** M VND.

![Policies](../images/task4_policies.png)

![Stock](../images/task4_stock.png)

The old rule does not know Tết is coming: stock **falls** before Tết (shelves empty in the peak), then **jumps** after Tết when sales drop.
The new rule builds stock before the peak and cuts it right after.

Fill rate by ABC class (policy C): A 97.9% · B 96.3% · C 94.2%, in line with the targets from Task 2.

## Decision / Đề xuất

- Replace the "same days for every product" rule with the Min–Max table [min_max_tet_2027.xlsx](min_max_tet_2027.xlsx):
  **normal** settings until 29/01/2027, **peak** settings 30/01 – 05/02/2027, very small orders on Tết days 1–3.
- Run demand sensing daily (Task 3). It adds little when the plan is good (+0.1 point fill rate here), but it protects us when the plan is wrong.
- Waste is still about 10% of sales for fresh goods, mostly right after Tết when demand falls by 75%. This is the input for Task 6 (near-expiry rules).

## How / Cách làm

1. **Ordering rule:** each evening, if stock < Min, order up to Max. Delivery at night, on the shelf next morning.
2. **Min** = safety stock + forecast for tomorrow. **Max** = Min + forecast for one more day.
3. **Safety stock** = z × σ × Tết factor. z from the service level target (Task 2): 98% → 2.05, 90% → 1.28. σ = how much daily demand moves around its normal weekday level.
4. **Shelf-life cap:** for fresh goods, Max ≤ (shelf life − 1) days of sales, never below Min.
5. **Simulation:** stock kept by age. Customers buy oldest first (FEFO). Unsold goods past shelf life are thrown away. Demand we cannot serve is lost.

## Files

| File | |
|---|---|
| [task4_safety_stock_minmax.ipynb](task4_safety_stock_minmax.ipynb) | notebook (about 1 minute) |
| [min_max_tet_2027.xlsx](min_max_tet_2027.xlsx) | Min–Max for 59 stores × their products (4,850 rows), normal and peak settings |

[← Back to main page](../README.md)
