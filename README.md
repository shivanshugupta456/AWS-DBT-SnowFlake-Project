# AWS DBT Snowflake Project

A modern dbt project for building analytical data models on Snowflake using an Airbnb-inspired dataset.

## Overview

This repository demonstrates a practical ELT workflow with:
- bronze, silver, and gold layer modeling
- dbt macros and reusable SQL logic
- snapshot-based dimensional models
- Snowflake-based data transformations

## Project Structure

- `aws_dbt_snowflake_project/` - Main dbt project
- `models/` - dbt models grouped by layer
- `macros/` - reusable dbt macros
- `analyses/` - SQL exploration files
- `snapshots/` - snapshot definitions
- `logs/` - dbt execution logs

## Prerequisites

- Python 3.9+
- dbt Core
- Access to a Snowflake account

## Setup

1. Create a virtual environment
2. Install required Python packages
3. Configure your Snowflake connection locally
4. Update the dbt profile with your account details

Example:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

## Running the Project

Run the following commands from the project root:

```bash
dbt debug
dbt run
dbt test
```

## Security Notes

- Do not commit secrets such as Snowflake passwords or tokens
- Keep credentials in local untracked files or environment variables
- Ensure `profiles.yml` is not pushed to GitHub

## License

MIT
