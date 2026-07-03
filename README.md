# Dynamic Pricing and Ride Cost Prediction

A machine learning project that analyzes ride-sharing data to implement dynamic pricing strategies and predict ride costs using Random Forest Regression.

## Overview

This project builds a dynamic pricing model inspired by real-world ride-sharing platforms like Uber and Ola. It adjusts ride prices based on real-time demand and supply conditions, and trains a predictive model to forecast ride costs.

## Features

- **Data Analysis & Visualization** — Explores ride cost distributions, patterns by vehicle type, time of booking, and location using Pandas and Plotly
- **Dynamic Pricing Model** — Implements demand-supply multipliers to adjust ride costs based on real-time conditions and calculates profit margins
- **Predictive Modeling** — Trains a Random Forest Regressor to predict ride costs from multiple features
- **Real-time Prediction** — Accepts user inputs and returns predicted ride cost instantly

## Dataset

- 1000 ride records
- Features: Number of Riders, Number of Drivers, Location Category, Customer Loyalty Status, Past Rides, Ratings, Time of Booking, Vehicle Type, Expected Ride Duration
- Target: Historical Cost of Ride

## Tech Stack

- Python
- Pandas, NumPy
- Plotly, Matplotlib
- Scikit-learn (Random Forest Regressor)

## Results

- Model evaluated using RMSE and R² Score
- Feature importance analysis to identify key pricing drivers
- Actual vs Predicted visualization for model performance

## How to Run

1. Clone the repository
2. Install dependencies:
```
pip install pandas numpy matplotlib plotly scikit-learn
```
3. Place `dynamic_pricing.csv` in the project folder
4. Open and run `dynamic_pricing.ipynb` in Jupyter Notebook or Google Colab
