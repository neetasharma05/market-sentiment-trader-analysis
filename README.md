# 📊 Market Sentiment vs Trader Behavior Analysis

## 📌 Objective
Analyze how Bitcoin market sentiment (Fear vs Greed) influences trader behavior and performance on Hyperliquid. The goal is to uncover patterns that can help design smarter trading strategies.

---

## 📂 Datasets Used

1. **Bitcoin Market Sentiment Dataset**
   - Contains daily sentiment classification (Fear / Greed)

2. **Hyperliquid Trader Dataset**
   - Includes trade-level data such as:
     - Account
     - Execution price
     - Trade size
     - Leverage
     - Closed PnL

---

## ⚙️ Methodology

### 🔹 Data Preparation
- Cleaned datasets (handled missing values & duplicates)
- Converted timestamps to date format
- Merged datasets on date
- Aggregated data at daily trader level

### 🔹 Feature Engineering
Created key metrics:
- Daily PnL per trader
- Trade count
- Win rate
- Average leverage
- Average trade size

---

## 📊 Analysis Performed

### 1. Performance vs Sentiment
- Compared PnL and win rate across Fear and Greed periods

### 2. Trader Behavior Analysis
- Trade frequency
- Leverage usage
- Position sizing

### 3. Trader Segmentation
- High vs Low leverage traders
- Frequent vs Infrequent traders
- Consistent vs Inconsistent performers

---

## 🔍 Key Insights

- Traders tend to use **higher leverage during Greed periods**, indicating increased risk appetite.
- Profitability is generally **higher during Greed phases** compared to Fear phases.
- **Trader behavior (leverage, trade frequency)** has a stronger impact on performance than sentiment alone.

---

## 💡 Strategy Recommendations

- **During Fear periods:**
  - Reduce leverage
  - Use smaller position sizes
  - Focus on risk management

- **During Greed periods:**
  - Increase trading activity cautiously
  - Experienced traders can take calculated risks

---

## 🤖 Bonus: Predictive Model

- Built a **Random Forest Classifier** to predict next-day profitability
- Features used:
  - Trade count
  - Average leverage
  - Win rate
  - Trade size
  - Market sentiment

### 📈 Findings:
- Behavioral features are more important than sentiment
- Model performance is limited due to class imbalance
- Indicates trading outcomes are probabilistic

---

## ⚠️ Limitations

- Dataset is imbalanced (more profitable days than losses)
- Model struggles to predict loss cases accurately
- Results may improve with more balanced data


