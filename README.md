# ConsumerDNA — AI Customer Segmentation & Predictive Analytics System

## Overview

ConsumerDNA is a machine learning and business analytics project that analyzes customer behavior and automatically segments customers into different groups using Artificial Intelligence and clustering techniques.

The project helps businesses understand customer personalities, spending behavior, and purchasing patterns to improve marketing strategies and customer targeting.

---

## Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

---

## Features

* Exploratory Data Analysis (EDA)
* Customer Behavior Analysis
* Data Visualization
* Feature Scaling
* K-Means Clustering
* Elbow Method
* Silhouette Score Evaluation
* Customer Segmentation
* Customer Segment Prediction System
* Business Intelligence Insights

---

## Dataset

The project uses the Mall Customer Segmentation dataset containing:

* Customer ID
* Gender
* Age
* Annual Income
* Spending Score

Dataset Source:
https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python

---

## Exploratory Data Analysis

EDA was performed to:

* Understand customer demographics
* Analyze age distribution
* Analyze annual income patterns
* Analyze spending behavior
* Identify customer trends and patterns

Visualizations included:

* Age Distribution
* Annual Income Distribution
* Spending Score Distribution
* Elbow Method Graph
* Customer Segmentation Graph

---

## Machine Learning Technique

### K-Means Clustering

K-Means clustering was used to group customers into different segments based on:

* Annual Income
* Spending Score

The Elbow Method was used to determine the optimal number of clusters.

---

## Customer Segments Identified

* Average Customers
* High Income, High Spending Customers
* High Income, Low Spending Customers
* Low Income, High Spending Customers
* Low Income, Low Spending Customers

---

## Model Evaluation

### Silhouette Score

The clustering model was evaluated using Silhouette Score to measure clustering quality and separation between customer groups.

---

## Prediction System

The project includes an AI-based prediction system that can predict customer segments using:

* Annual Income
* Spending Score

Example:

* Income = 85
* Spending Score = 90

Predicted Segment:

* High Income, High Spending Customer

---

## Business Insights

* Premium customers can be targeted with luxury marketing campaigns.
* Budget customers may respond better to discounts and offers.
* High-spending customers are valuable for retention strategies.
* Customer segmentation helps businesses improve personalized marketing.

---

## Folder Structure

ConsumerDNA/
│
├── ConsumerDNA.ipynb
├── README.md
├── requirements.txt
│
├── dataset/
│   └── Mall_Customers.csv
│
├── images/
│   ├── age_distribution.png
│   ├── income_distribution.png
│   ├── spending_distribution.png
│   ├── elbow_method.png
│   └── customer_segments.png
│
└── outputs/
└── customer_insights.txt

---

## Outcome

This project demonstrates:

* Unsupervised Machine Learning
* Customer Analytics
* Business Intelligence
* Predictive Analytics
* AI-driven Customer Segmentation

The project combines machine learning with business strategy to generate meaningful customer insights and improve decision-making.

---

## Author

Developed by Monicka Sree
