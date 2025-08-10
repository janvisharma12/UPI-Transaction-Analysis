# 📊 UPI Transaction Analysis – Power BI Dashboard

## 📌 Overview
This Power BI project presents a comprehensive analysis of **UPI (Unified Payments Interface)** transactions for the year **2024**.  
The dashboard visualizes transaction patterns, identifies trends, and breaks down data by **cities, currencies, banks**, and other key parameters.  

It is designed to demonstrate **data visualization skills**, **interactive filtering**, and **dashboard storytelling**.

---

## 📂 Dataset Details
The dataset used for this project contains **simulated/anonymized** UPI transaction records with the following attributes:

- **BankNameSent** – Name of the bank initiating the transaction  
- **BankNameReceived** – Name of the bank receiving the transaction  
- **City** – Location where the transaction occurred  
- **DeviceType** – Device used for the transaction (e.g., Mobile, Desktop)  
- **Gender** – Gender of the account holder  
- **Age Groups** – Age bracket of the account holder  
- **MerchantAccountNumber** – Unique identifier for the merchant account  
- **PaymentMethod** – Method used (e.g., QR, UPI ID, Mobile number)  
- **Purpose** – Reason for the transaction (e.g., shopping, bill payment)  
- **TransactionType** – Type of transaction (e.g., credit, debit)  
- **Currency** – Currency used (e.g., INR, USD, EUR, GBP)  
- **Amount** – Transaction amount  
- **RemainingBalance** – Balance left after the transaction  

---

## 📊 Dashboard Features

### **Page 1 – Monthly Transaction Trends**
- **Line Chart** – Displays total transactions per month for 2024, with values labeled.  
- **Column Chart** – Compares transaction amounts across months.  
- **Interactive Filters/Slicers** – Filter data by:  
  - Bank Name (Sent & Received)  
  - City  
  - Device Type  
  - Gender  
  - Age Group  
  - Merchant Account Number  
  - Payment Method  
  - Purpose  
  - Transaction Type  

### **Page 2 – City & Currency Breakdown**
- **Matrix Table** – Shows monthly transaction amounts and remaining balances by:
  - City (Bangalore, Delhi, Hyderabad, Mumbai)  
  - Currency (EUR, USD, GBP, INR)  
- **Conditional Formatting** – Highlights high-value transactions for quick spotting.  
- Supports **cross-filtering** through slicers for detailed exploration.  

---

## 💡 Key Insights
- **Transaction Peaks** in May and October, indicating seasonal spending patterns.  
- **City-wise Differences** in transaction amounts and retained balances.  
- **Currency-based Trends** reveal high-value transactions in specific currencies for certain cities.  

---

## 🛠 Tools & Technologies
- **Power BI Desktop** – Data modeling, report creation, and visualization  
- **DAX (Data Analysis Expressions)** – For calculated measures and custom fields  
- **ETL within Power BI** – Data cleaning and transformation using Power Query  

---
