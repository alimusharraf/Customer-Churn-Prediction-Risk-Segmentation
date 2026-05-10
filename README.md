````markdown
# Customer Churn Prediction & Risk Segmentation

## Project Overview

This project focuses on predicting customer churn for a telecom company using machine learning and customer analytics techniques. The objective is to identify customers likely to leave the service and segment them into different risk categories based on churn probability.

The project includes:
- Exploratory Data Analysis (EDA)
- Data preprocessing and feature engineering
- Machine learning model training and evaluation
- Customer risk segmentation
- Data visualizations and business insights

---

## Dataset

Dataset Used:
- Telco Customer Churn Dataset

Dataset Source:
- Kaggle: Telco Customer Churn Dataset by BlastChar
  Go to this link and download the dataset: 🔗 
  https://www.kaggle.com/datasets/blastchar/telco-customer-churn

The dataset contains customer demographic information, contract details, billing information, tenure, internet services, and churn status.

---

## Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- Scikit-learn
- Jupyter Notebook

---

## Machine Learning Models Used

The following machine learning models were trained and compared:

1. Logistic Regression
2. Random Forest Classifier
3. Gradient Boosting Classifier

Logistic Regression achieved the best overall performance based on ROC-AUC and F1-score.

---

## Project Workflow

1. Data Loading & Exploratory Data Analysis
2. Data Cleaning & Preprocessing
3. Feature Engineering
4. Feature Scaling
5. Model Training & Evaluation
6. Hyperparameter Tuning
7. Customer Risk Segmentation
8. Data Visualization
9. Business Recommendations

---

## Risk Segmentation

Customers were segmented into three categories based on predicted churn probability:

- High Risk
- Medium Risk
- Low Risk

This helps businesses identify vulnerable customers and take proactive retention actions.

---

## Visualizations Included

- Correlation Heatmap
- Feature Importance Chart
- Churn Rate by Contract Type
- Tenure Distribution by Churn
- Risk Tier Pie Chart
- Interactive Plotly Scatter Plot

---

## Key Findings

- Customers with month-to-month contracts had the highest churn rate.
- Customers with shorter tenure were more likely to churn.
- Higher monthly charges were associated with increased churn probability.
- Contract type, tenure, and monthly charges were the most important churn factors.

---

## Business Recommendations

- Provide personalized retention offers to high-risk customers.
- Encourage customers to move toward long-term contracts.
- Improve support and engagement for newer customers.
- Monitor high monthly charge customers closely.

---

## How to Run the Project

1. Clone or download the project folder
2. Install dependencies:

```bash
pip install -r requirements.txt
````

3. Open the Jupyter Notebook:

```bash
jupyter notebook
```

4. Run `analysis.ipynb`

---

## Project Structure

```text
ChurnAnalysis/
│
├── analysis.ipynb
├── requirements.txt
├── README.md
├── summary.pdf
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── charts/
```

---

## Conclusion

This project demonstrates how machine learning and data analytics can help businesses predict customer churn, identify high-risk customers, and improve customer retention strategies through data-driven insights.

```
```
