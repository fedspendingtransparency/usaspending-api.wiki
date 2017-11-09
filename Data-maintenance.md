# Data Loading

## Historical budget authority data

These are loaded in a one-time (but repeatable, idempotent) process by running `python manage.py load_budget_authority --quarter <N>`.  Data comes from spreadsheets checked into the repository - see usaspending_api/etl/management/commands/load_budget_authority.py for details.

As of July 2017, the data has been loaded with `--quarter 2`.  

## FSRS subaward data

These are nightly updates from broker executed by running `python manage.py load_fsrs`. Data comes from fsrs_grant, fsrs_subgrant, fsrs_procurement, and fsrs_subcontract tables and relies on transactions and awards that already exist in the database.

# Data Repair

## Locations 

`python manage.py fix_locations` runs location-loading code for places of performance and recipient locations against the broker data without re-loading entire records.  It is idempotent, so that it can be run multiple times safely.  Usage samples:

- `python manage.py fix_locations --piid 12345` - reloads transaction data related to the award with PIID 12345.

- `python manage.py fix_locations --help` gives documentation for all options.

- `python manage.py fix_locations` reloads location data for the current fiscal year wherever it "looks wrong" - presently, this means US locations where state data is empty.

- `python manage.py fix_locations --fiscal-year 2015` - same, but for FY 2015

- `python manage.py fix_locations --limit 100` - Stop after fixing 100 suspicious places of performance and 100 suspicious recipient locations.

- `python manage.py fix_locations --only-final-transactions` - To save time, only checks and fixes location data related to the most recent transaction for each award.  This is the location information that is surfaced from the Awards page.

At present `fix_locations` only affects contract data, not assistance data.  

## Subawards

Branch: `feature-fsrs-loader`

Command to initiate: `python manage.py load_fsrs`

Notes:
* This needs a migration to run if it has not already, as it alters the `Subaward` Django model to remove its dependencies on Submission data. To run migrations: `python manage.py migrate` (generic migration command)
* Initial run should load _everything_ since the `subaward` starts out empty.
* Subsequent loads should only pull in new data based on the what the highest `broker_award_id` that we currently have. It will get everything larger than that ID (which is a primary key for the broker).
* This needs to be incorporated into our data loading cadence in addition to daily Award data.