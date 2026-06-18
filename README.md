#  Sentiment Driven Crypto Trading Analysis

##  Overview
This project analyzes how Bitcoin market sentiment (Fear & Greed Index) impacts trader performance using historical trading data from Hyperliquid. The goal is to uncover patterns in profitability, risk behavior, and decision-making under different market conditions.

---

##  Objective
To explore the relationship between market sentiment and trading outcomes, and derive insights that can improve trading strategies and risk management.

---

##  Datasets Used

### 1. Bitcoin Market Sentiment Dataset
- Columns: Date, Value, Classification (Fear, Greed, etc.)
- Represents overall market psychology

### 2. Historical Trader Data (Hyperliquid)
- Includes: Account, Execution Price, Size, Side, PnL, Timestamp, etc.
- Contains detailed trade-level activity

---

##  Methodology

###  Data Preprocessing
- Converted timestamps to datetime format  
- Extracted date for merging  
- Merged datasets on date  
- Handled missing values  

###  Feature Engineering
- Created **PnL (Profit & Loss)** column  
- Generated **win/loss indicator** (`is_profit`)  
- Grouped data by sentiment  

###  Analysis
- Average, total PnL by sentiment  
- Win rate across market conditions  
- Behavioral patterns under Fear vs Greed  

---

## Key Findings

-  **Extreme Greed** shows the highest win rate (~46.5%) and highest average PnL  
-  **Extreme Fear** has the lowest win rate (~37%), indicating poor performance  
-  Moderate sentiment phases show inconsistent results  
-  Market sentiment significantly influences trader behavior and outcomes  

---

##  Visualization

The project includes bar charts comparing:
- Win rate across sentiment categories  
- Average PnL by market condition  

---

##  Key Insight

**Trader performance improves in optimistic market conditions, with momentum-driven strategies performing best during Extreme Greed phases, while Fear-driven markets reduce trading efficiency due to uncertainty.**

---

##  Conclusion

Market sentiment plays a crucial role in shaping trading outcomes. Incorporating sentiment indicators into trading strategies can enhance decision-making and improve risk-adjusted returns.

---

## Future Scope

- Analyze leverage impact on profitability  
- Build predictive models for trade success  
- Segment traders based on behavior  
- Develop real-time sentiment-based trading strategies  

---

##  Tech Stack
- Python  
- Pandas  
- Matplotlib  

---

##  How to Run

```bash
# Clone repository
git clone https://github.com/your-username/sentiment-alpha.git

# Install dependencies
pip install pandas matplotlib

# Run notebook
jupyter notebook
