# Linear Regression Basics

A beginner-friendly Python (Jupyter Notebook) repository demonstrating simple linear regression using standard least-squares formulas and time-series trend forecasting, complete with Matplotlib visualizations.

## 📂 Repository Contents

* **`task2.ipynb`** — Contains the complete code, outputs, and graphs for both exercises:
  1. **Linear Regression (Full Normal Equations):** Fits a straight line ($y = a + bx$) to a given dataset ($x = [1, 2, 3, 4, 5]$, $y = [2, 4, 5, 4, 5]$) using standard regression formulas and plots the best-fit line.
  2. **Sales Trend & 2024 Forecast:** Analyzes historical sales data from 2019–2023 (in crores) by shifting the time origin to 2021 ($\sum x = 0$), calculates the linear trend equation, and forecasts sales for 2024.

## 📊 Results Summary

| Problem | Fitted Equation | Key Result |
| :--- | :--- | :--- |
| **Q1: Linear Fit** | $y = 2.20 + 0.60x$ | Best-fit line plotted against actual data |
| **Q2: Sales Trend** | $y = 14.00 + 2.00x$ *(where $x = \text{Year} - 2021$)* | **2024 Forecast:** 20.00 crore |

## 🛠️ Requirements

* Python 3.x
* Jupyter Notebook
* `numpy`
* `matplotlib`

To install the required libraries, run:
```bash
pip install numpy matplotlib
