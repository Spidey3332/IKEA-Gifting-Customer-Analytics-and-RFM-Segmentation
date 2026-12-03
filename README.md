# 🛋️ IKEA Gifting: Customer Analytics & RFM Segmentation

**An end-to-end data analytics project using SQL, Python, and Power BI**

![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

> ⚠️ **Disclaimer:** "IKEA Gifting" is a **fictional company name** created for this educational portfolio project. It is not affiliated with, endorsed by, or representative of the real IKEA corporation. All figures come from a public, anonymized dataset and do not reflect any real company's performance. The IKEA-style branding is used for design and storytelling only.

> 🎓 **Guided project:** This project follows a public tutorial series by **MansiG** on YouTube. I worked through the full workflow (SQL cleaning, Python RFM scoring, Power BI dashboard) and documented it here as part of my learning.

---

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Problem](#-business-problem)
3. [Business Questions](#-business-questions-answered)
4. [Key Insights](#-key-insights)
5. [Dashboard Preview](#-dashboard-preview)
6. [Data Source](#-data-source)
7. [Tech Stack](#-tech-stack)
8. [Project Workflow](#-project-workflow)
9. [Dashboard Structure](#-dashboard-structure)
10. [Code Samples](#-code-samples)
11. [Repository Contents](#-repository-contents)
12. [How to Reproduce](#-how-to-reproduce)
13. [Known Issues & Next Steps](#-known-issues--next-steps)
14. [Acknowledgements](#-acknowledgements)

---

## 📌 Project Overview

This project simulates a real-world analytics engagement for a fictional UK-based gifting and home décor e-commerce brand. The goal is to take **raw, messy transactional data** all the way to a **decision-ready Power BI dashboard**, following the workflow a data analyst would use inside a real company:

**Define the problem → Clean the data in SQL → Build the logic in Python → Deliver insights in Power BI**

It was built as part of a public tutorial series that teaches SQL, Python, and Power BI as **one connected skillset** rather than three isolated topics.

### 🧠 Approach

- **Question first, data second.** A **Business Requirements Document** (included in this repo) defines the business questions before any data work, so every technical step traces back to a defined question.
- **A less common dataset.** *Online Retail II* is used instead of the heavily used Olist dataset.
- **Real data cleaning.** The raw data is cleaned from scratch instead of using a pre-cleaned version, so the project covers real problems: mixed date formats, invalid row types, duplicate transactions, and missing customer IDs.

---

## 🎯 Business Problem

The business wants to **identify its most valuable customers** and **reduce churn** among customers at risk of leaving. Leadership has no structured view of customer value, so retention efforts are reactive instead of targeted.

## ❓ Business Questions Answered

1. Who are the most valuable customers, and how much revenue do they contribute?
2. Which customers have gone quiet and are at risk of churning?
3. How do customer value and retention trend by month, quarter, and year?
4. How do customer value and churn differ across countries?
5. What concrete actions should the business take for each customer segment?

---

## 💡 Key Insights

| Metric | Value |
|---|---|
| Total customers | **5,881** |
| Total revenue | **~$17.4M** |
| Average customer value | **~$2,954** |
| Most valuable group | **At Risk segment: 2,189 customers
---

## 👤 Author

**Shivam Sharma**
🔗 [LinkedIn](#) · 🔗 [GitHub](#)

⭐ If you found this project helpful, please give it a star!
