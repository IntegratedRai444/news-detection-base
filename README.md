
# 📰 Fake News Detection System (Machine Learning Based)

## 📌 Project Overview
Fake news has become a major issue in the digital era, spreading misinformation rapidly through social media and online platforms.
This project implements a **Fake News Detection System** using **real-world CSV datasets** and **traditional Machine Learning techniques**.
The system classifies news articles as **Real** or **Fake** based on textual content analysis.

## 🎯 Objectives
- Detect fake and real news using real datasets
- Apply Natural Language Processing (NLP) techniques
- Train and evaluate supervised machine learning models
- Build an understandable and effective fake news classifier

## 🧠 Technologies Used
- Programming Language: Python
- Environment: Jupyter Notebook
- Libraries:
  - pandas
  - numpy
  - scikit-learn
  - nltk
  - matplotlib / seaborn
- Dataset Format: CSV files

## 📂 Dataset Description
The project uses **real labeled CSV datasets** containing news articles.

Typical dataset columns:
- title  : News headline
- text   : Full news content
- label  : 0 = Fake News, 1 = Real News

Dataset directory:
```
datasets/
```

## ⚙️ Methodology
### 1. Data Collection
- Real-world CSV datasets are used for training and testing

### 2. Data Preprocessing
- Text cleaning and normalization
- Stopword removal
- Tokenization

### 3. Feature Extraction
- Bag of Words (BoW)
- TF-IDF Vectorization

### 4. Model Training
- Logistic Regression
- Naive Bayes
- Support Vector Machine (SVM)

## 📊 Model Evaluation
- Accuracy Score
- Confusion Matrix
- Precision, Recall, F1-score

## ✅ Conclusion
This project demonstrates how Machine Learning and NLP techniques can be effectively used to detect fake news using real-world datasets.
It provides a strong foundation for further improvements such as deep learning or real-time deployment.
# news-detection-base
