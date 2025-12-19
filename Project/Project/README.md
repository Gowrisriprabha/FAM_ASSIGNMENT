#  Stock Price Aggregation & Technical Indicators

##  Problem Statement
You are provided with a 2-year historical dataset containing daily stock prices for 10 unique stock symbols in a single CSV file.  
The objective of this project is to:
- Resample daily stock data to monthly frequency
- Calculate technical indicators (SMA 10, SMA 20, EMA 10, EMA 20)
- Partition the processed data into individual files per stock symbol

---

## Dataset Information
- **File Name:** stock_prices.csv  
- **Frequency:** Daily  
- **Duration:** 2 Years  
- **Number of Symbols:** 10  

### Columns
| Column | Description |
|------|------------|
| date | Trading date |
| symbol | Stock ticker symbol |
| open | Opening price |
| high | Highest price |
| low | Lowest price |
| close | Closing price |
| volume | Trading volume |

##  Data Processing Workflow

### 1. Data Loading & Cleaning
- Convert the `date` column to datetime format
- Sort data by `symbol` and `date`
- Handle missing values using forward fill where required

---

### 2. Monthly Resampling
Daily stock data is resampled to monthly frequency for each symbol using the following aggregation rules:

| Metric | Aggregation |
|------|-------------|
| Open | First value of the month |
| High | Maximum value of the month |
| Low | Minimum value of the month |
| Close | Last value of the month |
| Volume | Sum of monthly volume |

---

### 3. Technical Indicator Calculation

#### Simple Moving Average (SMA)
- SMA 10: 10-period moving average of closing prices
- SMA 20: 20-period moving average of closing prices

**Formula:**
SMA = (Sum of closing prices over N periods) / N

---

#### Exponential Moving Average (EMA)
- EMA 10
- EMA 20

**Formula:**
Multiplier = 2 / (N + 1)
EMA = (Current Price - Previous EMA) × Multiplier + Previous EMA


- The first EMA value is initialized using the corresponding SMA.

---

### 4. Data Partitioning
- The final processed dataset is split by stock symbol
- Each symbol is saved as a separate CSV file

**Example Output:**
output/
├── AAPL_monthly.csv
├── MSFT_monthly.csv
├── TSLA_monthly.csv
└── ...

---

##  Project Structure
├── stock_prices.csv
├── Fampay_Assignment_Data_Engineering.ipynb
├── output/
│ ├── SYMBOL_1_monthly.csv
│ ├── SYMBOL_2_monthly.csv
│ └── ...
└── README.md


##  Assumptions
- The dataset contains valid trading days only
- Missing values are minimal and handled using forward fill
- Monthly open price is the first available value
- Monthly close price is the last available value
- EMA calculations begin after sufficient data points are available
- Prices are assumed to be adjusted prices
- Timezone differences are ignored


##  Tech Stack
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Final Output
Each stock symbol has a separate monthly CSV file containing:
- Aggregated OHLCV data
- SMA 10 and SMA 20
- EMA 10 and EMA 20

This project demonstrates time-series resampling, financial data processing, and technical indicator computation.

