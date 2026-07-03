# Primetrade Data Science Assignment

This repository contains the analysis for exploring the relationship between trader performance (Hyperliquid historical data) and the Bitcoin Market Sentiment (Fear/Greed Index).

## Files Included

- `Primetrade_Analysis.ipynb`: The main Jupyter Notebook containing the full exploratory data analysis and strategy recommendations.
- `analysis.py`: Python script version of the analysis.
- `download_and_explore.py`: Script used to download the datasets from Google Drive.
- `generate_notebook.py`: Script used to convert the analysis into the final Jupyter Notebook format.
- `plots/`: Directory containing all visualizations generated during the analysis.

## Key Insights

- **Asymmetric Risk/Reward over Win Rate**: "Smart Money" traders (top 5% by PnL) have a lower win rate (35%) than average traders (41%). They excel by cutting losses quickly and letting winners run.
- **Aggressive Sizing in Greed Phases**: Smart Money scales up position sizes during "Greed" and "Extreme Greed" phases, successfully capitalizing on strong bullish momentum.
- **High Volume during Fear**: The vast majority of trading volume and activity across the exchange occurs during "Fear" regimes.

## How to Run

Install the necessary dependencies:
```bash
pip install pandas numpy matplotlib seaborn gdown
```

Run the data download script, then the analysis script, or open the Jupyter notebook directly:
```bash
python download_and_explore.py
python analysis.py
```
