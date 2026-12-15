# Task 1 – Can we trust the sales data?

*Dữ liệu bán hàng có tin được không?*

> 🚧 In progress / Đang thực hiện

## Result / Kết quả

_To be updated._

## Decision / Đề xuất

_To be updated._

## How / Cách làm

1. Load data into SQLite, check duplicates, negative values, unusual values, missing days, unknown codes.
2. Flag typing errors: compare each value with the 28-day median of the same product and store.
3. Separate "no row" cases: store not open yet / closed, closed for Tết, or real missing data.
4. Keep one fixed area code, because province names changed after the merger on 01/07/2025.
5. Mark stockout days and estimate the demand that was lost.

## Files

_To be updated._

[← Back to main page](../README.md)
