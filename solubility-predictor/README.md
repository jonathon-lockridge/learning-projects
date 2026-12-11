# Solubility Predictor

I built a machine learning model that predicts how well a molecule dissolves in water (aqueous solubility, logS) from four molecular descriptors.

## What I did
- Loaded the Delaney solubility dataset (1,144 molecules)
- Split the data into a training set (80%) and a test set (20%)
- Trained two models: Linear Regression and Random Forest
- Compared them using mean squared error (MSE) and R²
- Plotted predicted vs. experimental logS

## Results
| Model | Test MSE | Test R² |
|---|---|---|
| Linear Regression | 1.021 | 0.789 |
| Random Forest | 1.408 | 0.709 |

Linear Regression did better on the test set than Random Forest. I think this is because my Random Forest is very shallow (max_depth=2), so it can't capture much detail.

## Beyond the tutorial: feature importance
Most important was MolLogP (importance ~0.99). Molecular weight played a minor role. The remaining two descriptors were not used. Oil-soluble compounds dissolve poorly in water, so the greater the MolLogP value, the less soluble a compound becomes.

My Random Forest restricts each tree to asking just 2 questions (max_depth=2), so the model mostly relies on the best single descriptor. A deeper Random Forest could distribute the importance more equally.

## What I learned
- Feature importance demonstrated which inputs truly matter. One descriptor (MolLogP) did almost all the work, and the chemistry explains why: oily molecules don't mix with water.
- Some changes only stick if you save them.
'df_models.reset_index(drop=True)' didn't change my table until I wrote 'df_models = df_models.reset_index(drop=True)'.

## Tools
Python, pandas, scikit-learn, matplotlib, Google Colab

## Credits
- Tutorial: [Data Professor, "Build your first machine learning model in Python"](https://www.youtube.com/watch?v=29ZQ3TDGgRQ)
- Data: Delaney, J. S. (2004). ESOL: Estimating Aqueous Solubility Directly from Molecular Structure. *Journal of Chemical Information and Computer Sciences*, 44(3), 1000–1005.
