# COVID-19 Vaccinations — Data Analysis (Python) - Adrian Wachowicz

## Main Goal
Analyze global COVID-19 vaccination trends and compare countries using real-world data.

## Dataset
`country_vaccinations.csv` downloaded from Kaggle

## What I used
Python, Pandas, Matplotlib

## What I did
- Cleaned and prepared time-series vaccination data
- Visualized:
      - Top 10 countries by total vaccinations (latest available date)
      - Vaccination trends over time for selected countries
      - Daily vaccinations in Poland with 7-day moving average

## my own insights 
- Vaccination totals vary greatly between countries due to population size.
- A 7-day moving average helps reveal the real trend in daily vaccinations.
- Comparing countries shows differences in vaccination rollout speed.
### Vaccination trend

![Trend](outputs/figures/trend_total_vaccinations.png)

### Top 10 countries by total vaccinations

![Top10](outputs/figures/top10_total_vaccinations.png)

### Poland daily vaccinations (7-day moving average)

![Poland](outputs/figures/poland_daily_vaccinations_ma7.png)
## How to run
```bash
pip install -r requirements.txt
python src/covid_analysis.py

