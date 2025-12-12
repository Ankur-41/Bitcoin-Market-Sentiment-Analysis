# 📈 Bitcoin Market Sentiment vs Trader Behavior

This project represent how bitcoin market sentiment influence trader’s using two real life datasets which are bitcoin market sentiment dataset and historical trader dataset from hyperliquid.

## 📂 Dataset Used :

1. **Bitcoin Market Sentiment Dataset** - Columns: `Date`, `Classification` (Fear / Greed) - Represents daily market sentiment
2. **Historical Trader Data from Hyperliquid** - Columns include: `account`, `symbol`, `execution price`, `size`, `side`, `time`, `start position`, `event`, `closedPnL`, `leverage`, etc. - This represents how trader react on market sentiments

## 🎯 Objectives :
Analyze how trading behavior (profitability, risk, volume) aligns or diverges from overall market sentiment (fear vs greed). Identify hidden trends or signals that could influence smarter trading strategies.

## Steps Performed in Trading Analysis

### Data Cleaning
* Converted the date column to datetime format.
* Checked for missing or null values and handled them.
* Ensured all numerical columns (Size Tokens, Sentiment) were of the correct numeric type.

### Feature Engineering
* Created a profit and loss column to evaluate easily.
* Creates sentiment score column which range from extreme fear – 0 to extreme greed – 4.
* Merged two dataframes by date.

### Analysis & Visualization
* Used seaborn and matplotlib to analyze pattern of market sentiment.
* Created countplot, barplot and piechart to evaluate traders behavior.

## Summary
* Traders mostly buy more tokens comparing to sell
* Traders perform significantly better during greed and fear
* Traders buy more tokes during extreme greed
* Traders perform open and close long because high risk –high reward
* Traders conserve more during fear

## Insights
* High leverage during fear which is dangerous
* Capacity of buying tokens is more during extreme greed
* Traders choose long position during fear

## Conclusion
This analysis represents how market sentiment encourages and influence traders to trade. After research we can design strategies and can improve risk management.
