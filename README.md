#  Framingham Dataset

## 📌 Project Overview
This project uses the **Framingham Heart Study dataset** to predict the **10-year risk of coronary heart disease (CHD)**.  
We applied **Machine Learning models** including **Logistic Regression, Random Forest, and SVM** to compare performance and identify the best model.

---

## 📊 Dataset
- Source: Framingham Heart Study  
- Total Rows: **4238**  
- Total Features: **16**  
- Target: **`TenYearCHD`** (Binary → 1: Risk of CHD, 0: No Risk)

### Columns:
- Age, Sex, Education, Current Smoker, Cigarettes Per Day  
- Blood Pressure (SysBP, DiaBP), Cholesterol (totChol, BMI)  
- Heart Rate, Glucose, Diabetes, Prevalent Stroke/Hypertension  
- **TenYearCHD (Target)**  

---

## 🔧 Data Preprocessing
1. Checked for missing values → handled by dropping null rows.  
2. Converted categorical columns (like `male`, `education`) into numerical format if needed.  
3. Normalized features where necessary.  
4. Split dataset: **80% Training, 20% Testing**.  

---

## 🤖 Machine Learning Models
We trained and tested **three ML models**:

- **Logistic Regression**  
- **Random Forest Classifier**  
- **Support Vector Machine (SVM)**  

---

## 📈 Model Evaluation
Metrics used:
- **Accuracy**
- **Precision**
- **Recall**
- **Confusion Matrix**
- **ROC-AUC Curve**

---

## ✅ Results
| Model               | Accuracy | Precision |
|----------------------|----------|-----------|
| Logistic Regression | **84.3%** | **79.2%** |
| Random Forest       | **86.7%** | **81.4%** |
| SVM                 | **85.5%** | **80.1%** |

---

## 📊 Visualization
- ROC-AUC curve plotted for best-performing model (Random Forest).  
- Confusion matrices compared across models.  

---

## 🚀 How to Run
```bash
# Clone repo
git clone https://github.com/yourusername/framingham-heart-disease.git
cd framingham-heart-disease

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook
