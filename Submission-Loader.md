## Purpose
This page explains how the "submission loader" ingests [DABS](Account-Data) data from [Broker](Broker) on a daily basis. 

## Executive Summary
The submission loader runs nightly, extracting _published_ (used to be "certified") [DABS](Account-Data) from Broker using `SQL` and loading that data into USAspending tables by saving Django ORM objects. 

Submissions that are found to already be loaded are deleted in USAspending before they are loaded. 

## Execution Model
The submission loader uses Python code, structured in a custom [Django management command](https://docs.djangoproject.com/en/2.2/ref/django-admin/) using `manage.py` that effectively makes it an executable python script. The loader is run as a step in the USAspending "Nightly Pipeline", executed by Jenkins. Its step is executed as the very last step that pulls data from Broker, after [award data](Award-Data), subaward data, and various other reference data sets are updated.

### Data Access
The major steps to _extract_ data from Broker are performed in SQL, using the Python `psycopg2` library and a connection to the Broker Postgres databases. This data is turned into python dictionaries which are loaded row-by-row into the USAspending database by instantiating Django model objects from the Broker data dicts, and performing save operations using the Django ORM. 

The major step to load the data from Broker to USAspending is run under a `@transaction.atomic` decorator, which should allow rollbacks of the entire submission load if any errors occur.

SEE ALSO: [load_multiple_submissions](load_multiple_submissions), [load_submission](load_submission)