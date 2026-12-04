# PLP Data Analytics Assignment 4: Student EDA and Duka Board Report

Two engagements in one repository, built with Python (pandas, matplotlib) and Looker Studio.

## Engagement 1: County education office (student performance EDA)

A County Director of Education wants evidence on which learners are most at risk of poor performance, to target a learner-support programme. The notebook `student_eda.ipynb` follows five EDA steps: Structure, Univariate, Bivariate, Multivariate and Hypotheses. It creates `average_score` and `performance_band` (At Risk below 60, Meeting 60 to 74, Exceeding 75 or more), builds a correlation matrix and pivot tables, and fits a trend line of average score against study hours.

### Five key EDA insights

1. **8.2% of learners are At Risk.** 99 of 1,200 students have an average score below 60. 56.0% are Meeting and 35.8% are Exceeding.
2. **Study hours is the strongest factor.** Correlation with average score is 0.70. Each extra hour goes with 2.12 more points (R² = 0.50).
3. **Attendance matters less.** Its correlation with average score is 0.36, and it is almost unrelated to study hours (-0.03).
4. **Private students score 5.5 points higher** (76.0 vs 70.5), and the gap stays in every attendance band and study-hour quartile.
5. **Gender and county do not separate learners much.** Female and male averages differ by 0.2 points. The At Risk share runs from 6.4% (Nakuru) to 9.2% (Nairobi).

All findings show association, not cause. See the Limitations section in
