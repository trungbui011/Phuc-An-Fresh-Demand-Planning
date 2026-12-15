# Task 3 – How much will we sell for Tết 2027?

*Tết 2027 sẽ bán bao nhiêu?*

## Result / Kết quả

The forecast for the 9 weeks around Tết 2027 is about 6.7 million units, which is 37% higher than the same days around Tết 2026, and most of this increase comes from new stores, since store-days go up 23% while demand per store-day goes up 11%. The chosen method was tested by forecasting Tết 2026 with data up to the end of October 2025, and its error on the Tết weeks was 6.7%, compared with about 21% for a simple moving average.

*Dự báo 9 tuần quanh Tết 2027 khoảng 6,7 triệu đơn vị, cao hơn 37% so với cùng kỳ Tết 2026, chủ yếu do có thêm cửa hàng. Phương pháp được chọn có sai số 6,7% khi dự báo thử Tết 2026.*

| Method | Error, all 20 weeks | Error, Tết weeks | Bias, Tết weeks |
|---|---:|---:|---:|
| 1. Moving average | 11.5% | 21.1% | −15.0% |
| 2. Holt (level and trend) | 11.7% | 21.3% | −14.8% |
| 3. Last Tết pattern × current level | 5.4% | 6.7% | −4.4% |
| 4. Regression | 7.8% | 9.4% | −7.4% |

![Back-test](../images/task3_backtest.png)

The low and high scenarios are the base forecast minus and plus 6.7%, which is the error measured in the test on Tết 2026.

![Forecast](../images/task3_forecast_2027.png)

| | Tết 2026 | Tết 2027 | Change |
|---|---:|---:|---:|
| Store-days (new stores in Cần Thơ, Đồng Nai and HCMC) | 3,002 | 3,689 | +23% |
| Demand per store-day | 1,636 | 1,819 | +11% |

A short-term correction (demand sensing) was also tested on the Tết 2026 season. Every day the last 7 days of actual demand are compared with the plan, and the next 7 days are corrected by half of the gap, because using the full gap reacted too strongly when demand started to rise quickly before Tết. With this correction the error of the 7-day forecast went down from 6.5% to 5.3% and the bias went from −4.5% to −1.7%.

![Demand sensing](../images/task3_sensing.png)

## Decision / Đề xuất

The buying team should order from suppliers based on the base scenario and agree with the main suppliers that they can deliver up to the high scenario, about 7% more, in the two peak weeks from 25/01 to 07/02/2027. Because Tết 2027 is on a Saturday, the week of 01/02 has five shopping days before Tết, so it is a peak week and not a holiday week as in 2026. Cần Thơ and Đồng Nai have not had a Tết yet, so they use the pattern of the same product group from other areas, and their sales should be checked every day from mid-January. Demand sensing should run every day from early January to correct the small negative bias of the plan.

## How / Cách làm

Demand was measured per store-day and only for stores open at least 90 days, so that new stores are not counted as demand growth. Days were lined up by the number of days to Tết instead of the calendar date, and the model works by day and then adds up to weeks, because Tết falls on a different weekday each year and a weekly model would copy the wrong shape. Four methods were tested on Tết 2026 with data up to 26/10/2025, and the method with the lowest error on the Tết weeks was used for the 2027 forecast from 28/12/2026 to 28/02/2027, multiplied by the store-days the chain will have, without the closed Tết days.

## Files

| File | |
|---|---|
| [task3_forecast_tet2027.ipynb](task3_forecast_tet2027.ipynb) | Notebook, about 1 minute |
| [du_bao_tet_2027.xlsx](du_bao_tet_2027.xlsx) | Forecast for the buying team with the total, by group, by area and full detail with 3 scenarios |

[← Back to main page](../README.md)
