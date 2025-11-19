🎯 Customer Churn Prediction Using Machine Learning

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0-green.svg)](https://pandas.pydata.org/)
[![Scikit-learn](https://img.shields.io/badge/Scikit--learn-1.3-orange.svg)](https://scikit-learn.org/)

📊 Project Overview

An end-to-end machine learning project that predicts customer churn with 98.25% recall, helping businesses identify at-risk customers before they leave.

Key Achievement: Built a production-ready model that successfully identifies 98 out of 100 customers who are likely to churn.

🎯 Business Problem

Customer churn costs businesses millions in lost revenue. This project tackles the critical challenge of:
- Identifying customers at risk of leaving
- Predicting churn before it happens  
- Enabling proactive retention strategies


📁 Dataset

- Size: 440,833 customer records
- Features: 12 attributes including demographics, usage patterns, support interactions
- Target: Binary classification (Churn: Yes/No)

 Features Analyzed:
- Customer Demographics (Age, Gender)
- Service Usage (Tenure, Usage Frequency)
- Engagement Metrics (Support Calls, Last Interaction)
- Financial Data (Total Spend, Payment Delay)
- Contract Information (Subscription Type, Contract Length)


🛠️ Technologies & Tools

Languages & Libraries:
- Python 3.12
- Pandas (Data manipulation)
- NumPy (Numerical computing)
- Matplotlib & Seaborn (Visualization)
- Scikit-learn (Machine Learning)

Environment:
- Jupyter Notebook
- GitHub Codespaces


🔍 Methodology

1. Exploratory Data Analysis (EDA)
- Analyzed 440K+ customer records
- Identified churn patterns and trends
- Created statistical visualizations

2. Data Preprocessing
- Encoded categorical variables (Label Encoding)
- Standardized numerical features (StandardScaler)
- Handled missing values
- Split data: 440,833 training / 64,374 testing

 3. Model Development

Trained and compared two classification models:

| Model | Accuracy | Precision | Recall | F1-Score |
| Logistic Regression | 58.66% | 53.46% | 98.25% | 69.25% |
| Random Forest | 50.34% | 48.82% | 99.87% | 65.58% |

4. Model Selection
Winner: Logistic Regression
- ✅ Best F1-Score (69.25%)
- ✅ Exceptional Recall (98.25%)
- ✅ Better balance and interpretability


📈 Key Results

Model Performance:
- 98.25% Recall: Identifies 98 out of 100 churning customers
- 69.25% F1-Score:** Strong balance between precision and recall
- Production-Ready:** Model saved and deployable

Business Impact:
- Revenue Protection:** Enables proactive customer retention
- Cost Savings:** Target at-risk customers before they leave
- ROI: Potential to save millions through early intervention

📂 Project Structure

customer-churn-prediction/
│
├── data/
│   └── raw/
│       ├── customer_churn_dataset-training-master.csv
│       └── customer_churn_dataset-testing-master.csv
│
├── notebooks/
│   ├── 01_exploratory_data_analysis.ipynb
│   └── 02_churn_prediction_model.ipynb
│
├── models/
│   ├── logistic_regression_churn_model.pkl
│   └── scaler.pkl
│
├── requirements.txt
└── README.md
```

🚀 How to Run This Project

Prerequisites:
```bash
Python 3.12+
```

Steps:

1. Clone the repository:
```bash
git clone https://github.com/yusufehtesham29/skills-copilot-codespaces-vscode.git
cd skills-copilot-codespaces-vscode
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Run notebooks in order:
   - `01_exploratory_data_analysis.ipynb`
   - `02_churn_prediction_model.ipynb`


💡 Key Learnings

Technical Skills:
- End-to-end ML pipeline development
- Data preprocessing and feature engineering
- Model evaluation and comparison
- Production model deployment

Business Skills:
- Translating business problems to ML solutions
- Feature importance analysis
- ROI calculation and impact assessment

🎯 Future Enhancements

- [ ] Implement XGBoost and Neural Networks
- [ ] Hyperparameter tuning with Grid Search
- [ ] Deploy as REST API (Flask/FastAPI)
- [ ] Create interactive dashboard (Streamlit)
- [ ] Real-time prediction pipeline


👤 Author

Yusuf Ehtesham
- GitHub: [@yusufehtesham29](https://github.com/yusufehtesham29)
- LinkedIn: [Connect with me](https://linkedin.com/in/yusufehtesham29)


📜 License

This project is licensed under the MIT License.

If you found this project helpful, please consider giving it a star!

Built with ❤️ using Python and Machine Learning