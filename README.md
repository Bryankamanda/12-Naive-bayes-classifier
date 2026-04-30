
# Naive Bayes Classifier – Titanic Survival & Email Spam Detection

##  Project Overview

This project demonstrates the implementation of the **Naive Bayes Classification algorithm** on two real-world problems:

1. **Titanic Survival Prediction (Structured Data)**
2. **Email Spam Classification (Text Data)**

Naive Bayes is a powerful **probabilistic machine learning algorithm** based on Bayes’ Theorem, widely used for classification tasks such as spam detection, medical diagnosis, and risk prediction.

---

##  Objectives
This project aims to:
* Understand and implement **Naive Bayes classification**
* Apply ML to both **structured and unstructured (text) data**
* Predict survival outcomes using passenger data (Titanic dataset)
* Detect spam messages using text classification techniques
* Evaluate model performance using standard metrics

---

##  Key Concepts Covered

### 1. Naive Bayes Classifier

Naive Bayes is a **probabilistic classifier** that assumes:

* Features are conditionally independent given the class label
* Uses Bayes’ Theorem to compute posterior probabilities

genui{"math_block_widget_always_prefetch_v2":{"content":"P(C \mid X) = \frac{P(X \mid C)P(C)}{P(X)}"}}

Where:

* ( C ) = class label
* ( X ) = input features

---

### 2. Titanic Survival Prediction (Structured Data)

####  Dataset Features:

* Age
* Sex
* Fare
* Passenger Class (Pclass)
* Family-related features (SibSp, Parch)
* Embarked location

####  Target:

* 1 → Survived
* 0 → Did not survive

####  Insight:

The model learns survival probability patterns based on passenger characteristics such as class, gender, and age.

---

### 3. Email Spam Classification (Text Data)

####  Approach:

* Convert text into numerical features (vectorization)
* Train Naive Bayes on labeled messages:

  * Spam
  * Not Spam (Ham)

####  Insight:

Naive Bayes performs especially well in **text classification tasks** due to word-frequency independence assumptions.

---

### 4. Model Assumptions

* Features are independent (simplifying assumption)
* Each feature contributes separately to the final prediction
* Works well even with relatively small datasets

---

##  Workflow Summary

### Titanic Model:

1. Load dataset
2. Handle categorical variables
3. Split into training and testing sets
4. Train Naive Bayes model
5. Predict survival outcomes
6. Evaluate accuracy and confusion matrix

---

### Spam Classifier:

1. Load email dataset
2. Convert text into numerical vectors
3. Train Naive Bayes classifier
4. Predict spam vs ham
5. Evaluate performance

---

##  Tools & Libraries Used

* Python 
* Pandas 
* NumPy 
* Scikit-learn 
* NLTK / Text preprocessing tools 
* Jupyter Notebook 

---

##  Model Evaluation

The models are evaluated using:

* Accuracy Score
* Confusion Matrix
* Precision & Recall (especially for spam detection)

These metrics help measure how well the model distinguishes between classes.

---

##  Key Insights

* Naive Bayes performs strongly on **text classification problems**
* It is highly efficient for **binary classification tasks**
* Works surprisingly well even with its strong independence assumption
* Simple but powerful baseline model for many ML problems

---

##  Real-World Applications

###  Titanic Model:

* Survival prediction systems
* Risk assessment modeling
* Historical data analysis

###  Spam Classifier:

* Email filtering systems
* SMS spam detection
* Content moderation systems

---

##  Why This Project Matters 

This project demonstrates:

* Understanding of **probabilistic machine learning models**
* Ability to handle both **structured and text datasets**
* Knowledge of feature engineering for text classification
* Practical implementation of classification pipelines
* Awareness of evaluation metrics for real-world ML tasks

---

##  Author

Bryan Kamanda


