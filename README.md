# 🏥 Patient Health & Insurance Risk Analytics

### Insurance Analytics | Risk Analysis | Preventive Healthcare

An exploratory data analysis project focused on identifying health risk patterns, understanding patient lifestyle factors and supporting preventive healthcare strategies within the health insurance industry.

---

## 🎯 Business Objective

The project explores how health insurers can use data analytics to:

- Identify high-risk patient profiles.
- Understand the relationship between lifestyle factors and health risk.
- Segment customers according to their risk levels.
- Design preventive healthcare programmes.
- Evaluate potential insurance pricing strategies.
- Identify opportunities to reduce future healthcare costs.

---

## 📊 Dataset

The analysis is based on an academic dataset containing 50 patients and 11 original variables.

| Variable | Description |
|---|---|
| patient_id | Patient identifier |
| age | Patient age |
| bmi | Body Mass Index |
| steps_per_day | Daily physical activity |
| sleep_hours | Daily sleep duration |
| smoking | Smoking status |
| alcohol_units_per_week | Weekly alcohol consumption |
| heart_rate | Heart rate |
| cholesterol | Cholesterol level |
| health_risk | Low, Medium or High risk |
| date | Measurement date |

---

## 🛠️ Technologies

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 🔍 Analytical Methodology

1. Data loading and initial exploration.
2. Identification of high-risk patient characteristics.
3. Statistical comparison between risk groups.
4. Numerical encoding of health risk categories.
5. Correlation analysis and data visualization.
6. Lifestyle and health risk analysis.
7. Customer segmentation by existing risk categories.
8. Evaluation of preventive and insurance strategies.
9. Identification of data limitations.

---

## 📈 Key Findings

### Customer Risk Segmentation

| Risk Level | Patients | Percentage |
|---|---:|---:|
| Low | 16 | 32% |
| Medium | 14 | 28% |
| High | 20 | 40% |

### Average Patient Characteristics by Risk Level

| Indicator | Low | Medium | High |
|---|---:|---:|---:|
| BMI | 22.91 | 26.44 | 30.44 |
| Cholesterol | 179.12 | 210.21 | 261.65 |
| Daily steps | 8,843.75 | 6,014.29 | 2,780.00 |
| Heart rate | 70.81 | 78.43 | 92.65 |
| Sleep hours | 7.56 | 6.29 | 5.25 |

High-risk patients show higher average BMI, cholesterol and heart rate, together with lower physical activity and shorter sleep duration.

### High-Risk Patient Profile

- Average age: 54.1 years.
- Average BMI: 30.44.
- Average daily steps: 2,780.
- Average cholesterol: 261.65.
- Average heart rate: 92.65.
- All 20 high-risk patients are smokers in this sample.

High-risk patients take approximately 6,000 fewer daily steps than low-risk patients.

### Correlation Analysis

| Variable | Correlation with Encoded Health Risk |
|---|---:|
| Daily steps | -0.9351 |
| Heart rate | +0.9335 |
| BMI | +0.9334 |
| Cholesterol | +0.9235 |

Among these four selected variables, daily physical activity shows the strongest absolute correlation with the encoded health risk level.

These correlations represent statistical associations within the sample and do not establish causality.

### Smoking and Cholesterol

| Smoking Status | Average Cholesterol |
|---|---:|
| Non-smokers | 193.63 |
| Smokers | 261.65 |

Smokers show higher average cholesterol levels within the analysed sample.

---

## 💡 Business Recommendations

### Preventive Healthcare

Prioritize preventive healthcare programmes for high-risk patients, subject to medical assessment.

### Healthy Lifestyle Programmes

Explore initiatives focused on:

- Physical activity.
- Smoking cessation.
- Healthy sleep habits.
- Regular health monitoring.

### Insurance Risk Management

Use patient risk segmentation to explore personalized preventive strategies and healthy lifestyle incentives.

Avoid automatic premium increases based solely on risk classification.

Any pricing strategy would require further actuarial, medical, financial, ethical and regulatory assessment.

### Exploratory Risk Scoring

The original analysis proposes a conceptual points-based scoring system using age, BMI, physical activity, smoking, alcohol consumption, cholesterol, heart rate and sleep duration.

This proposal is exploratory and has not been clinically or statistically validated.

---

## ⚠️ Limitations

The analysis has several important limitations:

- Small sample of 50 patients.
- No insurance premium data.
- No medical expenditure or claims data.
- No information about actual customer profitability.
- Only one measurement per patient.
- No validated predictive model.

It is not possible to determine which customer segment is more profitable without revenue and healthcare cost information.

Furthermore, individual health trends cannot be established because repeated measurements of the same patients are unavailable.

The results are descriptive and should not be generalized to the wider insured population without further analysis.

---

## 🎓 Project Context

Academic case study developed during the Data Analytics Bootcamp at Neoland.

The project combines exploratory data analysis, statistical interpretation, risk segmentation and business decision-making within an insurance context.

---

## 👩‍💻 Author

**Isabel Pardo Morales**

Data Analyst | Business Intelligence | Finance & Business Analytics

[GitHub Profile](https://github.com/isabelpardomorales)
