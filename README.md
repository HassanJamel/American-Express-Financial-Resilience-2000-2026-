<p align="center">
  <a href="https://www.kaggle.com/code/hassanjameelahmed/axp-stock-forecasting-trend-analysis-2000-2026" target="_blank">
    <img src="2004.png" alt="AXP" alt="AXP" width="500">
  </a>
</p>
<br>

# Project Name: AXP Predict - Advanced American Express Stock Analytics
## 1. Project Overview & PRD

**Project Name:** AXP Predict
**Version:** 1.0.0
**Status:** Active
**Description:** This project provides a comprehensive historical dataset and analysis framework for the American Express Company (AXP). It aim to empower financial analysts and data scientists with high-fidelity stock market data for trend analysis, volatility modeling, and predictive forecasting.

## 2. Kaggle Dataset Information

### Column Details:

| Column Name | Data Type | Description                                                       |
| :---------- | :-------- | :---------------------------------------------------------------- |
| **Date**    | DateTime  | The date of the trading session (Format: MM/DD/YYYY).             |
| **Close**   | Float     | The final price at which the stock traded during the session.     |
| **High**    | Float     | The highest price reached by the stock during the session.        |
| **Low**     | Float     | The lowest price reached by the stock during the session.         |
| **Open**    | Float     | The price at which the stock first traded when the market opened. |
| **Volume**  | Integer   | The total number of shares traded during the session.             |

## 3. Top 5 Kaggle Tags

1. `Financial Analysis`
2. `Stock Market`
3. `Time Series Forecasting`
4. `Data Visualization`
5. `Econometrics`

## 4. SEO-Optimized Metadata

**Project Name:** American Express (AXP) Historical Stock Data [2000-2026]
**Description:** Comprehensive historical stock price dataset for American Express Company (AXP). Includes daily Open, High, Low, Close, and Volume data from 2000 to 2026. Perfect for algorithmic trading, financial modeling, and AI-driven market prediction.

## 5. Dataset Coverage

The dataset provides daily historical trading data for American Express (AXP) listed on the New York Stock Exchange (NYSE). It covers every trading day from early 2000 through early 2026, ensuring high continuity and minimal missing values for standard trading sessions.

## 6. Temporal and Geospatial Scope

- **Start Date:** 01/03/2000
- **End Date:** 01/30/2026
- **Geospatial Scope:** United States (NYSE - New York Stock Exchange)

## 7. Data Provenance

**Source:** Historical market data extracted from Yahoo Finance API.
**Transformations:**

- Raw data was fetched using Python-based scrapers (yfinance/pandas_datareader).
- Date formats were standardized to MM/DD/YYYY.
- Precision of price columns was maintained to capture micro-fluctuations.
- No synthetic data was added; all records represent actual market sessions.

## 8. Dataset Collection Methodology

The data was collected via the Yahoo Finance API, which aggregates real-time and historical data from the NYSE. The collection script executed a bulk download of historical daily bars, ensuring that split-adjusted and corporate action-reflective prices (though represented as raw Close here) were validated against official exchange records.

## 9. Challenges and Problems

- **Market Volatility:** Sudden price gaps due to macroeconomic events (e.g., 2008 Financial Crisis, 2020 Pandemic) can skew predictive models.
- **Data Gaps:** Non-trading days (weekends/holidays) create irregularities in time-series sequences.
- **Adjustments:** Managing the difference between raw closing prices and adjusted closing prices for long-term ROI calculations.

## 10. Data Source & Link

**Primary Source:** Yahoo Finance
**Link:** [https://finance.yahoo.com/quote/AXP/history](https://finance.yahoo.com/quote/AXP/history)

## 11. Problem Development (Step-by-Step)

1. **Initial Need:** Investors required a way to track the historical performance of credit and financial services leaders post-1990s expansion.
2. **Data Fragmentation:** Early financial data was siloed in paid terminals (Bloomberg/Reuters), making it inaccessible to independent researchers.
3. **The Rise of Public APIs:** The emergence of platforms like Yahoo Finance democratized access to raw CSV exports.
4. **Complexity Increase:** As high-frequency trading grew, the need for clean, daily interval data became critical for backtesting simple strategies.
5. **Modern Requirement:** Today, the challenge has evolved from "finding data" to "processing massive historical volumes" for Deep Learning and Transformer-based market forecasting.
