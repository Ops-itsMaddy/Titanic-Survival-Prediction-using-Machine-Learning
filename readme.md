# Titanic Survival Prediction using Machine Learning

This project builds a predictive model to determine the survival probability of passengers aboard the Titanic. By utilizing historical data, the model identifies patterns based on features like age, gender, and passenger class.

## 📌 Project Overview
The Titanic disaster is one of the most infamous shipwrecks in history. This project explores the "women and children first" protocol and other factors to predict survival outcomes using **Logistic Regression**.



## 📊 Dataset Features
The model uses the following features from the Titanic dataset:
* **PassengerId**: Unique ID for each passenger.
* **Survived**: Survival status (0 = No, 1 = Yes).
* **Pclass**: Ticket class (1 = 1st, 2 = 2nd, 3 = 3rd).
* **Sex**: Gender of the passenger.
* **Age**: Age in years.
* **SibSp**: Number of siblings/spouses aboard.
* **Parch**: Number of parents/children aboard.
* **Fare**: Passenger fare.
* **Embarked**: Port of Embarkation (C = Cherbourg, Q = Queenstown, S = Southampton).

## 🛠️ Implementation Details
1. **Data Cleaning**: 
   - Handled missing 'Age' values by replacing them with the mean.
   - Dropped the 'Cabin' column due to excessive missing data.
   - Fixed missing 'Embarked' values using the mode.
2. **Feature Engineering**: 
   - Converted categorical 'Sex' and 'Embarked' columns into numerical values (e.g., Male: 0, Female: 1).
3. **Model Training**: 
   - Trained a **Logistic Regression** model using the Scikit-learn library.
4. **Evaluation**: 
   - **Training Accuracy**: ~80.76%.
   - **Testing Accuracy**: ~78.21%.

## 🚀 How to Use
1. Clone this repository.
2. Install the required libraries:
   ```bash
   pip install -r requirements.txt