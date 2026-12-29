# Intelligent System Resource Monitoring and Failure Prediction

## Overview

This project aims to develop an intelligent system for monitoring
computational resources, detecting abnormal system behaviour,
and predicting potential resource-related failures using
machine learning and time-series analysis.

The project combines concepts from Operating Systems,
Data Science, Machine Learning, Deep Learning,
and Software Engineering.

## Objectives

- Monitor CPU, memory, disk and network utilisation.
- Analyse system resource consumption patterns.
- Identify abnormal resource utilisation behaviour.
- Investigate resource saturation and performance degradation.
- Develop time-series features from system telemetry.
- Implement and compare machine learning models.
- Explore deep learning approaches for temporal prediction.
- Evaluate anomaly detection and failure-risk prediction.
- Develop a cross-platform resource monitoring system.

## Dataset

GWA-T-12 Bitbrains - fastStorage

The dataset contains resource utilisation traces
collected from 1,250 virtual machines.

### Available Features

- Timestamp
- CPU cores
- CPU capacity provisioned
- CPU usage (MHz)
- CPU usage (%)
- Memory capacity provisioned
- Memory usage
- Disk read throughput
- Disk write throughput
- Network received throughput
- Network transmitted throughput

## Project Methodology

1. System resource monitoring and data collection
2. Dataset selection and inspection
3. Data validation
4. Data preprocessing
5. Exploratory data analysis
6. Feature engineering
7. Anomaly detection
8. Machine learning implementation
9. Deep learning experimentation
10. Model evaluation and comparison
11. Real-time monitoring integration

## Technology Stack

### Currently Used

- Python
- Pandas
- Kaggle
- Jupyter Notebook
- Git and GitHub

### Planned

- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- PyTorch or TensorFlow
- Psutil

## Initial Dataset Inspection

The first CSV file (1.csv) was successfully loaded
and inspected.

| Property | Result |
|---|---|
| Number of records | 8,634 |
| Number of columns | 11 |
| Numerical columns | 11 |
| Missing values | 0 |
| File delimiter | Semicolon |

These observations apply only to the inspected file.
Dataset-wide validation is pending.

## Repository Structure

    intelligent-system-resource-monitoring/
    ├── notebooks/
    │   └── 01-data-inspection.ipynb
    ├── README.md
    ├── .gitignore
    └── LICENSE

Additional directories will be introduced as
the project progresses.

## Project Progress

- [x] Operating Systems fundamentals
- [x] Initial local resource data collection
- [x] Public dataset selection
- [x] Kaggle environment setup
- [x] Initial dataset inspection
- [ ] Detailed feature interpretation
- [ ] Timestamp verification
- [ ] Dataset-wide validation
- [ ] Data preprocessing
- [ ] Exploratory data analysis
- [ ] Feature engineering
- [ ] Machine learning implementation
- [ ] Deep learning implementation
- [ ] Model evaluation
- [ ] Real-time monitoring integration

## Research Considerations

The availability of explicit failure labels has not
yet been established.

The prediction methodology will be determined after
dataset validation and exploratory data analysis.

Anomalous resource usage will not automatically
be treated as a confirmed system failure.

## Project Status

Under active development.

## Author

Rudranshi Patel

Computer Science Undergraduate
