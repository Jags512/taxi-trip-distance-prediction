This challenge focuses on building advanced machine learning models to solve real-world problems. Participants will work with carefully curated datasets and compete to achieve the best performance metrics.

Target Column: trip_distance_miles
Metric: root_mean_squared_error


Techniques Used:

Data Cleaning: Missing value imputation using median

Feature Encoding: One-Hot Encoding for categorical features

Pipeline Modeling: End-to-end ML pipeline

Cross-Validation: 5-Fold CV for reliable RMSE

Evaluation Metric: Root Mean Squared Error (RMSE)

Ensemble Learning: Boosting-based regression

🧩 Features Used:

Numerical Features

Trip duration

Pickup / dropoff coordinates

Passenger count

Time-based values (if present)

Categorical Features

Pickup location

Dropoff location

Vendor ID

Payment type (if available)

All categorical features are converted using One-Hot Encoding
Numerical features are passed directly to the model

🤖 Algorithm Used:
Gradient Boosting Regressor

Type: Ensemble learning (Boosting)

Learns from previous model errors
