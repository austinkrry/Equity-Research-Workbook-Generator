# Equity Research Workbook Generator

Generates comprehensive Excel-based equity research reports using Python, Yahoo Finance data, financial metrics, technical indicators, and automated workbook generation.

## Overview

The Equity Research Workbook Generator is a Python application that automates the creation of comprehensive Excel-based equity research reports for publicly traded companies. Using market and financial data from Yahoo Finance, the application compiles company information, financial statements, technical indicators, valuation metrics, institutional ownership, analyst recommendations, and historical price data into a professionally formatted Excel workbook.

This project was developed to streamline the equity research process by reducing the manual effort required to gather data from multiple sources and organize it into a consistent report format.

---

## Features

* Generates a multi-sheet Excel equity research workbook
* Retrieves company profile and market data using Yahoo Finance
* Calculates technical indicators including:

  * Relative Strength Index (RSI)
  * Moving Average Convergence Divergence (MACD)
  * Stochastic Oscillator
* Calculates Weighted Average Cost of Capital (WACC)
* Includes analyst recommendations and price targets
* Imports financial statements, balance sheets, and cash flow statements
* Summarizes key valuation and financial metrics
* Displays institutional ownership information
* Optionally imports historical price and volume data
* Automatically generates price charts within Excel

---

## Technologies Used

* Python
* yfinance
* pandas
* openpyxl

---

## Installation

Install the required Python packages:

```bash
pip install -r requirements.txt
```

---

## Usage

Run the application:

```bash
python security_profile_generator.py
```

The program will prompt for:

1. Stock ticker symbol
2. Whether to include historical price data
3. Beginning date for price history (optional)
4. Whether to export the completed workbook

The finished report is exported as:

```
<TICKER>_security_profile.xlsx
```

---

## Workbook Contents

The generated workbook includes:

* Company Information
* Financial Risk & Governance
* Stock Data & Market Performance
* Financial Summary
* Recommendations & Price Targets
* Dividends & Earnings
* Key Metrics
* Employees & Leadership
* Institutional Holdings
* Income Statement
* Balance Sheet
* Cash Flow Statement
* Historical Price & Volume Data (optional)

---

## Project Structure

```
equity-research-workbook-generator/
│
├── security_profile_generator.py
├── Security_Profile_Template.xlsx
├── requirements.txt
├── README.md
└── screenshots/
```

---

## Future Improvements

Planned enhancements include:

* Batch processing for multiple tickers
* Additional valuation models
* Peer comparison analysis
* Expanded technical indicators
* PDF report generation
* Command-line arguments
* Improved logging and error handling

---

## Disclaimer

This software is intended for educational and research purposes only. Financial data is provided through Yahoo Finance and may not always be complete, accurate, or current. This application should not be considered investment advice.
