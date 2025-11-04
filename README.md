# 🎬 Film Junky Union – Sentiment Analysis for Movie Reviews (NLP)

A sentiment analysis project developed for **Film Junky Union**, a growing community of classic movie enthusiasts.  
The goal of this project was to **automatically detect negative movie reviews** using a labeled IMDB dataset.  
The model needed to achieve an **F1-score of at least 0.85** on the test set — a target successfully reached and surpassed.

---

## 🧠 Project Overview

This project focuses on **Natural Language Processing (NLP)** techniques to classify movie reviews as _positive_ or _negative_.  
Multiple models were trained and evaluated using different text vectorization methods (TF-IDF, Word Embeddings, and Transformers).

The best-performing model — **Logistic Regression with TF-IDF** — achieved an **F1-score of 0.88**, exceeding the project requirement.

---

## 🧩 Objectives

- Clean and preprocess a real-world dataset of IMDB movie reviews.
- Explore the data to identify key distribution patterns and sentiment trends.
- Implement multiple machine learning models for sentiment classification.
- Evaluate and compare models using accuracy, F1-score, APS, and ROC-AUC.
- Achieve at least **0.85 F1-score** on the test dataset.

---

## 📊 Exploratory Data Analysis (EDA)

Several visualizations were created to better understand the dataset:

- **Distribution of positive and negative reviews over time**
- **Distribution of ratings** across all movies
- **Number of reviews per movie** (bar and KDE plots)
- **Number of movies released per year**

These analyses provided valuable insights into data balance, sentiment tendencies, and time-based review trends.

---

## 🧪 Models and Results

| Model                            | Accuracy (Train) | Accuracy (Test) | F1 (Train) | F1 (Test) | APS (Test) | ROC-AUC (Test) |
| -------------------------------- | ---------------- | --------------- | ---------- | --------- | ---------- | -------------- |
| **Dummy Classifier**             | 0.50             | 0.50            | 0.00       | 0.00      | 0.50       | 0.50           |
| **Logistic Regression (TF-IDF)** | 0.93             | **0.88**        | 0.93       | **0.88**  | 0.95       | **0.95**       |
| **LightGBM**                     | 0.92             | 0.86            | 0.92       | 0.87      | 0.94       | 0.94           |
| **Random Forest**                | 0.88             | 0.84            | 0.89       | 0.84      | 0.91       | 0.92           |
| **BERT (Transformers)**          | 0.84             | 0.82            | 0.83       | 0.82      | 0.90       | 0.90           |

✅ **Best Model:** Logistic Regression + TF-IDF  
It achieved an **F1-score of 0.88** on the test set, surpassing the 0.85 benchmark.

Although **BERT** showed slightly lower scores, it displayed **excellent consistency** between train and test metrics, indicating strong generalization capability.

---

## 🧩 Tech Stack

| Category                         | Tools                                                                            |
| :------------------------------- | :------------------------------------------------------------------------------- |
| **Language**                     | Python 3.10                                                                      |
| **Data Processing**              | Pandas, NumPy                                                                    |
| **Visualization**                | Matplotlib, Seaborn                                                              |
| **Modeling**                     | Scikit-learn (Logistic Regression, Random Forest), LightGBM, BERT (Transformers) |
| **Vectorization / NLP**          | TF-IDF, ToktokTokenizer, spaCy, NLTK (stopwords)                                 |
| **Text Cleaning**                | re, string                                                                       |
| **Optimization**                 | GridSearchCV (hyperparameter tuning)                                             |
| **Evaluation Metrics**           | Accuracy, F1-score, Average Precision Score (APS), ROC-AUC                       |
| **Transformers / Deep Learning** | Hugging Face Transformers, Torch (PyTorch backend)                               |
| **Progress & Runtime**           | tqdm (progress bars), time (execution tracking), math (metric calculations)      |

---

## ⚙️ Workflow

1. **Data Loading and Cleaning**

   - Removed duplicates and null values
   - Normalized text (lowercase, punctuation removal, etc.)

2. **EDA and Visualization**

   - Explored review and rating distributions
   - Analyzed sentiment trends by year

3. **Feature Engineering**

   - Implemented **TF-IDF** and **word embeddings**
   - Tokenized text for transformer-based models

4. **Model Training**

   - Trained multiple classifiers: Logistic Regression, LightGBM, Random Forest, and BERT

5. **Evaluation**
   - Compared metrics (F1, Accuracy, APS, ROC-AUC) across models
   - Selected the model with the highest performance

---

## 🧾 Key Insights

- **TF-IDF-based models** still perform exceptionally well for traditional sentiment analysis tasks.
- **Transformer models** (like BERT) generalize better and remain stable even on unseen data.
- Data imbalance and linguistic nuance remain major challenges in sentiment classification.

---

## 🏁 Conclusion

The project successfully achieved its objective by developing a **high-performing NLP model** for movie review sentiment classification.  
The **Logistic Regression + TF-IDF** pipeline stood out with an **F1-score of 0.88**, confirming its reliability and interpretability for practical deployment.

---
