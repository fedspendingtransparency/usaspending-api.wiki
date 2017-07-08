# Data Loading

## Historical budget authority data

These are loaded in a one-time (but repeatable, idempotent) process by running `python manage.py load_budget_authority --quarter <N>`.  Data comes from spreadsheets checked into the repository - see usaspending_api/etl/management/commands/load_budget_authority.py for details.

As of July 2017, the data has been loaded with `--quarter 2`.  