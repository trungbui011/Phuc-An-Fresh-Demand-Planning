# Data / Dữ liệu

**Simulated sales data** for a fresh grocery chain ("Phuc An Fresh", not a real company) in HCMC and nearby provinces, from 01/01/2025 to 31/12/2026.
Based on [FreshRetailNet-50K](https://huggingface.co/datasets/Dingdong-Inc/FreshRetailNet-50K) (see that page for its license), adjusted to the Vietnam market: lunar calendar and Tết, weather, and market events in 2025–2026.

*Dữ liệu mô phỏng của chuỗi hàng tươi giả định "Phúc An Fresh", dựa trên FreshRetailNet-50K, điều chỉnh theo thị trường Việt Nam.*

## Get the data / Tải dữ liệu

The full data is too big for GitHub. Download the zip in **Releases**, unzip into `data/raw/`.
Small samples to look at quickly are in [`sample/`](sample/).

## Files / Các file

| File | What it is | Rows |
|---|---|---|
| `ban_hang_ngay.csv` | Daily sales by store × product | ~3,000,000 |
| `dim_cua_hang.csv` | Stores: area, province, open / close date | 60 |
| `dim_san_pham.csv` | Products: group, unit, shelf life, cost, price | 150 |
| `lich_va_thoi_tiet.csv` | Calendar (solar + lunar, days to Tết, holidays) and weather by area | 730 |
| `su_kien.csv` | Market events and their dates | 9 |
| `chi_so_chi_phi_thang.csv` | Monthly cost index (prices, transport, cold-storage power) | 24 |
| `dap_an_nhu_cau_that.csv` | Demand before stockouts. Used **only** to score results at the end | ~3,000,000 |

**`ban_hang_ngay.csv` columns**

| Column | Meaning |
|---|---|
| `ngay` | date |
| `ma_cua_hang` | store code (PA001…) |
| `ma_hang` | product code (SP0001…) |
| `sl_ban` | quantity sold (kg for fresh food, units for packed goods) |
| `ty_le_gia` | selling price ÷ list price (1.0 = no discount) |
| `khuyen_mai_chuoi` | 1 = chain-wide promotion |
| `so_gio_het_hang` | hours out of stock that day (06:00–22:00) |
| `tinh` | province as recorded on that day |

## Key assumptions / Giả định chính

**Store network / Mạng lưới cửa hàng**

| Area | Stores | Note |
|---|---|---|
| HCMC inner city | 36 + 4 opened in 2026 | 1 store closed 30/09/2026 |
| Former Bình Dương | 6 | province name changed after merger 01/07/2025 |
| Former Long An | 6 | DC at Bến Lức; province name changed 01/07/2025 |
| Đồng Nai | 2 | opened 04/2026 and 09/2026 |
| Cần Thơ | 6 | opened 07–09/2026, served by cross-dock |

**Product groups / Nhóm hàng** (names and shelf life are assumed)

| Group | Shelf life (days) | Products |
|---|---|---|
| Rau củ – Vegetables | 3 | 89 |
| Trái cây – Fruit | 7 | 29 |
| Thịt tươi – Fresh meat | 3 | 15 |
| Thủy hải sản – Seafood | 2 | 8 |
| Trứng & sữa – Eggs & dairy | 14 | 5 |
| Đông lạnh – Frozen | 180 | 3 |
| Món ăn chế biến sẵn – Ready meals | 2 | 1 |

**Tết / Tết Nguyên đán**: sales rise from about 30 days before Tết, peak at about 2× normal 1–2 days before, then drop sharply on days 1–3. 30% of stores close on days 1–2.
Tết dates: 29/01/2025, 17/02/2026, forecast target 06/02/2027.

**Market events 2025–2026 / Sự kiện thị trường**

| Event | Dates | Effect |
|---|---|---|
| US reciprocal tariffs | 04–08/2025 | lower demand in former Bình Dương |
| African swine fever | 06–09/2025 | less pork, more poultry & seafood |
| Pork shortage before Tết | 11/2025 – 02/2026 | more pork stockouts |
| Central Vietnam floods | 10–11/2025 | more vegetable stockouts |
| Competitor opens nearby | from 09/2025 | 2 stores lose sales |
| Household business tax change | 2026 | small, slow rise in modern-trade sales |
| Saltwater intrusion (Mekong) | 03–04/2026 | more vegetable stockouts |
| Strait of Hormuz disruption | 03–10/2026 | slightly lower demand, transport cost +25% |
| Unusual heatwave | 07/2026 | hotter, less rain, more vegetable stockouts |

Cost and selling prices in `dim_san_pham.csv` are assumed for calculation only.
