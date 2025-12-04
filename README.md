IoT Anomaly Detection
Problem Overview

This project builds an end-to-end anomaly detection system for IoT time-series data using a real AWS EC2 CPU utilization dataset from the Numenta Anomaly Benchmark (NAB). The goal is to automatically identify unusual sensor patterns that may indicate performance issues or maintenance needs. Since real anomaly labels are limited, we focus on unsupervised learning.

Approach

The pipeline loads the dataset, handles missing values and outliers, creates rolling statistical features, splits data into train/test sets, scales features, trains two different anomaly detection models, and visualizes the results.

Data Preparation & Feature Engineering

Data is cleaned using forward/backward fill and quantile clipping. Rolling features (mean, standard deviation, min, max, and rolling difference) are added to capture local time-series behavior. Values are standardized to improve model performance.

Models

Two approaches are used:

Isolation Forest: Detects points that are easier to isolate in feature space. It works well for spike anomalies and is fast to run.

LSTM Autoencoder: Learns to reconstruct normal sequences and flags high reconstruction error as anomalies. It captures temporal behavior effectively.

Thresholds are selected using quantiles for both models.

Results & Insights

Isolation Forest is fast and handles sharp changes well, while the LSTM Autoencoder performs better on gradual or sequence-based anomalies. Visual evaluation confirms that both models detect unusual CPU utilization patterns. A hybrid strategy is recommended for real-world systems.

Limitations

No explicit anomaly labels are included in the dataset, so evaluation is mostly visual and threshold-based. Model performance depends on parameter tuning and feature choices.

Future Work

Possible improvements include using labeled datasets, transformer-based time-series models, seasonal decomposition, and deployment with dashboards for real-time alerts.

