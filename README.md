# Weather Temperature Prediction with SimpleRNN

This project builds a TensorFlow/Keras `SimpleRNN` model that predicts the next day's mean temperature from the previous 14 days of multivariate daily weather observations.

## Dataset

The notebook automatically downloads the Kaggle **Daily Climate Time Series Data** dataset (`sumanthvrao/daily-climate-time-series-data`) with KaggleHub. It uses:

- Mean temperature (target and input feature)
- Humidity
- Wind speed
- Mean pressure, when available

## Workflow

1. Load and explore the daily weather data.
2. Plot temperature over time and handle missing values.
3. Split data chronologically into 70% training, 15% validation, and 15% test sets.
4. Fit `MinMaxScaler` only on training data.
5. Build 14-day multivariate input sequences.
6. Train a Keras `SimpleRNN` regression model with early stopping and checkpointing.
7. Evaluate using RMSE, MAE, and R².
8. Plot predicted versus actual test temperatures.
9. Produce a recursive seven-day temperature forecast.

## Running in Google Colab

1. Upload the `.ipynb` file to Google Colab.
2. Select **Runtime → Run all**.
3. Wait until every cell finishes.
4. Download the executed notebook using **File → Download → Download .ipynb**.

The dataset and the saved `.keras` checkpoint do not need to be uploaded to GitHub.
