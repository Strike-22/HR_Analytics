# HR Analytics — Employee Attrition Analysis

[![GitHub repo](https://img.shields.io/badge/GitHub-Strike--22/HR_Analytics-blue?logo=github)](https://github.com/Strike-22/HR_Analytics)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Jupyter Notebook](https://img.shields.io/badge/Made%20with-Jupyter-orange?logo=jupyter)](https://jupyter.org/)
[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)

An end-to-end exploratory data analysis (EDA) project on employee attrition using Jupyter notebooks. The goal is to understand what drives employees to leave the company and uncover patterns in the HR workforce data.

**🔗 Live repository:** https://github.com/Strike-22/HR_Analytics

## 📊 Project Overview

This project explores the **IBM HR Analytics Employee Attrition & Performance** dataset. It performs data cleaning, exploratory analysis, visualization, and statistical testing to identify key factors associated with employee attrition.

### Key questions explored
- What is the overall attrition rate?
- Which departments, job roles, and demographics have the highest attrition?
- How do age, salary, overtime, and tenure relate to attrition?
- Which variables are the strongest predictors of employees leaving?

## 📁 Repository Structure

```
HR_Analytics/
├── README.md                # Project overview and instructions
├── LICENSE                  # License (MIT)
├── requirements.txt         # Python dependencies
├── .gitignore               # Git ignore rules
├── data/
│   └── new_d.csv            # Cleaned HR attrition dataset (committed)
├── HR_Analytics.ipynb       # Main analysis notebook
├── anaytics.ipynb           # Supplementary EDA notebook
├── new.ipynb                # Data-loading / Kaggle source notebook
├── pra.ipynb                # Practice / scratch notebook
└── test.ipynb               # Statistical tests notebook
```

> ⚠️ `new_d.csv` is committed for convenience so you can run the notebooks immediately without downloading anything.

## 📦 Dataset

**Source:** [HR-Analytics-Prediction](https://www.kaggle.com/datasets/rishikeshkonapure/hr-analytics-prediction) on Kaggle (`HR-Employee-Attrition.csv`).

`new_d.csv` contains employee-level records with fields such as:
- **Target:** `Attrition` (Yes / No)
- **Demographics:** `Age`, `Gender`, `MaritalStatus`, `EducationField`
- **Job:** `Department`, `JobRole`, `JobLevel`, `BusinessTravel`, `OverTime`
- **Compensation:** `MonthlyIncome`, `HourlyRate`, `PercentSalaryHike`
- **Tenure & engagement:** `YearsAtCompany`, `YearsWithCurrManager`, `TrainingTimesLastYear`, `EnvironmentSatisfaction`, `JobSatisfaction`, `WorkLifeBalance`

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Strike-22/HR_Analytics.git
cd HR_Analytics
```

### 2. Set up a virtual environment (recommended)

```bash
# Create environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate

# Activate (macOS / Linux)
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter

```bash
jupyter notebook
# or
jupyter lab
```

Open `HR_Analytics.ipynb` (the main notebook) and run the cells top to bottom.

## 🛠 Requirements

Listed in `requirements.txt`:

```
numpy
pandas
matplotlib
seaborn
scipy
kagglehub
jupyter
```

Install all at once:

```bash
pip install -r requirements.txt
```

## 📓 Notebooks

| Notebook | Purpose |
|----------|---------|
| `HR_Analytics.ipynb` | Main EDA notebook — cleaning, visualizations, attrition insights |
| `anaytics.ipynb` | Additional exploratory charts (gender, department, age distribution) |
| `new.ipynb` | Dataset download via KaggleHub and initial load |
| `pra.ipynb` | Practice / scratch work |
| `test.ipynb` | Statistical hypothesis tests (scipy) on attrition factors |

## 🔍 Example Insights

- Overall attrition rate is approximately **16%**.
- Employees who work **OverTime** are significantly more likely to attrite.
- Sales and Research & Development departments show notable attrition patterns.
- Younger employees and those with fewer years at the company tend to have higher attrition.
- Lower job satisfaction and work-life balance scores correlate with leaving.

*(Exact figures depend on the notebook cell outputs; run the notebooks to regenerate charts and tables.)*

## 🧹 Data Cleaning Notes

The committed `new_d.csv` is a cleaned version of the raw Kaggle file:
- Duplicate / unnamed index columns removed
- Missing values checked and handled
- Categorical columns standardized
- An `Age_Category` column derived (Young / Adult)

## 🤝 Contributing

Contributions are welcome! Feel free to open issues or submit pull requests with:
- Additional visualizations
- Predictive modeling (classification) for attrition
- Improved data cleaning
- Bug fixes and documentation

## 📄 License

This project is licensed under the **MIT License**. See [`LICENSE`](LICENSE) for details.

## 🙏 Acknowledgments

- Dataset courtesy of Kaggle: [rishikeshkonapure/hr-analytics-prediction](https://www.kaggle.com/datasets/rishikeshkonapure/hr-analytics-prediction)
- Built with Python, pandas, matplotlib, seaborn, and Jupyter.
