# Purpose
This page explains how the "submission loader" ingests [DABS](Account-Data) data from [Broker](Broker) on a daily basis. 

# Execution Model
The submission loader uses Python code, structured in a custom [Django management command](https://docs.djangoproject.com/en/2.2/ref/django-admin/) using `manage.py` that effectively makes it an executable python script. The loader is run as a step in the USAspending "Nightly Pipeline", executed by Jenkins. Its step is executed as the very last step that pulls data from Broker, after [award data](Award-Data), subaward data, and various other reference data sets are updated.

## Data Access
The major steps to _extract_ data from Broker are performed in SQL, using the Python `psycopg2` library and a connection to the Broker Postgres databases. This data is turned into python dictionaries which are loaded row-by-row into the USAspending database by instantiating Django model objects from the Broker data dicts, and performing save operations using the Django ORM. 

The major step to load the data from Broker to USAspending is run under a `@transaction.atomic` decorator, which should allow rollbacks of the entire submission load if any errors occur.

# `load_submission`

`load_submission` is responsible for pulling File A, B, C data and Submission metadata from Broker for a single DABS submission.  It is executed from the command line via `./manage.py load_submission submission_id` and is an integral part of the nightly USAspending pipeline where its execution is initiated indirectly via the `load_multiple_submissions` command.

`load_submission` accepts two command line arguments:
* `submission_id` is a required positional argument used to indicate a single Broker `submission.submission_id` to be loaded.
* `--test` is an optional switch that causes the loader to utilize a "phony cursor" that reads data from `usaspending_api/etl/tests/etl_test_data.json`
  rather than attempting to pull data from Broker.  As the name implies, this is strictly for testing.

*MORE INCOMING*

# `load_multiple_submissions`

`load_multiple_submissions` is responsible for identifying submissions to be loaded and instantiating said loads by executing a `load_submission` per new/updated submission.  It is executed from the command line via `./manage.py load_multiple_submissions fy quarter` and is an integral part of the nightly USAspending pipeline where its execution is initiated directly via the pipeline process.

`load_multiple_submissions` accepts three command line arguments:
* `fy` is a required positional argument that restricts the search for new/updated submissions to a single fiscal year.
* `quarter` is a required positional argument that restricts the search for new/updated submissions to a single fiscal quarter.
* `--safe` is an optional switch that causes the loader to only lists out submissions that are to be loaded.  No data are created or updated when this switch is supplied.

Submissions are loaded from Broker based on the following criteria:
* `submission.reporting_fiscal_year` for the fiscal year indiciated by the `fy` command line argument.
* `submission.reporting_fiscal_period` for the fiscal quarter indicated by the `quarter` command line argument.
* Not flagged as File D by the `submission.d2_submission` boolean.
* `published` (status 2) or `updated` (status 3) as indicated by the `submission.publish_status_id` column.
* "Certified" as indicated by the submission identifier's presence in the Broker `certify_history` table.

Missing submissions are identified by their absence from USAspending's `submission_attributes` table.  Updated submissions are identified by their `update_date` being less than Broker's maximum `certify_history.certified_date` for the submission.  Submissions can be certified multiple times if their data are re-submitted for corrections thus ending up with multiple certifications and multiple certification dates.