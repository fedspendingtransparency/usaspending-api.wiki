# Data Ingest Process
Data is submitted to [the DATA Act Broker](/broker) in the form of [FABS](./fabs) and [DABS](/dabs) submissions. When a Broker user makes a [DABS](/dabs) submission, it contains the following files:
* [File A](/file-a)
* [File B](/file-b)
* [File C](/file-c)
* [File D1](/file-d1)
* [File D2](/file-d2)
* [File E](/file-e)
* [File F](/file-f)

These files are not passed into USA Spending directly, but converted to a series of database tables that USA Spending's nightly data load accesses directly. USA Spending's loader then transfers them to USA Spending's Postgres schema, currently modeled as [awards](/award) and [transactions](/transaction). 

To improve search performance, the Postgres data is then loaded into and [Elasticsearch](/elasticsearch) index.