# 📊 FinTech Quantitative Portfolio

> MSc-level quantitative finance implementations covering portfolio optimisation, regression, time series modelling, and blockchain simulation.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)

---

## 📌 Overview

This repository contains all Python implementations from **MSO4130 (Mathematics and Blockchain Technology for Financial Technology)** — an MSc-level module covering quantitative methods applied to real financial problems.

Each task is fully self-contained with documented code, mathematical derivations, and output visualisations.

---

## 📚 Tasks Covered

### 1. 📈 Portfolio Valuation & Optimisation
- Matrix algebra for multi-asset portfolio valuation
- Gradient ascent optimisation of a profit function P(x, y)
- Efficient frontier computation

### 2. 📉 Regression Analysis
- **OLS (Ordinary Least Squares)** regression on financial datasets
- **Logistic Regression** for binary classification of financial outcomes
- Residual analysis and model evaluation (R², MSE, confusion matrix)

### 3. 🕐 Time Series Modelling
- **ARMA modelling** of Bitcoin (BTC) price data
- Stationarity testing (ADF test)
- ACF/PACF analysis for order selection
- Forecast evaluation

### 4. 🔗 Blockchain & Merkle Trees
- Construction of a **Merkle tree** over 100 simulated transactions
- SHA-256 hashing at each node
- **Digital signature verification** using asymmetric cryptography
- Tamper detection demonstration

---

## 📁 Project Structure

```
FinTech-Quantitative-Portfolio/
├── task1_portfolio/
│   ├── portfolio_valuation.py
│   └── gradient_ascent.py
├── task2_regression/
│   ├── ols_regression.py
│   └── logistic_regression.py
├── task3_timeseries/
│   └── arma_bitcoin.py
├── task4_blockchain/
│   ├── merkle_tree.py
│   └── digital_signatures.py
├── data/
│   └── btc_prices.csv
├── outputs/              # Generated plots and results
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/Sivanisubash/FinTech-Quantitative-Portfolio.git
cd FinTech-Quantitative-Portfolio
pip install -r requirements.txt
```

Run any task individually:

```bash
python task1_portfolio/portfolio_valuation.py
python task4_blockchain/merkle_tree.py
```

---

## 🛠️ Tech Stack

| Purpose | Library |
|---------|---------|
| Numerical computing | NumPy, SciPy |
| Data manipulation | Pandas |
| Machine learning | scikit-learn |
| Visualisation | Matplotlib |
| Cryptography | hashlib, cryptography |

---

## 📊 Sample Output

- Efficient frontier plot
- ARMA forecast vs actual BTC prices
- Merkle tree structure diagram
- Regression coefficient tables

---

## 👩‍💻 Author

**Sivani Subash**  
MSc Financial Technology  
[GitHub](https://github.com/Sivanisubash) · [LinkedIn](https://linkedin.com/in/your-linkedin)
