# ⚡ EV Charging Recommendation System

An intelligent **Electric Vehicle (EV) Charging Recommendation System** that predicts **State of Charge (SOC) consumption** using Machine Learning and recommends the **nearest suitable charging stations** based on the vehicle's remaining battery, route characteristics, and geographical location.

The system compares **Random Forest** and **XGBoost** regression models to accurately estimate energy consumption while considering vehicle dynamics and terrain elevation. It then identifies the optimal charging station using the **Haversine Distance Algorithm** and energy availability analysis.

---

## 📋 Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Datasets Used](#datasets-used)
- [Machine Learning Pipeline](#machine-learning-pipeline)
- [Nearest Charging Station Recommendation](#nearest-charging-station-recommendation)
- [Installation](#installation)
- [How to Run the Project](#how-to-run-the-project)
- [Project Directory Structure](#project-directory-structure)
- [Results & Visualizations](#results--visualizations)
- [Future Enhancements](#future-enhancements)
- [Author](#author)
- [License](#license)

---

# 📖 Overview

The increasing adoption of Electric Vehicles requires intelligent systems capable of accurately predicting battery consumption and recommending charging stations before the battery reaches critical levels.

This project combines **Machine Learning**, **Geographical Information Systems (GIS)**, and **Route Analysis** to build a smart recommendation engine that:

- Predicts battery SOC consumption for a trip
- Compares Random Forest and XGBoost models
- Identifies the nearest charging stations
- Estimates the energy required to reach each station
- Assists EV drivers in selecting the most suitable charging location

---

# 🏗️ System Architecture

The proposed system consists of four major stages:

### 1️⃣ Feature Extraction

The user provides:

- Current Latitude
- Current Longitude
- Destination Coordinates
- Vehicle Speed
- Trip Duration
- Route Altimetry (10 Elevation Points)

↓

### 2️⃣ SOC Prediction

The Machine Learning model predicts the battery percentage expected to be consumed during the journey.

↓

### 3️⃣ Charging Station Search

The system searches a charging station database and calculates the distance to every charging station using the **Haversine Formula**.

↓

### 4️⃣ Recommendation Engine

The nearest charging stations are ranked based on:

- Distance
- Remaining Battery
- Energy Required
- Charging Station Availability

---

### Architecture Diagram

Place your architecture image inside:

```
hardware_software_assets/
```



---

# 📊 Datasets Used

Two datasets are used throughout the project.

---

## 🚗 Historical Battery Dataset

**File**

```
kagglesoc.csv
```

Contains historical trip information including:

| Feature | Description |
|----------|-------------|
| Latitude | Start Coordinate |
| Longitude | Start Coordinate |
| Destination Latitude | Destination Coordinate |
| Destination Longitude | Destination Coordinate |
| Vehicle Speed | Average Speed (km/h) |
| Trip Duration | Travel Time (minutes) |
| Altimetry | 10 Elevation Samples |
| SOC Consumed | Battery Percentage Consumed |

---

## 🔋 Charging Station Dataset

**File**

```
unique_stations_dataset.csv
```

Contains:

- Charging Station Name
- Latitude
- Longitude
- Operator
- Charger Type
- Power Output (kW)
- Connector Type
- Availability

Example operators:

- Tata Power
- Zeon Charging
- Statiq
- Ather Grid
- ChargeZone

---

# 🤖 Machine Learning Pipeline

The model training script:

```
model/train_soc_model.py
```

performs the following tasks.

---

## Data Preprocessing

- Missing value removal
- Feature extraction
- Dataset cleaning
- Feature normalization using Min-Max Scaling

---

## Feature Configuration

### Input Features (X)

- Latitude
- Longitude
- Destination Latitude
- Destination Longitude
- Vehicle Speed
- Trip Duration
- Altimetry Point 1
- Altimetry Point 2
- ...
- Altimetry Point 10

### Target Variable (y)

```
SOC Consumed
```

---

## Machine Learning Models

### 🌳 Random Forest Regressor

Configuration

- Estimators: 100
- Maximum Depth: 15

Used as the baseline prediction model.

---

### 🚀 XGBoost Regressor

Configuration

- Estimators: 300
- Learning Rate: 0.05
- Maximum Depth: 6

Provides improved prediction accuracy through gradient boosting.

---

## Performance Metrics

Both models are evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- R² Score

---

# 📍 Nearest Charging Station Recommendation

The recommendation engine is implemented in:

```
model/station_finder.py
```

---

## User Inputs

The user provides:

- Current Latitude
- Current Longitude

---

## Distance Calculation

The system calculates the distance between the vehicle and every charging station using the **Haversine Formula**.

\[
d = 2R \arcsin\left(\sqrt{\sin^2\left(\frac{\Delta\phi}{2}\right)+\cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta\lambda}{2}\right)}\right)
\]

where:

- \(R\) = Earth's Radius
- \(\phi\) = Latitude
- \(\lambda\) = Longitude

---

## Energy Analysis

For each nearby charging station, the system estimates:

- Distance (km)
- Expected Energy Required (kWh)
- Remaining Battery
- Estimated Reachability

Finally, the nearest **Top 5 charging stations** are recommended.

---

# 💻 Installation

Clone the repository

```bash
git clone https://github.com/yourusername/EV-Charging-Recommendation-System.git
```

Navigate into the project

```bash
cd EV-Charging-Recommendation-System
```

Install the required dependencies

```bash
pip install pandas numpy scikit-learn xgboost matplotlib
```

---

# ▶️ How to Run the Project

## Step 1 – Train the Machine Learning Models

```bash
python model/train_soc_model.py
```

The script trains both Random Forest and XGBoost models and displays:

- MSE
- RMSE
- MAE
- R² Score

---

## Step 2 – Run the Charging Station Recommendation Engine

```bash
python model/station_finder.py
```

Provide:

- Path to datasets
- Current Latitude
- Current Longitude

The system recommends the nearest charging stations based on energy availability.

---

# 📂 Project Directory Structure

```
EV-Charging-Recommendation-System
│
├── datasets/
│   ├── kagglesoc.csv
│   └── unique_stations_dataset.csv
│
├── model/
│   ├── train_soc_model.py
│   ├── station_finder.py
│   ├── random_forest_model.pkl
│   └── xgboost_model.pkl
│
├── hardware_software_assets/
│   ├── architecture_block.png
│   ├── model_comparison.png
│   ├── case_study_1_cbe.png
│   └── case_study_2_munnar.png
│
├── README.md
└── requirements.txt
```



## 📊 Model Comparison

Compare the prediction accuracy of Random Forest and XGBoost.


---

## 🚗 Case Study 1

Coimbatore Route Evaluation



---

## ⛰️ Case Study 2

Munnar Hill Route Analysis

This experiment demonstrates the effect of elevation changes on EV battery consumption.



---

# 🚀 Future Enhancements

- Deep Learning-based SOC Prediction (LSTM)
- Real-Time Traffic Integration
- Weather-Based Energy Consumption Modeling
- Live Charging Station Availability
- Dynamic Route Optimization
- Mobile Application Integration
- Fast Charger Prioritization
- Google Maps API Integration
- Battery Health Estimation
- Reinforcement Learning for Smart Charging Decisions

---

# 👨‍💻 Author

**Shuhash SK**

Electrical and Computer Engineering Student

Areas of Interest

- Electric Vehicles
- Machine Learning
- Embedded Systems
- Intelligent Transportation Systems
- IoT
- Artificial Intelligence

---

# 📜 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and contribute to this project.
