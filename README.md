## 🛒 Big Mart Sales Prediction Using Machine Learning

### 📌 Situation

The goal was to predict product sales across multiple retail stores. The dataset presented challenges such as **missing values**, **inconsistent product category labels**, and **variation across different outlet types**.

---

### ⚙️ Steps / Actions Performed

1. Cleaned the dataset and handled missing values in **Item_Weight** and **Item_Visibility**
2. Corrected inconsistent product category labels to ensure data consistency
3. Encoded categorical variables using appropriate encoding techniques
4. Scaled numerical features to improve model performance
5. Trained an **XGBoost Regressor**, chosen because it performs well on **structured data with multiple features** and captures non-linear relationships in sales data
6. Tuned model hyperparameters using **cross-validation** to reduce overfitting
7. Evaluated model performance using the **R² (R-squared) metric**, as the target variable is continuous sales values rather than discrete classes

---

### 📊 Model Evaluation

* Evaluation Metric: **R² Score**
* The model demonstrated strong predictive performance on unseen data

---

### 🔍 One Key Finding

**Outlet type** and **item MRP (Maximum Retail Price)** have a significantly stronger impact on sales than **item visibility** alone.

---

### 🧾 Conclusion

The XGBoost regression model effectively captured complex relationships within the retail sales data and provided valuable insights into the key factors influencing product sales across different store types.

---
### Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- XGBoost
```


