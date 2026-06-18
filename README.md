# ANN Iris Flower Classification

A professional Machine Learning project that classifies Iris flowers into three species using an Artificial Neural Network (ANN) built with TensorFlow/Keras.

---

## Project Overview

This project uses the famous Iris dataset to build a deep learning classification model. The model learns from flower measurements and predicts the species of a flower with high accuracy.

### Target Classes

- Iris Setosa
- Iris Versicolor
- Iris Virginica

---

## Dataset Information

The dataset contains **150 samples** with **4 input features**:

| Feature | Description |
|---------|--------------|
| Sepal Length | Length of sepal in cm |
| Sepal Width | Width of sepal in cm |
| Petal Length | Length of petal in cm |
| Petal Width | Width of petal in cm |

**Target Variable:** Iris Species

Dataset Source:
- Scikit-learn built-in Iris Dataset

---

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-Learn
- TensorFlow / Keras
- Joblib
- Matplotlib

---

## Project Workflow

### 1. Import Required Libraries

Import all necessary libraries for data processing, model building, and evaluation.

### 2. Load Dataset

- Load Iris dataset using Scikit-Learn.
- Convert data into a Pandas DataFrame.
- Add target column.

### 3. Data Preprocessing

- Check Missing Values
- Check Duplicate Values
- Dataset Information
- Statistical Summary

### 4. Feature & Target Separation

```python
X = df.drop("Target", axis=1)
y = df["Target"]
