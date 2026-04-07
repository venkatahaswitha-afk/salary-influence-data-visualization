# Salary Influence Analysis — Data Visualization

Exploratory data analysis and hypothesis-driven visualization of salary influencing factors using the UCI Adult Census dataset. Built as part of ASU's CSE 578: Data Visualization course.

---

## Overview

This project investigates what demographic and occupational factors most influence whether an individual earns above or below $50K/year. Five hypotheses were tested using a range of visualization techniques — scatter plots, multi-bar charts, mosaic plots, and box plots — after preprocessing and class balancing the dataset.

**Dataset:** UCI Adult Census Income Dataset (~48,000 records, 14 features including age, education, occupation, hours worked, and income class)

---

## Hypotheses & Visualizations

### Hypothesis 1 — Education level influences salary
Higher education levels correlate with higher income. Individuals with advanced degrees (Bachelors, Masters, Doctorate) show significantly higher rates of earning >$50K.

![Education vs Salary](us-1.png)

---

### Hypothesis 2 — Occupation type influences salary
Certain occupations (Executive/Managerial, Professional Specialty) skew heavily toward the >$50K income bracket, while service and farming roles skew toward ≤$50K.

![Occupation vs Salary](us-2.png)

---

### Hypothesis 3 — Hours worked per week influences salary
Individuals working more hours per week are more likely to earn above $50K, though the relationship is non-linear — full-time workers (40 hrs) dominate both income classes.

![Hours vs Salary - Chart 1](us-3-2.png)
![Hours vs Salary - Chart 2](us-3-3.png)

---

### Hypothesis 4 — Age influences salary
Earning potential peaks in mid-career (ages 35–55). Younger individuals under 30 are heavily concentrated in the ≤$50K bracket regardless of other factors.

![Age vs Salary - Chart 1](us-4-1.png)
![Age vs Salary - Chart 2](us-4-2.png)

---

### Hypothesis 5 — Combined factors (education + occupation + hours) interact to influence salary
When multiple factors are considered together, the combination of higher education and professional/managerial occupation is the strongest predictor of earning >$50K — stronger than any single factor alone.

![Combined - Chart 1](us-5-1.png)
![Combined - Chart 2](us-5-2.png)
![Combined - Chart 3](us-5-3.png)

---

## Tech Stack

- **Language:** Python
- **Libraries:** Pandas, NumPy, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook
- **Dataset:** UCI Adult Census Income (via UC Irvine ML Repository)

---

## Preprocessing Steps

- Removed rows with missing values (marked as `?` in the dataset)
- Applied class balancing to address the income class imbalance (~75% ≤$50K vs ~25% >$50K)
- Encoded categorical variables for visualization compatibility
- Normalized continuous features (age, hours-per-week) for cross-variable comparison

---

## Key Findings

- **Education is the strongest single predictor** — Doctorate and Masters degree holders earn >$50K at nearly 3× the rate of high school graduates
- **Occupation compounds education** — even within the same education level, professional/managerial roles dramatically outperform service roles
- **Hours worked matters, but has diminishing returns** — working beyond 50 hrs/week does not significantly increase the likelihood of >$50K earnings
- **Age effect is strongest between 35–55** — experience-linked salary growth levels off after 55

---

## Files

| File | Description |
|------|-------------|
| `DataVisualization.ipynb` | Full notebook with code and inline visualizations |
| `adult.data` / `adult.data.csv` | UCI Adult Census dataset |
| `us-*.png` | Exported visualization charts |
| `output.xlsx` | Processed analysis output |
