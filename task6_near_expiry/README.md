# Task 6 – What to do with products close to expiry?

*Hàng sắp hết hạn xử lý sao?*

## Result / Kết quả

**A smart rule (move first, then discount only where it pays) cuts waste by 29% and adds 4.7 billion VND gross profit in 3 months.
"Always 30% off" also cuts waste, but loses 3.9 billion VND: it gives discounts on goods that would have sold anyway.**
*Quy tắc thông minh giảm 29% hàng hủy và tăng 4,7 tỷ lợi nhuận gộp. Giảm 30% tràn lan cũng giảm hủy nhưng mất 3,9 tỷ.*

Simulation on top of Task 4 (new Min–Max + sensing), 48 stores, 01/01 – 31/03/2026. Every evening: goods with **one selling day left**.

| Policy | Waste (M VND at cost) | Waste % of goods bought | Gross profit vs do nothing (M VND) |
|---|---:|---:|---:|
| 1. Do nothing | 29,237 | 9.4% | 0 |
| 2. Always 30% off | 23,393 | 7.4% | **−3,932** |
| **3. Smart rule** | **20,790** | **6.8%** | **+4,747** |

First 2 weeks after Tết (when demand falls by 75%): waste 19.3% → **14.8%** of goods bought.

![Near expiry](../images/task6_near_expiry.png)

**Why a discount often does not pay:**
- Customers react to price differently by product group (measured from 2025 discount days): vegetables 0.46, fruit 1.30, seafood 1.40, meat 1.50, ready meals 1.94.
- A discount also goes to customers who would have paid full price. For **vegetables** (89 of 150 products) this loss is bigger than the extra sales, so the best action is to **move**, not to discount.
- Moving works because a nearby store was going to order the same product tonight anyway: it orders less, the chain buys less.

## Decision / Đề xuất

Every evening, for products with one selling day left and more stock than tomorrow's forecast:
1. **Move first**: if another store in the same area orders this product tonight, send the extra stock there (about 1,500 VND/kg).
2. **Then discount by the rule card** ([quy_tac_can_date.xlsx](quy_tac_can_date.xlsx)):

| Product group | Last-day stock = 25% of shelf | 50% | 75% | 100% |
|---|---|---|---|---|
| Vegetables, eggs & dairy, frozen | No discount | No discount | No discount | No discount |
| Fruit, meat, seafood | No discount | No discount | 50% off | 50% off |
| Ready meals | No discount | 50% off | 50% off | 50% off |

3. **Never discount everything** that has stock left: that is the most expensive option.

## How / Cách làm

1. Measure price elasticity by product group from 2025 discount days (demand vs normal demand of the same store, product and weekday).
2. Re-run the Task 4 simulation with stock tracked by age. Each evening find last-day units B and tomorrow's forecast f.
3. Smart rule: move B − f to same-area stores that order tonight (up to their order and forecast), then choose 0 / 20 / 30 / 50% to bring back the most money.
4. Compare gross profit (revenue − goods bought − moving cost + stock at the end). Cost already paid is sunk: it does not change the decision.

## Files

| File | |
|---|---|
| [task6_near_expiry.ipynb](task6_near_expiry.ipynb) | notebook (about 2 minutes) |
| [quy_tac_can_date.xlsx](quy_tac_can_date.xlsx) | rule card for store managers + simulation results |

[← Back to main page](../README.md)
