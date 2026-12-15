# Task 5 – Does Cần Thơ need its own warehouse?

*Cần Thơ nên mở kho riêng chưa?*

## Result / Kết quả

**Not now. Keep the cross-dock. Under the base assumptions an own warehouse costs more at every size from 6 to 30 stores, and the gap grows with more stores.
The decision does not depend on the number of stores. It depends on two things: how much extra waste the warehouse causes, and how much fresh produce it can buy locally.**
*Chưa nên mở kho riêng. Quyết định không phụ thuộc số cửa hàng, mà phụ thuộc hàng hủy thêm và tỉ lệ mua rau trái tại chỗ.*

Volume today: about **1,710 kg per store per day** (6 stores, Oct–Dec 2026), 99% fresh goods, 84% vegetables and fruit.

| Stores | A. Cross-dock (VND/kg) | B. Own warehouse (VND/kg) | B − A (million VND/day) |
|---:|---:|---:|---:|
| 6 | 3,257 | 3,514 | +2.6 |
| 10 | 2,892 | 3,331 | +7.5 |
| 15 | 2,615 | 3,350 | +18.9 |
| 20 | 2,523 | 3,264 | +25.4 |
| 30 | 2,369 | 3,211 | +43.2 |

![Cần Thơ](../images/task5_cantho.png)

**Why the usual logic ("more stores → own warehouse") does not work here:**
- An own warehouse saves money by **filling trucks better**. But Cần Thơ already sends about 10 tonnes a day, so trucks are already full every night. There is almost nothing to save.
- Goods wait 1–2 more days in a warehouse. With 99% fresh goods worth about 46,000 VND/kg, **2% extra waste costs more than all the trucks saved**.
- The step shape of the lines comes from whole trucks: 9 tonnes needs 2 trucks, so does 16 tonnes.

**What would change the answer** (B − A at 15 stores, million VND/day):

| Scenario | B − A |
|---|---:|
| Base | +18.9 |
| Fuel +25% (like the 2026 Hormuz period) | +17.5 |
| Extra waste 1% instead of 2% | +7.1 |
| Buy 30% of vegetables + fruit from Mekong Delta farms | +9.2 |
| **All three together** | **−6.0** |

## Decision / Đề xuất

- **Keep the cross-dock** for 2027, including the Tết peak.
- Re-open the question **only if** the chain can (1) buy a large share of vegetables and fruit directly from Mekong Delta farms, and (2) keep fresh goods in the warehouse less than 1 day. Test (1) first: it is cheap to try with a few suppliers.
- Fuel price alone does not change the decision.

## How / Cách làm

1. Measure volume, fresh share and value per kg from the Cần Thơ data (Task 1 estimated demand).
2. Price the trucks, rent and staff from public price lists and job ads (sources in the Excel file).
3. Build a cost model with **live formulas**: every assumption is a blue cell. Cost per day and per kg for 6 – 30 stores.
4. Test the three levers a manager can argue about: fuel, extra waste, local buying.

## Files

| File | |
|---|---|
| [task5_cantho_network.ipynb](task5_cantho_network.ipynb) | notebook: volume from data, same model in Python, charts |
| [cantho_kho_rieng.xlsx](cantho_kho_rieng.xlsx) | **cost model with live formulas**: change any blue cell, results and chart update |

[← Back to main page](../README.md)
