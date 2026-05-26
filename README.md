# Employees_future_prediction
# Employee Attrition Prediction Using Machine Learning

## Project Overview

This project focuses on predicting whether an employee will leave the company or not using Machine Learning algorithms. The dataset contains employee information such as education, city, payment tier, age, gender, work experience, and bench history.

The main goal of this project is to analyze employee behavior and build predictive models that help organizations reduce employee attrition.

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Jupyter Notebook

---

## Dataset Information

The dataset contains the following features:

| Feature                   | Description                         |
| ------------------------- | ----------------------------------- |
| Education                 | Employee education level            |
| JoiningYear               | Year of joining company             |
| City                      | Employee work city                  |
| PaymentTier               | Salary/payment category             |
| Age                       | Employee age                        |
| Gender                    | Male/Female                         |
| EverBenched               | Whether employee was benched or not |
| ExperienceInCurrentDomain | Domain experience                   |
| LeaveOrNot                | Target variable                     |

Target Variable:

* `0` → Employee stays
* `1` → Employee leaves

---

## Data Preprocessing

The following preprocessing steps were performed:

* Checked missing values
* Performed exploratory data analysis
* Converted categorical features using One-Hot Encoding
* Split dataset into training and testing sets

---

## Exploratory Data Analysis

The project includes visualizations for:

* Education distribution
* City distribution
* Joining year analysis
* Gender analysis
* Employee attrition count

Libraries used:

* Matplotlib
* Seaborn

---

## Machine Learning Models Used

### 1. Logistic Regression

Used for binary classification problems.

### 2. Support Vector Machine (SVM)

Implemented using polynomial kernel.

### 3. Random Forest Classifier

Used ensemble learning for prediction.

### 4. XGBoost Classifier

Boosting algorithm for high-performance prediction.

---

## Model Evaluation

The models were evaluated using:

* Accuracy Score

Example results:

| Model               | Accuracy          |
| ------------------- | ----------------- |
| Logistic Regression | High Accuracy     |
| SVM                 | Moderate Accuracy |
| Random Forest       | High Accuracy     |
| XGBoost             | Best Performance  |

---

## Project Workflow

1. Import libraries
2. Load dataset
3. Data preprocessing
4. Exploratory Data Analysis
5. Feature encoding
6. Train-test split
7. Model training
8. Prediction
9. Accuracy evaluation

---

## Future Improvements

* Hyperparameter tuning
* Feature engineering
* Deployment using Flask or Streamlit
* Real-time prediction system

---

## Conclusion

This project demonstrates how Machine Learning can help organizations predict employee attrition and make better HR decisions. Different classification algorithms were implemented and compared for prediction performance.

---

## Author

Komal Ghadge

Electronics and Telecommunication Engineering Student
Interested in Data Science and Machine Learning
