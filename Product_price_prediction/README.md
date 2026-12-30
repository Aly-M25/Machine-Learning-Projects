# Product Price Prediction

A machine learning notebook exploring product price prediction from e-commerce events. It compares linear regression models with different feature sets and evaluation splits, and includes a separate logistic regression experiment for predicting event type.

## Project files

- `product_price_prediction.ipynb` — data preparation, modeling, evaluation, and conclusions
- `product_price_prediction.pdf` — notebook export
- `archive/2019-Oct.csv` — data used by the notebook
- `archive/2019-Nov.csv` — additional data included in the folder, currently unused

## Requirements

Python, Jupyter Notebook, pandas, NumPy, and scikit-learn 1.6 or newer (for shuffled GroupKFold).

```bash
python -m pip install jupyter pandas numpy "scikit-learn>=1.6"
```

## Run locally

1. Open a terminal in the project folder.
2. Place `2019-Oct.csv` inside the `archive` folder.
3. Start Jupyter and open the notebook.

```bash
jupyter notebook product_price_prediction.ipynb
```

Run the cells in order. The CSV files are several gigabytes, and the notebook loads the October data into memory. Use a machine with sufficient RAM or reduce the input data for a smaller trial. Results from a subset may differ.

## Regression experiments

The target is `price`. The models use linear regression with preprocessing pipelines.

| Experiment | Evaluation | Features | MAE | R² |
|---|---|---|---:|---:|
| 1 | Chronological 80/20 | Event type, calendar features, past category and brand prices | 150.76 | 0.486 |
| 2 | Chronological 80/20 | Experiment 1 plus past product price | 11.40 | 0.976 |
| 3 | Random 80/20 | Event type, target-encoded brand and category | 151.04 | 0.524 |
| 4 | Random 80/20 | Experiment 3 plus target-encoded product ID | 5.24 | 0.996 |
| 5 | 3-fold GroupKFold by product | Same features as experiment 4 | — | ~0 |

Scores are from the saved notebook. MAE is in the dataset's price units. Chronological experiments calculate training history from earlier rows and map test history from training data. The training median is used as a fallback.

Product identity substantially improves scores when products can appear in both training and evaluation data. Grouped validation produces R² scores near zero on unseen products. The time-based and random experiments also change the feature set, so their scores do not isolate the effect of time features.

## Event-type classification

The notebook also uses logistic regression to predict `view`, `cart`, or `purchase` from price, product ID, category ID, brand, and user session. The saved stratified random split reports 95.9% accuracy and 94.1% weighted F1.

Sessions may appear in both training and test data. Evaluate with a session-grouped split to assess performance on unseen sessions.

## Data handling

The notebook reads selected columns from the October CSV. It handles missing categorical values, uses one-hot or target encoding, and scales numeric features where applicable. Keep large CSV files out of Git unless your repository has an appropriate data storage solution.
