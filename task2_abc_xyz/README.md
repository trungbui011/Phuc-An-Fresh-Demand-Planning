# Task 2 – Which products need the closest watch?

*Mã nào cần theo dõi kỹ nhất?*

## Result / Kết quả

The 150 products were grouped by revenue (ABC) and by how stable their daily demand is (XYZ), and the 23 AX products, which sell a lot and are easy to predict, make 43% of revenue in 2026, so they get the highest service level target of 98%. On the other side there are 34 C products with a shelf life of 3 days or less, mostly vegetables, and for these products the main risk is waste rather than stockout, so they should be ordered in small amounts every day.

*150 mã được chia theo doanh thu (ABC) và độ ổn định (XYZ). 23 mã AX tạo 43% doanh thu nên được đặt mức có hàng cao nhất là 98%, còn 34 mã nhóm C có hạn ngắn thì rủi ro chính là hủy hàng nên đặt ít và đặt thường xuyên.*

| Class | Products | Share of products | Share of revenue 2026 |
|---|---:|---:|---:|
| A | 58 | 39% | 80% |
| B | 50 | 33% | 15% |
| C | 42 | 28% | 5% |

![Pareto](../images/task2_pareto.png)

![Matrix](../images/task2_matrix.png)

The split is less extreme than the usual rule that 20% of products make 80% of revenue, because the 150 products in the data are already the best sellers of the chain. There is no CX product, since the products that sell little are also the least stable, which is normal when a product sells only a few units a day. The class can also change by area, as 82 of 150 products have a different class in at least one area, mostly by one step, and 3 products are A in HCMC inner city but only C in Cần Thơ.

## Decision / Đề xuất

| Cell | Service level target | How to manage |
|---|---:|---|
| AX | 98% | Should not run out, so the forecast is reviewed every week |
| AY, BX | 97% | |
| AZ, BY, CX | 95% | AZ products are big but unstable, so promotions and events are checked with Sales before ordering |
| BZ, CY | 92% | |
| CZ | 90% | Small and unstable, so they are ordered in small amounts and often |

These targets are used in Task 4 to calculate safety stock, and the short-life C products should not have a large safety stock. Min–Max should also be set by area and not for the whole chain, especially for Cần Thơ.

## How / Cách làm

Revenue for 2026 was calculated from the estimated demand of Task 1 multiplied by the selling price, so that products which often run out are not pushed down the list. Products were sorted by revenue and cut at 80% and 95% of the running total. Stability was measured by the coefficient of variation of daily demand for each store, without the Tết period because Tết happens every year and can be planned, and the median across stores was used, with X up to 0.5, Y from 0.5 to 0.8 and Z above 0.8.

## Files

| File | |
|---|---|
| [task2_abc_xyz.ipynb](task2_abc_xyz.ipynb) | Notebook |
| [phan_loai_abc_xyz.xlsx](phan_loai_abc_xyz.xlsx) | Excel file for the warehouse team with a guide, the matrix, every product and the class by area |

[← Back to main page](../README.md)
