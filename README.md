# Employees-performance-predicted
🧠 Employee Performance Prediction  Machine Learning project project that predicts employee productivity and performance based on multiple workplace factors . The system analyzes historical performance data and uses Linear Regression, Random Forest, and XGBoost models to forecast future productivity.

## 🚀 Project Overview

Employee performance prediction plays a key role in **HR analytics**, helping organizations identify high-performing employees, detect productivity issues, and optimize resource allocation.  

This project leverages **machine learning algorithms** to:
- Predict employee productivity
- Identify potential attrition risks
- Improve workforce management and decision-making

The project uses the **Garment Worker Productivity dataset** to train and evaluate ML models.

---

## 🧩 Key Features

✅ Data preprocessing, cleaning, and feature engineering  
✅ Correlation heatmap and exploratory data analysis (EDA)  
✅ Model training with **Linear Regression**, **Random Forest**, and **XGBoost**  
✅ Model comparison using **MAE**, **MSE**, and **R² Score**  
✅ Flask web app with 13 interactive input fields  
✅ Instant deployment using **Ngrok** in Google Colab  
✅ Exported trained model (`best_model.pkl`) and encoder files  

---

## 🧠 Machine Learning Workflow

1. **Data Collection** – Load dataset directly from a GitHub link.  
2. **Preprocessing** – Handle nulls, encode categorical data, and extract date features.  
3. **Model Training** – Train three models:
   - Linear Regression  
   - Random Forest Regressor  
   - XGBoost Regressor  
4. **Evaluation** – Compare all models using performance metrics.  
5. **Model Saving** – Save best-performing model as `.pkl` for web deployment.  
6. **Web App Deployment** – Create a Flask web interface to predict performance interactively.  

---

## 📊 Dataset Information

**Dataset:** [Garment Worker Productivity Dataset](https://raw.githubusercontent.com/Sayan2509/Productivity-Prediction-of-Garment-Employees/refs/heads/main/garments_worker_productivity.csv)  

**Columns Used:**
- `quarter`, `department`, `day`, `team`, `targeted_productivity`,  
  `smv`, `over_time`, `incentive`, `idle_time`, `idle_men`,  
  `no_of_style_change`, `no_of_workers`, `month`, and  
  `actual_productivity` (target).

---

## 💻 How to Run in Google Colab

1. Open Google Colab: [https://colab.research.google.com](https://colab.research.google.com)
2. Copy and paste the full project code from this repository.
3. Run all cells sequentially:
   - Data Loading
   - Preprocessing
   - Model Training
   - Flask Web App
4. A **public URL** will appear (via Ngrok).  
   Click it to access your live **Employee Performance Predictor App**.

---

## 🌐 Flask Web App Preview

The deployed web app allows users to input **13 employee parameters** and get a **predicted productivity score**.

**Features of Web App UI:**
- Responsive glassmorphism design  
- Gradient color theme (blue & pink)  
- Instant prediction display  
- User-friendly input fields  

---

## 🧾 Model Performance Example

| Model              | MAE   | MSE   | R² Score |
|--------------------|-------|-------|-----------|
| Linear Regression  | 0.08  | 0.012 | 0.71      |
| Random Forest      | 0.05  | 0.007 | 0.86      |
| XGBoost            | 0.04  | 0.006 | 0.89 ✅ |

✅ **Best Model Selected:** XGBoost

---

## 📦 Saved Files

| File Name | Description |
|------------|-------------|
| `best_model.pkl` | Trained ML model |
| `encoder.pkl` | Label encoder for categorical features |
| `feature_columns.pkl` | List of selected features |
| `app.py` | Flask web app code |

---

## 🧰 Tech Stack

**Languages & Libraries**
- Python 🐍  
- Pandas, NumPy  
- Scikit-learn  
- XGBoost  
- Matplotlib, Seaborn  
- Flask  
- Pyngrok  

**Platform**
- Google Colab  
- Jupyter Notebook  

---

## 🎯 Project Objectives

- Predict and improve employee performance using ML  
- Support HR teams with data-driven insights  
- Enable resource and talent optimization  

---

## 🤝 Contribution

Contributions are welcome!  
Feel free to fork the repo, open issues, or submit pull requests for enhancements.

---

## 🏷️ Tags
`Machine Learning` `HR Analytics` `Employee Productivity` `Flask` `Google Colab` `XGBoost` `Random Forest`

---

## 📜 License

This project is released under the **MIT License**.

---

## 👩‍💻 Author

Developed by: Maddiboina Hemalatha  
  
mail: maddiboinahema@gmail.com
