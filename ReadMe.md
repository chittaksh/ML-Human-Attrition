# 📊 HR Employee Attrition Prediction & Workforce Analytics

![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success.svg)

An end-to-end Machine Learning project that analyzes HR metrics to uncover drivers of workforce turnover and builds predictive models to forecast employee attrition risk.

---

## 📌 Project Overview

Employee turnover (attrition) poses significant financial and operational challenges to organizations through lost productivity, recruitment costs, and domain expertise drain. 

This repository provides a comprehensive machine learning workflow to:
1. **Analyze HR Data**: Explore demographic, compensation, and workplace satisfaction variables influencing attrition.
2. **Train Predictive Models**: Implement supervised machine learning algorithms to classify employee churn risk.
3. **Derive Strategic Insights**: Highlight major risk factors (e.g., overtime, travel frequency) to aid retention strategies.

---

## 📂 Dataset Overview

The project uses the **HR Employee Attrition** dataset containing **1,470 employee records** across **35 features**.

* **Target Variable**: `Attrition` (`Yes` / `No`)
* **Class Distribution**: 
  * Retained (`No`): 1,233 employees (~83.88%)
  * Attrition (`Yes`): 237 employees (~16.12%)
* **Key Feature Domains**:
  * **Demographics**: Age, Gender, Marital Status, Education, Distance From Home.
  * **Job & Role**: Department, Job Role, Job Level, Total Working Years, Years at Company, Years in Current Role.
  * **Compensation & Work Environment**: Monthly Income, Percent Salary Hike, OverTime, Business Travel, Stock Option Level.
  * **Satisfaction Ratings**: Environment Satisfaction, Job Satisfaction, Work-Life Balance, Performance Rating.

---

## 🛠️ Data Preprocessing & Feature Engineering

1. **Data Cleaning**: Removed zero-variance and non-informative administrative columns (`EmployeeCount`, `StandardHours`, `Over18`, `EmployeeNumber`).
2. **Categorical Encoding**:
   * Binary mapping for target variable (`Attrition` $\rightarrow$ `1` / `0`).
   * Label Encoding for multi-class nominal categorical variables (`BusinessTravel`, `Department`, `EducationField`, `Gender`, `JobRole`, `MaritalStatus`, `OverTime`).
3. **Feature Scaling**: Standardized numerical features using `StandardScaler` to optimize scale-sensitive models.
4. **Data Splitting**: Applied an **80/20 Stratified Train-Test Split** to maintain the target class distribution across train and test sets.

---

## 🤖 Machine Learning Algorithms & Performance

Five supervised classification models were implemented and evaluated on the test dataset ($N = 294$):

| Algorithm | Accuracy | Precision | Recall | F1-Score |
| :--- | :---: | :---: | :---: | :---: |
| **Naive Bayes** | 0.786578 | 0.411721 | 0.605769 | **0.489662**
| **Logistic Regression** | **0.854576** | 0.621337 | 0.353462 | 0.448816
| **Decision Tree** | 0.776369 | 0.352355 | 0.389103 | 0.367557
| **Random Forest** | 0.852896 | **0.735714** | 0.197179 | 0.308522
| **K-Nearest Neighbors** | 0.833325 | 0.589872 | 0.105769 | 0.176417

### 📈 Model Evaluation Summary
* **Logistic Regression** delivered the best overall balance across Precision, F1-Score, and.
* **Naive Bayes** captured the highest Recall ($70.21\%$), making it effective at catching at-risk employees, albeit with a higher rate of false positives.

---

## 💡 Key Business Drivers & Recommendations

Based on model feature coefficients and exploratory data analysis:

1. **Overtime Work**: Strongest positive predictor for attrition. High work hours directly drive burnout.
   * *Action*: Implement workload tracking and cap continuous overtime hours.
2. **Business Travel Frequency**: Frequent travel strongly correlates with departure.
   * *Action*: Introduce flexible working arrangements or rest days following extensive travel.
3. **Role Stagnation**: Employees with longer durations since their last promotion are at higher risk.
   * *Action*: Conduct regular career audits and structure clear promotion pathways.

---

## ⚙️ Installation & Usage

1. **Clone the Repository**:
   ```bash
   git clone [https://github.com/chittaksh/ML-Employee-Attrition.git](https://github.com/chittaksh/ML-Employee-Attrition.git)
   cd ML-Employee-Attrition
```


## 📂 Repository Structure

```text
├── data/               		# Raw and processed data storage
│	└── HR-Employee-Attrition.csv
├── docs/               
│   ├── 1. HR attrition BRD.docx # Requirements documents
│   └── HR_Employee_Attrition_Project_Report.docx #
├── presentation
│	└──	Final Presentation.pptx	
├──	HumanAttritation.ipynb		# Solution Notebook		
└── README.md           		# Project documentation
```
