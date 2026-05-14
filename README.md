# finance-project
# 💹 Finance Project

A Python-based exploratory data analysis project focused on **stock market data** for major bank stocks. Using real financial data pulled directly via Python libraries, this project investigates stock performance, volatility, and risk across a defined time period.

---

## 📌 Overview

This project analyses historical stock data for major banks and financial institutions, exploring how they performed over time — including during key market events. It focuses on visualising trends, calculating returns, and comparing risk across stocks using pandas and financial data tools.

---

## 📁 Repository Structure

```
finance-project/
│
├── Finance Project.ipynb   # Main notebook with full analysis
└── README.md               # Project documentation
```

---

## 🧪 What's Inside the Notebook

- **Data Collection** — Pulling historical stock price data using `pandas-datareader` or `yfinance`
- **Exploratory Data Analysis** — Inspecting closing prices, volume, and price history across multiple bank stocks
- **Returns Analysis** — Calculating daily returns and visualising their distributions
- **Risk Analysis** — Comparing volatility and standard deviation across stocks
- **Correlation Analysis** — Heatmaps showing how different stocks move relative to each other
- **Visualisations** — Line plots, pair plots, kde distributions, candlestick-style charts, and heatmaps
- **Rolling Statistics** — Moving averages and rolling standard deviation over time

---

## 🏦 Stocks Analysed

The project focuses on major bank stocks, typically including:

| Ticker | Company |
|--------|---------|
| BAC | Bank of America |
| C | Citigroup |
| GS | Goldman Sachs |
| JPM | JPMorgan Chase |
| MS | Morgan Stanley |
| WFC | Wells Fargo |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/townspace/finance-project.git
   cd finance-project
   ```

2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn yfinance pandas-datareader jupyter
   ```

3. Launch the notebook:
   ```bash
   jupyter notebook "Finance Project.ipynb"
   ```

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Jupyter Notebook | Interactive development environment |
| pandas | Data manipulation and time series analysis |
| NumPy | Numerical computing |
| Matplotlib / Seaborn | Data visualisation |
| yfinance / pandas-datareader | Fetching historical stock market data |

---

## 📊 Key Concepts

- **Daily Returns** — The percentage change in closing price from one day to the next, used to measure short-term performance
- **Volatility** — Measured via standard deviation of returns; higher volatility = higher risk
- **Rolling Average** — A smoothed trend line calculated over a moving window of days
- **Correlation** — Measures how closely two stocks move together; important for portfolio diversification

---

## ⚠️ Disclaimer

This project is for **educational purposes only**. Nothing in this analysis constitutes financial advice. Past stock performance is not indicative of future results.

---

## 📬 Contact

Created by [@townspace](https://github.com/townspace) — feel free to raise an issue or get in touch!
