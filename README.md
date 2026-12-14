# Statistics with Python

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25170799.svg)](https://doi.org/10.5281/zenodo.25170799)

Course materials of **Statistics with Python**, a hands-on course in data analysis for researchers in the life
sciences, developed for the Train-MELIS training programme for predoctoral researchers at the Department of Medicine
and Life Sciences of Universitat Pompeu Fabra.

## Course manual

The written companion to the course is available as a PDF:
**[Statistics with Python — course manual](manual/Statistics_with_Python_manual.pdf)**.
Its LaTeX source is in [`manual/source`](manual/source) (compile with XeLaTeX).

## Contents

| Folder | Topic |
|---|---|
| `1. Data Exploration and Description` | Exploratory data analysis with pandas and seaborn, and a gene-expression project |
| `2. Association and Correlation` | Correlation metrics, contingency tables, conditional correlation and Simpson's paradox |
| `3. Study Design` | Bias, randomisation and blocking, confounders (quiz and project) |
| `4.-5. Probability Foundations and Estimation` | Probability distributions, confidence intervals, bootstrap and error propagation |
| `6. Hypothesis testing` | Parametric and non-parametric tests, power and multiple-testing corrections |
| `7. Linear Regression` | Linear models with statsmodels, diagnostics, robust regression, WLS and GLMs |
| `8. Beyond this course` | Machine learning with scikit-learn and Bayesian statistics with PyMC |

Each folder contains tutorial notebooks with exercises (`*.ipynb`) and their solved versions (`*_solved.ipynb`).
The slides of the course (`Statistics_with_Python_slides.pdf`) and a reference of the mathematical definitions used
throughout (`statistics_mathematical_foundations.pdf`) are in the root folder.

The notebooks use `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`, `scikit-learn` and `pymc`.

## How to cite

Torregrosa Cortés, G. (2026). *Statistics with Python: course materials and manual*. Zenodo.
https://doi.org/10.5281/zenodo.25170799

The DOI above always points to the latest version. The materials as taught in February 2026 are archived as
version v1.0: https://doi.org/10.5281/zenodo.25170800

## Licence

Text, slides, figures and the manual: [CC BY 4.0](LICENSE-CONTENT.md). Code: [MIT](LICENSE).
