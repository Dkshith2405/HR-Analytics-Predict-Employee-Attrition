# HR Analytics – Predict Employee Attrition

## Abstract
This project analyzes employee attrition using HR data. The objective is to identify key factors that drive attrition and to build predictive models that help HR improve employee retention strategies. Both Python (EDA + ML models) and Power BI (dashboard) were used.

---

## Tools & Technologies
- Python: Pandas, Matplotlib, Seaborn, Scikit-learn
- Models: Logistic Regression, Decision Tree, Random Forest
- Visualization: Power BI
- Dataset: HR Employee Attrition dataset (1470 employees)

---

## Data Preparation
- Converted `Attrition` → Yes = 1, No = 0.
- Encoded categorical variables with Label Encoding.
- Standardized numeric features (Age, MonthlyIncome, etc.) for stability.
- Verified no missing values or duplicates.

---

## EDA Insights
- Sales & HR → higher attrition than R&D.
- Age 26–35 → highest attrition.
- Lower salary → higher attrition.
- Overtime workers → strong predictor of attrition.
- Lack of promotions and job dissatisfaction → key drivers.

---

## Model Results
### Logistic Regression (Accuracy ~81%)
- OverTime (+): overtime workers more likely to leave.
- YearsSinceLastPromotion (+): longer without promotions increases attrition.
- JobSatisfaction (-): higher satisfaction reduces attrition.

### Random Forest (Accuracy ~86%)
- MonthlyIncome: low salary strongly linked to attrition.
- Age: younger employees leave more often.
- TotalWorkingYears: less experience → higher attrition.
- OverTime: consistent strong predictor.

Logistic Regression = interpretability  
Random Forest = predictive power

---

## Power BI Dashboard
- Overall attrition ≈ 16%
- Higher in Sales & HR
- Younger employees leave more
- Lower salary groups most at risk

---

## Conclusion
Attrition is driven by workload, compensation, career growth, and satisfaction.

### Recommendations:
1. Reduce overtime workload.
2. Improve promotions and growth opportunities.
3. Adjust salaries for low-income bands.
4. Retain younger employees in Sales & HR with tailored policies.

---

## 📂 Repository Structure
