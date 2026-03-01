# Stroke Prediction

A small project that explores stroke risk prediction from clinical and demographic data using machine learning and deep learning methods.

Purpose: develop reproducible experiments and models to predict stroke occurrence and evaluate model performance on an imbalanced medical dataset.

## Project structure
- `notebooks/` : Jupyter notebooks (analysis, experiments)
- `src/`       : Python modules and helper scripts
- `data/`      : Raw and processed datasets (do not commit large files)
- `models/`    : Saved model artifacts
- `reports/`   : Figures and generated reports
- `requirements.txt` : Python dependencies

## Setup
1. Create a virtual environment (Windows PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Launch JupyterLab / Notebook:

```powershell
jupyter lab
# or
jupyter notebook
```

## Notes
- The `Stroke_Prediction.ipynb` has been moved into the `notebooks/` folder. Update any local paths if needed.
- Add large data files to `data/` and avoid committing them to git; use `.gitignore` to exclude them.

If you want, I can move the notebook into `notebooks/` now and update any paths.
