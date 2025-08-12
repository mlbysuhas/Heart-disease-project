# ❤️ Heart Disease Prediction using Machine Learning

📌 Project Overview
This project focuses on predicting the likelihood of heart disease in patients using machine learning classification techniques. Cardiovascular diseases are one of the leading causes of death globally, and early detection plays a crucial role in improving treatment outcomes. By leveraging historical patient data, this project aims to build an efficient predictive model that can assist in risk assessment.

---

## 📂 Dataset
- **Source**: UCI Machine Learning Repository / Kaggle
- **Features**:
  - Age, sex, chest pain type, resting blood pressure, cholesterol, fasting blood sugar, max heart rate, etc.
- **Target**:
  - `1` → Presence of heart disease  
  - `0` → Absence of heart disease

---

## ⚙️ Steps Involved
1. **Data Loading & Preprocessing**
   - Handle missing values
   - Encode categorical features
   - Scale numerical values

2. **Exploratory Data Analysis (EDA)**
   - Visualize class distribution
   - Correlation heatmap
   - Feature distribution plots

3. **Model Training**
   - Logistic Regression
   - Random Forest
   - KNN
   - Support Vector Machine (SVM)

4. **Model Evaluation**
   - Accuracy, Precision, Recall, F1-score
   - ROC-AUC curve
   - Confusion Matrix
     
5. **Feature Importance**
   This is where you'll get different information about each of the features in your data. You can do this via doing your own research (such as looking at the links above) or by talking      to a subject matter expert (someone who knows about the dataset).

---
## 🛠️ Technologies Used

   - Python
   - Pandas – Data manipulation
   - NumPy – Numerical computations
   - Matplotlib / Seaborn – Data visualization
   - Scikit-learn – Machine learning model training and evaluation


 ## 🚀 Outcome
  The final tuned model demonstrated high predictive accuracy and robust generalization ability. Such a model could be integrated into healthcare applications to provide quick and           reliable risk assessments, aiding doctors in early diagnosis.

---

## 🚀 Installation & Usage
```bash
# Clone the repository
git clone https://github.com/mlbysuhas/heart-disease-prediction.git

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook Heart-disease-project.ipynb
