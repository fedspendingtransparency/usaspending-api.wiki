The "Advanced Search" page of [USAspending-website](/fedspendingtransparency/usaspending-website) calls out to a series of api endpoints based on the tab selected by the user:
* [spending_by_award](https://api.usaspending.gov/api/v2/search/spending_by_award) for the "table" tab, backed by the universal_award_matview [materialized view](materialized-views)
* [spending_over_time](https://api.usaspending.gov/api/v2/search/spending_over_time) for the "time" tab, backed by
* [spending_by_geography](https://api.usaspending.gov/api/v2/search/spending_by_geography) for the "map" tab, backed by the summary_transaction_geo_view materialized view
* [spending_by_category](https://api.usaspending.gov/api/v2/search/spending_by_category) for the "categories" tab, backed by the 

Every search uses the same set of [search filters](Search-Filters)