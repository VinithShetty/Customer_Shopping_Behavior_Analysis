# Customer Shopping Behavior Analysis

This project explores customer shopping behavior using a cleaned and feature-engineered dataset in a Jupyter Notebook.

## Contents

- `Customer_Shopping_Behavior_Analysis.ipynb` — end-to-end workflow (load → inspect → clean → engineer features → optional DB load)
- `customer_shopping_behavior.csv` — source dataset used by the notebook

## What the notebook does

1. Loads the CSV into a pandas DataFrame.
2. Performs quick EDA:
   - `head()`, `info()`, `describe()`
   - missing-value checks
3. Cleans and prepares data:
   - imputes missing values in **Review Rating** using the median within each **Category**
   - standardizes columns to `snake_case`
4. Feature engineering:
   - `age_group` via quartiles (`qcut`)
   - `purchase_frequency_days` mapped from `frequency_of_purchases`
   - drops redundant `promo_code_used` after verifying it matches `discount_applied`
5. (Optional) Loads the prepared data into a SQL database (PostgreSQL / MySQL / SQL Server examples included).

## Requirements

- Python 3.10+ (tested with Python 3.12)
- Jupyter Notebook / VS Code Jupyter extension

Python packages used in the notebook:

- `pandas`
- `sqlalchemy`
- `psycopg2-binary` (PostgreSQL, optional)
- `pymysql` (MySQL, optional)
- `pyodbc` (SQL Server, optional)

## How to run

1. Open `Customer_Shopping_Behavior_Analysis.ipynb` in VS Code (or Jupyter).
2. Ensure the notebook kernel is a Python environment with the dependencies installed.
3. Run the cells from top to bottom.

If you prefer to install dependencies up-front:

```bash
pip install pandas sqlalchemy
# Optional database drivers
pip install psycopg2-binary pymysql pyodbc
```

## Database loading (optional)

The notebook includes example code to write the DataFrame to a SQL table via `df.to_sql(...)`.

### Security note (recommended)

Avoid hardcoding database usernames/passwords directly in the notebook.

Recommended alternatives:

- environment variables (e.g., `PGUSER`, `PGPASSWORD`, `PGHOST`, `PGPORT`, `PGDATABASE`)
- a local `.env` file loaded with `python-dotenv` (and added to `.gitignore`)

### PostgreSQL connection string gotcha

If your password contains special characters (for example `@`), you must URL-encode it before building the SQLAlchemy URL. Otherwise, the connection URL can be mis-parsed and produce host errors.

Example:

```python
from sqlalchemy import create_engine
from urllib.parse import quote_plus

password_escaped = quote_plus(password)
engine = create_engine(
    f"postgresql+psycopg2://{username}:{password_escaped}@{host}:{port}/{database}"
)
```

## Output

- Cleaned and feature-engineered DataFrame available as `df` in the notebook
- (Optional) A SQL table (e.g., `customer`) created/replaced in your target database

## Notes

- This repository is notebook-first; there is no standalone Python package or CLI.
- If a database connection fails, confirm the DB service is running locally and the host/port/credentials are correct.
