# Commodity Price Predictor 📈

This project uses time series analysis to forecast the prices of various essential commodities across different geographical zones in India. It leverages the **SARIMA (Seasonal AutoRegressive Integrated Moving Average)** model to predict prices for the next 90 days, providing valuable insights for consumers, farmers, and policymakers.



---

## 🌟 Features

* **Wide Commodity Coverage**: Forecasts prices for 22 essential items including oils, grains, pulses, and vegetables.
* **Zonal Forecasting**: Provides specific predictions for 5 different geographical zones of India (North, South, East, West, North-East).
* **Time Series Modeling**: Employs the powerful **SARIMA** model to capture historical trends and seasonality in price data.
* **3-Month Forecast**: Generates a 90-day (3-month) price forecast for any given commodity and zone combination.
* **Data Visualization**: Plots the forecasted prices along with upper and lower confidence intervals for clear and easy interpretation.
* **Efficient Pre-computation**: Features a system to batch-train models for all commodity-zone pairs and save the forecasts. This allows for instant retrieval without needing to retrain the model on every request.

---

## 🛠️ How It Works

The prediction process follows these steps:

1.  **Data Loading & Preprocessing**: The system loads historical daily price data for a specific commodity-zone pair. The data is cleaned, and the date column is set as a time series index to prepare it for modeling.

2.  **SARIMA Model Training**: A SARIMA `(p,d,q)(P,D,Q,s)` model is trained on the historical data. The model is configured with a seasonal period of 12 to identify and learn from monthly seasonal patterns in the price data.

3.  **Forecasting & Serialization**: The trained model is used to predict price values for the next 90 days. The resulting forecast DataFrame, which includes the mean forecast and confidence intervals, is saved as a **`.pkl`** file for quick access later.

4.  **Batch Training**: The notebook automates the process by looping through all 22 commodities and 5 zones, training and saving a unique forecast for each of the 110 combinations.

5.  **User Interaction**: A user can input a commodity and a zone to instantly load the corresponding pre-computed forecast and view the results in both tabular and graphical format.

---

## 💻 Technologies Used

* **Python**: Core programming language.
* **Pandas**: For data manipulation, preprocessing, and analysis.
* **Statsmodels**: For implementing the SARIMA time series model.
* **Matplotlib**: For plotting and visualizing the forecast data.
* **Pickle**: For model/forecast serialization (saving and loading).
* **Google Colab**: The project is designed to run in a Google Colab environment, utilizing Google Drive for data storage.

---

## 📊 Dataset

The model is trained on a time series dataset of daily commodity prices. To use this notebook, your dataset should be structured as follows:

* A main directory (e.g., `sih_dataset`).
* Inside, sub-directories for each commodity type (e.g., `oils`, `grains`, `pulses`).
* Inside the type-specific folders, individual CSV files for each commodity-zone pair.
* The naming convention for the files must be `commodity_zone.csv` (e.g., `wheat_north.csv`, `onion_south.csv`).
* Each CSV file should contain at least two columns: `date` and `value`.

---

## 🚀 How to Use

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/Srahaman33/comodity-price-predictor.git](https://github.com/Srahaman33/comodity-price-predictor.git)
    ```

2.  **Set Up Your Dataset:**
    * Create a dataset on your Google Drive that follows the structure described in the **Dataset** section.
    * Upload your CSV files to the appropriate folders.

3.  **Run in Google Colab:**
    * Open the `price_prediction.ipynb` notebook in Google Colab.
    * Update the `base_path` variable in the fifth code cell to point to your dataset's location in Google Drive. For example:
        ```python
        base_path = '/content/drive/MyDrive/MyData/sih_dataset'
        ```
    * Also ensure the `sarima_models` directory path is correct.

4.  **Execute the Notebook:**
    * Run the notebook cells sequentially.
    * The first full run will execute `train_and_save_all_models()`, which trains and saves a forecast for every commodity. This may take a significant amount of time.
    * In the final cell, you will be prompted to enter a `commodity` and a `zone`. Provide the inputs to see the forecast.

5.  **View Results:**
    * The notebook will print a table with the forecasted prices for the next 90 days and display a plot of the forecast.
    * On subsequent runs, the pre-computed `.pkl` files will be loaded, providing results instantly.
