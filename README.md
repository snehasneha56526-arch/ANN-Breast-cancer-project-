# 🧬 Breast Cancer Classification Using Artificial Neural Network (ANN)

![Python](https://img.shields.io/badge/Python-3.x-blue)
![TensorFlow](https://img.shields.io/badge/TensorFlow-Keras-orange)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-yellow)
![Project Status](https://img.shields.io/badge/Status-Ongoing-blue)

## 📌 Project Overview

This project is currently under development and focuses on building a Breast Cancer Classification model using an **Artificial Neural Network (ANN)**.

The project uses the Breast Cancer Wisconsin Diagnostic dataset available through Scikit-learn to classify breast cancer cases into two categories: **Malignant (cancerous)** and **Benign (non-cancerous)**.

The development process involves dataset exploration, data preprocessing, feature scaling, ANN architecture development, model training, performance evaluation, and visualization.

Each stage is being implemented and tested progressively to gain practical experience with Artificial Neural Networks and the machine learning workflow.

**Project Status: Ongoing 🚧**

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

### Breast Cancer Cell Images

<p align="center">
  <img src="./cells.png/Screenshot%202026-12-26%20160551.png" width="85%" alt="Breast cancer cell screenshot 1">
</p>

<p align="center">
  <img src="./cells.png/Screenshot%202026-12-26%20160605.png" width="85%" alt="Breast cancer cell screenshot 2">
</p>

<p align="center">
  <img src="./cells.png/Screenshot%202026-12-26%20160620.png" width="85%" alt="Breast cancer cell screenshot 3">
</p>

*These images are included for educational purposes to illustrate breast cell characteristics. They are not a diagnostic guide.*

- **Benign:** Non-cancerous growth.
- **Malignant:** Cancerous growth.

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
| Python | Programming language |
| NumPy | Numerical operations |
| Pandas | Data exploration and handling |
| TensorFlow / Keras | ANN development and training |
| Scikit-learn | Dataset loading, preprocessing and evaluation |
| Matplotlib | Data visualization |

## 🔄 Planned Project Workflow

The following workflow represents the stages planned for this project.

```mermaid
flowchart TD
    A["Dataset Loading"] --> B["Data Exploration"]
    B --> C["Feature and Label Separation"]
    C --> D["Train-Test Split (80:20)"]
    D --> E["Feature Scaling"]
    E --> F["ANN Model Development"]
    F --> G["Model Training"]
    G --> H["Model Evaluation"]
    H --> I["Performance Visualization"]
```

## 🧠 Planned ANN Architecture

The proposed Artificial Neural Network consists of an input layer, two hidden layers, and one output layer.

```mermaid
flowchart TD
    A["Input Layer<br/>30 Features"] --> B["Hidden Layer 1<br/>16 Neurons · ReLU"]
    B --> C["Hidden Layer 2<br/>8 Neurons · ReLU"]
    C --> D["Output Layer<br/>1 Neuron · Sigmoid"]
    D --> E["Prediction<br/>0 = Malignant<br/>1 = Benign"]
```

### Planned Model Configuration

| Component | Configuration |
|---|---|
| Input Layer | 30 features |
| Hidden Layer 1 | 16 neurons, ReLU |
| Hidden Layer 2 | 8 neurons, ReLU |
| Output Layer | 1 neuron, Sigmoid |
| Optimizer | Adam |
| Loss Function | Binary Crossentropy |
| Evaluation Metric | Accuracy |
| Epochs |
