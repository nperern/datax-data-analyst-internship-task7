# datax-data-analyst-internship-task7
# Task 7: Basic Sales Summary from SQLite Using Python

A lightweight data pipeline that creates an idempotent SQLite database (`sales_data.db`), runs SQL aggregations via `sqlite3` and `pandas`, reconciles grand totals, exports a summary CSV, and generates a revenue bar chart.

## Tools Used
* **Python 3** (`sqlite3`, `pandas`, `matplotlib`)
* **Google Colab** (notebook execution)
* **SQLite** (`sales_data.db` with a single `sales` table)

## Repository Structure
```text
task7-sqlite-sales-summary/
├── Sales_summary.ipynb        # End-to-end notebook
├── sales_data.db              # SQLite database (18 rows, 8 products)
├── sales_summary.csv          # Aggregated product summary
├── sales_chart.png            # Revenue by product bar chart
├── INTERVIEW_QUESTIONS.md     # Answers to all 7 Task 7 questions
└── README.md                  # Project summary & results
