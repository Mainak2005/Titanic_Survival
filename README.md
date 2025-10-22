# 🚢 Titanic Passenger Survival Prediction

### 📘 Overview

This project predicts the survival chances of passengers aboard the Titanic using the **Kaggle Titanic dataset**. The dataset includes information such as passenger class, age, sex, fare, and family details. Using **Decision Tree** and **Random Forest** algorithms, this project aims to determine which factors had the greatest influence on passenger survival.

---

### 🎯 Objectives

* To analyze the Titanic dataset and understand key patterns in survival data.
* To build and compare **Decision Tree** and **Random Forest** classification models.
* To evaluate model performance using accuracy and confusion matrix.
* To identify important features that contribute most to survival prediction.

---

### 🧠 Machine Learning Algorithms Used

1. **Decision Tree Classifier** – A simple and interpretable model used to visualize decision boundaries.
2. **Random Forest Classifier** – An ensemble model that combines multiple decision trees to improve accuracy and prevent overfitting.

---

### 🗂️ Dataset

**Source:** [Kaggle - Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic)
**Main Features:**

* `Pclass` – Passenger class
* `Sex` – Gender
* `Age` – Age in years
* `SibSp` – Number of siblings/spouses aboard
* `Parch` – Number of parents/children aboard
* `Fare` – Ticket fare
* `Embarked` – Port of embarkation

**Target Variable:** `Survived` (0 = No, 1 = Yes)

---

### ⚙️ Workflow

1. **Data Collection:** Import the Titanic dataset from Kaggle.
2. **Data Cleaning:** Handle missing values and encode categorical variables.
3. **Exploratory Data Analysis (EDA):** Understand data distribution and relationships.
4. **Feature Selection:** Identify key predictors of survival.
5. **Model Building:** Train Decision Tree and Random Forest classifiers.
6. **Evaluation:** Compare performance using metrics like accuracy, confusion matrix, and feature importance.

---

### 📊 Results

* The **Random Forest model** achieved higher accuracy compared to the Decision Tree, showing better generalization.
* Key factors influencing survival include **Sex**, **Pclass**, and **Age**.

---

### 🧩 Tools & Libraries

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn
* Jupyter Notebook

---

### 📈 Example Output

```
Accuracy (Decision Tree): 0.79  
Accuracy (Random Forest): 0.83
```

---

### 🧑‍💻 Author

**Mainak Ball**
Data Science Enthusiast | Machine Learning Learner

---


---
