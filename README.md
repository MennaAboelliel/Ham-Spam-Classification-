# 📊 Spam Detection using NLP (Machine Learning Project)

## 📌 Overview
This project is a Natural Language Processing (NLP) based spam detection system.  
It classifies SMS messages as either **Spam** or **Ham (Not Spam)** using different machine learning models.

The project is implemented in Google Colab and includes data preprocessing, feature engineering, visualization, and multiple classification algorithms for comparison.

---

## 🎯 Objective
The main goal of this project is to:
- Clean and preprocess text data
- Extract useful features from messages
- Build and compare multiple ML models
- Classify messages as spam or not spam

---

## 📂 Dataset
- File used: `spam.tsv`
- Format: Tab-separated values
- Columns:
  - `label` → spam or ham
  - `message` → SMS text content

---

## 🧠 Workflow

### 1️⃣ Data Preprocessing
- Lowercasing text
- Removing special characters and numbers
- Removing stopwords
- Stemming using PorterStemmer
- Creating cleaned text column

---

### 2️⃣ Feature Engineering
- Message length
- Number of punctuation marks
- TF-IDF vectorization

---

### 3️⃣ Data Visualization
- Distribution of message length for spam vs ham
- Distribution of punctuation usage
- WordCloud for spam messages

---

## 🤖 Machine Learning Models Used

The following models were trained and evaluated:

### 🔹 Random Forest Classifier
- Ensemble-based model
- Used with TF-IDF features

### 🔹 Support Vector Machine (SVM)
- Linear kernel SVC
- Good performance for text classification

### 🔹 Naive Bayes (MultinomialNB)
- Strong baseline for NLP tasks

### 🔹 Logistic Regression
- Simple and effective linear classifier

### 🔹 SGD Classifier
- Efficient linear model for large-scale data

---

## 📊 Evaluation Metrics
Each model was evaluated using:
- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-score)

---

## 📈 Results
- All models achieved strong performance in spam classification
- SVM and Logistic Regression performed particularly well
- TF-IDF helped significantly improve text feature representation

---

## 🧪 Example Predictions

```python
clf.predict(["Free entry in 2 a wkly comp to win FA Cup final tkts"])
# Output: spam

clf.predict(["Ok lar... Joking wif u oni..."])
# Output: ham
