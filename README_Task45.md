# Task 45 - Time Series Demand Forecasting

## Project Description

This project predicts future service demand using historical time-series
data. A Moving Average forecasting method is used to estimate the demand
for the next month.

## Objective

-   Analyze historical demand data.
-   Identify demand trends.
-   Build a baseline forecasting model.
-   Predict future demand.
-   Visualize demand using graphs.

## Technologies Used

-   Python
-   Pandas
-   Matplotlib

## Dataset

  Date       Demand
  ---------- --------
  Jan-2024   120
  Feb-2024   130
  Mar-2024   125
  Apr-2024   140
  May-2024   150
  Jun-2024   145
  Jul-2024   160
  Aug-2024   170
  Sep-2024   165
  Oct-2024   180
  Nov-2024   190
  Dec-2024   200

## Workflow

1.  Import libraries.
2.  Create the dataset.
3.  Convert dates.
4.  Calculate the 3-month moving average.
5.  Forecast next month's demand.
6.  Display the graph.

## Output

-   Next Month Forecast: **190.0**
-   Demand Trend Graph
-   Moving Average Graph

## How to Run

Install dependencies:

``` bash
pip install pandas matplotlib
```

Run:

``` bash
python task45.py
```

## Conclusion

This project demonstrates a simple time-series forecasting system using
the Moving Average method.
