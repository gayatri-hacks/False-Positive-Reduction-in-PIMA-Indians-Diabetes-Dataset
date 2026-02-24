False Positive Reduction in PIMA Indians Diabetes Dataset
Overview

This project builds a two-stage machine learning pipeline designed to reduce false positives in diabetes prediction using the PIMA Indians Diabetes Dataset.
The workflow includes a main classifier, followed by a meta-classifier that filters out potential false positives to improve reliability in healthcare-related predictions.

Objectives

Train a strong baseline model for diabetes prediction.

Reduce false positives using a secondary classifier (meta-classifier).

Perform feature engineering, hyperparameter tuning, and model comparison.

Evaluate the complete end-to-end pipeline using standard classification metrics and visualizations.

Dataset

The PIMA Indians Diabetes Dataset contains medical diagnostic measurements used to predict the likelihood of diabetes.
Features include glucose level, blood pressure, BMI, age, insulin levels, and others.

Project Structure

Data Loading and Preprocessing

Handling missing or zero-value entries.

Normalization and optional feature transformations.

Main Model Development

Experiments with multiple classifiers.

Best model selected based on validation accuracy and stability.

Hyperparameter tuning using grid search.

Meta-Classifier for False Positive Reduction

Trained on the main model’s output probabilities.

Learns to identify and filter out potential false positives.

Feature Engineering

Creation of additional derived features.

Improved separability for both main and meta-classifier.

Evaluation

Classification report for baseline vs. improved pipeline.

Confusion matrices for both stages.

Precision-Recall and ROC curves.

Comparison of false positive counts before and after applying the meta-classifier.

Visualizations

The notebook includes:

ROC curves for the main and meta-classifier.

Precision-Recall curves.

Confusion matrices.

Bar chart comparing false positives before and after the meta-classifier.

These visualizations help quantify how well the pipeline reduces false positives while maintaining overall accuracy.

Key Results

Improved accuracy and more stable predictions after tuning.

Significant reduction in false positives using the meta-classifier stage.

End-to-end pipeline outperforms standalone classifier performance.

Technologies Used

Python

Scikit-learn

LightGBM (if used as the final main model)

NumPy and Pandas

Matplotlib and Seaborn

How to Run

Install required Python libraries:

pip install numpy pandas scikit-learn lightgbm matplotlib seaborn


Open the notebook:

jupyter notebook False_Positive_Reduction_in_PIMA_Indians_Diabetes_Dataset.ipynb


Run all cells in sequence.

Future Improvements

Incorporate deep learning models for improved representation learning.

Explore cost-sensitive learning to directly minimize false positive risk.

Implement calibration techniques for probability outputs.
