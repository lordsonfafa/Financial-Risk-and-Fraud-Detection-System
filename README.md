### Fraud Detection System

This is a system that helps administrators anad users to detect fraudulent transactions and it also helps by keeping track of credit sales of clients and also explains all its decisions using a Large Language Model

## Project Structure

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
