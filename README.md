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

All findings show association, not cause. See the Limitations section in the notebook.

## Engagement 2: Duka Electronics board report

The Duka Electronics board meets to review the first half of 2026 (1,000 orders, January to June). The notebook `board_report.ipynb` plans the story first (audience, decision, Big Idea and SCR), then builds four charts with insight titles calculated in code, a before-and-after chart makeover, and a one-page report. A live Looker Studio dashboard is linked in `dashboard.md`.

### Board report

![Duka Electronics board report](reports/duka_board_report.png)

### Board Summary

Duka Electronics earned KES 71.8 million from 1,000 orders in the first half of 2026. Most of the money comes from two products: laptops and tablets bring 85% of revenue. Nairobi is our biggest branch, with 36% of sales.

June was the weakest month, at KES 10.9 million. That is 19% below the April peak. The number of orders stayed about the same, but each order was smaller. The average order fell from KES 80,948 in April to KES 67,305 in June.

Online sales are a good opportunity. They already bring 32% of revenue, and an online order is worth about the same as an in-store order.

For the second half, we recommend two things. First, protect laptop and tablet sales, because they lift the size of each order. Second, grow online orders. We will track average order size monthly to see if this works. The data covers six months only.

## How to run

1. Install the libraries:

   ```
   pip install -r requirements.txt
   ```

2. Create the data files (student_performance.csv and duka_sales.csv):

   ```
   python generate_data.py
   ```

3. Run the notebooks from top to bottom (Restart and Run All):
   - `student_eda.ipynb`
   - `board_report.ipynb`

The raw CSV files are not committed. They are created again by `generate_data.py`.

## Files

- `generate_data.py`: both dataset generators (student performance seed 55, Duka Electronics seed 2026)
- `student_eda.ipynb`: Engagement 1 EDA
- `board_report.ipynb`: Engagement 2 storyboard, charts and one-page report
- `figures/`: EDA charts, the report charts, and `before.png` and `after.png` from the chart makeover
- `reports/duka_board_report.png`: the one-page board report
- `dashboard.md`: Looker Studio link and screenshots
- `requirements.txt`: Python libraries used
