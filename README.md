# Telco Churn Analysis

This repository contains a Jupyter notebook exploring a Telco churn dataset and training models to predict customer churn.

Files:
- `telco_churn.ipynb` - exploratory data analysis and modeling notebook
- `Telco-Churn.csv` - source dataset (small CSV)

Setup:
1. Create and activate a Python virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

Make the project Git-ready and push to GitHub:

```bash
# initialize local repo (run once)
git init
git add .
git commit -m "Initial commit"

# create a GitHub repo (use web UI or `gh` CLI), then add remote and push:
# replace <USERNAME> and <REPO> with your names
git remote add origin https://github.com/<USERNAME>/<REPO>.git
git branch -M main
git push -u origin main
```

If you prefer using the GitHub CLI:

```bash
gh repo create <USERNAME>/<REPO> --public --source=. --remote=origin --push
```

Notes:
- Update `README.md` with a project description and results before sharing.
- If your dataset is large or sensitive, add it to `.gitignore` and use data hosting instead.
