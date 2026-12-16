# Daily Bike Demand Forecasting

Daily bike rental counts support decisions about how much capacity an operator needs to plan for. This project compares a recurrent model with statistical and persistence baselines under a chronological holdout.

## Data and Evaluation

The analysis uses historical daily rental totals in date order. The notebook uses a chronological 80/20 split and evaluates rolling one-day-ahead forecasts. The recurrent model consumes the preceding 14 observed days. SARIMA updates its state with the latest actuals as the holdout advances.

## Method

The notebook studies autocorrelation and weekly structure, fits a recurrent neural network, and reports SARIMA and naïve persistence alongside it. The comparison measures mean absolute error in daily rentals.

## Historical Results

| Model | Historical test MAE, rentals per day |
| --- | ---: |
| RNN, 14-day window | 841.53 |
| SARIMA | 843.61 |
| Naïve persistence | 878.39 |

## Interpretation

The RNN and SARIMA finished close together in this holdout. The practical choice depends on the stability of the gap, the information available at forecast time, and the cost of maintaining each model.

## Selected Visualization

The plots compare the original training series with one-day and seven-day differencing. They illustrate why the treatment of recurring weekly structure matters before fitting SARIMA.

![Historical autocorrelation diagnostics for daily and weekly differencing](assets/demand-autocorrelation.png)

## Repository Structure

- [RNN, SARIMA, and persistence on a chronological split](notebooks/bike-demand-baselines.ipynb)

## Reproducibility and Data Availability

Python dependencies were identified from the archived code and documented in [requirements.txt](requirements.txt). Historical package versions and runtime compatibility were not verified.

Input datasets are excluded. The experiments were not rerun during preparation. Reproduction would require access to the original inputs and environment.

## References and Attribution

Work by the academic project team. The archived daily file matches the schema and calendar coverage of [Hadi Fanaee-T’s UCI Bike Sharing dataset](https://doi.org/10.24432/C5W894), listed under CC BY 4.0. The original classroom distribution channel is unconfirmed.
