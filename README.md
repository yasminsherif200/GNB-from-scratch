# Gaussian Naive Bayes from Scratch - AI321

This project implements Gaussian Naive Bayes from scratch in a Jupyter notebook and evaluates it on the Breast Cancer dataset.

## Project files

- `GNB.ipynb` — assignment notebook with the implementation, tests, evaluation, experiments, visualizations, scikit-learn comparison, and Task 7 answers.
- `Gaussian_Naive_Bayes_Report.pdf` — assignment report.

## Notebook workflow

The notebook prepares a stratified train/test split, implements model fitting and prediction, and checks the implementation with a small sanity-test dataset. It also reports classification metrics and confusion matrices, tests the effect of duplicating a feature, plots per-feature Gaussian distributions and 2D decision regions, and compares the learned parameters with scikit-learn's `GaussianNB`.

## Requirements

- Python
- Jupyter Notebook or JupyterLab
- NumPy
- Matplotlib
- scikit-learn

Install the Python dependencies with:

```bash
python -m pip install numpy matplotlib scikit-learn jupyter
```

## Run

From the project directory, start Jupyter:

```bash
jupyter notebook
```

Open `GNB.ipynb` and run the cells from top to bottom.
