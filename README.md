# Task 45 - Time Series Demand Forecasting

## Project Description
This project predicts future service demand using historical time-series data. A Moving Average forecasting method is used to estimate the demand for the next month. The project also visualizes demand trends using graphs.

## Objective
- Analyze historical demand data.
- Identify demand trends over time.
- Build a baseline forecasting model.
- Predict future demand.
- Visualize demand using graphs.

## Technologies Used
- Python
- Pandas
- Matplotlib

## Dataset
A sample dataset containing monthly service demand is used.

### Sample Data

| Date | Demand |
|------|--------|
| Jan-2024 | 120 |
| Feb-2024 | 130 |
| Mar-2024 | 125 |
| Apr-2024 | 140 |
| May-2024 | 150 |
| Jun-2024 | 145 |
| Jul-2024 | 160 |
| Aug-2024 | 170 |
| Sep-2024 | 165 |
| Oct-2024 | 180 |
| Nov-2024 | 190 |
| Dec-2024 | 200 |

## Project Workflow
1. Import required libraries.
2. Create the demand dataset.
3. Convert the Date column to datetime format.
4. Calculate the 3-month Moving Average.
5. Predict the next month's demand.
6. Display the forecast result.
7. Plot the demand trend and moving average graph.

## Forecasting Method
This project uses the **Moving Average** technique.

**Formula:**

Forecast = (Last 3 Demand Values) / 3

## Output
- Next Month Forecast = **190.0**
- Demand Trend Graph
- Moving Average Graph

## Folder Structure

```
Task45/
│── task45.py
│── README.md
```

## How to Run

1. Install the required libraries:

```bash
pip install pandas matplotlib
```

2. Run the program:

```bash
python task45.py
```

## Expected Result

- The program prints the predicted demand for the next month.
- A graph displays the historical demand and the moving average trend.

## Future Improvements
- ARIMA Forecasting
- SARIMA Forecasting
- Facebook Prophet
- LSTM Deep Learning Model
- Streamlit Dashboard

## Conclusion
This project demonstrates a simple time-series forecasting system using the Moving Average method. It provides a basic prediction of future demand and helps understand demand trends through data visualization.# task45
