# Air Quality Sensor Fault Prediction

This project looks at readings from an air quality monitor that has two PM2.5 sensors, and builds a model to predict when the readings are faulty.

## Data
297,177 readings from 15 October 2021 to 21 January 2022. Each row has two PM2.5 readings, temperature, relative humidity, and Offset_fault (0 or 1). About 37 percent of rows are flagged as faults.

## What is in this repository
- `Air_Sensors_EDA.ipynb`: exploratory data analysis
- `Air_Quality_Model.ipynb`: baseline and decision tree models
- `train.csv`: the air sensors dataset used
- `requirements.txt`: the Python libraries needed

## Main findings
- Weather and time of day do not explain the fault flag.
- In fault rows, Sensor2 reads about 7 lower than Sensor1.
- A few large single-sensor spikes are not flagged as faults.

## Models
| Model | Accuracy | F1 |
|---|---|---|
| Linear regression (baseline) | 0.870 | 0.805 |
| Decision tree (depth 10) | 0.932 | 0.908 |

The decision tree caught about 90 percent of real faults against about 73 percent for the baseline. It relied mostly on the gap between the two sensors.

## How to run
1. Install the libraries with `pip install -r requirements.txt`
2. Make sure `train.csv` is in the same folder as the notebooks
3. Open the notebooks in Jupyter and run all cells

## Limitations
The data was split at random, so scores may be slightly optimistic. The meaning of Offset_fault is not documented in the data file.
