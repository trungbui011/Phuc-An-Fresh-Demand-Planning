# Task 2 – Which products need the closest watch?

*Mã nào cần theo dõi kỹ nhất?*

## Result / Kết quả

**23 products (AX) bring 43% of revenue and are easy to predict: they get the highest service level target.
34 short-life C products carry the highest waste risk.**
*23 mã AX tạo 43% doanh thu và dễ dự báo, được đặt mức có hàng cao nhất. 34 mã nhóm C hạn ngắn có rủi ro hủy cao nhất.*

| | Products | % of products | % of revenue 2026 |
|---|---:|---:|---:|
| A | 58 | 39% | 80% |
| B | 50 | 33% | 15% |
| C | 42 | 28% | 5% |

![Pareto](../images/task2_pareto.png)

![Matrix](../images/task2_matrix.png)

- ABC is less extreme than the usual "20% of products = 80% of revenue", because the 150 products are already the best sellers of the chain.
- No product is CX: small products are also the least stable.
- 82 of 150 products have a different class in at least one area, mostly one step (A↔B or B↔C). 3 products are A in HCMC inner city but only C in Cần Thơ.

## Decision / Đề xuất

| Cell | Service level target | How to manage |
|---|---:|---|
| AX | 98% | Never run out. Forecast carefully, review weekly |
| AY, BX | 97% | |
| AZ, BY, CX | 95% | AZ: big but unstable → check promotions and events with Sales before ordering |
| BZ, CY | 92% | |
| CZ | 90% | Small, unstable → order little and often |

- Use these targets in Task 4 (safety stock).
- For the 34 short-life C products: no big safety stock, small daily orders. Main risk is waste, not stockout.
- Set Min–Max by area, not chain-wide, especially for Cần Thơ.

## How / Cách làm

1. **ABC:** revenue 2026 = estimated demand (Task 1) × price. Sort, add up, cut at 80% and 95%.
2. **XYZ:** coefficient of variation (CV) of daily demand per store, Tết period removed. Median across stores. X ≤ 0.5, Y 0.5–0.8, Z > 0.8.
3. Combine into 9 cells, set a service level target for each.
4. Add shelf life and compare classes by area.

## Files

| File | |
|---|---|
| [task2_abc_xyz.ipynb](task2_abc_xyz.ipynb) | notebook |
| [phan_loai_abc_xyz.xlsx](phan_loai_abc_xyz.xlsx) | Excel for the warehouse team: how to read, matrix, every product, class by area |

[← Back to main page](../README.md)
