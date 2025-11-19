# Abbreviation Expansion Automation

This project automates the process of expanding abbreviated values found in Research Development Services (RDS) tracking files.
It replaces shortened codes in the Agency Identifier and PERSONNEL columns with their full official names.

This script is designed to help clean and standardize historical proposal data (FYXX.csv files) for better reporting, clarity, and Smartsheet/Airtable integrations

# Features
🔹 1. Automated Abbreviation Expansion

- Expands Agency Identifier values to full agency names

- Expands PERSONNEL (reviewer initials) into full staff names

- Supports multiple personnel per cell (e.g., "CN, NG" → "Cody Nicholls, Nate Gahr")

🔹 2. In-Place Replacement

- Replaces values within the same column

- Keeps original column names and original order

- Does not create extra columns
