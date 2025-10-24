## 1\. Project Overview

This project explores the relationship between Bitcoin Market Sentiment (Fear/Greed Index) and high-frequency trading data from Hyperliquid. The objective is to uncover behavioral patterns among traders and translate those findings into **actionable, data-driven trading strategies.**

The core insight derived is the validation of a **contrarian trading strategy**, demonstrating that the highest rewards are achieved by **aggressively accumulating during market 'Fear,'** while participating in the 'Greed' phase yields the lowest profitability.

## 2\. Repository Structure

The repository strictly follows the required submission format.

```
ds_/
├── notebook_1.ipynb                # Primary Google Colab notebook containing all code.
├── csv_files/                      # Directory for all processed and intermediate data.
│   ├── daily_trader_performance.csv  # Granular performance aggregated by Account/Day.
│   ├── final_merged_data.csv           # Full merged dataset (Trader data + Sentiment).
│   └── final_sentiment_performance_summary.csv # Final table used for the report (Avg PnL, Avg Net Flow).
├── outputs/                        # (Empty as visual analysis was not mandatory.)
├── ds_report.pdf                   # Final summarized insights, analysis, and strategies.
└── README.md                       # This setup and documentation file.
```

## 3\. Setup and Dependencies

This analysis was performed using a standard Python data science environment. The primary analysis file is available via Google Colab.

### 3.1. Libraries

To replicate the analysis locally (outside of Colab), the following Python libraries are required:

| Library | Purpose |
| :--- | :--- |
| **pandas** | Data loading, cleaning, and aggregation (Feature Engineering). |
| **numpy** | Numerical operations. |
| **matplotlib / seaborn** | (Optional) Data visualization tools for exploratory analysis. |

You can install these dependencies using pip:

```bash
pip install pandas numpy matplotlib seaborn
```

### 3.2. Data Source

The project utilizes two proprietary datasets provided by the team:

1.  **Historical Trader Data (Hyperliquid):** Granular, high-frequency trade records.
2.  **Bitcoin Market Sentiment Dataset:** Daily Fear/Greed Index classifications.

## 4\. Analytical Workflow

The analysis followed a rigorous four-step process detailed in `notebook_1.ipynb`:

1.  **Data Cleaning & Unification:** Granular timestamps in the trader data were standardized and unified with the daily date format of the sentiment data.
2.  **Feature Engineering:** Granular trade data was aggregated by `Account` and `Date` to calculate **Daily PnL** and **Daily Trading Volume**.
3.  **Core Analysis (Merging):** The aggregated performance metrics were merged with the **Sentiment Classification** to link trader results directly to market mood.
4.  **Insight Generation:** Comparative analysis was performed on PnL vs. Sentiment and **Net Flow (Buy - Sell Volume) vs. Sentiment** to isolate profitable behavioral patterns (Contrarian vs. Herd).

## 5\. Key Findings (Refer to `ds_report.pdf`)

The final report provides three **Actionable Trading Strategies** based on the following evidence:

| Finding | Metric | Result | Strategic Implication |
| :--- | :--- | :--- | :--- |
| **Peak Profitability** | Avg Daily PnL during 'Fear' | **$18,663.23** | **Buy Signals** must be prioritized during 'Fear.' |
| **Herd Confirmation** | Avg Daily PnL during 'Greed' | **$6,533.00** (Lowest) | **New Trades** should be avoided during 'Greed' due to low reward. |
| **Exit Signal** | Avg Daily Net Flow during 'Extreme Greed' | **$-\$68,183$ (Net Selling)** | **Profit-taking** must be automated during 'Extreme Greed.' |

## 6\. Access and Verification

The entire workflow can be reviewed and verified via the shared Google Colab link:

**Google Colab Link:** ["https://colab.research.google.com/drive/14KbcnaOle0duqfOYa_b8SMsyhs_mRTOL?usp=sharing"]