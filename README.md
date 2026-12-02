### Fraud Detection System

This system will help financial administrators detect fraudulent transactions. it also predicts credit risks involved in loan applications. It also has an LLM which explains why a transaction has been flagged as fraudulent

## Project Structure

```
financial-risk-platform/
├── .gitignore
├── README.md
├── LICENSE
├── requirements.txt
├── data/
│ ├── raw/ (contains only .gitkeep; the CSV is ignored)
│ ├── interim/ (contains only .gitkeep; derived, ignored)
│ └── processed/ (contains only .gitkeep; derived, ignored)
├── notebooks/
│ └── 01_eda_paysim.ipynb
├── src/
│ ├── **init**.py
│ ├── make_interim.py (raw -> interim: types, cleaning)
│ ├── make_processed.py (interim -> processed: features, split)
│ └── evaluate.py (precision, recall, F1 from a 2x2 table)
├── tests/
│ └── test_evaluate.py (checks your hand calculation in code)
├── models/ (contains only .gitkeep)
└── docs/
└── DECISIONS.md
```
