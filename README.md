# Formula 1 Results, 1950 to 2024

Race results in CSV files that are ready to analyze, and a small rice grain data set used in a class.

## What it is

Every Formula 1 World Championship race from 1950 to 2024, split into tables that can be joined together.

## Why it is useful

Formula 1 is a good subject for learning data analysis. The questions are easy to understand, the data is large enough to be interesting, and the tables have to be joined, as they do in real work.

## Files

| File | One row for each | Rows |
|---|---|---|
| `results.csv` | driver in each race, with grid, finish, points and laps | 26,519 |
| `races.csv` | race, with year, round, circuit and date | 1,125 |
| `drivers.csv` | driver | 859 |
| `constructors.csv` | team | 212 |
| `circuits.csv` | circuit | 77 |
| `grain-training.csv` | rice grain, with seven measurements and its variety | 3,048 |
| `grain-holdout.csv` | rice grain with no variety given, for testing a model | 762 |

## How the tables connect

- `results.raceId` matches `races.raceId`
- `results.driverId` matches `drivers.driverId`
- `results.constructorId` matches `constructors.constructorId`
- `races.circuitId` matches `circuits.circuitId`

Two things to know: a value of `\N` means missing, and a `grid` of 0 means that the driver started from the pit lane.

## What you need

- Python 3.10 or newer
- pandas: `pip install pandas`

## Try it

```python
import pandas as pd

results = pd.read_csv("results.csv")
races = pd.read_csv("races.csv")[["raceId", "year"]]
data = results.merge(races, on="raceId")

pole = data[data["grid"] == 1]
print((pole["positionOrder"] == 1).mean())  # share of races won from pole: about 0.42
```

## Projects that use this data

- [F1 Pole Advantage, F1 Team Dominance and Rice Grain Shapes](https://github.com/cedizone/data-analysis-lab)
- [F1 Podium Predictor and Rice Grain Classifier](https://github.com/cedizone/machine-learning-lab)

I collected these public data sets for practice. They are not my own measurements, so check the terms of the original sources before using them commercially.

---

More of my work: [ebenezermensah.com](https://ebenezermensah.com/projects/)
