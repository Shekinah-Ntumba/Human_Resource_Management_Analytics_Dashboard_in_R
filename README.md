# 💼 HR Analytics Dashboard with R Shiny

This project focuses on analyzing employee data to gain insights into **workforce composition, salary distribution, and departmental performance**. Using **R** for data cleaning and visualization, and **Shiny** for an interactive dashboard, it provides HR teams with a dynamic way to explore employee demographics and organizational trends.

---

## 🧠 Project Overview

The goal of this project is to help the HR department understand key metrics such as:

* **Total employees** in each department
* **Average salary** and **average age** distribution
* **Gender balance** across departments
* **Educational background** of employees

By integrating R’s analytical power with Shiny’s interactivity, the project transforms raw HR data into a visual, user-friendly tool for decision-making.

The dataset used contains employee attributes such as:

* Department
* Gender
* Age
* Education Field
* Monthly Income

The data was loaded, cleaned, and filtered to remove inconsistencies before being visualized within the Shiny framework.

---

## 🧰 Tools & Technologies

* **R Programming Language:** For data analysis and visualization.
* **Shiny & Shinydashboard:** For creating the interactive dashboard interface.
* **ggplot2:** For graphical visualizations (bar charts and histograms).
* **dplyr:** For data manipulation and filtering operations.

---

## 📊 Dashboard Features

The dashboard is designed using **Shiny’s interactive components**, allowing HR personnel to explore workforce data by department.

### **1. Key Metrics (Value Boxes)**

At the top of the dashboard, three key performance indicators (KPIs) are displayed:

* **Total Employees** — Shows the total number of employees in the selected department.
* **Average Salary** — Displays the mean monthly income of the department’s employees.
* **Average Age** — Indicates the average employee age in that department.

These value boxes automatically update when a new department is selected.

---

### **2. Interactive Charts and Insights**

The dashboard contains several interactive plots:

#### **a. Gender Distribution**

A bar chart showing the **count of male and female employees** in the selected department.
*Helps visualize gender diversity and balance.*

#### **b. Age Distribution**

A histogram representing **the spread of employee ages**.
*Highlights whether a department is dominated by younger or older staff.*

#### **c. Education Field Distribution**

A bar chart summarizing **the number of employees by their education field**.
*Reveals which fields of study are most common in each department.*

---

## 🖼️ Dashboard Visualization


## 💡 Insights & Observations

**Findings:**

* Departments such as **Sales** and **Research & Development** have higher employee counts.
* **Average salaries** vary significantly across departments, with technical roles earning more.
* The **age distribution** shows that most employees are in their late 20s to early 40s.
* Some departments exhibit **gender imbalance**, providing an opportunity for diversity initiatives.

**Recommendations:**

* Review pay structures across departments to ensure fairness.
* Implement diversity and inclusion programs where gender gaps exist.
* Focus training and career development initiatives on younger employees to improve retention.

---

## ⚙️ System Setup

**Hardware Requirements:**

* **Processor:** Intel Core i5 or higher
* **RAM:** Minimum 8 GB (for smooth rendering of visualizations)
* **Storage:** At least 512 GB HDD or 256 GB SSD
* **GPU:** Optional; integrated graphics are sufficient

**Software Requirements:**

* **R (Version ≥ 4.3.0)** — For coding and data analysis
* **RStudio (Latest version)** — For project development
* **Shiny Package (≥ 1.8.0)** — For web-based interactivity
* **ggplot2 (≥ 3.5.0)** and **dplyr (≥ 1.1.0)** — For visualization and data processing

---

## 📈 Outcome

The HR Analytics Dashboard enables organizations to:

* Monitor key HR metrics in real time
* Gain deeper insights into workforce trends
* Support evidence-based HR decisions

By combining **data analysis and visualization**, this project delivers a comprehensive, interactive tool for understanding employee demographics and improving organizational efficiency.
