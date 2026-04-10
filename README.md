
# Diabetes Prediction System 🏥

## About The Problem
Diabetes is one of the fastest-growing chronic diseases globally, affecting over 
537 million adults as of 2021 — a number projected to rise to 783 million by 2045. 
In India alone, over 77 million people are currently diagnosed with Type 2 diabetes, 
making it the diabetes capital of the world. Early detection is critical because 
diabetes caught in its early stages can be managed effectively, preventing severe 
complications like kidney failure, blindness, and cardiovascular disease.

Machine learning offers a powerful solution — by analyzing patterns in routine 
medical measurements, models can flag high-risk patients early, enabling doctors 
to intervene before the disease fully develops.

## What This Project Does
This project builds a Diabetes Prediction System trained on the Pima Indians 
Diabetes Database. Given 8 routine medical measurements of a patient, the model 
predicts whether the patient is diabetic or non-diabetic using a Support Vector 
Machine (SVM) classifier.

## Dataset
[Pima Indians Diabetes Database — UCI Machine Learning](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)

- 768 patient records
- 8 input features
- Binary target: 0 = Non-Diabetic, 1 = Diabetic
- Dataset has class imbalance: 500 non-diabetic vs 268 diabetic

## Input Features
| Feature | Description |
|---|---|
| Pregnancies | Number of times pregnant |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic blood pressure (mm Hg) |
| SkinThickness | Triceps skin fold thickness (mm) |
| Insulin | 2-Hour serum insulin (mu U/ml) |
| BMI | Body mass index (weight in kg / height in m squared) |
| DiabetesPedigreeFunction | Diabetes likelihood based on family history |
| Age | Age in years |

## Model
| Model | Training Accuracy | Test Accuracy |
|---|---|---|
| SVM — Linear Kernel | 78.50% | 74.67% |

Stratified train-test split (80-20) was used to preserve the class 
distribution in both training and test sets.

## Project Workflow
- Loaded and analyzed the Pima Indians Diabetes dataset
- Performed statistical exploration and class distribution analysis
- Standardized all features using StandardScaler for SVM compatibility
- Applied stratified train-test split to handle class imbalance
- Trained a Support Vector Machine with linear kernel
- Evaluated model on both training and test data
- Built a real-time prediction system for new unseen patient data

## How To Run
```bash
pip install numpy pandas scikit-learn
jupyter notebook DiabetesPrediction.ipynb
```

## Sample Prediction
```python
input_data = (5, 166, 72, 19, 175, 25.8, 0.587, 51)
# Output → The person is diabetic
```

## Tech Stack
Python | NumPy | Pandas | Scikit-learn | SVM | StandardScaler

## Future Improvements
- Add more models (Random Forest, XGBoost) for comparison
- Handle class imbalance using SMOTE
- Build a Streamlit web interface for real-time predictions
- Deploy on Streamlit Cloud for public access