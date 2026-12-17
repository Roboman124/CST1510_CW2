# Project Overview: COVID-19 Top 50 Countries Dashboard

**Student:** Owen Gotz | **Student ID:** M01088973 | **Course:** CST1510 - CW2

## What’s the Project?
I’m building a dashboard using Python, Pandas, and Streamlit to view and manage COVID-19 data for the top 50 countries.

## What Problem Does It Solve?
- **Centralized Data:** Keeps COVID-19 figures for the top 50 countries stored in a structured SQLite database rather than static spreadsheets.
- **Safer Record Management:** Makes it easy to add rows, edit individual values by `row_id`, and delete records behind a confirmation checkbox to prevent accidental removals.
- **Cleaner Numbers:** Rounds decimal inputs up to the next whole number automatically when adding values.
- **Controlled Access:** Stops unauthorized users from viewing or changing the dataset by requiring login on protected pages.

## What Am I Building?
Here’s a quick rundown of the tech stack and features:
- **Secure Login:** Uses `bcrypt` password hashing and a session guard (`require_login()`) to protect the dashboard pages.
- **Database:** Powered by SQLite (`sqlite3`) with `load_data.py` to populate the initial data and modular helpers under `app_model/` (`db.py`, `records.py`, and `session.py`) handling CRUD operations.
- **Web Dashboard:** Designed with Streamlit and Pandas, pairing a Data page for viewing records with a tabbed Manage page.
- **Dynamic Forms & Rounding:** Generates text or numeric input boxes automatically from the database columns and applies `math.ceil()` to numeric entries before saving.

