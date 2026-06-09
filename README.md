Titanic Survival — End-to-End ML Pipeline

This repository contains a Jupyter notebook that builds and evaluates models to predict Titanic survival.

Files of interest
- `titanic-survival-end-to-end-ml-pipeline.ipynb` — main notebook (preprocessing, EDA, models, CV, tuning, ensemble)
- `titanic/` — dataset files (train.csv, test.csv, gender_submission.csv)
- `voting_model.joblib` — saved ensemble model (created by the notebook)

Quick setup
1. Create and activate a Python environment (recommended):

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
# or cmd
.\.venv\Scripts\activate.bat
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open the notebook:

```bash
code titanic-survival-end-to-end-ml-pipeline.ipynb
# or
jupyter notebook titanic-survival-end-to-end-ml-pipeline.ipynb
```

Create a GitHub repository and push
1. On GitHub, create a new empty repository (do NOT initialize with a README).
2. In this project folder run:

```bash
git init
git add .
git commit -m "Initial commit: Titanic survival pipeline"
# add remote (replace URL with your repo)
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

Notes
- If your dataset is large or you want to keep data private, do NOT push the `titanic/` folder — add it to `.gitignore` and provide instructions to download it instead.
- To include dataset, ensure you have permission to publish it.
