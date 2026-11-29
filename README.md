# PowerCo SME Customer Churn Prediction

## Business context
PowerCo is a major utility provider serving small and medium-sized enterprises (SMEs).
The energy market is changing fast: new competitors, flexible pricing models, clean energy
alternatives and digital-first customer experiences are giving customers more choice.
As a result, PowerCo is losing customers at a higher-than-average rate.

## Business problem
Is customer churn driven by **price sensitivity**, and can we **predict which customers
are likely to leave** so PowerCo can act before they do?

## Approach
1. **EDA**: understand customer consumption, contracts, pricing and churn patterns
2. **Feature engineering**: build price-change features (e.g. December vs. January off-peak prices)
3. **Modeling**: train a Random Forest classifier to predict churn
4. **Evaluation**: measure performance and identify the main churn drivers

## Why it matters
Retaining an existing customer is typically cheaper than acquiring a new one.
An early-warning churn model lets the business target retention offers at
at-risk customers instead of discounting for everyone.
## Next steps
- Hyperparameter tuning and cross-validation
- Handling class imbalance
- Testing other models (e.g. Gradient Boosting)

## Author
**Fatima EZ-Zahrae Rahmouni**: [LinkedIn link] ·


# -BCG-EDA---Project-powerco-churn-prediction
Customer churn prediction for an energy utility: EDA, feature engineering (price-change features) and a Random Forest classifier in Python.
# PowerCo Customer Churn Prediction

End-to-end data analysis project to predict which energy customers are likely to churn,
and to test whether price sensitivity is a driver of churn.

## Project overview
PowerCo, a gas and electricity utility, is losing customers. This project:
1. Explores client and price data to understand churn behaviour
2. Engineers features, including price changes between January and December
3. Trains a Random Forest classifier to predict churn

## Repository structure
```
├── notebooks/
│   ├── 01_eda.ipynb                  # Exploratory data analysis
│   ├── 02_feature_engineering.ipynb  # Feature creation
│   └── 03_modeling.ipynb             # Random Forest training and evaluation
├── data/                             # client_data.csv, price_data.csv (not included)
├── requirements.txt
└── README.md
```

## Tech stack
Python · pandas · NumPy · matplotlib · seaborn · scikit-learn · Jupyter

## How to run
1. Clone the repo
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
   ```
2. Install dependencies
   ```bash
   pip install -r requirements.txt
   ```
3. Place `client_data.csv` and `price_data.csv` in the `data/` folder
4. Run the notebooks in order (01 → 02 → 03)

## Key findings
- [Churn rate: X% of customers]
- [Most important features: ...]
- [Does price sensitivity drive churn? Your conclusion]

## Model results
| Metric | Score |
|--------|-------|
| Accuracy | [..] |
| Precision | [..] |
| Recall | [..] |

