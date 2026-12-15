# Task 3 – How much will we sell for Tết 2027?

*Tết 2027 sẽ bán bao nhiêu?*

## Result / Kết quả

**Forecast for 9 weeks around Tết 2027: 6.7 million units, +37% vs the same days around Tết 2026.
Tested on Tết 2026, the chosen method was off by 6.7% on Tết weeks.**
*Dự báo 9 tuần quanh Tết 2027: 6,7 triệu đơn vị, tăng 37% so với cùng kỳ Tết 2026. Thử trên Tết 2026, sai số 6,7%.*

**Back-test:** forecast made at the end of October 2025, compared with what really happened around Tết 2026.

| Method | Error, all 20 weeks | Error, Tết weeks | Bias, Tết weeks |
|---|---:|---:|---:|
| 1. Moving average | 11.5% | 21.1% | −15.0% |
| 2. Holt (level + trend) | 11.7% | 21.3% | −14.8% |
| **3. Last Tết pattern × current level** | **5.4%** | **6.7%** | **−4.4%** |
| 4. Regression | 7.8% | 9.4% | −7.4% |

![Back-test](../images/task3_backtest.png)

**Forecast Tết 2027** (low / high = base ± 6.7%):

![Forecast](../images/task3_forecast_2027.png)

**Short-term correction (demand sensing):** every day, compare the last 7 days with the plan and correct the next 7 days by half the gap.
Tested on the Tết 2026 season (5/1 – 8/3/2026), forecast of the next 7 days:

| | Error | Bias |
|---|---:|---:|
| Plan only (made end of Oct) | 6.5% | −4.5% |
| **Plan + demand sensing** | **5.3%** | **−1.7%** |
| Last 3 weeks before Tết: plan → sensing | 7.6% → 6.3% | −4.8% → −2.3% |

![Demand sensing](../images/task3_sensing.png)

Where the +37% comes from:

| | Tết 2026 | Tết 2027 | Change |
|---|---:|---:|---:|
| Store-days (more stores: Cần Thơ, Đồng Nai, 4 new in HCMC) | 3,002 | 3,689 | +23% |
| Demand per store-day | 1,636 | 1,819 | +11% |

## Decision / Đề xuất

- Order from suppliers based on the **base** scenario. Agree with key suppliers that they can deliver up to the **high** scenario (+7%) in the 2 peak weeks (25/01 – 07/02/2027).
- Tết 2027 falls on a **Saturday**, so the week of 01/02 has 5 shopping days before Tết. That week is a peak week, not a holiday week like in 2026.
- Cần Thơ and Đồng Nai have never had a Tết: they use the pattern of the same product group from other areas. Check their sales every day from mid-January and adjust quickly.
- The chosen method was slightly low on Tết 2026 (−4.4%). Demand sensing removes most of this: run it every day from early January 2027 and use it for store orders (Task 4).

## How / Cách làm

1. Daily demand **per store-day**, only stores open at least 90 days (like-for-like), so new stores do not look like demand growth.
2. Line up days by **days to Tết**, not by calendar date. Model by day, then add up to weeks, because Tết falls on a different weekday each year.
3. Back-test 4 methods on Tết 2026 (train to 26/10/2025), choose the lowest error on Tết weeks.
4. Forecast 28/12/2026 – 28/02/2027 by area × product group, multiply by the store-days we will have (closed Tết days removed).
5. Demand sensing: each day, correct the next 7 days by half the gap between actual and plan in the last 7 days. Back-tested on the Tết 2026 season.

## Files

| File | |
|---|---|
| [task3_forecast_tet2027.ipynb](task3_forecast_tet2027.ipynb) | notebook (about 1 minute) |
| [du_bao_tet_2027.xlsx](du_bao_tet_2027.xlsx) | forecast for the buying team: total, by group, by area, full detail with 3 scenarios |

[← Back to main page](../README.md)
