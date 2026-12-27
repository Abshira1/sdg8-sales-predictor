# SDG 8: Local Small Business Sales Predictor

A machine learning project built for the **Power Learn Project (PLP) Academy — AI for Software Engineering** specialization assignment.

## Problem Statement
Local small shop owners find it hard to know how much stock to prepare each day because sales change a lot from day to day. My model predicts whether daily sales will be **High** or **Low** from the day of the week, payday period, market day, online promotion, and weather, so that they can plan stock and staffing better.

## Data Source
* **File:** `synthetic_shop_sales.csv` (200 rows, 6 columns)
* **Note:** This dataset is 100% **synthetic (made-up)** data generated in Python using `numpy` and `pandas`. It contains no real names, phone numbers, or customer records.

| Column | Description |
| :--- | :--- |
| `day_of_week` | Day of the week (Monday–Sunday) |
| `is_payday_period` | `1` = Payday period, `0` = Regular day |
| `is_market_day` | `1` = Local market day, `0` = Regular day |
| `online_promo` | `1` = Online promotion posted, `0` = No promotion |
| `weather` | Weather condition (`Sunny` or `Rainy`) |
| `sales_level` | **Target variable:** `High` or `Low` daily sales |

## What the Notebook Does
1. **Generates & Loads Data (C1–C2):** Creates 200 synthetic daily sales rows and inspects them with `head()`, `shape`, `info()`, and `describe()`.
2. **Explores & Answers Questions (C3):** Uses `filter`, `groupby`, and `sort` to answer three questions about sales patterns.
3. **Cleans Data (C4):** Checks for missing values, duplicate rows, and messy text formatting, showing row counts before and after.
4. **Visualizes Insights (C5):** Generates three charts (`countplot` of sales levels, grouped `countplot` by online promotion, and bar chart of high-sales days by weekday).
5. **Trains & Evaluates a Model (C6–C10):** Splits data 80/20 (`train_test_split`), encodes text columns with `OneHotEncoder`, trains a `DecisionTreeClassifier`, evaluates it with accuracy and a confusion matrix, and compares it against a simple baseline guess.

## Limitations (When Not to Trust It)
This model is trained on synthetic data representing normal days only. Do not trust it for public holidays, extreme weather events, or unexpected local disruptions, as none of those situations are in the training data.

## Files in This Repository
* `SDG8_Small_Business_Sales_Predictor.ipynb` — Complete Google Colab notebook
* `synthetic_shop_sales.csv` — Synthetic dataset used for training and testing
* `README.md` — Project overview and documentation

## How to Run This Notebook
1. Download `SDG8_Small_Business_Sales_Predictor.ipynb` and `synthetic_shop_sales.csv` from this repository.
2. Open [Google Colab](https://colab.research.google.com/), click **File > Upload notebook**, and upload `SDG8_Small_Business_Sales_Predictor.ipynb`.
3. Upload `synthetic_shop_sales.csv` to the Colab **Files** panel (folder icon on the left), then click **Runtime > Run all**.
  
5. ## AI Usage Disclosure
AI assistance (Gemini) was used to help brainstorm the SDG 8 project idea, structure the Google Colab workflow to match the Core requirements (C1–C10), troubleshoot a Markdown vs. Code cell syntax error, and draft this README. All code cells were run, verified, and reviewed individually in Google Colab.

## Author
Abshira Mohamed Ali — Power Learn Project (PLP) Academy, AI for Software Engineering
