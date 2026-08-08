# Stock Portfolio Backtesting Dashboard

## Project Overview

This project analyzes the historical performance and risk of a stock portfolio using Python and Power BI.

The project simulates an equal-weight investment portfolio containing AAPL, MSFT, and NVDA using historical market data from 2021 to 2025.

The objective is to evaluate portfolio performance, measure risk, compare individual stocks, and communicate the results through an interactive Power BI dashboard.

---

## Business Problem

Investors need to understand historical portfolio performance and risk before evaluating an investment strategy.

This project answers the following questions:

- How did the portfolio value change over time?
- What was the portfolio's total historical return?
- Which stock generated the highest historical return?
- Which stock experienced the highest volatility?
- What was the portfolio's maximum drawdown?
- How did individual stock performance compare with the overall portfolio?

---

## Stocks Analyzed

- Apple (AAPL)
- Microsoft (MSFT)
- NVIDIA (NVDA)

---

## Tools & Technologies

- Python
- Pandas
- NumPy
- yFinance
- Google Colab / Jupyter Notebook
- Power BI
- DAX
- GitHub

---

## Methodology

1. Collected historical stock price data using yFinance.
2. Checked the dataset for missing values and data quality.
3. Calculated daily stock returns.
4. Created an equal-weight portfolio using AAPL, MSFT, and NVDA.
5. Simulated an initial investment of ₹100,000.
6. Calculated portfolio value over time.
7. Calculated total portfolio return.
8. Calculated annualized volatility.
9. Calculated maximum drawdown.
10. Compared the historical performance of individual stocks.
11. Created an interactive Power BI dashboard.
12. Derived business insights from portfolio and stock-level performance.

---

## Key Metrics

- Initial Investment
- Final Portfolio Value
- Total Return
- Annualized Volatility
- Maximum Drawdown

---

## Key Business Insights

- NVDA delivered the highest historical return among the selected stocks during the backtesting period.
- NVDA also exhibited the highest volatility, indicating that higher historical returns were accompanied by greater price fluctuations.
- The equal-weight portfolio provides exposure across multiple stocks rather than depending entirely on a single stock.
- Maximum drawdown highlights the potential downside experienced by the portfolio during the backtesting period.

---

## Power BI Dashboard

### Portfolio Overview

The dashboard includes:

- Initial Investment
- Final Portfolio Value
- Total Return
- Annualized Volatility
- Maximum Drawdown
- Portfolio Value Over Time

### Stock Analysis

The dashboard includes:

- Stock Performance Comparison
- Stock Return Comparison
- Key Business Insights

---

## Project Structure

```text
Stock-Portfolio-Backtesting/
│
├── Data/
│   ├── portfolio_analysis.csv
│   ├── portfolio_summary.csv
│   ├── stock_performance.csv
│   ├── stock_prices.csv
│   └── stock_returns.csv
│
├── Notebook/
│
├── Power BI/
│   └── Stock_Portfolio_Backtesting.pbix
│
├── Scripts/
│
├── SQL/
│
└── README.md