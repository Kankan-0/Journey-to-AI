# E-Office SLA Breach Prediction Using Machine Learning

## Overview
This project uses Machine Learning to predict whether E-Office files or tickets are likely to breach their SLA deadlines using historical records.

📓 [Open eOffice logs breach prediction Notebook](Kankan_LabAssignment2.ipynb)

## Algorithms Used
- Decision Tree Classifier
- Logistic Regression

## Technologies Used
- Python
- Pandas, NumPy
- Matplotlib
- Scikit-learn

## Workflow
1. Load and explore the dataset.
2. Preprocess and split the data.
3. Train both classification models.
4. Evaluate using Accuracy, Precision, Recall, and F1-score.
5. Compare model performance.

## Results

| Metric | Decision Tree | Logistic Regression |
|--------|---------------|---------------------|
| Precision | 85% | 91.1% |
| Recall | 75.6% | 91.1% |

**Conclusion:** Logistic Regression performed better in identifying potential SLA breaches.

## How to Run
1. Install dependencies:
   `pip install pandas numpy matplotlib seaborn scikit-learn`
2. Place `eoffice_logs.csv` inside the `data/` folder.
3. Open and run the Jupyter Notebook.
