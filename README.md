🪑 Furniture Price Prediction

📌 Overview

This project predicts furniture prices using a comprehensive dataset containing features such as furniture type, customer rating, delivery charges, and sale discounts.
Through data cleaning, exploratory data analysis (EDA), and predictive modeling, we identify key factors influencing prices, evaluate feature importance, and forecast price trends.

Five regression models were implemented:

Linear Regression

Random Forest Regressor

Support Vector Regression (SVR)

K-Nearest Neighbors (KNN) Regressor

Bagging Regressor


📂 Dataset

Source: Online furniture retail platform
Size: 2,000 listings

Key Features:

furniture – Category of furniture (e.g., sofa, bed, table)

rate – Customer rating (0 = unrated)

delivery – Delivery charge to customer

sale – Discount offered (as a percentage)

price – Final price after discount

Preprocessing Steps:

Removed 39 missing price entries

Converted sale from string (%) to float

Averaged non-zero ratings to replace zero ratings

Encoded categorical variables using Target Encoding


🔍 Exploratory Data Analysis (EDA)

Correlation Heatmap → Slight positive correlation between delivery charges and price, minimal/negative correlation for discounts and ratings.

Bar Plot → Top 10 most popular furniture types.

Scatter Plots → Price vs. Rating and Price vs. Discount showed no strong correlation.


⚙️ Model Implementation

Data Split: 80% training / 20% testing

Models & Key Parameters:

Random Forest: n_estimators=150, max_depth=60

SVR: kernel='linear', C=0.6

KNN: n_neighbors=10

Bagging: n_estimators=50, random_state=42

Evaluation Metrics:

Mean Absolute Error (MAE)

Mean Squared Error (MSE)


📊 Results
Model	MAE	MSE
Linear Regression	860.57	3,399,544.40
Random Forest	1606078.21	339.22
Support Vector Machine	783.04	4,057,619.98
KNN	783.04	4,057,619.98
Bagging Regressor	343.31	1,688,979.42


Key Insights:

Random Forest and Bagging Regressor outperformed simpler models.

Ensemble methods captured non-linear relationships better than linear approaches.

🚀 Future Improvements

Advanced Models → Gradient Boosting (XGBoost, LightGBM), Neural Networks, Elastic Net, Bayesian Regression

Feature Engineering → Add economic indicators, customer sentiment, technical pricing metrics

Model Optimization → Cross-validation, hyperparameter tuning, AutoML

Deployment → Real-time API, cloud deployment (AWS, GCP, Azure)


📦 Installation & Usage
# Clone repository
git clone https://github.com/yourusername/furniture-price-prediction.git
cd furniture-price-prediction

# Install dependencies
pip install -r requirements.txt

# Run analysis
python main.py


👤 Author

Charan Tej B
MATH 448 – Introduction to Statistics and Machine Learning
San Francisco State University
