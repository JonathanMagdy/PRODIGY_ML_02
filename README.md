# House Prices & Customer Segmentation — Notebooks

Professional, reproducible notebooks for two small exploratory projects:

- predicting-house-prices-with-linear-regression.ipynb — a Coursera-style walkthrough for predicting house prices using linear regression and feature engineering.
- Mall Customer Segmentation Data/customer-segmentation-k-means-analysis.ipynb — an interactive, visual K-Means clustering analysis of the Mall Customers dataset.

This README helps you get the notebooks running locally, reproduce the visualizations, and extend the analysis.

---

## Repository structure

- `predicting-house-prices-with-linear-regression.ipynb` — House prices notebook and submission.csv
- `house-prices-advanced-regression-techniques/` — Original Kaggle competition CSVs and metadata (train.csv, test.csv, sample_submission.csv, data_description.txt)
- `Mall Customer Segmentation Data/` — Contains the `customer-segmentation-k-means-analysis.ipynb` notebook and related assets


## Goals and highlights

- Provide clean, well-documented notebooks that are runnable locally.
- Use modern visualization styles (Seaborn/Matplotlib + Plotly) for publication-quality figures.
- Demonstrate a full data-science mini-workflow: exploration, visualization, modeling (KMeans / Linear Regression), and result presentation.


## Quick setup (Windows PowerShell)

1. Create a new conda environment (recommended) or use your preferred Python environment:

```powershell
conda create -n dsproj python=3.10 -y; conda activate dsproj
```

2. Install minimal dependencies:

```powershell
pip install -U pip
pip install numpy pandas matplotlib seaborn scikit-learn plotly jupyterlab
```

Optional (for programmatic Kaggle downloads):

```powershell
pip install kaggle
# configure ~/.kaggle/kaggle.json with your API token
```

Notes:
- The Mall customers notebook previously used a `kagglehub` helper. That import is guarded to avoid crashes; place `Mall_Customers.csv` alongside the notebook if you prefer not to download.


## How to open and run the notebooks

Open Jupyter Lab / Notebook from the repository root:

```powershell
jupyter lab
# or
jupyter notebook
```

Then open either notebook from the file browser and run cells from the top. Running the Mall Customers notebook requires the file `Mall_Customers.csv` to be available in one of these locations:

- `Mall_Customers.csv` (notebook folder)
- `./Mall_Customers.csv`
- `../input/Mall_Customers.csv`
- `input/Mall_Customers.csv`

If the notebook detects none of those, it will raise a helpful FileNotFoundError and indicate where to place the file.


## Reproducible visual styles and export

- The notebooks set a consistent Seaborn theme and Plotly template so figures are publication-ready.
- To export a notebook to HTML after running all cells:

```powershell
jupyter nbconvert --to html "predicting-house-prices-with-linear-regression.ipynb" --execute --ExecutePreprocessor.timeout=600
```


## Recommended experiments / next steps

- For the house-prices notebook: add cross-validation, regularization (Ridge/Lasso), or tree-based models for improved performance.
- For clustering: try DBSCAN or GaussianMixture, or tune KMeans with silhouette scores.
- Create a small script to export essential figures as PNGs for reports.


## Troubleshooting

- Missing package errors: install the package in the environment you're running Jupyter from. Check `which python` / `where python` and confirm `pip` installs into that environment.
- Plotly interactivity in Jupyter: if the 3D plot doesn't render inline, try `pip install ipywidgets` and enable the notebook extensions, or open the generated HTML export.


## License & Contact

This repository is provided for educational/demo purposes. You may reuse the notebooks under the terms of the MIT license (or update if you prefer a different license).

If you want tailored changes (palette, figure export, or converting to a reproducible script), open an issue or contact the repository owner.

---

Thanks for checking this out — run the notebooks and let me know which plot or section you'd like refined next.