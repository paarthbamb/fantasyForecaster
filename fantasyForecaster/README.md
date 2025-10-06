# fantasy football performance forecaster

developed independently by ayo

this project actually scrapes player stats from espn's public fantasy api, builds simple usage-trend and matchup features, and trains a linear regression model to predict weekly ppr fantasy points. it also creates correlation heatmaps and an actual-vs-predicted scatter to help explore how matchup rank and usage trends relate to fantasy output.

## requirements
- python 3.8+
- requests
- pandas
- numpy
- scikit-learn
- matplotlib
- seaborn
- joblib

install with:

```bash
pip install requests pandas numpy scikit-learn matplotlib seaborn joblib
```

## usage

run from the repo folder:

```bash
python fantasy_football_forecaster.py --season 2024 --week 1 --out ff_models
```

- outputs a trained linear regression model, scaler, report.json and plots in the `--out` folder.

## notes
- the script tries to fetch defensive ranking info for opponents; if that endpoint is not available it will impute medians.
- espn's public api structure varies over time; small field-name changes may require slight adjustments.
- this is a student project baseline; it's intentionally simple and easy to interpret.
