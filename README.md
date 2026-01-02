📊 Commodity Price Analysis (1960-2021)
A comprehensive analysis of 60 years of global commodity prices, examining trends, volatility, correlations, and market behavior across major economic events.
🎯 Project Overview
This project analyzes historical commodity price data spanning six decades, covering agricultural products, energy resources, and precious metals. The analysis addresses seven key business questions that provide actionable insights for investors, traders, and market analysts.
📈 Business Questions Analyzed

Price Volatility Analysis - Which commodities carry the highest investment risk?
Correlation Analysis - Which commodity prices move together?
Long-term Growth - Which commodities have grown most over 60 years?
Crisis Impact - How did commodities respond to 2008 and 2020 crises?
Decade-by-Decade Trends - What patterns emerge across different time periods?
Category Performance - How do agricultural, energy, and metals compare?
Recent Trends (2015-2021) - What are the latest market movements?

🛠️ Technologies Used

Python 3.x
Pandas - Data manipulation and analysis
NumPy - Numerical computations
Matplotlib - Data visualization
Seaborn - Statistical graphics

📁 Dataset
The dataset contains 62 years of annual commodity prices (1960-2021) for 31 different commodities including:

Agricultural: Cocoa, Coffee, Tea, Sugar, Cotton, Tobacco, etc.
Energy: Crude Oil, Coal, Natural Gas
Metals & Others: Silver, Palm Oil, Groundnut Oil, etc.

🚀 Getting Started
Prerequisites
bashpip install pandas numpy matplotlib seaborn
Running the Analysis
bashpython commodity_analysis.py
📊 Key Findings

Volatility: Energy commodities showed significantly higher volatility than agricultural products
Correlations: Strong positive correlations found between related commodities (e.g., vegetable oils)
Crisis Response: Different commodity categories showed distinct behavior during economic downturns
Long-term Growth: Several commodities showed 1000%+ growth over the 60-year period

📸 Visualizations
The analysis generates three key visualizations:

volatility_analysis.png - Top 10 most volatile commodities
correlation_heatmap.png - Commodity price correlation matrix
price_trends.png - Historical price trends for selected commodities

💡 Use Cases

Investment portfolio diversification
Risk management and hedging strategies
Market trend forecasting
Economic research and policy analysis
Trading strategy development

📝 Analysis Methodology

Volatility Measurement: Coefficient of Variation (CV = σ/μ × 100)
Correlation Analysis: Pearson correlation coefficient
Growth Calculation: Percentage change from base year
Crisis Analysis: Year-over-year comparison during key periods

🤝 Contributing
Feel free to fork this repository and submit pull requests. For major changes, please open an issue first to discuss proposed changes.
📧 Contact
Kwadwo Oppong -(https://www.linkedin.com/in/k-oppong/) - koppongsefa@gmail.com
📄 License
This project is licensed under the MIT License - see the LICENSE file for details.
🙏 Acknowledgments

Data source: Kaggle Dataset 
Inspiration: Financial market analysis and commodity trading research


⭐ If you found this analysis helpful, please consider giving it a star!

GitHub Repository Structure Suggestion
commodity-price-analysis/
│
├── data/
│   └── commodity_prices.csv
│
├── output/
│   ├── volatility_analysis.png
│   ├── correlation_heatmap.png
│   └── price_trends.png
│
├── commodity_analysis.py
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
requirements.txt
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
