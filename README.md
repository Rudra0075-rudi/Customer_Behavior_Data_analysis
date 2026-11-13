# Customer Shopping Behaviour Analysis

An end-to-end analysis of 3,900 shopping records across 18 original fields, combining Python data preparation, SQL analysis and a Power BI dashboard.

## Questions explored
- Which customer segments and product categories contribute most to revenue?
- How do discounts and subscriptions relate to purchasing behaviour?
- How do purchase frequency, age groups and review ratings vary?

## Technology
Python, Pandas, SQLAlchemy, **MySQL** and Power BI. The committed notebook uses MySQL through PyMySQL.

## Files
| File | Purpose |
| --- | --- |
| [customer-shopping-analysis.ipynb](customer-shopping-analysis.ipynb) | Cleaning, feature preparation and MySQL export |
| [customer_shopping_behavior.csv](customer_shopping_behavior.csv) | Source dataset |
| [customer_behavior_dashboard.pbix](customer_behavior_dashboard.pbix) | Power BI report |
| [customer-shopping-analysis.pdf](customer-shopping-analysis.pdf) | Readable project presentation |
| [customer-shopping-analysis.pptx](customer-shopping-analysis.pptx) | Editable presentation |

## Run the notebook
1. Install Python and Jupyter, plus `pandas`, `sqlalchemy` and `pymysql`.
2. Keep the notebook and CSV in the same directory.
3. Create a local MySQL database and set `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_HOST`, `MYSQL_PORT` and `MYSQL_DATABASE` in your environment.
4. Open the notebook and run the cells in order.
5. The export creates a new `customer` table and stops if that table already exists. Choose a separate table or database when rerunning.
6. Open the PBIX file in Power BI Desktop and update its data-source settings for your machine.

The notebook fills missing review ratings using category medians, standardises column names, creates age groups and maps purchase frequency to days. It checks whether discount and promo-code fields duplicate each other before dropping the promo-code column.

## Interpretation
These are descriptive patterns in the supplied dataset. They do not establish that discounts or subscriptions cause changes in spending.

**Author:** Rudra Joyti Maitra Soham
