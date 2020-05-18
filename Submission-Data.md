# Data Ingest Process
Data is submitted to [the DATA Act Broker](Broker) in the form of [FABS](FABS) and [DABS](FABS) submissions. When a Broker user makes a DABS submission, it contains the following files:
* [File A](File-A)
* [File B](File-B)
* [File C](File-C)
* [File D1](File-D1)
* [File D2](File-D2)
* [File E](File-E)
* [File F](File-F)

These files are not passed into USA Spending directly, but converted to a series of database tables that USA Spending's nightly data load accesses directly. USA Spending's loader then transfers them to USA Spending's Postgres schema, currently modeled as [awards](Award) and [transactions](Transaction). 

To improve search performance, the Postgres data is then loaded into and [Elasticsearch](Rlasticsearch) index.