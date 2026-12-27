# Heart Disease Bias Audit

Code for my English paper looking at bias in medical datasets, using the Kaggle Heart Failure Prediction dataset (`heart.csv`).

## What's in here
- `heart_analysis.ipynb`: loads the data, checks for weird values, trains a Random Forest model, and splits the accuracy by sex.

## What I found
- **Overall accuracy:** around 88% on the 80/20 split.
- **Gender split:** there are way more men than women in the dataset (146 men vs. 38 women in my test split—update if your new run gave different numbers).
- **Bad data:** some rows have `0` listed for `Cholesterol`, which isn't physically possible and shows there are gaps in the data.

## How to run it
1. Make sure you have `pandas`, `numpy`, and `scikit-learn` installed (`pip install pandas numpy scikit-learn`).
2. Put `heart.csv` in the same folder as `heart_analysis.ipynb`.
3. Open the notebook and run all cells.
