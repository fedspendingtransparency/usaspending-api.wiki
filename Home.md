# USASpending API Documentation
API Endpoint documentation can be found in the repo, using the path usaspending-api/usaspending_api/api_docs/api_documentation/



| Available Wiki |
| ------------------- |
|[Common Filter Object](#common-filter-object) |
| [/api/v2/autocomplete/awarding_agency/](#awarding-agency-autocomplete) |
| [/api/v2/autocomplete/cfda/](#cfda-autocomplete) |
| [/api/v2/autocomplete/funding_agency/](#funding-agency-autocomplete) |
| [/api/v2/autocomplete/naics/](#naics-autocomplete) |
| [/api/v2/autocomplete/psc/](#psc-autocomplete) |
| [/api/v2/autocomplete/recipient/](#recipient-autocomplete) |
| [/api/v2/autocomplete/toptier_agency/](#toptier-agency-autocomplete) |
| [/api/v2/award_spending/award_category/](#award-spending-award-category) |
| [/api/v2/award_spending/recipient/](#award-spending-recipient) |
| [/api/v2/awards/last_updated/](#awards-last-updated) |
| [/api/v2/download/awards/](#awards-download) |
| [/api/v2/download/transactions/](#transactions-download) |
| [/api/v2/download/status/](#download-status) |
| [/api/v2/download/count/](#download-count) |
| [/api/v2/federal_accounts/:federal_account_id/available_object_classes](#federal-accounts-object-class) |
| [/api/v2/financial_balances/agencies/](#financial-balances) |
| [/api/v2/references/toptier_agencies/](#toptier-agencies) |
| [/api/v2/search/spending_over_time/](#spending-over-time) |
| [/api/v2/search/spending_by_category/](#spending-by-category) |
| [/api/v2/search/spending_by_geography/](#spending-by-geography) |
| [/api/v2/search/spending_by_award/](#spending-by-award) |
| [/api/v2/search/spending_by_award_count/](#spending-by-award-count) |
| [/api/v2/spending/](#spending-explorer) |
| [/api/v2/search/transaction_spending_summary/](#transaction-spending-summary) |
| [/api/v2/search/spending_by_transaction/](#spending-by-transaction) |
| [/api/v2/search/spending_by_transaction_count/](#spending-by-transaction-count) |
| [/api/v2/search/transaction_sum/](#transaction-sum) |


## [Common Filter Object](#usaspending-api-documentation)

Many search filters use a common `filter` request object. This is documented at [https://github.com/fedspendingtransparency/usaspending-api/wiki/Search-Filters-v2-Documentation](https://github.com/fedspendingtransparency/usaspending-api/wiki/Search-Filters-v2-Documentation)

**Note:** All API endpoints will generally have the same error responses, unless otherwise documented under the endpoint in question. Please refer to [API Response Errors](#api-response-errors).

## [Awarding Agency Autocomplete](#usaspending-api-documentation)
**Route:** `/api/v2/autocomplete/awarding_agency/`

**Method:** `POST`

This route sends a request to the backend to retrieve awarding agencies matching the specified search text.

### Request example

```
{
    "search_text": "test",
    "limit": 10
}
```

### Request Parameters Description

* `search_text` - **required** - a string that contains the search term(s) on which to search for the awarding agencies
* `limit` - **optional** - an integer representing the number of desired entries. It can be an integer or a string representation of an integer. Defaults to 10.

### Response (JSON)

```
{
    "results": {
        [
            {
                "id": 1301,
                "toptier_flag": false,
                "toptier_agency": {
                    "cgac_code": "097",
                    "fpds_code": "9700",
                    "abbreviation": "DOD",
                    "name": "Department of Defense"
                },
                "subtier_agency": {
                    "subtier_code": "5703",
                    "abbreviation": "",
                    "name": "Air Force Operational Test and Evaluation Center "
                },
                "office_agency": null
            },
            ...
        ]
    }
}
```
## [CFDA Autocomplete](#usaspending-api-documentation)
**Route:** `/api/v2/autocomplete/cfda/`

**Method:** `POST`

This route sends a request to the backend to retrieve CFDA programs matching the specified search text.

### Request example

```
{
    "search_text": "561",
    "limit": 10
}
```

### Request Parameters Description

* `search_text` - **required** - a string that contains the search term(s) on which to search for the CFDA programs
* `limit` - **optional** - an integer representing the number of desired entries per budget title type. It can be an integer or a string representation of an integer. Defaults to 10.

### Response (JSON)

```
{
    "results": [
        {
            "program_number": "561110",
                "program_title": "title",
                "popular_name": "pop name"
        },
        ....

    ],

}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

## [Funding Agency Autocomplete](#usaspending-api-documentation)
**Route:** `/api/v2/autocomplete/funding_agency/`

**Method:** `POST`

This route sends a request to the backend to retrieve funding agencies matching the specified search text.

### Request example

```
{
    "search_text": "test",
    "limit": 10
}
```

### Request Parameters Description

* `search_text` - **required** - a string that contains the search term(s) on which to search for the funding agencies
* `limit` - **optional** - an integer representing the number of desired entries. It can be an integer or a string representation of an integer. Defaults to 10.

### Response (JSON)

```
{
    "results": {
        [
            {
                "id": 1301,
                "toptier_flag": false,
                "toptier_agency": {
                    "cgac_code": "097",
                    "fpds_code": "9700",
                    "abbreviation": "DOD",
                    "name": "Department of Defense"
                },
                "subtier_agency": {
                    "subtier_code": "5703",
                    "abbreviation": "",
                    "name": "Air Force Operational Test and Evaluation Center "
                },
                "office_agency": null
            },
            ...
        ]
    }
}
```

## [NAICS Autocomplete](#usaspending-api-documentation)
**Route:** `/api/v2/autocomplete/naics/`

**Method:** `POST`

This route sends a request to the backend to retrieve NAICS objects matching the specified search text.

### Request example

```
{
    "search_text": "OFFICE ADMINISTRATIVE SER",
    "limit": 10
}
```

### Request Parameters Description

* `search_text` - **required** - a string that contains the search term(s) on which to search for the NAICS objects
* `limit` - **optional** - an integer representing the number of desired entries per budget title type. It can be an integer or a string representation of an integer. Defaults to 10.

### Response (JSON)

```
{
    "results": [
        {
            "naics": "561110",
            "naics_decription": "OFFICE ADMINISTRATIVE SERVICES"
        },
        ....

    ],

}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

## [PSC Autocomplete](#usaspending-api-documentation)
**Route:** `/api/v2/autocomplete/psc/`

**Method:** `POST`

This route sends a request to the backend to retrieve product or service (PSC) codes and their descriptions based on a search string. This may be the 4-character PSC code or a description string.

### Request examples

```
{
    "search_text": "rail"
}
```

```
{
    "search_text": "V213"
}
```

### Request Parameters Description

* `search_text` - **required** - a string that contains the search term(s) on which to search for the award IDs
* `limit` - **optional** - an integer representing the number of desired entries per budget title type. It can be an integer or a string representation of an integer. Defaults to 10.

### Response example

```
{
    "results": [
        {
            "product_or_service_code": "2220",
            "psc_description": "RAIL CARS"
        },
        {
            "product_or_service_code": "AS30",
            "psc_description": "R&D-TRANS-RAIL"
        }
    ]
}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

## [Recipient Autocomplete](#usaspending-api-documentation)
**Route:** `/api/v2/autocomplete/recipient`

**Method:** `POST`

This route sends a request to the backend to retrieve Parent and Recipient DUNS matching the search text in order of similarity.

### Request Example
```
{
    "search_text": "booz",
    "limit": 10
}
```
### Query Parameters Description

**search_text** - `required` - a string that contains the search term(s) or DUNS number on which to search.

**limit** - `optional` - an integer representing the number of desired entries per budget title type. It can be an integer or a string representation of an integer. Defaults to 10.

### Request example
**`Searching on a string of text`**
```
{
    "search_text": "booz"
}
```
### Response (JSON)

HTTP Status Code: 200
```
{
    "results": {
        "parent_recipient": [
            {
                "legal_entity_id": 12325,
                "recipient_name": "BOONE, TOWN OF",
                "parent_recipient_unique_id": "021395942"
            },
            {
                "legal_entity_id": 10208,
                "recipient_name": "BOONE, COUNTY OF",
                "parent_recipient_unique_id": "021688650"
            },
            {
                "legal_entity_id": 8051,
                "recipient_name": "BOONE, COUNTY OF",
                "parent_recipient_unique_id": "077392728"
            },
            {
                "legal_entity_id": 365364,
                "recipient_name": "HENRY BOOTH HOUSE",
                "parent_recipient_unique_id": "113654735"
            },
            {
                "legal_entity_id": 7855,
                "recipient_name": "BONITZ, INC.",
                "parent_recipient_unique_id": "157497124"
            },
            {
                "legal_entity_id": 106024,
                "recipient_name": "BOOZ ALLEN HAMILTON HOLDING CORPORATION",
                "parent_recipient_unique_id": "964725688"
            },
            {
                "legal_entity_id": 12061,
                "recipient_name": "BOWIE, CITY OF",
                "parent_recipient_unique_id": "077792802"
            },
            {
                "legal_entity_id": 11870,
                "recipient_name": "BOVINA, CITY OF",
                "parent_recipient_unique_id": "044480080"
            },
            {
                "legal_entity_id": 9886,
                "recipient_name": "TOWN OF BOURNE",
                "parent_recipient_unique_id": "076614395"
            },
            {
                "legal_entity_id": 11611,
                "recipient_name": "BONHAM, CITY OF",
                "parent_recipient_unique_id": "078389319"
            }
        ],
        "recipient": [
            {
                "legal_entity_id": 91215,
                "recipient_name": "BOOM, ROBERT",
                "recipient_unique_id": "809391944"
            },
            {
                "legal_entity_id": 359728,
                "recipient_name": "BOOM!HEALTH",
                "recipient_unique_id": "932807902"
            },
            {
                "legal_entity_id": 504712,
                "recipient_name": "BOOKPAL, LLC",
                "recipient_unique_id": "608477035"
            },
            {
                "legal_entity_id": 875,
                "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                "recipient_unique_id": "006928857"
            },
            {
                "legal_entity_id": 64703,
                "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                "recipient_unique_id": "077368509"
            },
            {
                "legal_entity_id": 91060,
                "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                "recipient_unique_id": "831527965"
            },
            {
                "legal_entity_id": 303117,
                "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                "recipient_unique_id": "085631448"
            },
            {
                "legal_entity_id": 367781,
                "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                "recipient_unique_id": "004679015"
            },
            {
                "legal_entity_id": 344579,
                "recipient_name": "Ox Bow",
                "recipient_unique_id": "620799648"
            },
            {
                "legal_entity_id": 346002,
                "recipient_name": "BOON EDAM INC.",
                "recipient_unique_id": "017625625"
            }
        ]
    }
}
```
### Request example
**`Searching on a specific DUNS number`**
```
{
  "search_text": "004679015"
}
```
### Response (JSON)

HTTP Status Code: 200
```
{
    "results": {
        "parent_recipient": [
            {
                "legal_entity_id": 503052,
                "recipient_name": "AUGUSTA SCHOOL DISTRICT 10",
                "parent_recipient_unique_id": "004939013"
            },
            {
                "legal_entity_id": 503330,
                "recipient_name": "SWEETWATER, CITY OF",
                "parent_recipient_unique_id": "079015137"
            },
            {
                "legal_entity_id": 8582,
                "recipient_name": "CITY OF GLOBE",
                "parent_recipient_unique_id": "070259015"
            },
            {
                "legal_entity_id": 14661,
                "recipient_name": "CENTRAL FLORIDA COMMUNITY ACTION AGENCY, INC.",
                "parent_recipient_unique_id": "046753901"
            },
            {
                "legal_entity_id": 502875,
                "recipient_name": "MONTICELLO SCHOOL DISTRICT 18",
                "parent_recipient_unique_id": "004932679"
            },
            {
                "legal_entity_id": 499304,
                "recipient_name": "BETHLEHEM CENTRAL SCHOOL DISTRICT",
                "parent_recipient_unique_id": "080467046"
            },
            {
                "legal_entity_id": 501128,
                "recipient_name": "LANCASTER COUNTY SCHOOL DISTRICT",
                "parent_recipient_unique_id": "084713015"
            },
            {
                "legal_entity_id": 502930,
                "recipient_name": "HOXIE SCHOOL DISTRICT 46",
                "parent_recipient_unique_id": "004935367"
            },
            {
                "legal_entity_id": 7889,
                "recipient_name": "PRAIRIE ENERGY COOPERATIVE",
                "parent_recipient_unique_id": "004795621"
            },
            {
                "legal_entity_id": 503026,
                "recipient_name": "MOUNTAIN VIEW SCHOOL DISTRICT 30",
                "parent_recipient_unique_id": "004937850"
            }
        ],
        "recipient": [
            {
                "legal_entity_id": 367781,
                "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                "recipient_unique_id": "004679015"
            }
        ]
    }
}
```
### Request example
**`Searching on a specific Parent DUNS number`**
```
{
  "search_text": "964725688"
}
```
### Response (JSON)

HTTP Status Code: 200
```
{
    "results": {
        "parent_recipient": [
            {
                "legal_entity_id": 106024,
                "recipient_name": "BOOZ ALLEN HAMILTON HOLDING CORPORATION",
                "parent_recipient_unique_id": "964725688"
            }
        ],
        "recipient": [
            {
                "legal_entity_id": 59980,
                "recipient_name": "CASA de Maryland, Inc.",
                "recipient_unique_id": "968872564"
            },
            {
                "legal_entity_id": 345245,
                "recipient_name": "Tapology Inc.",
                "recipient_unique_id": "964726744"
            },
            {
                "legal_entity_id": 348001,
                "recipient_name": "LSS HOUSING WILLOW WOOD INC",
                "recipient_unique_id": "964747278"
            },
            {
                "legal_entity_id": 349167,
                "recipient_name": "LAWRENCE AREA NON-PROFIT HOUSING CORPORATION",
                "recipient_unique_id": "964757988"
            },
            {
                "legal_entity_id": 506307,
                "recipient_name": "GRANO REFORESTATION, INC.",
                "recipient_unique_id": "969256882"
            },
            {
                "legal_entity_id": 5906,
                "recipient_name": "ADINO, INC.",
                "recipient_unique_id": "964776228"
            },
            {
                "legal_entity_id": 7010,
                "recipient_name": "NEW VISION ENTERPRISE INCORPORATED",
                "recipient_unique_id": "964751143"
            },
            {
                "legal_entity_id": 8141,
                "recipient_name": "Grand River Township",
                "recipient_unique_id": "964754712"
            },
            {
                "legal_entity_id": 12775,
                "recipient_name": "CHHE",
                "recipient_unique_id": "968872580"
            },
            {
                "legal_entity_id": 63811,
                "recipient_name": "BIT DIRECT INC",
                "recipient_unique_id": "968839642"
            }
        ]
    }
}
```
### Errors
Possible HTTP Status Codes:

- 400 : Missing parameters

- 500 : All other errors

### Response (JSON)
**Sample Error**
```
{
    "details": "Missing one or more required request parameters: search_text"
}
```

## [Toptier Agency Autocomplete](#usaspending-api-documentation)
**Route:** `/api/v2/autocomplete/toptier_agency/`

**Method:** `POST`

This route sends a request to the backend to retrieve toptier agency names matching the specified search text.

### Request example

```
{
    "search_text": "test",
    "limit": 10
}
```

### Request Parameters Description

* `search_text` - **required** - a string that contains the search term(s) on which to search for the toptier agency name
* `limit` - **optional** - an integer representing the number of desired entries per budget title type. It can be an integer or a string representation of an integer. If it is not provided, all results will be returned.

### Response (JSON)

```
{
    "results": {
        [
            {
                "agency_id": 1,
                "agency_name": "Department of Justice"
            }
            ...
        ]
    }
}
```

## API Response Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

## [Award Spending Award Category](#usaspending-api-documentation)
**Route**: `/api/v2/award_spending/award_category`

Retrieve Award Spending Amounts for all Award Category with Respective Top Tier and Sub Tier Agencies

**Method**: `GET`

This route sends a request to the backend to retrieve awarded amounts for all award categories for a specified awarding agency based on the fiscal year.

`Awarding agency may be a sub tier agency.`

**Query Parameters Description**

**-** `fiscal_year` - **required** - an integer representing the fiscal year to filter on.

**-** `awarding_agency_id` - **required** - an integer representing the toptier_agency_id to filter on.

**Request Example**

`http://localhost:8000/api/v2/award_spending/award_category/?awarding_agency_id=246&fiscal_year=2017`

**Response (JSON)**

HTTP Status Code: 200

```
{
    "page_metadata": {
        "count": 3,
        "page": 1,
        "has_next_page": false,
        "has_previous_page": false,
        "next": null,
        "current": "http://localhost:8000/api/v2/award_spending/award_category/?awarding_agency_id=246&fiscal_year=2017&limit=100&page=1",
        "previous": null
    },
    "results": [
        {
            "award_category": "contract",
            "obligated_amount": "1310545328.31"
        },
        {
            "award_category": null,
            "obligated_amount": "1426115.40"
        },
        {
            "award_category": "grant",
            "obligated_amount": "-10900170.33"
        }
    ]
}
```

**Errors**

Possible HTTP Status Codes:

- 400 : Missing parameters

- 500 : All other errors
```
{
    "message": "Missing required query parameters: fiscal_year & awarding_agency_id"
}
```

## [Award Spending Recipient](#usaspending-api-documentation)
**Route**: `/api/v2/award_spending/recipient`

Retrieve Award Spending Amounts for all Recipients with Respective Top Tier and Sub Tier Agencies

**Method**: `GET`

This route sends a request to the backend to retrieve awarded amounts for all recipients for a specified awarding agency based on the fiscal year, and optional award category.

`Awarding Agency may be a Sub-Tier Agency.`

`Recipients ordered by Obligated Amount.`

**Query Parameters Description**

**-** `fiscal_year` - **required** - an integer representing the fiscal year to filter on.

**-** `awarding_agency_id` - **required** - an integer representing the toptier_agency_id to filter on.

**-** `award_category` - **optional** - contract, grant, loans, direct dayment, other, null. Default: All

**Request Example (without optional category)**

`/api/v2/award_spending/recipient?fiscal_year=2017&awarding_agency_id=246`

**Response (JSON)**

HTTP Status Code: 200

```
{
    "page_metadata": {
        "count": 6221,
        "page": 1,
        "has_next_page": true,
        "has_previous_page": false,
        "next": "http://localhost:8000/api/v2/award_spending/recipient/?awarding_agency_id=246&fiscal_year=2017&limit=100&page=2",
        "current": "http://localhost:8000/api/v2/award_spending/recipient/?awarding_agency_id=246&fiscal_year=2017&limit=100&page=1",
        "previous": null
    },
    "results": [
        {
            "award_category": "contract",
            "obligated_amount": "68887647.00",
            "recipient": {
                "recipient_id": 5466,
                "recipient_name": "J.E. DUNN CONSTRUCTION COMPANY"
            }
        },
        {
            "award_category": "contract",
            "obligated_amount": "61667232.21",
            "recipient": {
                "recipient_id": 2618,
                "recipient_name": "CORRECTIONS CORPORATION OF AMERICA"
            }
        },
        {
            MORE RESULTS...{
                 ...

            }
        },
```

**Request Example (contract)**

`/api/v2/award_spending/recipient/?award_category=contract&awarding_agency_id=246&fiscal_year=2017&limit=100&page=1`

```
{
    "page_metadata": {
        "count": 5369,
        "page": 1,
        "has_next_page": true,
        "has_previous_page": false,
        "next": "http://localhost:8000/api/v2/award_spending/recipient/?award_category=contract&awarding_agency_id=246&fiscal_year=2017&limit=100&page=2",
        "current": "http://localhost:8000/api/v2/award_spending/recipient/?award_category=contract&awarding_agency_id=246&fiscal_year=2017&limit=100&page=1",
        "previous": null
    },
    "results": [
        {
            "award_category": "contract",
            "obligated_amount": "68887647.00",
            "recipient": {
                "recipient_id": 5466,
                "recipient_name": "J.E. DUNN CONSTRUCTION COMPANY"
            }
        }
```

**Request Example (grant)**

`/api/v2/award_spending/recipient/?award_category=grant&awarding_agency_id=246&fiscal_year=2017&limit=100&page=1`

```
{
    "page_metadata": {
        "count": 683,
        "page": 1,
        "has_next_page": true,
        "has_previous_page": false,
        "next": "http://localhost:8000/api/v2/award_spending/recipient/?award_category=grant&awarding_agency_id=246&fiscal_year=2017&limit=100&page=2",
        "current": "http://localhost:8000/api/v2/award_spending/recipient/?award_category=grant&awarding_agency_id=246&fiscal_year=2017&limit=100&page=1",
        "previous": null
    },
    "results": [
        {
            "award_category": "grant",
            "obligated_amount": "8192902.35",
            "recipient": {
                "recipient_id": 1717,
                "recipient_name": "Florida Department of Legal Affairs"
            }
        }
```

**Errors**

Possible HTTP Status Codes:

- 400 : Missing parameters

- 500 : All other errors
```
{
    "message": "Missing required query parameters: fiscal_year & awarding_agency_id"
}
```

## Awards Last Updated
**Route:** `/api/v2/awards/last_updated/`

**Method:** `GET`

This route sends a request to the backend to retrieve the last updated date for the Award data.

### Response (JSON)

```
{
  "last_updated": "08/01/2017"
}
```

`last_updated` will be an empty string if there is no Award data available to check against.


### Errors
Possible HTTP Status Codes:
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

## [Awards Download](#usaspending-api-documentation)
**Route:** `/v2/download/awards/`

**Method:** `POST`

This route sends a request to the backend to begin generating a zipfile of award data in CSV form for download.

### Request example

```
{
    "filters": {},
    "columns": [
        "award_type",
        "awarding_agency_code"
    ]
}
```

### Request Parameters Description

* `filters` - *required* - a standard Search v2 JSON filter object
* `columns` - *required* - an array of column names (using the `value` string from the `/v2/download/columns` endpoint)
    * API should generate a CSV with columns in the same order as the array
    * An empty columns array returns all available columns

### Response (JSON)

```
{
   "status":"ready",
   "total_rows":null,
   "file_name":"5757660_968336105_awards.zip",
   "total_size":null,
   "total_columns":null,
   "message":null,
   "url":"/Volumes/exlinux/Users/catherine/werk/dataact/usaspending-api/downloads/5757660_968336105_awards.zip",
   "seconds_elapsed":null
}
```

* `total_size` is the estimated file size of the CSV in kilobytes, or `null` if not finished
* `total_columns` is the number of columns in the CSV, or `null` if not finished
* `total_rows` is the number of rows in the CSV, or `null` if not finished
* `file_name` is the name of the zipfile containing CSVs that will be generated
    * File name is a timestamp followed by `_awards`
* `status` is a string representing the current state of the CSV generation request. Possible values are:
    * `ready` - job is ready to be run
    * `running` - job is currently in progress
    * `finished` - job is complete
    * `failed` - job failed to complete

  For this endpoint, `status` will always be `ready`, since the response is returned before generation begins
* `url` - the URL for the file
* `message` - a human readable error message if the `status` is `failed`, otherwise `null`
* `seconds_elapsed` is time spent generating the CSVs; always `null` for this endpoint, since the response is returned before generation begins


## [Transactions Download](#usaspending-api-documentation)
**Route:** `/v2/download/transactions/`

**Method:** `POST`

This route sends a request to the backend to begin generating a zipfile of transaction data in CSV form for download.

### Request example

```
{
    "filters": {},
    "columns": [
        "award_type",
        "awarding_agency_code"
    ]
}
```

### Request Parameters Description

* `filters` - *required* - a standard Search v2 JSON filter object
* `columns` - *required* - an array of column names (using the `value` string from the `/v2/download/columns` endpoint)
    * API should generate a CSV with columns in the same order as the array
    * An empty columns array returns all available columns

### Response (JSON)

```
{
   "status":"ready",
   "total_rows":null,
   "file_name":"5757388_622958899_transactions.zip",
   "total_size":null,
   "total_columns":null,
   "message":null,
   "url":"/Volumes/exlinux/Users/catherine/werk/dataact/usaspending-api/downloads/5757388_622958899_transactions.zip",
   "seconds_elapsed":null
}
```

* `total_size` is the estimated file size of the CSV in kilobytes, or `null` if not finished
* `total_columns` is the number of columns in the CSV, or `null` if not finished
* `total_rows` is the number of rows in the CSV, or `null` if not finished
* `file_name` is the name of the zipfile containing CSVs that will be generated
    * File name is timestamp plus `_transactions`
* `status` is a string representing the current state of the CSV generation request. Possible values are:
    * `ready` - job is ready to be run
    * `running` - job is currently in progress
    * `finished` - job is complete
    * `failed` - job failed to complete

  For this endpoint, `status` will always be `ready`, since the response is returned before generation begins
* `url` - the URL for the file
* `message` - a human readable error message if the `status` is `failed`, otherwise `null`
* `seconds_elapsed` is time spent generating the CSVs; always `null` for this endpoint, since the response is returned before generation begins



## [Download Status](#usaspending-api-documentation)
**Route:** `/v2/download/status/`

**Method:** `GET`

This route gets the current status of a download job that was earlier requested with the `v2/download/awards/` or `v2/download/transaction/` endpoint.

### Query Parameters Description

* `file_name` - *required* - Taken from the `file_name` field of the `v2/download/awards/` or `v2/download/transactions` response.

### Response (JSON)


```
{
   "status":"finished",
   "total_rows":3317,
   "file_name":"5757388_622958899_transactions.zip",
   "total_size":3334.475,
   "total_columns":214,
   "message":null,
   "url":"/Volumes/exlinux/Users/catherine/werk/dataact/usaspending-api/downloads/5757388_622958899_transactions.zip",
   "seconds_elapsed":"0.438393"
}
```

* `total_size` is the estimated file size of the CSV in kilobytes, or `null` if not finished
* `total_columns` is the number of columns in the CSV, or `null` if not finished
* `total_rows` is the number of rows in the CSV, or `null` if not finished
* `file_name` is the name of the zipfile containing CSVs that will be generated
    * File name is timestamp followed by `_transactions` or `_awards`
* `status` is a string representing the current state of the CSV generation request. Possible values are:
    * `ready` - job is ready to be run
    * `running` - job is currently in progress
    * `finished` - job is complete
    * `failed` - job failed to complete
* `url` - the URL for the file
* `message` - a human readable error message if the `status` is `failed`, otherwise it is `null`
* `seconds_elapsed` is the time taken to genereate the file (if `status` is `finished` or `failed`), or time taken so far (if `running`)

## [Download Count](#usaspending-api-documentation)

**Route:** ` /v2/download/count/`

**Method:** `POST`

Returns the number of transactions that would be included in a download request for the given filter set.

### Request

POST a JSON body:

```
{
    "filters": {
        "time_period": [
            {
                "start_date": "2001-01-01",
                "end_date": "2001-01-31"
            }
        ]
    }
}
```

#### Request Parameters Description

* `filters` - *required* - a standard [Search v2 JSON](https://github.com/fedspendingtransparency/usaspending-api/wiki/Search-Filters-v2-Documentation) filter object

### Response

```
{
    "transaction_rows_gt_limit": true
}
```

* `transaction_rows_gt_limit` is a boolean returning whether the transaction count is over the maximum row limit.

**Note:** This endpoint will only count the rows for _transactions_. Frontend will disable the download button whenever transaction row count exceeds 500,000 regardless of the award row count. We'll name the key `transaction_rows` in case we need to add award counts in the future.

## [Federal Accounts Object Class](#usaspending-api-documentation)
**Route**:```/api/v2/federal_accounts/:federal_account_id/available_object_classes```

**Method**: ```GET```

This route sends a request to the backend to retrieve minor object classes rolled up under major classes filtered by federal account.

### Required Parameters
* ```federal_account_id```: **required** - an integer representing the federal account id to filter on

### Response (JSON)
HTTP Status Code: 200

```
{
    "results": [
        {
            "id": "20",
            "name": "Contractual services and supplies",
            "minor_object_class": [
                {
                    "id": "220",
                    "name": "Transportation of things"
                },
            ...]
        },
    ...]
}
```

### Response Attributes Description
* ```id```: Major object class id (Major object class code) Reference for filtering
* ```name```: Major object class name/label
* ```minor_object_class:id```: Minor object class id (Minor object class code). Reference for filtering
* ```minor_object_class:name```: Minor object class name/label

### Errors
Possible HTTP Status Codes:
* 400: Missing Parameter
* 500: All other errors


## [Financial Balances](#usaspending-api-documentation)
**Route:** `/api/v2/financial_balances/agencies`

**Method:** `GET`

This route retrieves financial balance information by funding agency and fiscal year

### Sample Request

`/api/v2/financial_balances/agencies?funding_agency=775&fiscal_year=2017`

### Request Params

* `fiscal_year` - **required** - an integer representing the fiscal year to filter on
* `funding_agency_id` - **required** - an integer representing the funding agency ID to filter on (should be an agency_id flagged as top tier)

### Response (JSON)

```
"results": [
    {
      "budget_authority_amount": "120112040.58",
      "obligated_amount": "299640.00",
      "outlay_amount": "8063724.83"
    }
]
```

## [Toptier Agencies](#usaspending-api-documentation)
**Route:** `/api/v2/references/toptier_agencies/`

**Method:** `GET`

This route sends a request to the backend to retrieve all toptier agencies and related, relevant data.

### Request example

```
/api/v2/references/toptier_agencies/?sort=agency_name&order=asc
```

### Query Parameters Description

* `sort` - **OPTIONAL** - Optional parameter indicating what value results should be sorted by. Valid options are any of the keys in the JSON objects in the response. Defaults to `agency_name`.
* `order` - **OPTIONAL** - Optional parameter indicating what direction results should be sorted by. Valid options include `asc` for ascending order or `desc` for descending order. Defaults to `asc`.

### Response (JSON)

```
{
    "results": [
      {
        'agency_id': 4,
        'abbreviation': 'tta_abrev',
        'agency_name': 'tta_name',
        'active_fy': '2017',
        'active_fq': '2',
        'outlay_amount': 2.00,
        'obligated_amount': 2.00,
        'budget_authority_amount': 2.00,
        'current_total_budget_authority_amount': 3860000000.00,
        'percentage_of_total_budget_authority': 1.21231
      },
      ...
    ]
}
```

### Response Attributes Description

* `agency_id`: Agency ID. Used as a reference for other endpoints for agency related lookups.
* `abbreviation`: The agency's acronym
* `agency_name`: Agency name
* `active_fy`: most recent fiscal year data is provided for that agency
* `active_fq`: most recent fiscal quarter data is provided for that agency
* `outlay_amount`: Agency's outlay amount
* `obligated_amount`: Agency's obligated amount
* `budget_authority_amount`: Agency total budget authority
* `current_total_budget_authority_amount`: Govenment total budget authority for the respective fiscal year
* `percentage_of_total_budget_authority`: budget_authority_amount / currnet_total_budget_amount

## [Spending over Time](#spending-over-time)
**Route:** `/api/v2/search/spending_over_time/`

**Method:** `POST`

This route takes award filters, and returns spending by time.  The amount of time is denoted by the "group" value.

### Request
group: how the data is broken up.  ex: `"quarter", "fiscal_year", "month"`

filter: how the awards are filtered.  The filter object is defined here.

https://github.com/fedspendingtransparency/usaspending-api/wiki/Search-Filters-v2-Documentation

```
{
    "group": "quarter",
    "filters": {
        "award_type_codes": ["A", "B", "03"],
        "award_ids": [1, 2, 3],
        "award_amounts": [
              {
            "lower_bound": 1000000.00,
            "upper_bound": 25000000.00
              },
              {
            "upper_bound": 1000000.00
              },
              {
            "lower_bound": 500000000.00
              }
             ],
    }
}
```


### Response (JSON)

```
{
    "group": "quarter"
    "results": [
        {
            "time_period": {"fiscal_year": "2017", "quarter": "3"},
                "aggregated_amount": "200000000"
        },
        ....

    ]
}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

### Other Search Filters
https://github.com/fedspendingtransparency/usaspending-website/wiki/Award-Search-Visualizations

## [Spending by Category](#spending-by-time)
**Route:** `/api/v2/search/spending_by_category/`

**Method:** `POST`

This route takes award filters, and returns spending by the defined category/scope.  The category is defined by the `category` keyword, and the scope is defined by is denoted by the `scope` keyword.

### Requests Overview
`category`: Major pivot for gathering the total obligation dollars, captured by `aggregated_amount`.

All Category Options:
* `awarding_agency`
* `funding_agency`
* `recipient`
* `cfda_programs`
* `industry_codes`


`scope`: Scope adds another level of aggregation to category.  The possible scopes are dependent on the category keyword.

`filter`: how the awards are filtered.  The filter object is defined here: [Filter Object](https://github.com/fedspendingtransparency/usaspending-api/wiki/Search-Filters-v2-Documentation)

`limit` (**OPTIONAL**):  how many results are returned. Defaults to `10`

`page` (**OPTIONAL**):  what page of results are returned. Defaults to `1`

### Awarding Agency
category: `awarding_agency`
scope: [`agency`, `subagency`, `office` (TBD)]

#### Example Request: "agency"
```
POST <usapending>/api/v2/search/spending_by_category/
BODY
{
    "category": "awarding_agency",
    "scope": "agency",
    "filters": {
        "time_period": [{
            "start_date": "2017-10-01",
            "end_date": "2018-09-30"
        }]
    },
    "limit": 5,
    "page": 1
}
```

#### Example Response: "agency"
```
{
    "category": "awarding_agency",
    "scope": "agency",
    "limit": 5,
    "results": [
        {
            "agency_name": "Department of Health and Human Services",
            "agency_abbreviation": "HHS",
            "aggregated_amount": 74410050836.86
        },
        {
            "agency_name": "Department of Energy",
            "agency_abbreviation": "DOE",
            "aggregated_amount": 3808583107.02
        },
        {
            "agency_name": "Department of Veterans Affairs",
            "agency_abbreviation": "VA",
            "aggregated_amount": 2626471945.91
        },
        {
            "agency_name": "National Aeronautics and Space Administration",
            "agency_abbreviation": "NASA",
            "aggregated_amount": 1634947240
        },
        {
            "agency_name": "Department of Homeland Security",
            "agency_abbreviation": "DHS",
            "aggregated_amount": 1388392891.24
        }
    ],
    "page_metadata": {
        "page": 1,
        "next": 2,
        "previous": null,
        "hasNext": true,
        "hasPrevious": false
    }
}
```
#### Example Request: "subagency"
```
POST <usapending>/api/v2/search/spending_by_category/
BODY
{
    "category": "awarding_agency",
    "scope": "subagency",
    "filters": {
        "time_period": [{
            "start_date": "2017-10-01",
            "end_date": "2018-09-30"
        }]
    },
    "limit": 5,
    "page": 1
}
```

#### Example Response: "subagency"
```
{
    "category": "awarding_agency",
    "scope": "subagency",
    "limit": 5,
    "results": [
        {
            "agency_name": "Centers for Medicare and Medicaid Services",
            "agency_abbreviation": "CMS",
            "aggregated_amount": 68301207828.29
        },
        {
            "agency_name": "Administration for Children and Families",
            "agency_abbreviation": "ACF",
            "aggregated_amount": 4597262702
        },
        {
            "agency_name": "Department of Energy",
            "agency_abbreviation": "DOE",
            "aggregated_amount": 3808234805.64
        },
        {
            "agency_name": "Department of Veterans Affairs",
            "agency_abbreviation": "VA",
            "aggregated_amount": 2626471945.91
        },
        {
            "agency_name": "National Aeronautics and Space Administration",
            "agency_abbreviation": "NASA",
            "aggregated_amount": 1634947240
        }
    ],
    "page_metadata": {
        "page": 1,
        "next": 2,
        "previous": null,
        "hasNext": true,
        "hasPrevious": false
    }
}
```
### Funding Agency
category: `awarding_agency`
scope: [`agency`, `subagency`, `office` (TBD)]

#### Example Request: "agency"
```
POST <usapending>/api/v2/search/spending_by_category/
BODY
{
    "category": "funding_agency",
    "scope": "agency",
    "filters": {
        "time_period": [{
            "start_date": "2017-10-01",
            "end_date": "2018-09-30"
        }]
    },
    "limit": 5,
    "page": 1
}
```

#### Example Response: "agency"
```
{
    "category": "funding_agency",
    "scope": "agency",
    "limit": 5,
    "results": [
        {
            "agency_name": "Department of Energy",
            "agency_abbreviation": "DOE",
            "aggregated_amount": 3787132039.67
        },
        {
            "agency_name": "Department of Veterans Affairs",
            "agency_abbreviation": "VA",
            "aggregated_amount": 2629536687.35
        },
        {
            "agency_name": "National Aeronautics and Space Administration",
            "agency_abbreviation": "NASA",
            "aggregated_amount": 1637479316.15
        },
        {
            "agency_name": "Department of Homeland Security",
            "agency_abbreviation": "DHS",
            "aggregated_amount": 1398128620.74
        },
        {
            "agency_name": "Department of Health and Human Services",
            "agency_abbreviation": "HHS",
            "aggregated_amount": 1262258799.83
        }
    ],
    "page_metadata": {
        "page": 1,
        "next": 2,
        "previous": null,
        "hasNext": true,
        "hasPrevious": false
    }
}
```

#### Example Request: "subagency"
```
POST <usapending>/api/v2/search/spending_by_category/
BODY
{
    "category": "funding_agency",
    "scope": "subagency",
    "filters": {
        "time_period": [{
            "start_date": "2017-10-01",
            "end_date": "2018-09-30"
        }]
    },
    "limit": 5,
    "page": 1
}
```

#### Example Response: "subagency"
```
{
    "category": "funding_agency",
    "scope": "subagency",
    "limit": 5,
    "results": [
        {
            "agency_name": "Department of Energy",
            "agency_abbreviation": "DOE",
            "aggregated_amount": 3786783738.29
        },
        {
            "agency_name": "Department of Veterans Affairs",
            "agency_abbreviation": "VA",
            "aggregated_amount": 2629536687.35
        },
        {
            "agency_name": "National Aeronautics and Space Administration",
            "agency_abbreviation": "NASA",
            "aggregated_amount": 1637479316.15
        },
        {
            "agency_name": "Centers for Disease Control and Prevention",
            "agency_abbreviation": "CDC",
            "aggregated_amount": 1089104979.51
        },
        {
            "agency_name": "Federal Emergency Management Agency",
            "agency_abbreviation": "FEMA",
            "aggregated_amount": 716689871.09
        }
    ],
    "page_metadata": {
        "page": 1,
        "next": 2,
        "previous": null,
        "hasNext": true,
        "hasPrevious": false
    }
}
```

### Recipient
category: `awarding_agency`
scope: [`duns`, `parent_duns`, `recipient_type` (TBD)]

#### Example Request: "duns"
```
POST <usapending>/api/v2/search/spending_by_category/
BODY
{
    "category": "recipient",
    "scope": "duns",
    "filters": {
        "time_period": [{
            "start_date": "2017-10-01",
            "end_date": "2018-09-30"
        }]
    },
    "limit": 5,
    "page": 2
}
```

#### Example Response: "duns"
```
{
    "category": "recipient",
    "scope": "duns",
    "limit": 5,
    "results": [
        {
            "legal_entity_id": 169645,
            "aggregated_amount": 2400453500,
            "recipient_name": "Arizona Health Care Cost"
        },
        {
            "legal_entity_id": 169543,
            "aggregated_amount": 1185747000,
            "recipient_name": "Connecticut"
        },
        {
            "legal_entity_id": 172296,
            "aggregated_amount": 742602000,
            "recipient_name": "Oklahoma Health Care Authority"
        },
        {
            "legal_entity_id": 169631,
            "aggregated_amount": 728145000,
            "recipient_name": "Nevada"
        },
        {
            "legal_entity_id": 170551,
            "aggregated_amount": 465507000,
            "recipient_name": "Maine"
        }
    ],
    "page_metadata": {
        "page": 2,
        "next": 3,
        "previous": 1,
        "hasNext": true,
        "hasPrevious": true
    }
}
```

#### Example Request: "parent_duns"
```
POST <usapending>/api/v2/search/spending_by_category/
BODY
{
    "category": "recipient",
    "scope": "parent_duns",
    "filters": {
        "time_period": [{
            "start_date": "2017-10-01",
            "end_date": "2018-09-30"
        }]
    },
    "limit": 5,
    "page": 2
}
```

#### Example Response: "parent_duns"
```
{
    "category": "recipient",
    "scope": "parent_duns",
    "limit": 5,
    "results": [
        {
            "aggregated_amount": 268820600.56,
            "recipient_name": "LAWRENCE LIVERMORE NATIONAL SECURITY LIMITED LIABILITY COMPANY",
            "parent_recipient_unique_id": "785627931"
        },
        {
            "aggregated_amount": 266898722.37,
            "recipient_name": "GLAXOSMITHKLINE LLC",
            "parent_recipient_unique_id": "238980408"
        },
        {
            "aggregated_amount": 232472684.8,
            "recipient_name": "BECHTEL MARINE PROPULSION CORPORATION",
            "parent_recipient_unique_id": "094878980"
        },
        {
            "aggregated_amount": 171467429.68,
            "recipient_name": "SAVANNAH RIVER NUCLEAR SOLUTIONS, LLC",
            "parent_recipient_unique_id": "798861048"
        },
        {
            "aggregated_amount": 140934433,
            "recipient_name": "UT BATTELLE LIMITED LIABILITY COMPANY",
            "parent_recipient_unique_id": "099114287"
        }
    ],
    "page_metadata": {
        "page": 2,
        "next": 3,
        "previous": 1,
        "hasNext": true,
        "hasPrevious": true
    }
}
```

### CFDA
category: `cfda_programs`

#### Example Request
```
POST <usapending>/api/v2/search/spending_by_category/
BODY
{
    "limit": 5,
    "page": 5,
    "filters": {
        "time_period": [{
            "start_date": "2017-10-01",
            "end_date": "2018-09-30"
        }]
    },
    "category": "cfda_programs"
}
```

#### Example Response
```
{
    "category": "cfda_programs",
    "limit": 5,
    "results": [
        {
            "cfda_program_number": "17.002",
            "aggregated_amount": 13150240.44,
            "program_title": "Labor Force Statistics",
            "popular_name": ""
        },
        {
            "cfda_program_number": "93.560",
            "aggregated_amount": 9000000,
            "program_title": "Family Support Payments to States Assistance Payments",
            "popular_name": null
        },
        {
            "cfda_program_number": "19.510",
            "aggregated_amount": 8816288,
            "program_title": "U.S. Refugee Admissions Program",
            "popular_name": "U.S. Refugee Admissions Program"
        },
        {
            "cfda_program_number": "19.018",
            "aggregated_amount": 7159318,
            "program_title": "Resettlement Support Centers (RSCs) for U.S. Refugee Resettlement",
            "popular_name": "PRM"
        },
        {
            "cfda_program_number": "12.401",
            "aggregated_amount": 6325490,
            "program_title": "National Guard Military Operations and Maintenance (O&M) Projects",
            "popular_name": ""
        }
    ],
    "page_metadata": {
        "page": 5,
        "next": 6,
        "previous": 4,
        "hasNext": true,
        "hasPrevious": true
    }
}
```

### Industry Codes
category: `industry_codes`
scope: [`psc`, `naics`]

#### Example Request: "psc"
```
POST <usapending>/api/v2/search/spending_by_category/
BODY
{
    "category": "industry_codes",
    "scope": "psc",
    "filters": {
        "time_period": [{
            "start_date": "2017-10-01",
            "end_date": "2018-09-30"
        }],
        "award_type_codes": ["A", "B", "C", "D"]
    },
    "limit": 5,
    "page": 1
}
```

#### Example Response: "psc"
```
{
    "category": "industry_codes",
    "scope": "psc",
    "limit": 5,
    "results": [
        {
            "psc_code": "M181",
            "aggregated_amount": 1466355584.93
        },
        {
            "psc_code": "6505",
            "aggregated_amount": 1177461817.17
        },
        {
            "psc_code": "M1JZ",
            "aggregated_amount": 883763023.2
        },
        {
            "psc_code": "AR22",
            "aggregated_amount": 527791969.82
        },
        {
            "psc_code": "S206",
            "aggregated_amount": 520770880.43
        }
    ],
    "page_metadata": {
        "page": 1,
        "next": 2,
        "previous": null,
        "hasNext": true,
        "hasPrevious": false
    }
}
```

#### Example Request: "naics"
```
POST <usapending>/api/v2/search/spending_by_category/
BODY
{
    "category": "industry_codes",
    "scope": "naics",
    "filters": {
        "time_period": [{
            "start_date": "2017-10-01",
            "end_date": "2018-09-30"
        }],
        "award_type_codes": ["A", "B", "C", "D"]
    },
    "limit": 5,
    "page": 1
}
```

#### Example Response: "naics"
```
{
    "category": "industry_codes",
    "scope": "naics",
    "limit": 5,
    "results": [
        {
            "naics_code": "561210",
            "aggregated_amount": 2349696344.73,
            "naics_description": "FACILITIES SUPPORT SERVICES"
        },
        {
            "naics_code": "541710",
            "aggregated_amount": 1029315785.97,
            "naics_description": "RESEARCH AND DEVELOPMENT IN THE PHYSICAL, ENGINEERING, AND LIFE SCIENCES"
        },
        {
            "naics_code": "541712",
            "aggregated_amount": 761652715.54,
            "naics_description": "RESEARCH AND DEVELOPMENT IN THE PHYSICAL, ENGINEERING, AND LIFE SCIENCES (EXCEPT BIOTECHNOLOGY)"
        },
        {
            "naics_code": "561612",
            "aggregated_amount": 480090803.04,
            "naics_description": "SECURITY GUARDS AND PATROL SERVICES"
        },
        {
            "naics_code": "541519",
            "aggregated_amount": 447390731.76,
            "naics_description": "OTHER COMPUTER RELATED SERVICES"
        }
    ],
    "page_metadata": {
        "page": 1,
        "next": 2,
        "previous": null,
        "hasNext": true,
        "hasPrevious": false
    }
}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

### Other Search Filters
[Link](https://github.com/fedspendingtransparency/usaspending-website/wiki/Award-Search-Visualizations)


## [Spending by Geography](#spending-by-geography)
**Route:** `/api/v2/search/spending_by_geography/`

**Method:** `POST`

This route takes award filters, and returns spending by state code, county code, or congressional district code.

### Request
scope: Scope defines what location is used for filtering the aggregated_amount.

geo_layer: Defines which geographical level should be returned in the request. Options include: "state", "county", "district"

geo_layer_filter: Defines a filter for a specific geographic area correlating to the geo_layer. It is a list of strings that are the unique identifiers for the geographic location.

- When `geo_layer` is `"state"` then  `the geo_layer_filters` should be the county `shape_code` ex: `["MN", "WA", "DC"]`. The state is the `state_code`
- When `geo_layer` is `"county"` then  the `the geo_layer_filters` should be the county `geo_id` ex: `["51041", "51117", "51179"]`. The county `shape_code` is a concatenation of the `state_FIPS_code` + the `county_code`
- When `geo_layer` is `"district"` then  the geo_layer filters should be the county geo_id ex: `["5109", "5109", "5109"]`. The county `shape_code` is a concatenation of the `state_FIPS_code` + the `congressional_code`


```JSON
{
	"scope": "place_of_performance",
        "geo_layer": "state",
        "geo_layer_filters":["MN", "WA", "DC"],
	"filters": {
	    "award_type_codes": ["A", "B", "03"],
	    "award_ids": [1, 2, 3],
	    "award_amounts": [
		      {
			"lower_bound": 1000000.00,
			"upper_bound": 25000000.00
		      },
		      {
			"upper_bound": 1000000.00
		      },
		      {
			"lower_bound": 500000000.00
		      }
    	     ]
	}
}
```


### Response (JSON) - State

```JSON
{
    "scope": "place_of_performance",
    "geo_layer": "state",
    "results": [
        {
            "shape_code": "MN",
            "display_name": "Minnesota",
            "aggregated_amount": 0
        },
        {
            "shape_code": "DC",
            "display_name": "District of Columbia",
            "aggregated_amount": 6393118.28
        },
        {
            "shape_code": "VA",
            "display_name": "Virginia",
            "aggregated_amount": 73700
        }
    ]
}

```

### Response (JSON) - County

```JSON
{
    "scope": "place_of_performance",
    "geo_layer": "county",
    "results": [
        {
            "shape_code": "51041",
            "display_name": "Chesterfield County",
            "aggregated_amount": 73700.27
        }
    ]
}

```

### Response (JSON) - Congressional District

```JSON
{
    "scope": "place_of_performance",
    "geo_layer": "district",
    "results": [
        {
            "shape_code": "5109",
            "display_name": "VA-09",
            "aggregated_amount": 47283.82
        }
    ]
}

```

### Response Fields
* `scope`: Choices are `place_of_performance` or `recipient_location` based on user's request
* `geo_layer`: Choices are `state`, `country`, or `district`  that is based on user's request 
* `shape_code`: Unique identifier used for mapping that is based on the `geo_layer`
* `display_name`: Display name for `shape code` for labels on map
* `aggregated_amount`: Sum of `federal_action_obligation` from the filtered transactions 

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```
### Other Search Filters
https://github.com/fedspendingtransparency/usaspending-website/wiki/Award-Search-Visualizations

## [Spending by Award](#spending-by-award)
**Route:** `/api/v2/search/spending_by_award/`

**Method:** `POST`

This route takes award filters and fields, and returns the fields of the filtered awards.

### Request
field: Defines what award variables are returned.

filter: Defines how the awards are filtered.  The filter object is defined here.

https://github.com/fedspendingtransparency/usaspending-api/wiki/Search-Filters-v2-Documentation

limit(**OPTIONAL**): how many results are returned

page (**OPTIONAL**):  what page of results are returned

sort (**OPTIONAL**): Optional parameter indicating what value results should be sorted by. Valid options are any of the fields in the JSON objects in the response. Defaults to the first `field` provided.

order (**OPTIONAL**): Optional parameter indicating what direction results should be sorted by. Valid options include `asc` for ascending order or `desc` for descending order. Defaults to `asc`.

```
{
  "filters": {
       "award_type_codes": ["10"],
       "agencies": [
            {
                 "type": "awarding",
                 "tier": "toptier",
                 "name": "Social Security Administration"
            },
            {
                 "type": "awarding",
                 "tier": "subtier",
                 "name": "Social Security Administration"
            },
            {
                 "type": "funding",
                 "tier": "toptier",
                 "name": "Social Security Administration"
            },
            {
                 "type": "funding",
                 "tier": "subtier",
                 "name": "Social Security Administration"
            }
       ],
       "legal_entities": [779928],
       "recipient_scope": "domestic",
       "recipient_locations": [650597],
       "recipient_type_names": ["Individual"],
       "place_of_performance_scope": "domestic",
       "place_of_performance_locations": [60323],
       "award_amounts": [
              {
                  "lower_bound": 1500000.00,
                  "upper_bound": 1600000.00
              }
       ],
       "award_ids": [1018950]
  },
  "fields": ["Award ID", "Recipient Name", "Start Date", "End Date", "Award Amount", "Awarding Agency", "Awarding Sub Agency", "Award Type", "Funding Agency", "Funding Sub Agency"],
  "sort": "Recipient Name",
  "order": "desc"
}
```
### Fields
The possible fields returned are split by contracts or assistace awards (loans, grants, etc.)

#### Possible Contract Fields w/ db mapping
```
    'Award ID': 'piid',
    'Recipient Name': 'recipient_name',
    'Start Date': 'period_of_performance_start_date',
    'End Date': 'period_of_performance_current_end_date',
    'Award Amount': 'total_obligation',
    'Contract Award Type': 'type_description',
    'Awarding Agency': 'awarding_toptier_agency_name',
    'Awarding Sub Agency': 'awarding_subtier_agency_name',
    'Funding Agency': 'funding_toptier_agency_name',
    'Funding Sub Agency': 'funding_subtier_agency_name'
 ```

#### Possible Grant Fields w/ db mapping
```
    'Award ID': 'fain',
    'Recipient Name': 'recipient_name',
    'Start Date': 'period_of_performance_start_date',
    'End Date': 'period_of_performance_current_end_date',
    'Award Amount': 'total_obligation',
    'Awarding Agency': 'awarding_toptier_agency_name',
    'Awarding Sub Agency': 'awarding_subtier_agency_name',
    'Award Type': 'type_description',
    'Funding Agency': 'funding_toptier_agency_name',
    'Funding Sub Agency': 'funding_subtier_agency_name'
```

#### Possible Loan Fields w/ db mapping
```
    'Award ID': 'fain',
    'Recipient Name': 'recipient_name',
    'Issued Date': 'action_date',
    'Loan Value': 'face_value_loan_guarantee',
    'Subsidy Cost': 'original_loan_subsidy_cost',
    'Awarding Agency': 'awarding_toptier_agency_name',
    'Awarding Sub Agency': 'awarding_subtier_agency_name',
    'Funding Agency': 'funding_toptier_agency_name',
    'Funding Sub Agency': 'funding_subtier_agency_name'
```

#### Possible Direct Payment Fields w/ db mapping
```
    'Award ID': 'fain',
    'Recipient Name': 'recipient_name',
    'Start Date': 'period_of_performance_start_date',
    'End Date': 'period_of_performance_current_end_date',
    'Award Amount': 'total_obligation',
    'Awarding Agency': 'awarding_toptier_agency_name',
    'Awarding Sub Agency': 'awarding_subtier_agency_name',
    'Award Type': 'type_description',
    'Funding Agency': 'funding_toptier_agency_name',
    'Funding Sub Agency': 'funding_subtier_agency_name'
```

#### Possible Other Award Fields w/ db mapping
```
    'Award ID': 'fain',
    'Recipient Name': 'recipient_name',
    'Start Date': 'period_of_performance_start_date',
    'End Date': 'period_of_performance_current_end_date',
    'Award Amount': 'total_obligation',
    'Awarding Agency': 'awarding_toptier_agency_name',
    'Awarding Sub Agency': 'awarding_subtier_agency_name',
    'Award Type': 'type_description',
    'Funding Agency': 'funding_toptier_agency_name',
    'Funding Sub Agency': 'funding_subtier_agency_name'
```

### Response (JSON)

```
{
    "limit": 10,
    "results": [
        {
            "internal_id": 1018950,
            "Award ID": null,
            "Recipient Name": "MULTIPLE RECIPIENTS",
            "Start Date": null,
            "End Date": null,
            "Award Amount": 1573663,
            "Awarding Agency": "Social Security Administration",
            "Awarding Sub Agency": "Social Security Administration",
            "Award Type": "10",
            "Funding Agency": "Social Security Administration",
            "Funding Sub Agency": "Social Security Administration"
        }
    ],
    "page_metadata": {
        "page": 1,
        "count": 1,
        "next": null,
        "previous": null,
        "hasNext": false,
        "hasPrevious": false
    }
}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

### Other Search Filters
https://github.com/fedspendingtransparency/usaspending-website/wiki/Award-Search-Visualizations

## [Spending by Award Count](#spending-by-award-count)
**Route:** `/api/v2/search/spending_by_award_count/`

**Method:** `POST`

This route takes award filters, and returns the number of awards in each award type (Contracts, Loans, Gran.

### Request

filter: Defines how the awards are filtered.  The filter object is defined here.

https://github.com/fedspendingtransparency/usaspending-api/wiki/Search-Filters-v2-Documentation


```
{
  "filters": {
       "award_type_codes": ["10"],
       "agencies": [
            {
                 "type": "awarding",
                 "tier": "toptier",
                 "name": "Social Security Administration"
            },
            {
                 "type": "awarding",
                 "tier": "subtier",
                 "name": "Social Security Administration"
            },
            {
                 "type": "funding",
                 "tier": "toptier",
                 "name": "Social Security Administration"
            },
            {
                 "type": "funding",
                 "tier": "subtier",
                 "name": "Social Security Administration"
            }
       ],
       "legal_entities": [779928],
       "recipient_scope": "domestic",
       "recipient_locations": [650597],
       "recipient_type_names": ["Individual"],
       "place_of_performance_scope": "domestic",
       "place_of_performance_locations": [60323],
       "award_amounts": [
              {
                  "lower_bound": 1500000.00,
                  "upper_bound": 1600000.00
              }
       ],
       "award_ids": [1018950]
  }
}
```


### Response (JSON)

```
{
    "results": {
        "grants": 0,
        "loans": 0,
        "contracts": 0,
        "direct_payments": 1,
        "other": 0
    }
}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

### Other Search Filters
https://github.com/fedspendingtransparency/usaspending-website/wiki/Award-Search-Visualizations

## [Spending Explorer](#spending-explorer)

**Route:** `/api/v2/spending/`

**Method:** `POST`

This route sends a request to the backend to retrieve spending data information through various types and filters.

### Request

```
{
    "type": "agency",
    "filters": {
        "fy": "2017",
        "quarter": "2"
    }
}
```
**Query Parameters Description**

**type** - `required` - a string that contains the type of spending to explore on.
  `explorer types` - *budget_function*, *budget_subfunction*, *federal_account*, *program_activity*, *object_class*, *recipients*, *awards*, *agency*

**filters** - `optional` - integer or string index values to filter explorers on.
  `filter options` - *budget_function*, *budget_subfunction*, *federal_account*, *program_activity*, *object_class*, *recipient*, *award*, *agency*, *fy*, *quarter*

#### Note:
- If fy is not provided in the filters, no results are returned
- If quarter is not provided in the filters but fy is, the last completed quarter of that fy is returned.

### Response (JSON)

**HTTP Status Code**: 200

```
{
    "total": 3710586195160.03,
    "end_date": "2017-06-30",
    "results": [
        {
            "amount": 1208140717396.79,
            "id": 777,
            "type": "agency",
            "name": "Department of Health and Human Services",
            "code": "075",
            "total": 1208140717396.79
        },
        {
            "amount": 814453033538.42,
            "id": 462,
            "type": "agency",
            "name": "Department of the Treasury",
            "code": "020",
            "total": 814453033538.42
        },
        {
            "amount": 793681110475.13,
            "id": 552,
            "type": "agency",
            "name": "Social Security Administration",
            "code": "028",
            "total": 793681110475.13
        },
        {
            "amount": 144830556846.39,
            "id": 533,
            "type": "agency",
            "name": "Office of Personnel Management",
            "code": "024",
            "total": 144830556846.39
        },
        {
            "amount": 141781627513.91,
            "id": 577,
            "type": "agency",
            "name": "Department of Veterans Affairs",
            "code": "036",
            "total": 141781627513.91
        },
        ...
    ]
}
```

### Errors

Possible HTTP Status Codes:

- 400 : Missing parameters, invalid fy or combination of fy and quarter

- 500 : All other errors

**Sample Errors**
```
{
    "details": "Incorrect fiscal year format, should be four digit year: YYYY"
}
```
```
{
    "details": "Requested fiscal year and quarter must have been completed 45 days or more prior to the current date."
}
```


## [Transaction Spending Summary](#transaction-spending-summary)
**Route:** `/api/v2/search/transaction_spending_summary/`

**Method:** `POST`

This route takes award filters, and returns the number of transactions and summation of federal action obligations.

MVP is to only surface prime awards. Later on sub-awards will be added

### Request

filter: Defines how the awards are filtered.  The filter object is defined here.

https://github.com/fedspendingtransparency/usaspending-api/wiki/Search-Filters-v2-Documentation

#### Example

```
{
    "filters": {
        "keyword": "booz allen",
        "agencies": [
            {
                 "type": "awarding",
                 "tier": "toptier",
                 "name": "Social Security Administration"
            },
            {
                 "type": "awarding",
                 "tier": "subtier",
                 "name": "Social Security Administration"
            },
            {
                 "type": "funding",
                 "tier": "toptier",
                 "name": "Social Security Administration"
            },
            {
                 "type": "funding",
                 "tier": "subtier",
                 "name": "Social Security Administration"
            }
       ],
       "award_amounts": [
              {
                  "lower_bound": 1500000.00,
                  "upper_bound": 1600000.00
              }
       ]
    }
}
```


### Response (JSON)

```
{
    "results": {
        {
            "prime_awards_count": 111111,
            "prime_awards_obligation_amount": 222222.22
        }
    }
}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
```

### Other Search Filters
https://github.com/fedspendingtransparency/usaspending-website/wiki/Award-Search-Visualizations



## [Spending by Transaction](#spending-by-transaction)
**Route:** `/api/v2/search/spending_by_transaction/`

**Method:** `POST`

This route takes keyword search fields, and returns the fields of the searched term.

### Request
field: Defines what award variables are returned.

filter: Defines how the transactions are filtered.  Search term and pannel-name are required. Transaction type is one of pane they are looking at. Can be one of the following- ["Contracts", "Grants", "Direct Payments", "Loans", "Other"]

https://github.com/fedspendingtransparency/usaspending-api/wiki/Search-Filters-v2-Documentation

limit(**OPTIONAL**): how many results are returned

page (**OPTIONAL**):  what page of results are returned

sort (**OPTIONAL**): Optional parameter indicating what value results should be sorted by. Valid options are any of the fields in the JSON objects in the response. Defaults to the first `field` provided.

order (**OPTIONAL**): Optional parameter indicating what direction results should be sorted by. Valid options include `asc` for ascending order or `desc` for descending order. Defaults to `asc`.

```
{
  "filters": {
       "keyword": "Booz Allen",
       "award_type_codes" : ["10"],
       },
  "fields": ["Award ID", "Recipient Name", "Action Date", "Transaction Amount", "Awarding Agency", "Awarding Sub Agency", "Award Type", "Funding Agency", "Funding Sub Agency", "Mod"],
  "sort": "Recipient Name",
  "order": "desc",
  "page": 1,
  "limit": 30,
}
```

### Response (JSON)

```
{
    "limit": 10,
    "results": [
        {
            "internal_id": "9359566,
            "Award ID": "9359566"",
            "Recipient Name": "MULTIPLE RECIPIENTS",
            "Action Date": "2018-12-23",
            "Transaction Amount": "481.00",
            "Awarding Agency": "Social Security Administration",
            "Awarding Sub Agency": "Social Security Administration",
            "Funding Agency": "Social Security Administration",
            "Funding Sub Agency": "Social Security Administration",
            "Mod": "0",
        }
    ],
    "page_metadata": {
        "page": 1,
        "hasNext": true,
    }
}
```

### Fields
The possible fields returned are split by contracts or assistace awards (loans, grants, etc.)

#### Possible Contract Fields w/ es mapping
```
    'Award ID': 'piid',
    'Recipient Name': 'recipient_name',
    'Action Date' : action_date,
    'Transaction Amount': 'transaction_amount',
    'Contract Award Type': 'type_description',
    'Awarding Agency': 'awarding_toptier_agency_name',
    'Awarding Sub Agency': 'awarding_subtier_agency_name',
    'Funding Agency': 'funding_toptier_agency_name',
    'Funding Sub Agency': 'funding_subtier_agency_name'

 ```
### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

## [Spending by Transaction Count](#transaction-count)
**Route:** `/api/v2/search/spending_by_transaction_count/`

**Method:** `POST`

This route takes keyword search fields, and returns the fields of the searched term.

### Request
field: Defines what award variables are returned.

keyword: search-phrase user submitted to search on

```
{
    "filters": {
        "keyword": "Education",
        "award_type": "prime", // out of scope
        "description_only": true // out of scope
    }
}
```

### Response (JSON)

```
{
    "results": {
        "grants": 0,
        "loans": 0,
        "contracts": 0,
        "direct_payments": 1,
        "other": 0
    }
}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

## [Transaction Sum](#transaction-sum)
**Route:** `/api/v2/search/transaction_sum/`

**Method:** `POST`

This route takes keyword search fields, and returns the fields of the searched term.

### Request
field: Defines what award variables are returned.

keyword: search-phrase user submitted to search on

```
{
    "filters": {
        "keyword": "DOD"
    }
}
```

### Response (JSON)

```
{
    "results": {
        "transaction_sum": {
            "value": 2123391.470062971
        }
    }
}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters or limit is not a valid, positive integer
* 500 : All other errors

```
{
  "detail": "Sample error message"
}
