# 🐧 Palmer Penguins: Which model actually wins?

A small, honest model comparison on the Palmer Penguins dataset
(333 penguins, 3 species, 4 measurements).

## Results (stratified 5-fold cross-validation)

| Model | CV accuracy |
|---|---|
| **KNN (k=5, scaled)** | **99.1%** |
| Logistic Regression | 98.8% |
| Random Forest | 97.6% |
| Decision Tree | 95.5% |

The interesting part is not the winner — it's that **complexity buys
nothing here**. The species are almost linearly separable, so simple
models match or beat heavier ones.

## What's in the notebook

- Exploratory pairplot of the four measurements by species
- Fair model comparison: same folds, scaling inside the pipeline
- **Scaling ablation for KNN: 78.4% → 99.1%** — body mass in grams
  otherwise drowns out bill measurements in millimetres
- Out-of-fold confusion matrix
- K-Means (elbow + k=3) vs. true species: Gentoo recovered perfectly,
  Adelie/Chinstrap mostly separated

## Run it

```bash
pip install seaborn scikit-learn pandas matplotlib
jupyter notebook penguins_model_comparison.ipynb
```

Data loads via `seaborn.load_dataset("penguins")`.
