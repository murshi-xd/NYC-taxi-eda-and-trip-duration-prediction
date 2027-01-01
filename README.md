# NYC taxi trip duration prediction

An analysis of all 10.9 million yellow taxi trips in New York City in January 2016, and a model that predicts how long a trip will take.

**Result:** the best model, XGBoost, is off by 3.2 minutes on average, and 81% of its predictions are within 5 minutes.

## Model results

Each model was trained on 800,000 trips and tested on 200,000 others, using distance, pickup hour, weekday, passenger count, vendor and rate code.

| Model | R² | RMSE (minutes) | Average error (minutes) |
|---|---|---|---|
| Baseline: always guess the average | 0.00 | 10.12 | 7.19 |
| Linear regression | 0.66 | 5.92 | 4.01 |
| Random forest | 0.74 | 5.16 | 3.30 |
| **XGBoost** | **0.75** | **5.03** | **3.21** |

<img src="images/actual_vs_predicted.png" alt="Scatter plot of actual and predicted trip durations. Most points are close to the perfect prediction line, and longer trips are often underestimated." width="480">

## What the data shows

- **Busiest times:** 6 pm and 7 pm, and Fridays
- **Longest trips:** around 3 pm, and on Tuesdays and Thursdays
- **Shortest trips:** at 6 am, and at weekends
- **Blizzard:** trips fell to about 77,000 on Saturday 23 January, compared with a Friday average of 390,000

<img src="images/duration_by_hour.png" alt="Line chart of average trip duration by pickup hour, lowest at 6 am and highest at 3 pm." width="640">

## A mistake I fixed

The first version of this project reported a perfect R² of 1.00. That was target leakage: the features were chosen by column position, and accidentally included the trip duration and the average speed calculated from it. The models had been given the answer.

Features are now chosen by name, and limited to what could be known before a trip starts. The notebook also checks that the leaked columns are left out. The scores are lower, but they are real.

[The original coursework presentation](docs/coursework_presentation.pptx) is kept as it was submitted, so its model results are out of date.

## Run it

You need Python 3.11. On a Mac, XGBoost also needs OpenMP: `brew install libomp`.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdir -p data
curl -o data/yellow_tripdata_2016-01.parquet https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2016-01.parquet
jupyter notebook taxi_trip_duration.ipynb
```

The data file is 151 MB. Running the whole notebook takes about 4 minutes on a Mac with 8 cores and 16 GB of memory.

## Limitations

- **Distance:** the model uses the distance actually driven. Before a real trip you would only have the planned route's distance, so live results could be slightly worse.
- **Long trips:** the model underestimates trips of over an hour by about 25 minutes on average.
- **One month only:** results may not apply to other seasons, and this month included a blizzard.
- **Invalid trips removed:** 1.2% of trips were left out, such as those with no distance, or lasting under a minute or over 3 hours.

## Next steps

Add pickup and drop-off zones, weather and traffic, then test the model on a later month.

## Data and licence

Data: [NYC Taxi and Limousine Commission trip records](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page). Code: [MIT](LICENSE).
