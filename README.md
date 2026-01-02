# Stock Prices Anomaly Detection using Deep Learning

This project explores advanced techniques for financial data analysis and anomaly detection. It transitions from traditional statistical methods like Principal Component Analysis (PCA) to deep learning architectures, specifically LSTM Autoencoders, to identify "rare events" or sudden price changes in the stock market.

## 🚀 Project Overview

The project is divided into two primary phases:

### Part A: Stock Market Analytics with PCA
- **Technique:** Principal Component Analysis (PCA).
- **Goal:** Analyze the S&P 500 stock prices of various companies to identify principal components that explain the highest variance.
- **Key Insight:** Understanding the dominant factors driving market movements and visualizing stock clusters using T-SNE.

### Part B: Anomaly Detection with LSTM Autoencoder
- **Model:** LSTM Autoencoder (Long Short-Term Memory).
- **Architecture:** An encoder-decoder structure designed to learn the compressed representation of time-series data.
- **Logic:** The model learns the "normal" patterns of the S&P 500 Index. When the reconstruction error (loss) exceeds a predefined threshold, the data point is flagged as an anomaly.
- **Results:** Successfully identified market turbulence and outliers corresponding to real-world financial events.

## 🛠️ Tech Stack

- **Language:** Python
- **Libraries:** TensorFlow, Keras, Scikit-learn, Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn

## 📊 Key Findings

* **PCA:** Effectively reduced dimensionality but was less sensitive to complex, non-linear temporal anomalies.
* **T-SNE:** Provided superior 2D visualization for identifying outliers in stock clusters.
* **LSTM Autoencoder:** Proven to be highly effective for unsupervised, temporal anomaly detection, capturing dependencies that traditional methods miss.

## 📂 Dataset

The project utilizes historical S&P 500 data:
1. `prices.csv`: Individual company stock prices.
2. `SPY.csv`: S&P 500 Daily Index time series.

