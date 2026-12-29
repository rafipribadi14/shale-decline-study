# Pennsylvania Shale Gas Decline Study

**Question:** How much production history does a decline curve need to predict a shale gas well's rate in year 5?

**Answer:** With 12 months of history, the median forecast error was -3%, but only 49% of wells were within 20% of the actual rate. With 36 months, 67% were. Early forecasts were close to unbiased across the group but unreliable for a single well.

## Data
Monthly production reported by Seneca Resources to the Pennsylvania DEP, January 2015 to October 2026, downloaded December 28, 2026 from the [Oil and Gas Well Production report](https://greenport.pa.gov/ReportExtracts/OG/OilGasWellProdReport).

## Method
1. Loaded the report into SQLite and kept monthly records for horizontal shale wells.
2. Selected 247 wells that first produced in 2016-2020, within 30 months of the start of drilling.
3. Calculated gas rate per producing day and dropped months with fewer than 25 producing days.
4. Fitted an Arps hyperbolic curve to the log of rate for each well, with b capped at 2.
5. For 228 wells with enough history, fitted the first 12, 24 and 36 months and compared the forecasts with actual rates in months 48-59 after peak.

## Results
| History | Median error | 10th to 90th percentile | Within 20% |
|---|---|---|---|
| 12 months | -3% | -45% to +37% | 49% |
| 24 months | +4% | -40% to +30% | 54% |
| 36 months | +4% | -24% to +27% | 67% |

![Example well](figures/fig1_example_well.png)

*For well 081-21648, a 24-month fit overestimates the year-5 rate by about 40%.*

![All wells](figures/fig2_all_wells.png)

*The median well falls to roughly 45% of its peak rate within about a year.*

![Decline exponent](figures/fig3_b_histogram.png)

*The decline exponent b varies widely (median 1.16), and 35 of 247 wells reach the cap of 2.*

![Forecast error](figures/fig4_forecast_error.png)

*More history mainly narrows the spread of errors. Whiskers show the 10th and 90th percentiles.*

## Limits
- The data has no lateral length, pressure, choke or completion information, so this is decline analysis, not rate-transient analysis.
- The formation is not recorded, so these are Pennsylvania shale gas wells, not necessarily Marcellus wells.
- Wells that appeared to be bought from other operators were excluded.
- Shut-in months were left out of the fits but not modeled.
- Results depend on the cap of b = 2, which many early fits reached.
- Fits with more history also forecast over a shorter gap, so the two effects are not separated.

## How to run
Install Anaconda, export the Seneca Resources report to `data/raw/seneca_production.csv`, create a `data/clean` folder, then run the notebooks in order from 01 to 05.
