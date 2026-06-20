# Fraud Detection Rule Design

A framework for designing, evaluating, and refining fraud detection rules for P2P payment platforms, developed in the context of an Italian Payment Service Provider (PSP).

The project combines expert-driven rule design with statistical analysis and machine learning (XGBoost, Random Forest) to iteratively optimise rules against key KPIs: Fraud Detection Rate (Recall), Precision, False Positive Rate, and Review Rate.

---

## Project Structure

```
Fraud-Detection-Rule-Design/
├── notebooks/
│   └── fraud_detection_rule_design.ipynb   # Main analysis notebook
├── images/                                  # Saved plots and charts
├── requirements.txt
└── README.md
```

## Notebook Sections

| # | Section |
|---|---------|
| 1 | Setup & Imports |
| 2 | Data Loading & Exploration |
| 3 | Feature Engineering |
| 4 | Exploratory Data Analysis (EDA) |
| 5 | Baseline Rule Design |
| 6 | Statistical & ML-Assisted Rule Refinement |
| 7 | Rule Evaluation & KPIs |
| 8 | Final Rule Set & Export |

---

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/pgriffo/Fraud-Detection-Rule-Design.git
cd Fraud-Detection-Rule-Design
```

### 2. Create and activate a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate        # macOS / Linux
# .venv\Scripts\activate         # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter notebook notebooks/fraud_detection_rule_design.ipynb
```

---

## Requirements

See [`requirements.txt`](requirements.txt). Main dependencies:

- `pandas`, `numpy`, `scipy` — data manipulation and statistics
- `scikit-learn`, `xgboost` — ML-assisted rule refinement
- `matplotlib`, `seaborn` — visualisation
- `jupyter` — interactive notebook environment
