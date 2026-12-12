# BME2315_Module4

Repository for Module 4

Name: Tess Vithoulkas and Rafah Iftikhar

Course: BME 2315 Computational BME

Instructor: Lavie Ngo

Date: 12/11/2026

Description of the Repository: This repository contains Module4_Final_JupyterNotebook.ipnyb, which is a compilation of code and explanations to generate a model that predicts the DSS time in lung squamous cell carcinoma (LUSC) and lung adenocarcinoma (LUAD) from genes associated with replicative immorality. In this Jupyter Notebook, we conducted data analysis with PCA and both hierarchical and k means clustering to visualize patterns. Then, we built 3 supervised classification models: Logistic Regression, Random Forest, and Decision Tree to predict 1-year DSS based on replicative immortality-associated genes. Lastly, we evaluated the performance of our classification model using quantitative metrics; we shifted to 5-fold stratified CV scored by ROC-AUC to address class imbalance and set our final model to be Logistic Regression Tuned C = 1 with class-weight = 'balanced'.
