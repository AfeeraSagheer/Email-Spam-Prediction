# Email-Spam-Prediction
# Email Spam Prediction using Machine Learning

## Project Overview

The Email Spam Prediction project is a Machine Learning-based application that classifies emails as **Spam** or **Ham (Not Spam)**. The project uses Natural Language Processing (NLP) techniques and machine learning algorithms to analyze email text and predict whether the message is unwanted spam.

This project demonstrates the complete machine learning workflow including:

* Data loading
* Data preprocessing
* Exploratory Data Analysis (EDA)
* Feature extraction using TF-IDF Vectorizer
* Model training
* Model evaluation
* Prediction system creation

---

# Dataset Information

The dataset contains email messages with two columns:

| Column Name | Description                      |
| ----------- | -------------------------------- |
| Category    | Label of the email (Spam or Ham) |
| Message     | Email text content               |

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn

---

# Machine Learning Workflow

## 1. Data Collection

The dataset is loaded using Pandas from a CSV file.

```python
spam_base = pd.read_csv("/content/drive/MyDrive/email.csv")
```

---

## 2. Data Preprocessing

The preprocessing steps include:

* Handling missing values
* Label encoding
* Text cleaning
* Converting labels into numerical format

Example:

```python
spam_base.loc[spam_base['Category'] == 'spam', 'Category'] = 0
spam_base.loc[spam_base['Category'] == 'ham', 'Category'] = 1
```

---

## 3. Exploratory Data Analysis (EDA)

Different graphs were created using Matplotlib and Seaborn to understand:

* Distribution of spam and ham emails
* Word frequency
* Message length analysis
* Correlation analysis

---

## 4. Feature Extraction

TF-IDF Vectorizer was used to convert textual email data into numerical feature vectors.

```python
from sklearn.feature_extraction.text import TfidfVectorizer
```

TF-IDF helps the machine learning model understand the importance of words in emails.

---

## 5. Train-Test Split

The dataset was divided into training and testing sets.

```python
from sklearn.model_selection import train_test_split
```

---

## 6. Model Training

Machine learning algorithms such as:

* Logistic Regression
* Naive Bayes
* Support Vector Machine (Optional)

were used to train the model.

Example:

```python
from sklearn.linear_model import LogisticRegression
model = LogisticRegression()
model.fit(X_train, Y_train)
```

---

# Model Evaluation

The model was evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report

Example:

```python
accuracy_score()
confusion_matrix()
classification_report()
```

---

# Prediction System

A predictive system was created where users can input custom email text and the model predicts whether the email is spam or ham.

Example:

```python
input_mail = ["Congratulations! You won a free lottery ticket."]
```

---

# Project Features

* Email spam detection
* Text preprocessing
* NLP implementation
* TF-IDF vectorization
* Machine learning classification
* Model evaluation metrics
* Real-time prediction capability

---

# Libraries Used

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report
```

---

# Future Improvements

* Deploy the model using Flask or Streamlit
* Improve accuracy using Deep Learning
* Add real-time email filtering
* Use advanced NLP techniques

---

# Conclusion

This project successfully demonstrates how Machine Learning and Natural Language Processing can be used to detect spam emails. The model helps automate email filtering and improves communication security by identifying unwanted messages efficiently.

---

# Author

**Afeera Sagheer**
Machine Learning & Data Science Enthusiast
