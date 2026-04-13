#  Short-Term Energy Forecasting

## LSTM vs Temporal Fusion Transformer (TFT) with Weather & Exogenous Features

---

##  Project Overview

This project focuses on **short-term electricity demand forecasting** using advanced deep learning models and exogenous variables.

The goal is to build accurate predictive models by combining:

*  Time series modeling
*  Weather data (temperature, irradiation)
*  Deep learning architectures (LSTM & TFT)

---

##  Objectives

* Analyze and preprocess energy demand data
* Extract **seasonal patterns** using clustering techniques
* Engineer meaningful features (temporal & exogenous)
* Train and compare:

  * 🔹 LSTM (Long Short-Term Memory)
  * 🔹 TFT (Temporal Fusion Transformer)
* Evaluate model performance using multiple metrics
* Understand the impact of external variables on predictions

---

##  Dataset

* Energy consumption time series (hourly or sub-hourly)
* Weather-related features:

  * Temperature 🌡️
  * Solar irradiation ☀️

---

##  Methodology

###  Data Preprocessing

* Handling missing values
* Normalization / scaling
* Time indexing and resampling

###  Feature Engineering

* Temporal features:

  * Hour, day, month
* Cyclical encoding:

  * sin/cos transformations
* Exogenous variables:

  * Weather data integration

---

###  Pattern Extraction

* K-Means clustering to identify **representative load profiles**
* Evaluation using:

  * Silhouette Score
  * Davies-Bouldin Index
  * Calinski-Harabasz Score

---

##  Models

###  LSTM

* Sequential deep learning model for time series
* Captures temporal dependencies
* Architecture:

  * Bidirectional LSTM
  * Dropout layers
  * Dense output

---

###  Temporal Fusion Transformer (TFT)

* Attention-based model for time series forecasting
* Handles:

  * Static features
  * Time-varying inputs
  * Interpretability (attention weights)

---

##  Evaluation Metrics

* Mean Absolute Error (MAE)
* Mean Squared Error (MSE)
* Root Mean Squared Error (RMSE)
* R² Score

---

##  Results

* LSTM provides strong baseline performance
* TFT improves:

  * Long-term dependencies
  * Interpretability
* Exogenous variables significantly enhance accuracy

---

## 🛠️ Technologies

* Python 
* Pandas, NumPy
* Scikit-learn
* TensorFlow / Keras
* Matplotlib, Seaborn

---

##  How to Run

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
pip install -r requirements.txt
jupyter notebook
```

---

##  Future Work

* Hyperparameter optimization
* Add more external data (holidays, economic indicators)
* Deploy model (API / dashboard)
* Explore advanced models (Transformers, XGBoost, Prophet)

---

##  Author

**Mohamed Ouazze**

---

##  License

For academic and research purposes only.
