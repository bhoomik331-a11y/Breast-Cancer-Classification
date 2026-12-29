# Breast Cancer Classification Using Machine Learning

## Project Overview
This project uses machine learning to classify breast cancer tumors as Benign or Malignant using the Wisconsin Breast Cancer Diagnostic Dataset.

## Dataset
- Source: UCI Machine Learning Repository
- Total Records: 569
- Features: 30 numerical features
- Target: Diagnosis (Benign or Malignant)

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Google Colab

## Data Preprocessing
- Checked missing values
- Checked duplicate records
- Converted diagnosis labels into numerical values
- Removed unnecessary ID column
- Split data into training and testing sets
- Applied StandardScaler

## Dimensionality Reduction
Principal Component Analysis (PCA) was applied while retaining 95% of the variance.

## Machine Learning Models
1. Logistic Regression
2. Support Vector Machine (SVM)

## Model Evaluation
Models were evaluated using:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- Classification Report
- ## Model Performance Results

| Metric | Logistic Regression | SVM |
|---|---:|---:|
| Accuracy | 97% | 96% |
| Precision (Malignant) | 100% | 97% |
| Recall (Malignant) | 93% | 93% |
| F1-score (Malignant) | 96% | 95% |

## Conclusion

Logistic Regression achieved 97% accuracy, while SVM achieved 96% accuracy on the test dataset.

Both models achieved 93% recall for the Malignant class.

Logistic Regression performed slightly better overall in this experiment.

**Note:** This project is for educational purposes only and is not a clinical diagnostic tool.

## Project Purpose
This is an educational machine learning project demonstrating classification and model evaluation techniques. It is not intended for real-world medical diagnosis.

## Author
Bhoomi Maheshwari
