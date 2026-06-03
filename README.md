# 🛒 Customer Segmentation using RFM Analysis & K-Means

## 📌 Project Overview

This project applies **unsupervised machine learning** to segment customers based on their purchasing behavior using **RFM (Recency, Frequency, Monetary) analysis** and **K-Means clustering**.

The goal is to understand customer behavior and group them into meaningful segments to help businesses improve marketing strategies, customer retention, and sales performance.

---

## 📊 Dataset

The dataset contains transactional data from an online retail store, including:

- InvoiceNo  
- StockCode  
- Description  
- Quantity  
- InvoiceDate  
- UnitPrice  
- CustomerID  
- Country  

---

## 🧹 Data Cleaning Steps

- Removed duplicate records  
- Handled missing values (dropped null CustomerID rows)  
- Removed canceled transactions (InvoiceNo starting with "C")  
- Removed invalid values (Quantity ≤ 0 and UnitPrice ≤ 0)  
- Converted InvoiceDate to datetime format  

---

## 🧮 Feature Engineering

Created a new feature:

- TotalPrice = Quantity × UnitPrice  

---

## 📊 RFM Analysis

Each customer is represented using:

- Recency → Days since last purchase  
- Frequency → Number of unique purchases  
- Monetary → Total spending  

---

## ⚙️ Modeling

- Algorithm: K-Means Clustering  
- Feature Scaling: StandardScaler  
- Optimal clusters selected using Elbow Method  

---

## 📈 Results

- Customers successfully grouped into meaningful clusters  
- Each cluster represents different buying behavior  

---

## 🧠 Business Insights

- VIP Customers → High frequency & high spending  
- Lost Customers → High recency, low activity  
- Regular Customers → Moderate engagement  
- New Customers → Low activity  

These insights can be used for:
- Targeted marketing  
- Customer retention  
- Personalized offers  

---

## 📊 Visualizations

- Elbow Method Plot  
- Customer Segments Distribution  
- Cluster Analysis (RFM averages)  

---

## 🛠️ Tools Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

## 🚀 How to Run

1. Clone the repository  
2. Install requirements  
3. Run the Jupyter Notebook or Google Colab  

---

## ☁️ Google Colab

This project can be run directly on Google Colab without any installation.

---

## 🏁 Conclusion

This project demonstrates how **RFM analysis and K-Means clustering** can be used to extract meaningful customer segments and generate actionable business insights.

---

⭐ If you like this project, feel free to star the repository!
