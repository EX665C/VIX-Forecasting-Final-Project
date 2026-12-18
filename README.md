# Forecasting the VIX five trading days ahead

Charlie Chen, Harry Chen, and Sacha Bidermann  
NYU Data Bootcamp · Section 001 · Final Group Project

[Read the final report](notebooks/03_Final_Report.ipynb) · [View the presentation](presentation.pdf)

## Can past VIX closes beat a no-change forecast?

If the VIX closes at 20 today, the easiest forecast is 20 five trading sessions later. For a team look through portfolio risk every week, does the recent history of the VIX help predict a change in volatility? We tested the no change rule against 6 alternatives on 999 forecasts with 5th day targets in 2022–2025.

The attention model brings down mean absolute error by 6.02% same as the no-change forecast. An autoregression came close. The 7 methods missed the spike on April 8, 2025, when the VIX closed at 52.33, and every forecast was below 22.

| Forecast method | Day-five MAE | Day-five RMSE |
|---|---:|---:|
| Attention | 2.111 | 3.423 |
| AR(1) | 2.152 | 3.429 |
| Persistence | 2.247 | 3.559 |

Both are in VIX points. Lower means smaller errors. We used not rounded values to calculate the percent improved. The [full comparison](notebooks/03_Final_Report.ipynb) covers our seven methods and explains why a lead of 0.041 points over AR(1) needs more tests.

## When did longer history help?

We grouped forecasts by the VIX close the day we made them. The table gives the avg. absolute error 5 sessions later, in VIX points.

| Starting VIX | Forecasts | Persistence | AR(1) | Attention |
|---|---:|---:|---:|---:|
| Below 15 | 252 | 1.153 | 1.132 | 1.118 |
| 15 to below 25 | 589 | 2.339 | 2.302 | 2.266 |
| 25 or higher | 158 | 3.646 | 3.221 | 3.119 |

When VIX started at 25 or more, attention brought MAE down by 0.527 points compared to persistence. These forecasts took for 15.8% of the sample and 61.6% of the reduction in absolute error. We made 131 of the 158 forecasts in 2022.

The 5 day correlation in our training data was 0.934, which explains why AR(1) was close using the latest info. Fine-tuning made Chronos better, but in the two lower groups, both versions did worse than just repeating the last value (persistence). The [modeling notebook](notebooks/02_Modeling.ipynb) shows our 7 methods by starting level.

## Project files

| File | What it contains |
|---|---|
| [data/dataset.csv](data/dataset.csv) | 5,563 daily Cboe observations from 2004–2025, before matching dates to the trading calendar |
| [notebooks/01_EDA.ipynb](notebooks/01_EDA.ipynb) | Data checks, trading dates, VIX history, correlations and five-day moves |
| [notebooks/02_Modeling.ipynb](notebooks/02_Modeling.ipynb) | Seven forecasting methods, attention bar chart, test scores and biggest miss |
| [notebooks/03_Final_Report.ipynb](notebooks/03_Final_Report.ipynb) | Research question, methods, results, limitations and next steps |
| [src/functions.py](src/functions.py) | Shared helpers for loading data, aligning sessions, splitting periods and displaying figures |
| [presentation.pdf](presentation.pdf) | Eight slides for the question, the model comparison and the largest miss |

## Read/run notebooks

The notebooks has saved tables/figures. Open the report to read the findings without training a model.

Google Colab · [01 EDA](https://colab.research.google.com/github/EX665C/VIX-Forecasting/blob/main/notebooks/01_EDA.ipynb) · [02 Modeling](https://colab.research.google.com/github/EX665C/VIX-Forecasting/blob/main/notebooks/02_Modeling.ipynb) · [03 Final report](https://colab.research.google.com/github/EX665C/VIX-Forecasting/blob/main/notebooks/03_Final_Report.ipynb)

We used the same 5,535 trading sessions in both notebooks. Training ends in 2018, validation is in 2019–2021 and testing is in 2022–2025. The modeling notebook downloads the public Chronos checkpoint at first. Another device or software version can have other results.

Rerunning the analysis adds charts to `artifacts/figures/`. The final report reads the plots from the two analysis notebooks. Save those notebooks after running them to update the local report.

## Sources

We used [Cboe VIX history](https://www.cboe.com/tradable-products/vix/vix-historical-data), the [XNYS trading calendar](https://github.com/gerrymanoim/exchange_calendars) and [Amazon Chronos-T5 Tiny](https://huggingface.co/amazon/chronos-t5-tiny).
