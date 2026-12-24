# Applied Math Projects

A portfolio of applied mathematics coursework completed in HSE University's [Big Data Analytics master's program](https://www.hse.ru/ma/bigdata-analytics/) («Аналитика больших данных»). The three projects apply differential calculus and linear algebra to numerical optimization, eigenvalue estimation, mathematical modeling, and dimensionality reduction. Course staff provided the original exercise designs and starter code.

## [Power Method](power_method.ipynb)

Estimates eigenvalues with normalized and unnormalized power iteration, Rayleigh quotients, and residual checks. Uses NumPy and Matplotlib to compare iteration paths, measure how the spectral ratio affects convergence, and apply shifted inverse iteration. In a hypothetical plant nursery, dominant eigenvalues of 0.8633 and 1.1165 predict decline and growth, respectively. A 20-year simulation shows the annual population ratios approaching those estimates.

## [Gradient Descent](gradient_descent.ipynb)

Fits linear regression with vectorized batch gradient descent on a reproducible synthetic dataset of 1,000 observations and 10 features. Uses NumPy for optimization, pandas for summary statistics and coefficient comparisons, Matplotlib to plot convergence, and scikit-learn for an ordinary least-squares reference. After 3,096 updates, training MSE fell from 30.361244 to 0.249274, compared with 0.248987 for the reference fit.

## [Singular Value Decomposition and Its Applications](singular_value_decomposition.ipynb)

Applies singular value decomposition (SVD) to image compression, dimensionality reduction of handwritten digits, and similarity search in facial image datasets. Uses NumPy, Matplotlib, scikit-learn, and Pillow. A rank-14 image approximation achieves approximately 19.93-fold compression with a relative error below 10%. The notebook projects 1,797 handwritten digits from 64 to two coordinates and compares face-image similarity searches using 4,096 pixel values and 100 SVD coordinates.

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

Open a notebook, select the Python 3 kernel, and run all cells from top to bottom. The Power Method and Gradient Descent notebooks generate their inputs locally and run without external datasets. The SVD notebook uses the built-in scikit-learn digits dataset and downloads a photograph and face images from external sources; an internet connection is required to run all sections. If the photograph cannot be downloaded automatically, follow the download instructions in the notebook and place `chain_small.jpg` in the working directory or its `data` subdirectory.
