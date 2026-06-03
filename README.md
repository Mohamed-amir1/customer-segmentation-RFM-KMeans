# 🛒 Customer Segmentation using RFM Analysis & K-Means

## 📌 Project Overview

This project applies **unsupervised machine learning** to segment customers based on their purchasing behavior using **RFM (Recency, Frequency, Monetary) analysis** and **K-Means clustering**.

The goal is to understand customer behavior and group them into meaningful segments to help businesses improve marketing strategies, customer retention, and sales performance.

---

## 📊 Dataset
The dataset used in this project is compressed due to its large size.

The dataset file is stored as a compressed file (.zip) in the repository.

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
-  <img width="716" height="452" alt="image" src="https://github.com/user-attachments/assets/25bf3f19-85ba-4373-84c7-8ae7013939e6" />
- Customer Segments Distribution
- <img width="642" height="455" alt="image" src="https://github.com/user-attachments/assets/69809e91-c710-4241-89d8-523a5c79dd39" />

- Cluster Analysis (RFM averages)
- <img width="347" height="188" alt="image" src="https://github.com/user-attachments/assets/83ec5d7d-fc59-4bb6-ac2b-9a03b496b958" />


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
