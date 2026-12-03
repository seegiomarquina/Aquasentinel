# AquaSentinel AI
### Intelligent Water Quality Monitoring, Contamination Prediction & Early-Warning Research System

AquaSentinel AI is an advanced Data Science research project designed to analyze water-quality measurements, identify abnormal sensor behavior, classify contamination risk, and forecast future water-quality trends.

The system combines machine learning, anomaly detection, time-series forecasting, statistical analysis, explainable AI, and algorithmic optimization into a unified environmental intelligence pipeline.

Rather than relying on a single prediction model, AquaSentinel AI integrates multiple analytical components to investigate water-quality conditions across multiple simulated monitoring stations.

---

## Project Objectives

- Analyze multi-parameter water-quality measurements.
- Calculate a research-oriented Water Quality Index (WQI).
- Classify observations into contamination-risk categories.
- Identify abnormal sensor readings using unsupervised learning.
- Forecast future turbidity measurements.
- Detect continuous contamination episodes.
- Compare monitoring stations using composite performance scores.
- Interpret model behavior through feature importance and SHAP.
- Apply efficient algorithms to rolling contamination-risk analysis.

## System Architecture

```text
             WATER QUALITY DATA
                      |
                      v
           DATA CLEANING & PROCESSING
                      |
                      v
            EXPLORATORY DATA ANALYSIS
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        WQI       RISK ENGINE   TEMPORAL
     CALCULATION  & LABELING    FEATURES
          |           |           |
          +-----------+-----------+
                      |
                      v
              MACHINE LEARNING
               /           \
              v             v
        RANDOM FOREST     XGBOOST
              \             /
               \           /
                v         v
             MODEL EVALUATION
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       ANOMALY     FORECASTING  EXPLAINABLE
      DETECTION    & ANALYSIS       AI
          |           |           |
          +-----------+-----------+
                      |
                      v
           ADVANCED INTELLIGENCE
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       EVENT       STATION       DSA
    INTELLIGENCE   RANKING    OPTIMIZATION
          |           |           |
          +-----------+-----------+
                      |
                      v
              RESEARCH REPORTS
```

## Technology Stack

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn, XGBoost |
| Explainable AI | SHAP, Permutation Importance |
| Anomaly Detection | Isolation Forest |
| Forecasting | Random Forest Regression |
| Model Evaluation | Scikit-learn Metrics |
| Serialization | Joblib |
| Development | Google Colab |

## Core Research Modules

### 1. Water Quality Intelligence

Develops a weighted Water Quality Index using multiple water-quality indicators:

- pH
- Turbidity
- Dissolved Oxygen
- Total Dissolved Solids
- Nitrate
- Chlorine

The resulting index provides a research-oriented summary of observed water-quality conditions.

### 2. Contamination Risk Classification

Two machine-learning models are trained and evaluated:

- Random Forest Classifier
- XGBoost Classifier

The models classify observations into:

- Low Risk
- Medium Risk
- High Risk

Evaluation includes accuracy, precision, recall, F1-score and confusion matrix analysis.

### 3. Unsupervised Anomaly Detection

Isolation Forest identifies unusual sensor observations without requiring predefined anomaly labels.

This module investigates abnormal patterns that may warrant additional monitoring or inspection.

### 4. Time-Series Forecasting

A Random Forest Regression model forecasts turbidity using historical lag features.

Features include:

- Previous 1-hour measurement
- Previous 3-hour measurement
- Previous 6-hour measurement
- Previous 12-hour measurement
- Previous 24-hour measurement
- Rolling mean and standard deviation
- Temperature and rainfall

The research pipeline also produces recursive 24-hour forecasts for individual monitoring stations.

### 5. Explainable AI

Model interpretation combines permutation feature importance and SHAP analysis.

The objective is to investigate which input variables contribute most to the model's predictive behavior.

### 6. Contamination Event Intelligence

Consecutive high-risk observations are grouped into contamination episodes.

Each event is evaluated using:

- Event duration
- Peak risk score
- Average risk score
- Maximum turbidity
- Minimum dissolved oxygen

### 7. Monitoring Station Performance

A composite station score compares simulated monitoring stations using water quality, contamination risk, anomaly rate and dissolved oxygen.

The resulting ranking is a comparative research indicator, not an official environmental rating.

## Data Structures & Algorithms

### DSA Problem: Sliding Window Maximum

**Algorithm:** Monotonic Deque

**Problem:** Given a sequence of contamination-risk measurements, determine the maximum risk score in every consecutive window of size K.

**Real-world application:** Identify the highest contamination-risk observation within every rolling 24-hour monitoring period.

**Complexity:**
- Time Complexity: O(N)
- Space Complexity: O(K)

The monotonic deque maintains candidate maximum values efficiently without repeatedly scanning every window.

## Project Structure

```text
AquaSentinel_AI/
│
├── data/
│   └── water_quality_dataset.csv
│
├── models/
│   ├── best_contamination_model.joblib
│   ├── turbidity_forecast_model.joblib
│   ├── anomaly_detection_model.joblib
│   └── anomaly_scaler.joblib
│
├── reports/
│   ├── executive_summary.json
│   ├── project_metadata.json
│   ├── model_comparison.csv
│   ├── feature_importance.csv
│   ├── station_intelligence.csv
│   ├── contamination_events.csv
│   ├── station_rankings.csv
│   ├── daily_water_quality_trends.csv
│   ├── monthly_water_quality_trends.csv
│   ├── alert_threshold_analysis.csv
│   ├── event_severity_summary.csv
│   ├── advanced_research_report.json
│   ├── dsa_rolling_risk.csv
│   └── 24_hour_turbidity_forecast.csv
│
└── visualizations/
    ├── eda_analysis.png
    ├── correlation_heatmap.png
    ├── confusion_matrix.png
    ├── feature_importance.png
    ├── shap_summary.png
    ├── anomaly_detection.png
    ├── forecast_performance.png
    ├── 24_hour_forecast.png
    ├── sliding_window_risk.png
    ├── station_risk.png
    ├── station_ranking.png
    ├── temporal_trends.png
    ├── probability_calibration.png
    ├── alert_threshold_analysis.png
    └── event_severity.png
```

## Model Evaluation

AquaSentinel AI evaluates classification models using:

- Accuracy
- Weighted Precision
- Weighted Recall
- Weighted F1-score
- Confusion Matrix

Forecasting performance is assessed using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Probability calibration is additionally examined using the Brier Score.

Actual evaluation values are generated during notebook execution and stored in the reports directory.

## Research Limitations

- The project uses synthetically generated water-quality observations.
- Contamination-risk labels are based on illustrative, predefined scoring rules.
- The WQI implementation is a custom research index, not an official regulatory formula.
- Forecasting assumes future weather variables remain at their latest observed values.
- Model performance on synthetic data does not establish real-world generalization.
- Anomaly detection identifies statistical deviations, not confirmed contamination incidents.

Real-world deployment would require validated sensor measurements, regulatory reference standards, field testing and domain-expert review.

## Future Scope

- Integration with real IoT water-quality sensors.
- Geospatial contamination-risk mapping.
- Weather-aware multi-horizon forecasting.
- Real-time anomaly monitoring.
- Stream processing for continuous sensor data.
- Model drift and sensor reliability monitoring.
- Integration with verified environmental datasets.

## Execution

The complete research pipeline is designed for Google Colab.

1. Open Google Colab.
2. Run the complete AquaSentinel AI notebook.
3. Execute the advanced research modules.
4. Inspect generated model evaluation reports.
5. Export the GitHub-ready project package.

## Disclaimer

AquaSentinel AI is an educational and research-oriented prototype using synthetic data. Its predictions, WQI scores and risk classifications must not be used as substitutes for laboratory testing, regulatory compliance assessments or professional water-safety decisions.

---

**AquaSentinel AI — Turning Water Quality Data into Environmental Intelligence.**
Unleash The Unlimit
