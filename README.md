# Superkart-sales-forecast

SuperKart Sales Forecasting - MLOps Pipeline
Python Scikit-Learn Streamlit Docker Status

📌 Business Context
SuperKart, a retail giant, seeks to predict future sales revenue to optimize supply chain procurement and territory planning. Accurate sales forecasting allows different verticals to chalk out their future course of action, reducing inventory risks and improving decision-making.

🎯 Objective
This project implements an automated MLOps pipeline to predict the Product_Store_Sales_Total (Revenue) based on historical product and store attributes. The solution leverages CI/CD practices to ensure scalability, consistency, and minimal manual intervention.

🏗️ Architecture & Workflow
Data Ingestion & Versioning: Data is loaded, cleaned, and split, then versioned back to Hugging Face Datasets
Model Training & Tuning:
Algorithms compared: Random Forest, Gradient Boosting, XGBoost
Hyperparameter tuning via GridSearchCV
Experiment tracking using MLflow
Model Evaluation:
The best model is selected automatically based on the lowest RMSE
Winner: Random Forest Regressor (R2 Score: ~0.93, RMSE Score: ~280.85)
Deployment:
The model is wrapped in a Streamlit web app
Containerized using Docker
Deployed to Hugging Face Spaces
CI/CD Automation:
GitHub Actions triggers the pipeline on every push to the main branch
📂 Repository Structure
├── .github/workflows/   						# CI/CD Pipeline (pipeline.yml)
├── data/                						# Processed datasets (optional, mostly on HF)
├── app.py               						# Streamlit Application logic
├── Dockerfile           						# Configuration for containerization
├── requirements.txt     						# Python dependencies
├── README.md            						# Project Documentation
├── dev/Advanced_MLOps_SuperKart_Randeep.ipynb 	# Research & Development Notebook
├── src/register_data.py					 	# Upload raw data to HF
├── src/process_data.py 						# Load, cleanup, prepare and stage data to HF for training
└── src/train.py 								# Train, evaluate and upload selected model to HF
🚀 How to Run Locally
1. Clone the repository

git clone [https://github.com/YOUR_USERNAME/SuperKart-MLOps-Sales-Forecast.git](https://github.com/YOUR_USERNAME/SuperKart-MLOps-Sales-Forecast.git)
cd SuperKart-MLOps-Sales-Forecast
2. Install Dependencies

pip install -r requirements.txt
3. Run the App

streamlit run app.py
📊 Model Performance
After extensive hyperparameter tuning and cross-validation, the Random Forest model outperformed others.

Model	RMSE	R2 Score
Random Forest	280.85	0.93
Gradient Boosting	284.43	0.92
XGBoost	285.58	0.92
🔗 Deployment
The application is live and can be accessed here: [Link to your Hugging Face Space]

🤝 Contributing
Fork the Project
Create your Feature Branch (git checkout -b feature/AmazingFeature)
Commit your Changes (git commit -m 'Add some AmazingFeature')
Push to the Branch (git push origin feature/AmazingFeature)
Open a Pull Request
📝 License
Distributed under the MIT License. See LICENSE for more information.
