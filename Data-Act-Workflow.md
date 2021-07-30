TDB Details on the Data Act Workflow

# DABS
Agencies report their data complying to the DAIMS through the Broker via **Data Act Broker Submissions (DABS)**. These submissions include the following files:
* [File A](Appropriations-(File-A)): Appropriations
* [File B](Object-Class,-Program-Activity-(File-B)): Object Class and Program Activity
* [File C](Award-Financial-(File-C)): Award Financial
* [File D1](Contracts-(FPDS)-(D1)): Award Contracts
* [File D2](Assistance-(FABS)-(D2)): Award Assistance
* [File E](Executive-Compensation-(File-E)): Executive Compensation
* [File F](Subawards-(File-F)): Subawards
* Error/warning Reports
* Comment Files

These files are bundled together into the DABS Submission and the data included within the submissions get stored in the Broker database.

# Nightly Pipeline and USASpending.gov
On a nightly basis, a pipeline runs and transfers any new data processed by the Broker to the [USASpending.gov](https://www.usaspending.gov/) database. After the data is fully processed, it is surfaced onto [USASpending.gov](https://www.usaspending.gov/), fulfilling the requirement of the DATA Act.