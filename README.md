# Hazardous asteroid prediction

A 2021 classification exercise on NASA's asteroid dataset: predict whether an asteroid is
potentially hazardous (PHA) from its orbital and physical parameters.

- `Hazardous_Asteroid_Prediction.ipynb` compares XGBoost, random forest, SVC and k-nearest
  neighbours, then looks at XGBoost feature importance and SHAP values.
- `astrodataset.ipynb` is a logistic-regression version with scaling and class balancing.

The models score close to 100% on the test set. That is less impressive than it looks: a PHA
is defined by its minimum orbit intersection distance (`moid`) and absolute magnitude (`H`),
as the notebook explains under "Why so great?". The main notebook drops those two columns, but
the orbital elements it keeps (such as perihelion distance `q` and eccentricity `e`) carry much
of the same information, and `astrodataset.ipynb` keeps them. The parallel-coordinates cell near
the end of the main notebook fails because it asks for `moid` and `H` after they were dropped.

The data is not included; the notebooks read a local `dataset.csv` of asteroids and their
orbital parameters.

This repository is archived and no longer maintained.
