📊 Fear & Greed Index vs Trading Behavior Analysis
📌 Project Overview

This project analyzes the relationship between the Fear & Greed Index and daily trading behavior (BUY and SELL trades).

The goal is to determine whether market sentiment influences trading decisions and to explore a simple sentiment-based trading strategy.

🎯 Objective

Analyze investor sentiment using the Fear & Greed Index

Aggregate daily BUY and SELL trades

Measure correlation between sentiment and trading activity

Visualize trends using charts

Implement a basic sentiment-based trading strategy

📂 Datasets Used
1️⃣ Fear & Greed Index Dataset

Contains:

Date

Index Value (0–100)

Classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)

2️⃣ Historical Trading Dataset

Contains:

Trade Timestamp

Trade Side (BUY / SELL)

Execution Price

Trade Volume

⚙️ Technologies Used

Python

Pandas

NumPy

Matplotlib

🛠 Data Processing Steps

Converted timestamps into proper datetime format

Extracted daily trade counts (BUY & SELL)

Merged trading data with sentiment data

Performed correlation analysis

Generated visualizations

📊 Analysis Performed
✔ Correlation Analysis

Measured:

Correlation between Fear & Greed Index and BUY trades

Correlation between Fear & Greed Index and SELL trades

✔ Visualization

Fear & Greed trend over time

Daily BUY trades

Daily SELL trades

✔ Strategy Backtest

Implemented simple rule:

BUY when Index < 25 (Extreme Fear)

SELL when Index > 75 (Extreme Greed)

HOLD otherwise

📈 Key Insights

Market sentiment impacts trading behavior.

Fear periods often show increased buying activity.

Greed periods may show increased selling activity.

Sentiment-based strategies can help in market timing decisions.

🚀 How to Run the Project

Install required libraries:

pip install pandas numpy matplotlib

Place the datasets in the same directory:

fear_greed_index.csv

historical_data.csv

Run the Python script:

python analysis.py

The output file:

final_analysis_output.csv
📁 Project Structure
├── fear_greed_index.csv
├── historical_data.csv
├── analysis.py
├── final_analysis_output.csv
├── charts/
│   └── summary.md
└── README.md
📚 Conclusion

This project demonstrates how behavioral finance indicators like the Fear & Greed Index can be combined with trading data to extract meaningful insights and build data-driven strategies.