# 🥗 Food Sanitary Quality Prediction (Kaggle – Alim’Confiance)  

## 📌 Project Overview  
This project leverages the **Alim’Confiance dataset** (official French food safety inspection results for 2023–2024) to build a machine learning model that predicts the sanitary quality of food establishments.  

The goal is to:  
- Help **regulatory authorities** prioritize inspections.  
- Enable **consumers** to make informed food safety choices.  
- Support **public health** by reducing foodborne illness risks.  

Sanitary quality is categorized into four classes:  
- **Très satisfaisant (Very satisfactory)**  
- **Satisfaisant (Satisfactory)**  
- **À améliorer (Needs improvement)**  
- **À corriger de manière urgente (Urgent correction needed)**  

---

## 🔹 Data Processing & Feature Engineering  
- **Data Cleaning**: Standardized addresses, corrected inconsistent city names (fuzzy matching).  
- **Categorical Encoding**: One-hot encoding for establishment activity types.  
- **Address Processing**: TF-IDF transformation on text columns (establishment name, address).  
- **Date & Postal Features**: Extracted temporal patterns and department codes.  
- **Feature Engineering**: Created binary flags for activities; selected **top 300 features** using Random Forest importance.  

---

## 🔹 Modeling  
Algorithms tested:  
- **Random Forest**  
- **XGBoost**  
- **LightGBM**  
- **CatBoost**  

### Results Summary  
- **Baseline**: Random Forest achieved the highest default accuracy (~0.67).  
- **Hyperparameter Tuning**:  
  - Random Forest: ~0.67 accuracy after GridSearch & RandomSearch.  
  - XGBoost: ~0.68 accuracy with tuned parameters.  
- **Comparison**:  
  - Random Forest – robust, simple, but less efficient with very large datasets.  
  - XGBoost – scalable and high-performing, requires careful tuning.  
  - CatBoost – excellent for categorical data, more resource-intensive.  

---

## 🔹 Final Approach: Ensemble Learning  
To enhance robustness, the final solution applied **ensemble majority voting** across the five top-performing models:  
- Random Forest (default, tuned 1 & 2)  
- XGBoost (tuned 1 & 2)  

✅ The ensemble approach delivered the **best predictive stability and accuracy (~0.68 CV accuracy)**.  

---

## 📌 Conclusion  
- Machine learning can predict food sanitary quality with **~68% cross-validated accuracy**.  
- **Ensemble voting** improved stability compared to single models.  
- This project demonstrates how ML can support **public health monitoring** by identifying high-risk establishments for inspection.  
