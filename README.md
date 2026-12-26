# Demographic Data Analyzer

freeCodeCamp **Data Analysis with Python** Certification — Project 2.

## Description

Analyze demographic data extracted from the 1994 Census database (`adult.data.csv`, UCI Machine Learning Repository) using Pandas, answering questions about race distribution, education, income (>50K), working hours, country, and occupation.

## Key results

- Race counts: White 27,816 · Black 3,124 · Asian-Pac-Islander 1,039 · Amer-Indian-Eskimo 311 · Other 271
- Average age of men: **39.4**
- Percentage with Bachelor's degrees: **16.4%**
- Higher education (Bachelors/Masters/Doctorate) earning >50K: **46.5%** — vs **17.4%** without higher education
- Minimum work hours per week: **1**, of whom **10.0%** earn >50K
- Country with the highest percentage of >50K earners: **Iran (41.9%)**
- Most popular occupation among >50K earners in India: **Prof-specialty**

## Run

```bash
pip install -r requirements.txt
python main.py
```

`main.py` prints all answers and runs the unit tests in `test_module.py` automatically (10 tests).

Dataset Source: Dua, D. and Graff, C. (2019). UCI Machine Learning Repository. Irvine, CA: University of California, School of Information and Computer Science.
