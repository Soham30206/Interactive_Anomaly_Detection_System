Interactive Anomaly Detection System Using Isolation Forest

Project Overview

This project is an interactive web-based anomaly detection application developed using Python, Flask, and the Isolation Forest machine learning algorithm.

It allows users to upload CSV datasets, configure machine learning parameters, identify unusual observations, and visualize results through interactive Plotly.js charts.

Technologies Used

* Python
* Flask
* Scikit-learn
* Pandas
* NumPy
* HTML
* CSS
* JavaScript
* Plotly.js
* Google Colab

Machine Learning Algorithm

Isolation Forest

Isolation Forest is an unsupervised machine learning algorithm used to identify unusual observations in datasets.

It detects anomalies by randomly partitioning data points using isolation trees.

Features

* CSV dataset upload
* Automatic numerical feature selection
* Missing value handling
* Isolation Forest anomaly detection
* Adjustable contamination parameter
* Adjustable number of estimators
* Interactive scatter plot
* Anomaly score distribution
* Normal and anomaly classification
* Downloadable prediction results
* Sample dataset for testing

Project Structure

Interactive-Anomaly-Detection-System/
│
├── app.py
├── requirements.txt
├── sample_anomaly_dataset.csv
│
├── templates/
│   └── index.html
│
└── static/
    └── style.css

Installation

Clone the repository:

git clone https://github.com/YOUR-USERNAME/Interactive-Anomaly-Detection-System.git

Navigate to the project directory:

cd Interactive-Anomaly-Detection-System

Install dependencies:

pip install -r requirements.txt

Run the application:

python app.py

Open the application in your browser:

http://127.0.0.1:5000

Model Parameters

Contamination

Controls the expected proportion of anomalies in the dataset.

Number of Estimators

Controls the number of isolation trees used by the Isolation Forest algorithm.

Visualizations

The application provides:

1. Interactive anomaly detection scatter plot.
2. Normal and anomalous observation comparison.
3. Anomaly score distribution.
4. Dataset statistics.
5. Detection results table.

Real-World Applications

* Financial fraud detection
* Network security
* Manufacturing quality control
* Unusual transaction detection
* Equipment monitoring

Conclusion

This project demonstrates the integration of unsupervised machine learning with a web-based application.

It provides an interactive platform for detecting anomalies and understanding how Isolation Forest parameters influence detection results.

Author

Machine Learning Project
