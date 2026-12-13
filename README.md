# Ocean Temperature Prediction

Predicting seawater temperature (`T_degC`) from oceanographic and weather measurements in the CalCOFI bottle and cast data (March 1949 to May 2021), using regression models in scikit-learn.

## Dataset

| File | Contents | Shape (rows × columns) |
|---|---|---|
| `194903-202105_Bottle.csv` | Water sample measurements: depth, temperature, salinity, oxygen, nutrients | 895,371 × 62 |
| `194903-202105_Cast.csv` | Sampling event details: date, position, weather | 35,644 × 61 |
| `Ocean_Dataset.csv` | Merged output, created by the notebook | 895,371 × 122 |

The two source files are joined on `Cst_Cnt` (many bottles to one cast). The data files are too large to include in the repository. Download the CSVs from [CalCOFI](https://calcofi.org) and place them beside the notebook.

## Workflow

1. Load both CSVs with `latin1` encoding and merge them.
2. Drop identifier, text, quality and other unused columns, including `R_TEMP`, `STheta` and `O2Sat` to reduce data leakage.
3. Remove rows with no temperature value (884,402 rows remain).
4. Fill missing numeric values with the column median.
5. Standardize the 61 features.
6. Apply PCA, keeping 98% of the variance (35 components).
7. Split 80/20 into training and test sets (`random_state=42`).
8. Train and score the regression models.

## Results

| Model | Test R² |
|---|---|
| Decision Tree | 0.956 |
| K-Nearest Neighbors | 0.935 |
| Linear Regression | 0.836 |

A Random Forest model is included in the notebook but commented out, so it has no score.

## Limitations

These scores are likely optimistic and should be treated as preliminary.

- **Possible target leakage:** `R_Sal` is still a feature and has a 0.96 correlation with `T_degC`. Its values suggest it is a quantity derived from temperature rather than a salinity reading.
- **Preprocessing before splitting:** median filling, scaling and PCA are fitted on the full dataset, including test rows.
- **Related samples across the split:** bottles from the same cast can appear in both training and test sets.
- **Single metric:** only R² on one split is reported, with no MAE, RMSE or cross-validation.

## Getting started

```bash
pip install numpy pandas scikit-learn jupyter
jupyter notebook Ocean_Temp_Project.ipynb
```


- Use a scikit-learn `Pipeline` so preprocessing is fitted on training data only.
- Split by cast or cruise (`GroupShuffleSplit`).
- Add MAE, RMSE and cross-validation, and run the Random Forest model.
