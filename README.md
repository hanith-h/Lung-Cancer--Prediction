# 🫁 Lung Cancer Prediction

A Machine Learning project that predicts **lung cancer survival outcomes** using patient diagnosis data.  
This project explores clinical, lifestyle, and demographic features to help understand factors influencing survival in lung cancer patients.

---

## 📘 Project Overview

Lung cancer is one of the most common and fatal diseases worldwide.  
This project aims to build a predictive model that can identify survival likelihood based on patient data such as age, gender, smoking status, BMI, and cancer stage.

**Objective:**  
Develop a supervised learning model that predicts whether a patient is likely to **survive or not** based on their medical and lifestyle attributes.

---

## 📊 Dataset Details

**File:** `dataset_med.csv`  
**Source:** Custom dataset (derived from clinical data samples)

### 🧩 Features
| Column | Description |
|--------|--------------|
| `id` | Unique patient identifier |
| `age` | Patient age at diagnosis |
| `gender` | Male / Female |
| `country` | Region or country of residence |
| `diagnosis_date` | Date of lung cancer diagnosis |
| `cancer_stage` | Cancer stage (I–IV) |
| `family_history` | Family history of cancer (Yes/No) |
| `smoking_status` | Current / Former / Never / Passive smoker |
| `bmi` | Body Mass Index |
| `cholesterol_level` | Cholesterol measurement |
| `hypertension` | High blood pressure (Yes/No) |
| `asthma` | Asthma presence (Yes/No) |
| `cirrhosis` | Liver cirrhosis (Yes/No) |
| `other_cancer` | Other cancer history (Yes/No) |
| `treatment_type` | Surgery / Chemotherapy / Radiation / Combined |
| `end_treatment_date` | Date treatment ended |
| `survived` | Target variable (Yes/No) |

---

## ⚙️ Project Workflow

1. **Data Preprocessing**
   - Handling missing values and categorical encoding  
   - Feature scaling and normalization  
   - Conversion of categorical variables into numeric form  

2. **Exploratory Data Analysis (EDA)**
   - Visualization of distributions and correlations  
   - Understanding impact of smoking, stage, and treatment on survival  

3. **Model Development**
   - Split dataset into training and testing sets  
   - Train multiple ML models (e.g., Logistic Regression, Random Forest, SVM)  
   - Evaluate model performance with accuracy, precision, recall, and F1-score  

4. **Model Evaluation**
   - Confusion Matrix  
   - ROC-AUC Curve  
   - Feature Importance Visualization  

---

## 🧠 Technologies Used

- Python 3.x  
- Jupyter Notebook (`.ipynb`)  
- Libraries:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `scikit-learn`
  - `xgboost` *(if used)*

---

## 🚀 How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/Lung-Cancer-Prediction.git
   cd Lung-Cancer-Prediction
Install dependencies:

bash
Copy code
pip install -r requirements.txt
Launch Jupyter Notebook:

bash
Copy code
jupyter notebook
Open and run:

Copy code
Lung_Cancer_Prediction.ipynb
📈 Results
Achieved accuracy of X% (replace with your actual result)

Most significant predictors: Cancer Stage, Smoking Status, Age, Treatment Type

Visualized feature importance and model performance metrics

🧑‍💻 Author :  Hanith
📧 Contact: hanithharid@mail.com
🔗 GitHub: github.com/hanith-h


