## Purpose
This page explains how the "submission loader" ingests [DABS](Account-Data) data from [Broker](Broker) on a daily basis. 

## Executive Summary
The submission loader runs nightly, extracting _published_ (used to be "certified") [DABS](Account-Data) from Broker using `SQL` and loading that data into USAspending tables by saving Django ORM objects. 

Submissions should load into USAspending after any dependent data changes are loaded, including the Broker [award data](Award-Data), which may create `award` records to be linked to, as well as reference data that the incoming data may refer to.

Submissions are for the most part copied over verbatim from Broker database tables that store valid File A/B/C data to USAspending database tables. File A data should be loaded before File B data, and File B data before File C data, because of cross-references in the data.

Some discrete quarterly deltas from an agency's last submission are calculated during load. Submissions that are found to already be loaded are deleted in USAspending before they are loaded. All subsequent discrete quarterly values that were derived from prior quarters that are within the same fiscal year and "downstream" (later) than the reloaded submission will have their values re-derived.
- **TODO: this only seems to exist for File B data, not File A, and even for File B, it is called before the submission is deleted and before the new submission is loaded. Does this do anything? Also File C has FYTD cumulative balances too. Why do we not derive quarterly values for it?**

**ETL Source -> Destination**
| Data | Broker Source | USAspending Destination |
| :--- | :--- | :--- |
| Submission Metadata | `certify_history` | `submission_attributes` |
| Submission | `submission` | `submission_attributes` |
| File A | `certified_appropriation` | `appropriation_account_balances` (FYTD TAS balances for budget/obligations/outlays), `appropriation_account_balances_quarterly` (discrete TAS balances for budget/obligations/outlays for quarter = difference between last quarter and this in same FY)| 
| [File B](File-B) | `certified_object_class_program_activity` | `financial_accounts_by_program_activity_object_class` (FYTD TAS+OC+PA balances for obligations/outlays), `tas_program_activity_object_class_quarterly` (discrete TAS+PA+OC balances for quarter = difference between last quarter and this in same FY) |
| File C | `certified_award_financial` | `financial_accounts_by_awards` (TAS+PA+OC+Award obligations/outlays) |

## Execution Model
The submission loader uses Python code, structured in a custom [Django management command](https://docs.djangoproject.com/en/2.2/ref/django-admin/) using `manage.py` that effectively makes it an executable python script. The loader is run as a step in the USAspending "Nightly Pipeline", executed by Jenkins. Its step is executed as the very last step that pulls data from Broker, after [award data](Award-Data), subaward data, and various other reference data sets are updated.

Jenkins directly calls the [load_multiple_submissions](load_multiple_submissions) Django management command with **HARDCODED** fiscal years and quarters that must be updated annually.  [load_multiple_submissions](load_multiple_submissions) is then responsible for calling [load_submission](load_submission) once per new/updated submission.

### Data Access
The major steps to _extract_ data from Broker are performed in SQL, using the Python `psycopg2` library and a connection to the Broker Postgres databases. This data is turned into python dictionaries which are loaded row-by-row into the USAspending database by instantiating Django model objects from the Broker data dicts, and performing save operations using the Django ORM. 

The major step to load the data from Broker to USAspending is run under a `@transaction.atomic` decorator, which should allow rollbacks of the entire submission load if any errors occur.

## Derived or Summarized Data
_This section covers any data in USAspending that is (re)calculated from the raw Broker data loaded, or otherwise summarized (rolled-up sum, average, etc.)._

### Deriving Discrete Quarterly Activity
This is done so that we can measure the increase or decrease in budget, obligations, or outlays from one quarter to the next. 

As submission data is loaded, the cumulative balances in USSGL fields are loaded, and then discrete quarterly values for those fields are derived and stored in a second `*_quarterly` table by taking the difference of two subsequent cumulative quarters for an Agency, within the same fiscal year. 

SEE ALSO: [load_multiple_submissions](load_multiple_submissions), [load_submission](load_submission)