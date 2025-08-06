# Autism (ASD) Prediction Analysis with Machine Learning

[](https://opensource.org/licenses/MIT)
[](https://www.python.org/downloads/)
[](https://scikit-learn.org/)

A data analysis and machine learning project to identify key factors and build a predictive model for Autism Spectrum Disorder (ASD) based on screening questionnaire and demographic data.

-----

### ⚠️ Important and Ethical Disclaimer

**This project is intended purely for research and educational purposes.** The model developed here **IS NOT A MEDICAL DIAGNOSTIC TOOL**. A diagnosis of ASD can only be made by a qualified healthcare professional after a comprehensive clinical evaluation.

The purpose of this project is to analyze patterns in data and understand which factors are most correlated with screening outcomes, not to label or diagnose individuals.

-----

### 📝 Project Description

This project uses machine learning techniques to analyze data collected from an autism screening questionnaire (such as the AQ-10). The goal is to build a classification model that can distinguish between individuals who exhibit traits of ASD and those who do not, based on questionnaire answers and demographic information. In addition to building a predictive model, this project also focuses on model interpretation to identify the most influential features (questions or demographic attributes) in the prediction.

### 🎯 Purpose & Motivation

  - **Understand Predictive Factors**: To identify which questions and demographic attributes are the strongest indicators in the ASD screening data.
  - **Explore Screening Tools**: To explore the potential of machine learning as an aid for quick and efficient initial screening, which may encourage individuals to seek professional consultation.
  - **Education**: To provide a case study on how machine learning can be applied to psychological and behavioral data, with an emphasis on interpretability and ethics.

### ✨ Key Features

  - **Exploratory Data Analysis (EDA)**: An in-depth investigation of the relationships between various features and the ASD diagnosis outcome.
  - **Data Preprocessing**: Effective handling of categorical and numerical data in preparation for modeling.
  - **Interpretable Classification Models**: Implementation of models like **Random Forest** that allow for feature importance analysis.
  - **Comprehensive Performance Evaluation**: Use of relevant evaluation metrics (Precision, Recall, F1-Score, Confusion Matrix) to understand the model's strengths and weaknesses.

### 📊 Dataset

The model is trained using the "Autistic Spectrum Disorder Screening Data" dataset available at the UCI Machine Learning Repository. This dataset includes data for adults, adolescents, and children. This project primarily focuses on the adult data.

  - **Source**: [UCI ASD Screening Data for Adult](https://www.google.com/search?q=https://archive.ics.uci.edu/dataset/374/autism%2Bscreening%2Badult)
  - **Key Features**:
      - `A1_Score` - `A10_Score`: Binary answers (1 or 0) to the 10 questions from the AQ-10 questionnaire.
      - `age`: Age in years.
      - `gender`: Gender.
      - `ethnicity`: The respondent's ethnicity.
      - `jundice`: Whether the respondent had jaundice at birth.
      - `autism`: Whether a first-degree relative has ASD.
      - `country_of_res`: The respondent's country of residence.
      - `result`: The total score from the questionnaire.
  - **Target Variable**: `Class/ASD` - The diagnostic result (YES/NO or 1/0).

### 🛠️ Tech Stack

  - **Language**: Python 3.8+
  - **Analysis Libraries**: Pandas, NumPy
  - **Visualization Libraries**: Matplotlib, Seaborn
  - **Machine Learning Library**: Scikit-learn

```

### 🧠 Methodology and Model

This project is approached as a **binary classification** problem.

**1. Data Preprocessing:**

  - **Handling Missing Values**: Filling or removing missing data if any exists.
  - **Encoding Categorical Features**: Converting non-numeric features like `gender`, `ethnicity`, and `jundice` into a numerical representation using techniques like One-Hot Encoding.

**2. Model Used:**

  - **Random Forest Classifier**: This model was chosen for its strong performance on tabular data, its robustness against overfitting (when properly configured), and most importantly, its ability to provide **feature importance** metrics. This allows us to rank which features are most predictive.

**3. Model Evaluation:**
Given the health context, the chosen evaluation metrics are:

  - **Recall (Sensitivity)**: Very important. This metric measures the model's ability to correctly identify all actual positive cases. In this context, we want to minimize false negatives (failing to detect someone who may have ASD traits).
  - **Precision**: Measures how accurate the positive predictions made by the model are.
  - **F1-Score**: The harmonic mean of Precision and Recall.
  - **Confusion Matrix**: To see a detailed breakdown of the model's performance on each class.

### 🤝 Contributing

Contributions in the form of analysis improvements, addition of new models, or documentation enhancements are very welcome. Please **Fork** this repository, create a new **Branch**, and submit a **Pull Request**.

### 📄 License

This project is licensed under the **MIT License**.
