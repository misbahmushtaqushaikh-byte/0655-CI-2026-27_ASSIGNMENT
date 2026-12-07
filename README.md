##  Exploratory Data Analysis & Feature Engineering for Flight Price Prediction

### Description
An end-to-end Exploratory Data Analysis (EDA) and Feature Engineering pipeline on the Flight Price Prediction dataset (`economy.csv` and `business.csv`, 300,261 combined records) to assess data quality, uncover fare trends, and generate an analysis-ready dataset (`flight_price_cleaned_engineered.csv`).

### Workflow & Tasks Performed
1. **Data Loading & Initial Inspection:** Loaded and combined raw datasets, inspecting dimensions, data types, non-null counts, and summary statistics.
2. **Data Quality Assessment:** Checked for missing values, removed exact duplicate records, standardized comma-formatted `price` strings, identified malformed duration entries, and analyzed price outliers via IQR.
3. **Exploratory Data Analysis (EDA):** Visualized fare distributions and pricing relationships across airlines, cabin class (`Economy` vs. `Business`), source/destination cities, number of stops, flight duration, departure hour, and travel dates.
4. **Date & Time Feature Engineering:** Extracted numeric day, month, year, departure hour/minute, and arrival hour/minute components before dropping raw date/time text columns.
5. **Stops & Duration Transformation:** Converted stop descriptions (`non-stop`, `1-stop`, `2+-stop`) into ordinal integers and parsed travel durations into total elapsed minutes (`duration_minutes`).
6. **Categorical Feature Encoding:** Applied One-Hot Encoding (`OneHotEncoder`) to nominal features (`airline`, `from`, `to`, `class`) while preserving row alignment and keeping the target `price` unencoded.
7. **Final Dataset Validation:** Confirmed zero missing values, zero remaining object/string columns, and exact row alignment (`300,259` rows × `32` columns) prior to exporting the final CSV.

### Conclusion
This project demonstrates how raw, inconsistently formatted flight-listing data can be systematically audited, visualized, cleaned, and transformed into a purely numeric dataset ready for machine learning models.
