# Falcon 9 First-Stage Landing Prediction

**Business question:** SpaceX prices launches far below competitors because it reuses the first stage. If you can predict whether that stage will land, you can estimate a launch's true cost, which is what a rival bidding against SpaceX needs to know.

![Launch dashboard](Interactive%20Dashboard%20with%20Plotly%20Dash/dashboard-overview-1.png)

---

## The short answer

Landing success is predictable from public launch data: launch site, payload mass, orbit and flight number. A tuned **logistic regression predicts landing outcomes with 83% accuracy** on held-out launches, and success rates climb steadily over time as SpaceX iterates.

| Model | Cross-validation accuracy | Test accuracy |
|---|---:|---:|
| Logistic regression | 84.6% | **83.3%** |
| Support vector machine | 84.8% | 83.3% |
| K-nearest neighbours | 84.8% | 83.3% |
| Decision tree | 87.5% | 83.3% |

Logistic regression is the pick: same test accuracy, simplest to explain. The test set is small (18 launches), so treat the ranking as indicative.

## How I got there

| Step | What I did | Where |
|---|---|---|
| Collect | SpaceX REST API, plus scraping launch records from Wikipedia | `api collection/`, `webscraping/` |
| Clean | Missing values, type fixes, landing-outcome labels, feature engineering | `Data Wrangling/` |
| Explore | SQL queries on SQLite, then charts on payload, orbit, site and year | `EDA/`, `EDA VISUALISATION/` |
| Map | Interactive Folium map of launch sites and their proximity to coast, rail and cities | `Interactive Visual Analytics with Folium lab/` |
| Dashboard | Plotly Dash app: success rate by site and by payload range | `Interactive Dashboard with Plotly Dash/` |
| Predict | Four classifiers tuned with GridSearchCV, compared on a held-out set | `Machine Learning Prediction lab/` |

<p>
<img src="Interactive%20Dashboard%20with%20Plotly%20Dash/dashboard-success-rate.png" width="49%" alt="Success rate by site">
<img src="Interactive%20Dashboard%20with%20Plotly%20Dash/dashboard-payload-range.png" width="49%" alt="Payload vs outcome">
</p>

## Run it

```bash
pip install pandas numpy matplotlib seaborn plotly dash folium scikit-learn requests beautifulsoup4
cd "Interactive Dashboard with Plotly Dash" && python spacex-dash-app.py   # open http://127.0.0.1:8050
```

The notebooks run in order from data collection to prediction. The Folium map is also saved as HTML in its folder.

**Built with:** Python · pandas · SQL (SQLite) · scikit-learn · Plotly Dash · Folium · BeautifulSoup

---

Completed as the capstone of the IBM Data Science Professional Certificate. Launch data is public, from the SpaceX API and Wikipedia.

Darshil Shethia · [LinkedIn](https://www.linkedin.com/in/darshildipenshethia/)
