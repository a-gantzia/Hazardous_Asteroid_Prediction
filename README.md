# Hazardous asteroid prediction

A 2021 classification exercise on NASA's asteroid dataset: predict whether an asteroid is
potentially hazardous (PHA) from its orbital and physical parameters.

- `Hazardous_Asteroid_Prediction.ipynb` compares XGBoost, random forest, SVC and k-nearest
  neighbours, then looks at XGBoost feature importance and SHAP values.
- `astrodataset.ipynb` is a logistic-regression version with scaling and class balancing.

All models score close to 100% on the test set. That is expected rather than impressive: a PHA
is defined by two of the input features (minimum orbit intersection distance, `moid`, and
absolute magnitude, `H`), so the models mostly relearn the definition. The notebook discusses
this under "Why so great?". The parallel-coordinates cell near the end fails because it uses
columns dropped earlier.

The dataset is not included; the notebooks expect the Kaggle "NASA: Asteroids Classification"
CSV.

This repository is archived and no longer maintained.
