# 🚀 XGBoost Breast Cancer Classification

A Machine Learning project that implements the **XGBoost (Extreme Gradient Boosting)** algorithm for **breast cancer classification** using Python.

---

## 📌 Project Overview

This project uses **XGBoost**, a powerful ensemble machine learning algorithm, to perform a **binary classification** task using the Breast Cancer dataset from Scikit-learn.

The model learns from medical measurement features and predicts the target class.

---

## 🧠 What is XGBoost?

**XGBoost** stands for **Extreme Gradient Boosting**.

It is a supervised machine learning algorithm based on an ensemble of decision trees.

XGBoost builds multiple decision trees sequentially, where new trees are designed to improve the prediction errors made by previous trees.

### 🔄 Simple Working Flow

```text
📊 Training Data
      ↓
🌳 Decision Tree 1
      ↓
❌ Prediction Errors
      ↓
🌳 Decision Tree 2 Improves Errors
      ↓
🔁 More Decision Trees
      ↓
🚀 Final Combined Prediction
