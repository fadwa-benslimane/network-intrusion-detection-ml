# Network Intrusion Detection Using Machine Learning

## Project Overview

This project focuses on detecting network intrusions using Machine Learning techniques. It explores data preprocessing, dimensionality reduction, and classification to distinguish between normal network traffic and potential attacks.

## Objectives

- Analyze network traffic data.
- Apply data preprocessing and feature standardization.
- Reduce data dimensionality using Principal Component Analysis (PCA).
- Build a classification model using the Perceptron algorithm.
- Evaluate model performance using accuracy and a confusion matrix.

## Technologies & Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset

The project uses `connexions_reseau.csv`, containing network connection information.

Features include:
- Connection duration
- Number of packets
- Bytes sent and received
- Number of distinct ports
- Authentication failure rate
- Number of requests per minute

The target variable (`label`) identifies normal traffic and attacks.

## Methodology

1. Data loading and exploration.
2. Data preprocessing and standardization.
3. Correlation analysis.
4. Principal Component Analysis (PCA).
5. Perceptron classification.
6. Model evaluation and comparison.

## Project Structure

```text
network-intrusion-detection-ml/
│
├── network_intrusion_detection.ipynb
├── connexions_reseau.csv
└── README.md
```

## Author

**Fadwa Benslimane**

Master's Student in Artificial Intelligence

[GitHub Profile](https://github.com/fadwa-benslimane) | [LinkedIn]([YOUR_LINKEDIN_URL](https://www.linkedin.com/in/fadwa-benslimane-6684b3413))

---

*An academic Machine Learning project exploring network security and intrusion detection.*
