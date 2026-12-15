# Task 6 – What to do with products close to expiry?

*Hàng sắp hết hạn xử lý sao?*

## Result / Kết quả

A rule that first moves extra stock to nearby stores and then gives a discount only where it pays reduces waste by 29% and adds about 4.7 billion VND of gross profit over three months. A flat 30% discount on all goods with stock left also reduces waste, but it loses about 3.9 billion VND, because the discount also goes to customers who would have paid the full price.

*Quy tắc chuyển hàng trước rồi mới giảm giá ở chỗ có lợi giúp giảm 29% hàng hủy và tăng khoảng 4,7 tỷ lợi nhuận gộp trong 3 tháng. Giảm 30% cho tất cả cũng giảm hủy nhưng mất khoảng 3,9 tỷ, vì khách đằng nào cũng mua giá gốc cũng được giảm.*

The test uses the same simulation as Task 4 with the new Min–Max and demand sensing, for 48 stores from 01/01 to 31/03/2026, and every evening it looks at goods that have only one selling day left.

| Policy | Waste (M VND at cost) | Waste % of goods bought | Gross profit vs do nothing (M VND) |
|---|---:|---:|---:|
| 1. Do nothing | 29,237 | 9.4% | 0 |
| 2. Always 30% off | 23,393 | 7.4% | −3,932 |
| 3. Move first, then the best discount | 20,790 | 6.8% | +4,747 |

In the first two weeks after Tết, when demand falls by about 75%, waste goes from 19.3% to 14.8% of goods bought.

![Near expiry](../images/task6_near_expiry.png)

Customers react to price differently by product group, and the price elasticity measured from 2025 discount days is 0.46 for vegetables, 1.30 for fruit, 1.40 for seafood, 1.50 for meat and 1.94 for ready meals. For vegetables, which are 89 of the 150 products, the money given away to normal customers is larger than the extra sales, so the better action is to move the goods to another store. Moving works because a nearby store was going to order the same product that evening anyway, so it orders less and the chain buys less.

## Decision / Đề xuất

Every evening, for products with one selling day left and more stock than tomorrow's forecast, the store should first move the extra stock to another store in the same area that orders this product that evening, at about 1,500 VND/kg, and then use the rule card in [quy_tac_can_date.xlsx](quy_tac_can_date.xlsx) for what is left. A discount on everything with stock left is the most expensive option and should not be used.

| Product group | Last-day stock is 25% of the shelf | 50% | 75% | 100% |
|---|---|---|---|---|
| Vegetables, eggs and dairy, frozen | No discount | No discount | No discount | No discount |
| Fruit, meat, seafood | No discount | No discount | 50% off | 50% off |
| Ready meals | No discount | 50% off | 50% off | 50% off |

## How / Cách làm

Price elasticity was measured for each product group from the 2025 discount days, by comparing demand with the normal demand of the same store, product and weekday. The Task 4 simulation was run again with stock tracked by age, and each evening the units with one selling day left were compared with tomorrow's forecast. The smart rule moves the extra units to same-area stores that order that evening, up to their order and their forecast, and then chooses 0, 20, 30 or 50% off to bring back the most money. Policies were compared by gross profit, which is revenue minus goods bought minus moving cost plus stock at the end, and the cost already paid for the goods is treated as sunk cost.

## Files

| File | |
|---|---|
| [task6_near_expiry.ipynb](task6_near_expiry.ipynb) | Notebook, about 2 minutes |
| [quy_tac_can_date.xlsx](quy_tac_can_date.xlsx) | Rule card for store managers and the simulation results |

[← Back to main page](../README.md)
