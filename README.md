# 🧬 Breast Cancer Classification Using Artificial Neural Network (ANN)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-yellow)
![Project Status](https://img.shields.io/badge/Status-Ongoing-blue)

## 📌 Project Overview

This project is currently under development and focuses on building a Breast Cancer Classification model using an **Artificial Neural Network (ANN)**.

The project uses the Breast Cancer Wisconsin dataset available through Scikit-learn to classify breast cancer cases into two categories: **Malignant (cancerous)** and **Benign (non-cancerous)**.

The development process involves dataset exploration, data preprocessing, feature scaling, ANN architecture development, model training, performance evaluation, and visualization.

Each stage is being implemented and tested progressively to gain practical experience with Artificial Neural Networks and the machine learning workflow.

<badge color="info">Project Status: Ongoing 🚧</badge>

## 🎯 Project Objectives

- Explore and understand the Breast Cancer Wisconsin dataset.
- Perform data preprocessing and feature scaling.
- Develop an Artificial Neural Network using TensorFlow and Keras.
- Train the model using the prepared dataset.
- Evaluate model performance using classification metrics.
- Visualize training and validation accuracy.
- Understand how ANN models perform binary classification.
- Gain practical experience in implementing a complete deep learning workflow.

## 🧫 Understanding Breast Cancer Cells

Breast cancer classification involves distinguishing between benign and malignant cases.

### Benign vs Malignant Cell Comparison

<p align="center">
  <img src="./cells.png" width="30%">
  <img src="./cells%20(1).png" width="30%">
  <img src="./cells%20(2).png" width="30%">
</p>

- **Benign:** Non-cancerous growth. Cells generally appear more organized.
- **Malignant:** Cancerous growth. Cells may show irregular shapes and abnormal growth patterns.

*The image is for educational illustration only and is not a diagnostic guide.*

## 📊 Dataset Information

The project uses the **Breast Cancer Wisconsin Diagnostic dataset** from `sklearn.datasets`.

| Property | Details |
|---|---|
| Dataset | Breast Cancer Wisconsin Diagnostic |
| Total Samples | 569 |
| Input Features | 30 |
| Target Classes | 2 |
| Problem Type | Binary Classification |
| Source | Scikit-learn |

### Target Classes

| Label | Class |
|---|---|
| 0 | Malignant |
| 1 | Benign |

### Input Features

The dataset contains 30 numerical features calculated from digitized images of breast mass samples.

These features describe different characteristics of cell nuclei.

Examples include:

- Radius
- Texture
- Perimeter
- Area
- Smoothness
- Compactness
- Concavity
- Concave points
- Symmetry
- Fractal dimension

Each characteristic includes measurements such as mean, standard error, and worst value.

**Input (X):** 30 numerical features.

**Output (y):** Target class (0 or 1).

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python
