# F1 Race Result Predictor

Predicts podium finishes using only pre-race information (2003-2024).

## Approach
- Data: Kaggle F1 World Championship dataset
- Features: grid position, driver and team rolling form (shifted so a race never sees its own result), experience
- Time-based split: train 2003-2021, validate 2022-2024

## Results
| Model | Podium AUC |
|---|---|
| Grid only | 0.914 |
| Random Forest | 0.934 |
| XGBoost | 0.936 |

Winner picked correctly: 35/68 races, equal to the pole-sitter baseline.

![Feature importance](feature_importance.png)

## Takeaways
- Qualifying dominates. Form features add a small gain.
- Fixed a leakage bug: teammates' results from the same race were leaking into team form.

## Run it
pip install -r requirements.txt, download the Kaggle dataset into data/, run notebook.ipynb