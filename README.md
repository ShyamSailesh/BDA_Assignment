# 📊 Big Data Analytics using PySpark

## 🚀 Overview

This project demonstrates the implementation of key Big Data Analytics techniques using **PySpark MLlib** on real-world datasets.

The project covers three major areas:

* 🔹 Classification (Fraud Detection)
* 🔹 Clustering (Retail Customer Segmentation)
* 🔹 Recommendation System (Books using ALS)

All tasks are implemented in **Google Colab** with proper evaluation metrics and visualizations.

---

## 🎯 Problem Statement

The main objective of this project is to apply scalable machine learning techniques using PySpark to solve real-world problems:

* Detect fraudulent transactions using classification models
* Group customers based on purchasing behavior using clustering
* Build a personalized recommendation system using collaborative filtering

---

## 🛠️ Technologies Used

* Python 🐍
* PySpark ⚡
* Google Colab ☁️
* Pandas 🧮
* Matplotlib 📈
* Seaborn 🎨

---

## 📂 Datasets Used

### 1️⃣ Classification – Credit Card Fraud Detection

* Real-world dataset with highly imbalanced classes
* Used to predict fraudulent transactions
---

### 2️⃣ Clustering – Online Retail Dataset

* Contains transaction details such as quantity and price
* Used to segment customers based on purchasing patterns

---

### 3️⃣ Recommendation System – Books Dataset

* User-book ratings dataset
* Used to generate recommendations using ALS algorithm

---

## ⚙️ Implementation Details

### 🔹 1. Classification (Logistic Regression)

* Feature vector creation using **VectorAssembler**
* Train-test split (80:20)
* Model: Logistic Regression

**Evaluation Metrics:**

* Accuracy
* Precision
* Recall
* F1 Score
* ROC AUC

📊 **Visualization:**

* Confusion Matrix Heatmap

---

### 🔹 2. Clustering (KMeans)

* Feature engineering using **VectorAssembler**
* Optimal K determined using **Elbow Method**
* Model: K-Means Clustering

**Evaluation Metric:**

* Silhouette Score

📊 **Visualization:**

* Cluster Scatter Plot
* Cluster Centers (Centroids)

---

### 🔹 3. Recommendation System (ALS)

* Collaborative Filtering using **ALS (Alternating Least Squares)**
* Train-test split on ratings data

**Evaluation Metric:**

* RMSE (Root Mean Square Error)

📊 **Visualization:**

* Actual vs Predicted Ratings Plot

---

## 📊 Results Summary

| Model               | Dataset       | Metric     | Value      |
| ------------------- | ------------- | ---------- | ---------- |
| Logistic Regression | Credit Card   | ROC AUC    | ~0.95      |
| K-Means             | Online Retail | Silhouette | ~0.6–0.8   |
| ALS                 | Books Dataset | RMSE       | ~0.8–1.2   |

---

## 🧠 Key Insights

* Fraud detection model performs well on imbalanced data using ROC AUC
* Clustering helps in identifying distinct customer segments based on purchasing behavior
* ALS model effectively generates personalized recommendations for users

These results highlight the capability of PySpark in handling large-scale data analytics tasks.

---

## ▶️ How to Run

1. Open the notebook in **Google Colab**
2. Install PySpark:

   ```bash
   !pip install pyspark
   ```
3. Run all cells sequentially
4. (Optional) Upload datasets if not using URLs

---

## 📁 Project Structure

```
📦 BDA_Assignment
┣ 📜 BDA_Assignment.ipynb
┣ 📜 README.md
```

---

## 🎯 Learning Outcomes

* Practical understanding of PySpark MLlib
* Implementation of classification, clustering, and recommendation systems
* Experience with real-world datasets
* Knowledge of model evaluation and visualization techniques

---

## 📌 Conclusion

This project showcases the application of PySpark in solving real-world problems using scalable machine learning techniques. It demonstrates how classification, clustering, and recommendation systems can be effectively implemented in a big data environment.

---

## 👨‍💻 Author

* **Name:** *K.Shyam Sailesh*
* **Course:** Big Data Analytics
* **Institution:** Chaitanya Bharathi Institute of Technology
* **Submitted To:** *Yenigalla Pallavi*
