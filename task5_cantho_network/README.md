# Task 5 – Does Cần Thơ need its own warehouse?

*Cần Thơ nên mở kho riêng chưa?*

## Result / Kết quả

The cross-dock should be kept for now, because under the base assumptions an own warehouse in Cần Thơ costs more at every size from 6 to 30 stores and the gap gets larger as the number of stores grows. The decision depends less on the number of stores and more on two things, which are how much extra waste the warehouse creates and how much fresh produce it can buy directly in the Mekong Delta.

*Nên giữ điểm trung chuyển, vì với các giả định cơ sở thì kho riêng đắt hơn ở mọi quy mô từ 6 đến 30 cửa hàng. Quyết định phụ thuộc vào mức hủy thêm và tỉ lệ rau trái mua được tại chỗ nhiều hơn là số cửa hàng.*

The Cần Thơ stores currently need about 1,710 kg per store per day (October to December 2026), of which 99% are fresh goods and 84% are vegetables and fruit.

| Stores | A. Cross-dock (VND/kg) | B. Own warehouse (VND/kg) | B − A (million VND/day) |
|---:|---:|---:|---:|
| 6 | 3,257 | 3,514 | +2.6 |
| 10 | 2,892 | 3,331 | +7.5 |
| 15 | 2,615 | 3,350 | +18.9 |
| 20 | 2,523 | 3,264 | +25.4 |
| 30 | 2,369 | 3,211 | +43.2 |

![Cần Thơ](../images/task5_cantho.png)

An own warehouse usually saves money by filling trucks better, but Cần Thơ already receives about 10 tonnes a day, so the trucks are already full every night and there is little to save. At the same time goods wait one or two more days in the warehouse, and with 99% fresh goods worth about 46,000 VND/kg, an extra waste of 2% costs more than the transport that is saved. The step shape of the lines comes from counting whole trucks, since 9 tonnes and 16 tonnes both need two trucks.

| Scenario at 15 stores | B − A (million VND/day) |
|---|---:|
| Base | +18.9 |
| Fuel +25%, as in the 2026 Hormuz period | +17.5 |
| Extra waste 1% instead of 2% | +7.1 |
| 30% of vegetables and fruit bought from Mekong Delta farms | +9.2 |
| All three together | −6.0 |

## Decision / Đề xuất

The chain should keep the cross-dock for 2027, including the Tết peak, and look at an own warehouse again only when it can buy a large share of vegetables and fruit directly from Mekong Delta farms and keep fresh goods in the warehouse for less than one day. The first point can be tested at low cost with a few local suppliers, while fuel price alone does not change the decision.

## How / Cách làm

Volume, fresh share and value per kg were measured from the Cần Thơ data using the estimated demand of Task 1. Truck prices, rent and salaries were taken from public price lists and job ads, and the sources are written next to each number in the Excel file. The cost model uses live formulas with every assumption in a blue cell, so a manager can change a number and see the new result for 6 to 30 stores, and three levers were tested: fuel price, extra waste and local buying.

## Files

| File | |
|---|---|
| [task5_cantho_network.ipynb](task5_cantho_network.ipynb) | Notebook with the volume from the data, the same model in Python and the charts |
| [cantho_kho_rieng.xlsx](cantho_kho_rieng.xlsx) | Cost model with live formulas, where changing a blue cell updates the results and the chart |

[← Back to main page](../README.md)
