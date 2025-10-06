# fantasy football performance forecaster

this project scrapes live player stats from espn’s fantasy football api and trains a linear regression model to predict weekly ppr fantasy points. it also visualizes correlations between matchup rank, usage trends, and projected fantasy output using matplotlib and seaborn.

### tech stack
- python  
- scikit-learn  
- pandas  
- matplotlib + seaborn  
- espn public api

### what it does
- collects and cleans live espn fantasy football data  
- engineers usage and matchup features  
- trains a linear regression model to predict ppr fantasy scores  
- evaluates model performance (rmse, r²)  
- visualizes correlations and prediction accuracy

### usage
run the script directly with:
```bash
python fantasy_football_forecaster.py
```

make sure to install dependencies first:
```bash
pip install requests pandas numpy scikit-learn matplotlib seaborn joblib
```

### notes
espn’s api sometimes changes field names or rate limits requests, so if you get errors while scraping, try again or adjust the json keys in the fetch function.

### credits
created independently by paarth bamb
