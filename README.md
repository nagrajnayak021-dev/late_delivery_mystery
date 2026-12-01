# late_delivery_mystery

An end-to-end data analysis project that investigates why food deliveries are late and recommends improvements for a delivery app.

## The Problem

A food delivery app operating in Noida and Greater Noida is experiencing an increase in late-delivery complaints. The goal is to identify the factors behind late deliveries and recommend practical fixes.

## Dataset

The project uses a practice dataset containing 1,525 orders. After removing duplicates, 1,500 orders remain across 13 columns:

- Order date and time
- Restaurant type
- Area
- Distance
- Weather
- Rider rating
- Preparation time
- Promised time
- Delivery time
- Order value
- Customer rating

This is not real company data. It was designed to behave like data from a real delivery app.

An order is considered late if it arrives more than five minutes after the promised time.

## Tools Used

- Excel
- Power Query
- PostgreSQL
- Python: NumPy, Pandas, Matplotlib, and Seaborn
- Power BI
- Git and GitHub
- PyCharm

## Project Structure

- `data/raw/` — original dataset, never modified
- `data/clean/` — cleaned dataset
- `excel/` — Excel and Power Query work

## Dashboard

[Power BI dashboard]()

## Limitations

This is practice data and does not identify whether late deliveries during rush hours are caused by rider supply, restaurant delays, or traffic. Additional data would be needed to determine the exact causes.

## How to Run

1. Install the required libraries:

   ```bash
   pip install -r requirements.txt
