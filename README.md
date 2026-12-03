
# Nigerian Bank Transactions Analysis

A data cleaning and analysis project on a raw transactions export from a Nigerian retail bank. The goal is to clean the data and give an operations team a clear view of **which states drive transaction volume** and **which channels customers use most and spend the most through**.

Everything is done in a single Jupyter notebook using **NumPy** and **Pandas**.

## Dataset

`transactions.csv` has 500 rows and 14 columns:

| Column | Description |
|---|---|
| `transaction_id` | Unique transaction reference |
| `customer_name`, `phone`, `email` | Customer details |
| `account_type` | Type of customer account |
| `branch_state`, `branch_city` | Branch location |
| `transaction_type` | Kind of transaction |
| `channel` | POS, ATM, USSD, Mobile App or Bank Branch |
| `transaction_amount` | Amount in naira, stored as text (e.g. `₦45000`) |
| `balance_after` | Account balance after the transaction (key metric) |
| `transaction_date` | Date, stored as text |
| `status` | Successful, Pending, Failed or Reversed |
| `narration` | Free-text description |

## What the notebook does

**Stage 1: Inspect**
- Loads only `balance_after` with NumPy and compares the mean and median to check for skew.
- Loads the full table with Pandas and runs `shape`, `head`, `info` and `describe`, then lists every data quality problem found.

**Stage 2: Clean** (on a copy, `df_clean`, in a deliberate order)
1. Fill missing `phone` values with `"Not provided"`
2. Drop rows where `balance_after` is missing
3. Remove duplicate rows
4. Strip `₦` from `transaction_amount` and convert to float with `pd.to_numeric(errors="coerce")`
5. Standardise `branch_state` to Title Case
6. Convert `transaction_date` to datetime and extract a `month` column

It ends with a validation block (row count, missing values, duplicates, dtypes, unique states) that uses `assert` checks.

**Stage 3: Transform and answer business questions** using `groupby().agg()`
1. Which `branch_state` has the highest total transaction volume?
2. Which `channel` is used most, and which has the highest average transaction?

Each table is followed by a markdown interpretation for the business.

## Key findings

- **Cleaning:** 500 rows became 490 (6 rows with missing `balance_after` and 4 duplicates removed). 30 inconsistent state labels collapsed into 10 clean states.
- **Top state by volume:** **Ogun** (about ₦5.12M, roughly 21% of total), followed by **Delta** (about ₦4.88M). Together they make up about 40% of volume.
- **Most-used channel:** **POS** (110 transactions, about 22%).
- **Highest average transaction:** **ATM** (about ₦70.6k), followed by POS (about ₦64.6k).

### Things to be aware of

- **The amounts are heavily skewed.** A few very large transactions (up to ₦3.15M) pull up totals and averages. Ogun's lead and ATM's high average both depend on them, and the ATM median is only about ₦9.1k.
- **About half of all transactions are not `Successful`** (Pending, Failed or Reversed). The brief asks for totals across all rows, so the main tables include them, and a successful-only check follows each table. On successful transactions only, Ogun's lead widens and POS has the highest average (about ₦79k).
- **10 rows have a `balance_after` of exactly 0.** These are valid numbers, not missing values, so they were kept, but they are worth checking with the data owner.

## Project structure

```
Nigerian_Bank_Analysis/
├── Nigerian_Bank_Transactions_Analysis.ipynb   # full analysis with outputs
├── transactions.csv                            # raw data
└── README.md
```



Python 3, NumPy, Pandas, Jupyter Notebook

## A note on the data

The file contains customer names, phone numbers and emails. If you fork or reuse this project with real customer data, do not publish it in a public repository.
