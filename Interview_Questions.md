
# Task 7: SQLite + Python Sales Summary — Interview Questions & Answers

## 1. How did you connect Python to a database?
Using Python's built-in `sqlite3` module via `conn = sqlite3.connect("sales_data.db")`, inside a `try...finally` block so the connection always closes cleanly.

## 2. What SQL query did you run?
    SELECT
        product,
        SUM(quantity) AS total_qty,
        ROUND(SUM(quantity * price), 2) AS revenue
    FROM sales
    GROUP BY product
    ORDER BY revenue DESC;

I also ran a grand-total reconciliation query (`COUNT(*)`, `SUM(quantity)`, `SUM(quantity * price)`) to verify the summary table sums back to all `18` transactions, `116` units, and `$13,395.00`.

## 3. What does `GROUP BY` do?
`GROUP BY product` collapses multiple transaction rows sharing the same product name into one summary row per product so aggregate functions like `SUM()` can compute product-level totals.

## 4. How did you calculate revenue?
Inside SQL using `ROUND(SUM(quantity * price), 2) AS revenue`, multiplying each row's `quantity` by its `price` before summing per product.

## 5. How did you visualize the result?
With `matplotlib` (`ax.bar(df["product"], df["revenue"])`), sorted descending by revenue, labeled directly with dollar values above each bar, and saved as `sales_chart.png` at 300 DPI.

## 6. What does `pandas` do in your code?
`pandas.read_sql_query()` runs the SQL query and loads the result directly into a DataFrame (`df`). From there, `pandas` computes derived columns (`revenue_share_pct`, `avg_unit_price`), formats the printed table, and exports `sales_summary.csv`.

## 7. What's the benefit of using SQL inside Python?
It combines SQL's fast, declarative aggregation/filtering at the data layer with Python's automation, analysis (`pandas`), and visualization (`matplotlib`) ecosystem in a single reproducible script.

## 8. Could you run the same SQL query directly in DB Browser for SQLite?
Yes. Because `sales_data.db` is a standard SQLite file, you can open it in DB Browser for SQLite and run the exact same `SELECT ... GROUP BY product` query inside the **Execute SQL** tab to get identical results.
