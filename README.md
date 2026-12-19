# Applied Math Projects

A portfolio of applied mathematics coursework completed in HSE University's [Big Data Analytics master's program](https://www.hse.ru/ma/bigdata-analytics/) («Аналитика больших данных»). The two projects apply differential calculus and linear algebra to numerical optimization, eigenvalue estimation, and mathematical modeling. Course staff provided the original exercise designs and starter code.

## [Power Method](power_method.ipynb)

Estimates eigenvalues with normalized and unnormalized power iteration, Rayleigh quotients, and residual checks. Uses NumPy and Matplotlib to compare iteration paths, measure how the spectral ratio affects convergence, and apply shifted inverse iteration. In a hypothetical plant nursery, dominant eigenvalues of 0.8633 and 1.1165 predict decline and growth, respectively. A 20-year simulation shows the annual population ratios approaching those estimates.

## [Gradient Descent](gradient_descent.ipynb)

Fits linear regression with vectorized batch gradient descent on a reproducible synthetic dataset of 1,000 observations and 10 features. Uses NumPy for optimization, pandas for summary statistics and coefficient comparisons, Matplotlib to plot convergence, and scikit-learn for an ordinary least-squares reference. After 3,096 updates, training MSE fell from 30.361244 to 0.249274, compared with 0.248987 for the reference fit.

## Run locally

Use Python 3.12. From the repository directory, create and activate a virtual environment.

```bash
python -m venv .venv
source .venv/bin/activate
```

In Windows PowerShell, activate it with `.\.venv\Scripts\Activate.ps1`.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open either notebook, select the Python 3 kernel, and run all cells from top to bottom. Both notebooks generate their inputs locally and run without external datasets.
