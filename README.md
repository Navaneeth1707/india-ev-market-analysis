# India Electric Vehicle Market Analysis (2022–2024)

Power BI analysis of India's electric vehicle adoption across states, vehicle categories, and manufacturers — built as a client deliverable during a Data Analyst internship at LLRI.

## Business Problem

India's EV market was expanding rapidly but unevenly across states and vehicle categories. This project analyzes national vehicle registration data to answer: where is EV adoption strongest, which manufacturers are gaining share, and what's driving customer choice — to support state-wise and maker-level planning decisions.

## Dataset

- **57M total vehicle registrations**, of which **2M are electric vehicles**, spanning 2022–2024
- Three source tables: vehicle sales by state, vehicle sales by maker, and a date dimension table for time intelligence

## Dashboard (4 pages)

**Page 1 — Overview**
KPI cards for total vehicles sold, EVs sold, penetration rate (3.61%), and maker-level EV CAGR (93.91%). Includes a sales trend over time, a state-by-state EV sales map, a state-level bar/line combo showing sales vs. penetration rate, and a 2-wheeler vs. 4-wheeler category breakdown.

**Page 2 — Maker & State Penetration**
Top and bottom 3 makers by EV sales (2-wheeler and 4-wheeler toggle), top 5 EV 4-wheeler makers trended by quarter (BYD India, Hyundai, Mahindra & Mahindra, MG Motor, Tata Motors), and top/bottom 5 states by penetration rate. Includes a direct Delhi vs. Karnataka penetration comparison table.

**Page 3 — CAGR & Seasonality**
Top 5 makers and states ranked by CAGR (Chandigarh, Chhattisgarh, Goa, Kerala, and others lead state-level growth), plus seasonal sales peaks by month (Jan–March is the strongest window; April–September is weakest). Includes a cost-comparison note: EV running cost is ~₹1.60/km vs. ₹6.63/km (petrol) for cars, and ~₹1.05/km vs. ₹1.75/km (petrol) for two-wheelers.

**Page 4 — Adoption Drivers**
Narrative page summarizing the three primary drivers of 4-wheeler EV adoption (cost savings, environmental concerns, government incentives via the FAME II scheme), the top 3 states by subsidy support (Delhi, Maharashtra, Tamil Nadu), and the top 5 states by adoption rate, linked to charging infrastructure investment.

## Key Findings

- EV penetration nationally sits at 3.61%, but varies sharply by state — Karnataka and Delhi lead adoption, supported by denser charging infrastructure.
- Maker-level EV CAGR of 93.91% indicates the market is still in a high-growth phase, not yet mature.
- Sales are strongly seasonal, peaking Jan–March and dipping April–September — relevant for inventory and campaign timing.
- Running-cost economics favor EVs substantially over petrol/diesel across both car and two-wheeler categories, reinforcing cost savings as a genuine (not just perceived) adoption driver.

## Tech Stack

- **Power BI** — dashboard, DAX measures (CAGR, penetration rate, time intelligence)
- **Excel** — source data preparation

## Project Structure

```
india-ev-market-analysis/
├── dashboard/
│   ├── ev_market_dashboard.pbix
│   └── screenshots/
│       ├── page1_overview.png
│       ├── page2_maker_state_penetration.png
│       ├── page3_cagr_seasonality.png
│       └── page4_adoption_drivers.png
├── data/
│   └── raw/
│       ├── dim_date.csv
│       ├── electric_vehicle_sales_by_makers.csv
│       └── electric_vehicle_sales_by_state.csv
└── README.md
```

## How to Run

1. Clone the repo
2. Open `dashboard/ev_market_dashboard.pbix` in Power BI Desktop
3. If prompted, point the data source to `data/raw/` on your local machine
