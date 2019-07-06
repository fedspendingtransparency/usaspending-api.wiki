The [advanced search endpoint](https://api.usaspending.gov/api/v2/search/spending_by_award) allows filtering on [country, state, and one of either county, city, or congressional district](/fedspendingtransparency/usaspending-api/blob/dev/usaspending_api/awards/v2/filters/location_filter_geocode.py), within a specified scope. 
  
When multiple levels of filtering are specified, filters are applied with AND logic within a filter, and OR logic between them. For example, `"place_of_performance_locations":[{"country":"USA","state":"AL"},{"country":"USA","state":"AK","city":"ANCHORAGE"}]}` contains two location filters. The first will select anything with a place of performance state of Alabama. The second will select anything with a place of performance state of Alaska AND a place of performance city of Anchorage. All results that match one filter or the other will be returned. 

## Scope
* Can be either Place of Performance or Recipient Location. The same search can filter on both criteria, returning only results that match both.

## Country
* Any value in the database with no value for country code will be updated to "USA" by the [materialized views](materialized-views). This does NOT apply to country names, but country names are not used for filtering.
* "FOREIGN" is used as a sentinel value to filter for anything other than the United States
* It IS possible to search on country without specifying any other location values

## State
* 

## County
* 

## Congressional District
* 

## City 
* Despite [autocomplete functionality for city](city-search-autocomplete) running off of (Elasticsearch)[Elasticsearch), filtering for city in the advanced search is done via the city_name column of [universal_awards_matview](/fedspendingtransparency/usaspending-api/blob/dev/usaspending_api/database_scripts/matview_generator/universal_award_matview.json)