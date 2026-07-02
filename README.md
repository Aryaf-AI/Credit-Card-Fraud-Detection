# Credit-Card-Fraud-Detection
## 📝 Overview
Data mining project designed to detect fraudulent credit card transactions. 
Developed as part of the AINT-351 Data Mining coursework

## 📊 Dataset & Preprocessing
* **Dataset:** 1,000,000 transaction records sourced from Kaggle.
* **Imbalance Challenge:** Initially, fraudulent transactions represented only 8.7% of the total data.
* **Data Mining Techniques:** Applied random undersampling to balance the classes perfectly 

## 🏆 Key Results
The **Decision Tree** classifier achieved the best overall performance:
* **Accuracy:** 99.98% (0.999857)
* **Recall:** ~1.00
* **Insight:** The near-perfect recall indicates the model successfully detected almost every fraudulent transaction.

## 🛠️ Tech Stack
* **Language & Environment:** Python, Google Colab
* **Libraries:** Scikit-learn, Pandas, NumPy, Matplotlib, Seaborn

## 🚀 How to Run
1. Open the `.ipynb` notebook in **Google Colab**.
2. The dataset will download automatically via the `kagglehub` integration.
3. Run all cells sequentially to execute data preprocessing, model training, and performance visualization.
