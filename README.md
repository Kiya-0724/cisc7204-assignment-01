# Monthly Visitor Arrivals and Hotel Room Occupancy in Macao, 2024–2025

Data Science project for CISC7204 — exploring the association between monthly
visitor arrivals and the average hotel room occupancy rate in Macao.

## Research Question

Is there a statistically significant positive association between monthly
visitor arrivals and the average hotel room occupancy rate in Macao from
January 2024 to December 2025? Do months with more arrivals tend to have
higher hotel occupancy?

## Dataset Source and Usage Permissions

The two source spreadsheets are open official public statistics published by
the Statistics and Census Service (DSEC), Government of the Macao SAR. They are
used here for academic study and non-commercial analysis only.

- Visitor arrivals: [DSEC visitor arrivals database](shturl.cc/9REv8eiScHz1bWzy3g6fM5Oqhq0daOcXq9ta0KWJR2FtoiqBqNffCEkFskWpT4iTUi

- Hotel occupancy: [DSEC statistics portal](https://www.dsec.gov.mo/statistic.aspx?lang=en-us)

Files included in this repository:

- `visitor-arrivals.xlsx` — monthly total visitor arrivals (number of persons)
- `hotel-occupancy.xlsx` — monthly average hotel room occupancy rate (%)
- `monthly_data_2024_2025.csv` — merged 24-month table produced by the notebook

Time filter: January 2024 – December 2025 (24 monthly observations).

## Methods and Tools

**Tools:** Python, Pandas, NumPy, Matplotlib, SciPy, openpyxl, xlrd.

1. Load the two `.xlsx` spreadsheets and parse the month labels.
2. Filter both series to January 2024 – December 2025 and merge by month.
3. Check missing values, duplicates, valid occupancy range (0–100%) and
   positive visitor counts.
4. Compute descriptive statistics, Pearson correlation coefficient and
   two-sided p-value, plus an optional fitted regression line.
5. Produce a time-series dual-axis line chart and a scatter plot with the
   fitted regression line.
6. Export the two figures to the `images/` directory.

## Key Findings

After merging, 24 complete monthly records are obtained with no missing months.
Monthly visitor arrivals range from 2,528,011 to 4,219,034 persons, and hotel
occupancy ranges from 82.8% to 93.1%. Both variables peak in August 2025.

- **Pearson r = 0.823**, n = 24, p = 7.86 × 10⁻⁷ (p < 0.001), R² = 0.678.
- There is a strong, statistically significant positive association: months
  with higher visitor arrivals generally correspond to higher occupancy.
- 17 of 23 month-to-month changes move in the same direction; the two measures
  do not move together in every single month.

### Visualizations

![Monthly trends of visitor arrivals and hotel occupancy](images/monthly_trends.png)

![Scatter plot of arrivals versus occupancy with fitted line](images/arrivals_vs_occupancy.png)

## Limitation

This analysis shows **correlation, not causation**. It does not control for
seasonality, hotel room supply, special local events, or the proportion of
same-day visitors. Monthly time-series observations may also be autocorrelated,
and the p-value assumes independent observations. The in-sample R² describes
the fit within these 24 observations; it is not an out-of-sample prediction
score and does not mean visitors caused 67.8% of occupancy.

## Repository Structure

cisc7204-assignment-01/
├── README.md
├── requirements.txt
├── Macao_reviewed.ipynb          # analysis notebook
├── visitor-arrivals.xlsx
├── hotel-occupancy.xlsx
├── monthly_data_2024_2025.csv     # merged table written by the notebook
└── images/
├── monthly_trends.png
└── arrivals_vs_occupancy.png

## How to Run the Analysis

From this folder:

```bash
# 1. Clone the repository
git clone https://github.com/Kiya-0724/cisc7204-assignment-01.git
cd cisc7204-assignment-01

# 2. (Optional) create a virtual environment
python -m venv .venv
# Windows:  .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook and run Kernel → Restart & Run All
jupyter notebook Macao_reviewed.ipynb
