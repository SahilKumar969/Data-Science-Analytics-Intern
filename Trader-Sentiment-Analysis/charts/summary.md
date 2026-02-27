📊 Fear & Greed Index vs Market Trading Behavior
Analysis Summary
1️⃣ Objective

The objective of this analysis was to study the relationship between the Fear & Greed Index and daily market trading behavior (BUY and SELL trades).

We aimed to determine whether investor sentiment influences trading activity.

2️⃣ Data Used
Dataset 1: Fear & Greed Index

Date

Index Value (0–100)

Classification (Extreme Fear, Fear, Neutral, Greed, Extreme Greed)

Dataset 2: Trading Data

Trade Timestamp

Trade Side (BUY / SELL)

Execution Price

Trade Volume

Daily BUY and SELL counts were calculated from the trading dataset.

3️⃣ Data Processing Steps

Converted timestamps into proper date format

Aggregated daily BUY and SELL counts

Merged daily trade data with Fear & Greed index data

Performed correlation analysis

Created trend visualizations

4️⃣ Charts Explanation
📈 Chart 1: Fear & Greed Index Over Time

This chart shows how investor sentiment changes daily.

Lower values indicate fear in the market

Higher values indicate greed

📊 Chart 2: Daily BUY Trades

This chart represents the number of BUY trades executed each day.
We observed that buying activity tends to increase during periods of fear.

📉 Chart 3: Daily SELL Trades

This chart shows daily SELL trades.
Selling pressure tends to rise when the index moves toward greed levels.

5️⃣ Correlation Results

Correlation between Fear & Greed Index and BUY trades

Correlation between Fear & Greed Index and SELL trades

The results indicate that investor sentiment has a measurable relationship with market behavior.

6️⃣ Strategy Backtesting

A simple sentiment-based strategy was tested:

BUY when Index < 25 (Extreme Fear)

SELL when Index > 75 (Extreme Greed)

HOLD otherwise

This strategy follows the behavioral finance principle:

“Be fearful when others are greedy and greedy when others are fearful.”

7️⃣ Conclusion

The analysis suggests that:

Market sentiment significantly influences trading activity.

Fear periods often create buying opportunities.

Greed periods may signal increased selling pressure.

This study demonstrates how psychological market indicators can be combined with trading data to develop data-driven investment strategies.