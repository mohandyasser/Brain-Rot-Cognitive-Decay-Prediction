# 🧠 Brain Rot — Cognitive Decay Prediction & Sentiment Analysis

A Data Science and Machine Learning project that explores the relationship between digital habits and cognitive decay, while also applying Natural Language Processing (NLP) to analyze sentiment in Steam game reviews.

## 📌 Project Overview

The project consists of two main parts:

1. **Cognitive Decay Prediction:** Using Machine Learning algorithms to classify cognitive decay levels based on behavioral and lifestyle features.
2. **Sentiment Analysis:** Using a fine-tuned DistilBERT model to classify Steam game reviews as Positive or Negative.

The goal is to combine predictive analytics and NLP techniques to extract meaningful insights from structured and unstructured data.

---

## 🎯 Part 1: Cognitive Decay Prediction

### Machine Learning Algorithms

We implemented and evaluated five different algorithms:

| Algorithm | Type |
|---|---|
| Decision Tree | Supervised Learning |
| Gaussian Naive Bayes | Supervised Learning |
| Logistic Regression | Supervised Learning |
| Random Forest | Supervised Learning |
| K-Means | Unsupervised Learning |

### Model Performance

The classification models were evaluated using Accuracy, Weighted F1-score, Macro F1-score, and Balanced Accuracy.

| Model | Accuracy | Weighted F1-score |
|---|---:|---:|
| Decision Tree | 87.83% | 87.85% |
| Gaussian Naive Bayes | 82.72% | 82.80% |
| Logistic Regression | 87.11% | 87.19% |
| Random Forest | **91.17%** | **91.13%** |

**Key Finding:** Random Forest achieved the highest accuracy and weighted F1-score among the supervised classification models.

### K-Means Clustering

K-Means was used to discover patterns and group participants into three clusters:

- Cluster 0: Mostly Normal.
- Cluster 1: Mostly Severe.
- Cluster 2: Mostly Mild.

The
