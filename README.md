# NYC Taxi Demand, Hotspots & Unusually Slow Trips

Where do New Yorkers hail taxis, how does pickup activity change after dark, and how well can we predict demand an hour ahead?

This project analyzes **1.44 million taxi trips** from January through June 2016. On the final 14 days of data, a gradient boosting model reduced mean absolute error by **46.7%** compared with using the previous hour’s pickup count.

[Explore the notebook](./nyc_taxi_data_mining_osm.ipynb) · [Run the analysis](#run-the-analysis) · [Data sources](#data-sources)

## What changes after dark?

One area stood out. In DBSCAN zone 8, the dataset recorded **1,195 daytime pickups** and **4,098 nighttime pickups**. Daytime covers 14 hours and nighttime covers 10. Accounting for that difference, the pickup rate was **4.8 times higher at night**.

| Pickup zone | Day, 06:00–19:59 | Night, 20:00–05:59 | Night rate vs. day rate |
| --- | ---: | ---: | ---: |
| Zone 0 | 889,059 | 437,846 | 0.69× |
| Zone 8 | 1,195 | 4,098 | 4.80× |
| Zone 9 | 1,001 | 1,619 | 2.26× |

These are counts across the six-month sample. Zone numbers refer to clusters learned from pickup coordinates. They do not correspond to official NYC taxi zone IDs.

The notebook uses two approaches to find hotspots.

- **K-Means** groups cells in a 30 × 30 grid by pickup volume. The highest-demand group contained three cells by day with `k = 3` and four by night with `k = 4`.
- **DBSCAN** groups nearby pickup coordinates using a 300-metre radius and a minimum of 80 samples. It found 10 zones in a sample of 150,000 pickups. A BallTree then assigned each trip to the nearest clustered sample point within 300 metres, leaving 28,765 trips unassigned.

## Forecasting hourly pickups

The model predicts the next hour’s pickup count for each zone. It uses counts from 1, 24 and 168 hours earlier, rolling averages over the previous 3 and 24 hours, calendar features and daily Central Park weather observations.

| Metric | Saved result |
| --- | ---: |
| Previous-hour baseline MAE | 5.89 pickups per zone per hour |
| Gradient boosting MAE | **3.14 pickups per zone per hour** |
| Gradient boosting RMSE | 9.24 pickups per zone per hour |
| Pooled R² | 0.989 |

The test period covers **June 17–30, 2016**. Each prediction uses the latest observed counts available up to the previous hour. The 3,696 test rows cover 336 hours across 10 zones and one group for unassigned trips.

Two details matter when interpreting these scores.

- Zone 0 contains **93.8% of clustered trips**. The pooled R² can hide differences in performance across smaller zones.
- The notebook learns the zones from the full period and uses observed daily weather. A live forecast would need zones learned from training data and weather information available at prediction time.

## Detecting unusually slow trips

An Isolation Forest flagged 14,272 unusual trips. Of those, **700 trips** had an estimated speed more than 30% below the median for the same pickup zone, hour and weekday/weekend category.

The speed estimate uses straight-line distance between pickup and drop-off coordinates. These trips are candidates for investigating delays. The data cannot establish whether traffic, a detour or an extended stop caused a particular delay.

## Explore the maps

Open the notebook in Jupyter or Google Colab to interact with the Folium maps. Select a marker to inspect the pickup count or speed deviation. If street tiles appear grey, turn off **Streets** to reveal the embedded NYC borough outlines.

## Run the analysis

### Data sources

Place both extracted CSV files in the same directory as the notebook. The recorded run retained **1,443,119 of 1,458,644 trips** after cleaning.

| File expected by the notebook | Download |
| --- | --- |
| `train.csv` | [NYC Taxi Trip Duration on Kaggle](https://www.kaggle.com/competitions/nyc-taxi-trip-duration/data) |
| `weather_data_nyc_centralpark_2016(1).csv` | [Weather Data in New York City, 2016 on Kaggle](https://www.kaggle.com/mathijs/weather-data-in-new-york-city-2016/data) |

If the weather filename lacks `(1)`, rename it to match the table or edit the path in Section 1.7. The weather dates use day-month-year order.

### Google Colab

1. Upload `nyc_taxi_data_mining_osm.ipynb` to [Google Colab](https://colab.research.google.com/).
2. Upload both CSVs to the runtime through the **Files** panel.
3. Select **Runtime → Run all**. The spatial clustering and anomaly detection cells can take several minutes.

### Local Jupyter

From the directory containing the notebook and both CSVs, run the following commands in a Python environment.

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scikit-learn folium branca
python -m jupyterlab nyc_taxi_data_mining_osm.ipynb
```

Run the cells in order. To reproduce the main results, check that the weather merge retains 1,443,119 rows and that the forecast test set contains 3,696 rows.

The maps use borough boundaries from the NYC Department of City Planning and optional street tiles from [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).
