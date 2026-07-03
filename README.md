# Primetrade Data Science Assignment

This repository contains the analysis for exploring the relationship between trader performance (Hyperliquid historical data) and the Bitcoin Market Sentiment (Fear/Greed Index).

## Files Included

- `Primetrade_Analysis.ipynb`: The main Jupyter Notebook containing the full exploratory data analysis, visualizations, and strategy recommendations.

## Key Insights

- **Asymmetric Risk/Reward over Win Rate**: "Smart Money" traders (top 5% by PnL) have a lower win rate (35%) than average traders (41%). They excel by cutting losses quickly and letting winners run.
- **Aggressive Sizing in Greed Phases**: Smart Money scales up position sizes during "Greed" and "Extreme Greed" phases, successfully capitalizing on strong bullish momentum.
- **High Volume during Fear**: The vast majority of trading volume and activity across the exchange occurs during "Fear" regimes.

## How to Run

1. Open `Primetrade_Analysis.ipynb` in Jupyter Notebook, JupyterLab, or VS Code.
2. Ensure you have the required datasets (`historical_data.csv` and `fear_greed.csv`) in the same directory.
3. Install dependencies (`pip install pandas numpy matplotlib seaborn`).
4. Run all cells to execute the analysis and generate the insights.
