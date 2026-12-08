# Copy-of-Agentic_AI_For_Personalised_Cardiac_Risk_Prediction

Agentic AI for Personalized Cardiac Risk Prediction Using Wearable Data and Medical History
(35,000 synthetic user records) (Machine Learning + Deep Learning)
GitHub Project Description
:::writing{variant="document" id="73182"}
# Agentic AI for Personalized Cardiac Risk Prediction Using Wearable Data and Medical History

## Project Overview

This project aims to develop an AI-based healthcare analytics system that predicts an individual's cardiac risk using wearable health measurements, demographic information, and medical history.

The project uses Python to generate 35,000 synthetic patient records containing health indicators such as heart rate, Heart Rate Variability (HRV), daily steps, sleep patterns, blood oxygen levels, blood pressure, BMI, diabetes status, cholesterol levels, and previous cardiac events.

The generated dataset is processed, analyzed, and used to train multiple Machine Learning and Deep Learning models to estimate cardiac risk.

## Key Features

1. **Synthetic Data Generation:** Creates 35,000 artificial patient records with statistically correlated health indicators.
2. **Exploratory Data Analysis (EDA):** Analyzes health patterns, distributions, and correlations using visualizations.
3. **Data Preprocessing:** Handles missing values, duplicate records, categorical encoding, and feature scaling.
4. **Feature Engineering:** Generates additional indicators such as pulse pressure, mean arterial pressure (MAP), cholesterol ratios, and health risk flags.
5. **Machine Learning Models:** Implements Logistic Regression, Random Forest, and LightGBM for cardiac event prediction.
6. **Deep Learning:** Implements a TensorFlow/Keras neural network for multi-output cardiac risk prediction.
7. **Model Explainability:** Uses SHAP to identify important features influencing model predictions.
8. **Personalized Prediction:** Tests trained models using an individual patient health profile.
9. **Model Saving:** Exports trained machine learning models using Joblib.

## Technologies Used

- Python
- Google Colab / Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- LightGBM
- TensorFlow / Keras
- SHAP
- Joblib

## Applications

- Healthcare data analytics
- Cardiac risk prediction research
- Wearable health monitoring analytics
- Personalized health risk assessment
- Machine Learning and Deep Learning experimentation
- Explainable AI in healthcare

## Dataset Information

- Total Records: 35,000
- Dataset Type: Synthetic medical and wearable health data
- Output Format: CSV
- Input Features: Demographics, wearable vitals, medical history, and metabolic indicators

## Disclaimer

The dataset is synthetically generated and does not represent real patients. Predictions are experimental and must not be used for medical diagnosis or treatment decisions.
:::Project workflow
1. Synthetic Data Generation
   35,000 artificial patient records.
2. Exploratory Data Analysis
   Visualize health patterns and correlations.
3. Data Preprocessing
   Clean, encode and scale the data.
4. Feature Engineering
   Create additional health indicators.
5. Machine Learning
   Logistic Regression, Random Forest and LightGBM.
6. Deep Learning
   TensorFlow multi-output neural network.
7. Explainable AI
   SHAP feature importance analysis.
8. Personalized Prediction
   Estimate risk level and cardiac category for a sample patient.
One important observation about your notebook
Your notebook's title says Agentic AI, but the current implementation contains:
- Machine Learning
- Deep Learning
- SHAP explainability
- Individual patient prediction
It does not yet implement an actual AI agent, LLM, RAG system, or autonomous tool-calling workflow.

So, before presenting it as a completed Agentic AI project, you'll need to add that component.

Also, the neural network's risk levels and cardiac categories are synthetically derived using heuristic formulas. The reported accuracy is therefore performance against simulated labels, not proof of real-world clinical accuracy.

My recommendation: Keep this notebook as the core prediction engine, then build the Agentic AI layer on top of it. That will make the project title and implementation match.

## Author

**Created by Raj Aman**

Feel free to use this project for learning and educational purposes.
Please use it responsibly and ethically.

If you find this project useful, don't forget to give it a ⭐ on GitHub!
