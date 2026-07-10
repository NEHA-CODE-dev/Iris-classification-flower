# Iris Flower Classification

## Project Overview

This project builds a machine learning classification model to predict the species of an Iris flower using four features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

The project compares multiple machine learning algorithms and selects the best-performing model.

## Dataset

Iris Classification Dataset from Kaggle

https://www.kaggle.com/datasets/bhanupratapbiswas/iris-classification-dataset

## Algorithms Used

* K-Nearest Neighbors (KNN)
* Logistic Regression
* Decision Tree

## Evaluation Metrics

The models were evaluated using:

* Accuracy
* Confusion Matrix
* Precision
* Recall

All evaluated models achieved excellent performance on the Iris dataset.

## Saved Model

The final trained model is saved as:

```
best_model.pkl
```

## Example Inference

```python
import joblib

model = joblib.load("best_model.pkl")

sample = [[5.1, 3.5, 1.4, 0.2]]

prediction = model.predict(sample)

print(prediction)
```
