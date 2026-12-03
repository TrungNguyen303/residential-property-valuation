# Residential Property Valuation
A machine-learning project that estimates residential property values in Poland for mortgage lending, built at the **Lion's Den: ING Risk Modelling Challenge** (Warsaw, April 2025).

<p align="center">
  <img src="docs/images/correlation_heatmap.png" alt="Correlation of each variable with the property value" width="750"/>
</p>

## 📌 Project Overview
Banks need fast, consistent property valuations when approving mortgages. Manual appraisals take 3–5 days and vary between appraisers.

In a team of four, we built a model that values a property as of a given date. The challenge had two stages:
- **Stage 1, preselection:** Warsaw apartment prices, using public data and features we built ourselves
- **Stage 2, main task:** property valuations across Poland (2014–2025), using data provided by the organisers

**My role:** exploratory data analysis and presenting the results.

---

## ⚙️ Tools & Technologies
- **Python (Pandas, NumPy)**: data cleaning and feature engineering
- **scikit-learn**: imputation (MICE), feature selection, Random Forest
- **Matplotlib, Seaborn**: exploratory analysis and charts

---

## 🔄 Project Workflow

1. **Stage 1: Warsaw Model**
   - Used a public Kaggle dataset of 2021 apartment listings, filtered to **8,926 Warsaw apartments**
   - Built location and ESG features: distance to the metro and city centre, a living-condition index, and an air-quality and safety index
   - Compared 7 models and chose a Random Forest

2. **Stage 2: Data Cleaning**
   - Filled missing values with MICE imputation
   - Fixed broken Polish characters and category typos (about 66% of one rating column)
   - Reduced extreme outliers (area skewness from 430 to under 1)

3. **Stage 2: Exploratory Analysis**
   - Studied distributions, outliers and correlations to find what drives property value

4. **Stage 2: Modelling & Presentation**
   - Trained a Random Forest on the selected features and tested it on a 20% hold-out set
   - Presented the model and its business value in the final pitch

---

## 📊 Key Insights

- 🏠 **Size Matters Most**
  Building and premises usable area have the strongest link to value (**r = 0.60** and **0.59**)

- 💼 **Local Economy**
  Higher county salaries go with higher values (**0.48**). Higher unemployment goes with lower values (**−0.32**)

- 🏗️ **Building Age**
  Newer buildings are worth more (**0.41**)

- 🌊 **Weak Factors**
  Population and flood-risk indicators have little effect on their own

- 🎯 **Model Accuracy**
  Stage 1 (Warsaw): **R² 0.899**. Stage 2 (Poland): **R² 0.844**, with an average error of about **60,000 PLN**

---

## 📈 Charts

<p align="center">
  <img src="docs/images/preliminary_feature_importance.png" alt="Feature importance, Warsaw model" width="49%"/>
  <img src="docs/images/preliminary_actual_vs_predicted.png" alt="Actual vs predicted price, Warsaw model" width="49%"/>
</p>

---

**Team:** Flying Vietnamese: Dat Thai, Giang Nguyen, Ky Anh Le, Trung Nguyen

**Note:** not affiliated with or endorsed by ING. No data is included: the main-task data belongs to the organisers, and the Warsaw data comes from [Kaggle](https://www.kaggle.com/datasets/dawidcegielski/house-prices-in-poland).
