# 📊 Customer Churn Prediction using Artificial Neural Network (ANN) & Logistic Regression

This project predicts **customer churn** using both:
- 🔹 **Artificial Neural Network (ANN)**
- 🔹 **Logistic Regression (LR)**

The dataset used is **Churn Modelling Dataset** from Kaggle.  
The objective is to compare traditional machine learning vs. neural networks for churn prediction.

---

## 📁 Dataset

**Source:** Kaggle – *Churn Modelling Dataset*  
Link: https://www.kaggle.com/datasets/shrutimechlearn/churn-modelling

### Features (after preprocessing)
- 11 input features  
- Encoded categorical columns: `Geography`, `Gender`  
- Dropped identifier columns: `RowNumber`, `CustomerId`, `Surname`

### Target
- `Exited`:  
  - 0 → Customer did **not** churn  
  - 1 → Customer **churned**

---

## 🧼 Data Preprocessing

✔ Removed unnecessary columns  
✔ One-Hot Encoding (Geography, Gender)  
✔ Standardized numerical features using **StandardScaler**  
✔ Train–Test split: **80% train / 20% test**

---

**Loss:** Binary Crossentropy  
**Optimizer:** Adam  
**Epochs:** 100  
**Validation Split:** 20%  

Total Trainable Parameters: **145**

---

## 🚀 Model Training Curves

### 🔹 Loss Curve
(Your attached loss plot)

### 🔹 Accuracy Curve
(Your attached accuracy plot)

---

## ✅ Model Performance

### **🔷 ANN Results**
| Metric | Value |
|--------|--------|
| **Test Accuracy** | **85.7%** |
| **Confusion Matrix** | `[[1517, 90], [196, 197]]` |

#### ANN Confusion Matrix Interpretation
| | Predicted 0 | Predicted 1 |
|---|------------|-------------|
| **Actual 0** | 1517 (TN) | 90 (FP) |
| **Actual 1** | 196 (FN) | 197 (TP) |

➡ ANN correctly identifies many churn cases but still misses some (FN = 196).  
➡ Overall performs significantly better than Logistic Regression.

---

### **🔶 Logistic Regression Results**
| Metric | Value |
|--------|--------|
| **Test Accuracy** | **81.10%** |

➡ ANN outperforms Logistic Regression by ~**4.6%**.  
➡ ANN more effectively captures nonlinear patterns in churn behavior.

---

## 🔍 Why ANN Performs Better

- Churn patterns are usually **non-linear**.  
- ANN captures complex interactions between features:  
  - Credit score  
  - Tenure  
  - Geography  
  - Age  
  - Estimated salary  
- Logistic Regression learns only **linear** decision boundaries → underfits.

---
