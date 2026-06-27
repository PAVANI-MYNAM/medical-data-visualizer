# Medical Data Visualizer

## 📌 Project Overview

This project is part of the **freeCodeCamp Data Analysis with Python Certification**.

The objective is to analyze medical examination data and visualize relationships between cardiovascular disease, body measurements, blood markers, and lifestyle factors using **Python**, **Pandas**, **Matplotlib**, and **Seaborn**.

---

## 📊 Dataset

The project uses the **Medical Examination Dataset**, which contains anonymized patient medical records collected during health examinations.

The dataset includes:

* Age
* Height
* Weight
* Blood Pressure
* Cholesterol Level
* Glucose Level
* Smoking Status
* Alcohol Consumption
* Physical Activity
* Cardiovascular Disease Indicator

Dataset File:

`medical_examination.csv`

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 📈 Project Tasks

The project performs the following operations:

* Calculates Body Mass Index (BMI)
* Creates an **Overweight** feature based on BMI
* Normalizes cholesterol and glucose values
* Generates a **Categorical Plot** comparing health indicators for patients with and without cardiovascular disease
* Cleans inconsistent medical records
* Computes a correlation matrix
* Generates a **Heat Map** showing relationships among medical variables

---

## 📂 Project Structure

```text
medical-data-visualizer/
│── medical_examination.csv
│── medical_data_visualizer.py
│── main.py
│── README.md
│── requirements.txt
│── catplot.png
│── heatmap.png
```

---

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/medical-data-visualizer.git
```

### 2. Navigate to the project folder

```bash
cd medical-data-visualizer
```

### 3. Install the required libraries

```bash
pip install -r requirements.txt
```

### 4. Run the project

```bash
python main.py
```

---

## 📷 Output

The project generates two visualizations:

* **Categorical Plot (`catplot.png`)**
* **Correlation Heat Map (`heatmap.png`)**

---

## 🎯 Learning Outcomes

Through this project, I practiced:

* Data preprocessing with Pandas
* Feature engineering using BMI
* Data normalization
* Data cleaning
* Correlation analysis
* Data visualization with Matplotlib and Seaborn
* Working with categorical variables
* Building reusable visualization functions

---
