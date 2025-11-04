# EEG Seizure Classification using Machine Learning

This project applies supervised learning to classify EEG segments as **Normal (0)** or **Seizure (1)** using tree-based machine learning methods.

## Overview
The workflow demonstrates a complete supervised learning pipeline:
- Data exploration and preprocessing  
- Training Decision Tree, C4.5 (Gain Ratio), and Random Forest models  
- Evaluating model accuracy and generalisation

## Dataset
- **Training set:** 3,171 samples × 17 features  
- **Testing set:** 829 samples × 17 features  
- **Features:** X1–X16  
- **Target:** y (0 = Normal, 1 = Seizure)

## Models Used
- Decision Tree (Gini)
- Decision Tree (Entropy)
- C4.5 via ChefBoost (Gain Ratio)
- Random Forest

The Random Forest achieved **100% accuracy** on the test data, confirming that the dataset was highly separable.

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt

