# daily-temperature-prediction-lstm
DeepLearning Task
# Daily Temperature Prediction Using LSTM

## 1. Introduction

This project focuses on implementing Long Short-Term Memory (LSTM), a type of Recurrent Neural Network (RNN), to predict daily minimum temperatures using historical weather data.

Temperature changes over time, and previous temperature records can help identify patterns that may be useful for predicting future values. Since temperature data is recorded sequentially, LSTM is suitable for this project because it can learn patterns from previous observations.

The main objective is to build an LSTM model using Python and TensorFlow, train it with historical temperature data, and evaluate its prediction performance using MAE and RMSE.

## 2. Case Description

Weather conditions can change from one day to another. Understanding previous temperature patterns can be useful when estimating future temperatures.

In this project, an LSTM model is developed to predict the minimum temperature for the next day based on temperature records from the previous 30 days.

The project is carried out through several steps:

1. Collect historical daily temperature data.
2. Explore and prepare the dataset.
3. Normalize the temperature values.
4. Create sequences from the previous 30 days.
5. Build and train an LSTM model.
6. Generate temperature predictions.
7. Evaluate the model and compare the predicted values with actual temperatures.

This project demonstrates how deep learning can be applied to a real-world time-series forecasting problem. However, the prediction is only based on historical temperature data and does not consider other weather factors.

## 3. Data Description

The dataset used in this project is the Daily Minimum Temperatures dataset from Melbourne, Australia, covering the period from 1981 to 1990.

**Dataset Source:**

https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv

**Dataset Information:**

- Location: Melbourne, Australia
- Period: 1981–1990
- Total observations: 3,650 daily records
- Data type: Time-series data
- Target variable: Daily minimum temperature
- Unit: Degrees Celsius (°C)

The dataset contains two columns:

| Column | Description |
|---|---|
| Date | Date of the temperature observation |
| Temp | Minimum temperature recorded on that day in Celsius |

The `Temp` column is used as the main feature for training the LSTM model.

### Data Preprocessing

Before training the model, several preprocessing steps are performed:

- Convert the Date column into datetime format.
- Arrange the records in chronological order.
- Check for missing values.
- Divide the dataset into 80% training data and 20% testing data.
- Normalize the temperature values using MinMaxScaler.
- Create input sequences using a 30-day window.

Each input sequence contains temperature records from the previous 30 days. The model then learns to predict the temperature for the following day.

## 4. Performance Analysis

The model is evaluated using the testing dataset, which contains temperature records that are not used during training.

Two evaluation metrics are used to measure the prediction performance: Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE).

### Mean Absolute Error (MAE)

MAE measures the average absolute difference between the actual temperature and the predicted temperature.

A lower MAE means that the predicted temperatures are closer to the actual values on average.

### Root Mean Squared Error (RMSE)

RMSE measures the prediction error by calculating the square root of the average squared differences between actual and predicted values.

This metric gives more weight to larger prediction errors. A lower RMSE generally indicates better prediction performance.

### Model Configuration

The LSTM model uses the following configuration:

| Parameter | Value |
|---|---|
| Model | LSTM |
| Input window | 30 days |
| LSTM units | 64 |
| Dense layer | 32 units |
| Output layer | 1 neuron |
| Optimizer | Adam |
| Loss function | Mean Squared Error |
| Batch size | 32 |
| Maximum epochs | 100 |
| Early stopping | Patience = 10 |

### Experimental Results

The model performance is measured after completing the training and testing process.

The evaluation results obtained from the experiment are shown below:

| Evaluation Metric | Result |
|---|---:|
| MAE | 1.72°C |
| RMSE | 2.181°C |

The results are also presented through two graphs:

1. **Training Loss vs. Validation Loss:** Shows how the model performs during the training process.
2. **Actual vs. Predicted Temperature:** Compares the model's predictions with the actual temperature values.

### Performance Discussion

Based on the experimental results, the LSTM model achieved an MAE of 1.72°C and an RMSE of 2.181°C.

The MAE result indicates that the average absolute difference between the predicted and actual temperatures is approximately 1.72°C.

Meanwhile, the RMSE result of 2.181°C shows that larger prediction errors have a greater influence on the evaluation score because RMSE gives more weight to larger errors.

These results indicate that the model is able to learn patterns from historical temperature data and generate predictions that are reasonably close to the actual temperatures.

The comparison graph can also help determine whether the model is able to follow the general temperature patterns in the testing dataset.

Although LSTM can learn patterns from historical temperature records, its predictions may not always be accurate. This is because temperature is influenced by other factors, including humidity, rainfall, wind speed, and atmospheric conditions, which are not included in this dataset.

## 5. Coding

The implementation is developed using Python in Google Colab.

### Libraries Used

The following libraries are used in this project:

- **NumPy:** Used for numerical calculations and array operations.
- **Pandas:** Used to load and process the dataset.
- **Matplotlib:** Used to visualize temperature data and model results.
- **TensorFlow/Keras:** Used to build and train the LSTM model.
- **Scikit-learn:** Used for data normalization and model evaluation.

### Implementation Steps

The Python notebook contains the following implementation:

1. Import the required libraries.
2. Load the temperature dataset.
3. Explore and visualize the data.
4. Preprocess and normalize the temperature values.
5. Create sequences using the previous 30 days.
6. Build the LSTM model.
7. Train the model using historical data.
8. Display the training and validation loss.
9. Generate predictions using the testing data.
10. Evaluate the model using MAE and RMSE.
11. Compare actual and predicted temperatures.
12. Predict the temperature for the day following the last available record.

### Google Colab Notebook

The complete Python implementation, including data preprocessing, model training, evaluation, and visualization, is available through the following Google Colab notebook:

**Google Colab:**

https://colab.research.google.com/drive/1hxGT14y42r7w5FDRz3zBKzRf367zEK6l?usp=sharing

The notebook is also included in this repository as:

`Daily_Temperature_Prediction_LSTM.ipynb`

## Conclusion

Through this project, LSTM is implemented to predict daily minimum temperatures using historical time-series data.

The model uses the previous 30 days of temperature records to estimate the temperature for the following day. Based on the experimental results, the model achieved an MAE of 1.72°C and an RMSE of 2.181°C.

The experiment demonstrates how LSTM can learn patterns from sequential data and how its performance can be evaluated using MAE, RMSE, and data visualization.

Overall, this project provides practical experience in applying deep learning to a temperature forecasting problem using Python, TensorFlow, and Google Colab.

## References

1. TensorFlow. *Time Series Forecasting*. https://www.tensorflow.org/tutorials/structured_data/time_series
2. TensorFlow. *Working with RNNs*. https://www.tensorflow.org/guide/keras/working_with_rnns
3. Brownlee, J. *Daily Minimum Temperatures Dataset*. https://raw.githubusercontent.com/jbrownlee/Datasets/master/daily-min-temperatures.csv
