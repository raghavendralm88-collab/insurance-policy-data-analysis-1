Program Note — Premium Insurance Data Analytics
Project: Premium Insurance Data Analysis
Language: Python 3.10
Notebook: project1.ipynb
Overview:
This program performs exploratory data analysis (EDA) on an insurance dataset containing customer policy and claims information. It loads and processes records with fields such as Policy Number, Customer ID, Gender, Age, Policy Type, Premium Amount, Coverage Amount, Claim Amount, and Claim Status.
Key Steps:

Data Loading — Reads the insurance dataset into a Pandas DataFrame.
Data Cleaning — Handles missing values (e.g., missing Claim Dates) and drops unnamed/redundant columns.
Exploratory Analysis — Generates summary statistics and examines distributions across policy types, genders, and age groups.
Visualizations — Uses Matplotlib and Seaborn to create charts such as violin plots (e.g., Age Distribution by Gender) and other visual summaries.
Report Generation — Exports a PDF report (primium insurance DA.pdf) using the ReportLab library, saved inside the firstproject/ folder.

Libraries Used: pandas, matplotlib, seaborn, reportlab, os

<img width="1836" height="765" alt="image" src="https://github.com/user-attachments/assets/7f098b58-5aae-4046-9fe7-264048913a2c" />

<img width="1117" height="764" alt="image" src="https://github.com/user-attachments/assets/58a02a3a-0db6-4280-8f82-1cb15939cc60" />
