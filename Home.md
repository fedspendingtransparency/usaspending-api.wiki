# USASpending API Documentation

| Available Endpoints |
| ------------------- |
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
| [/api/v2/federal_accounts/object_class/:federal_account_id](#federal-accounts-object-class) |
| [/api/v2/financial_balances/agencies/](#financial-balances) |
| [/api/v2/references/toptier_agencies/](#toptier-agencies) |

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

This route sends a request to the backend to retrieve award IDs matching the specified search text.

### Request example

```
{
	"search_text": "561",
	"limit": 10
}
```

### Request Parameters Description

* `search_text` - **required** - a string that contains the search term(s) on which to search for the award IDs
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

This route sends a request to the backend to retrieve award IDs matching the specified search text.

### Request example

```
{
	"search_text": "OFFICE ADMINISTRATIVE SER",
	"limit": 10
}
```

### Request Parameters Description

* `search_text` - **required** - a string that contains the search term(s) on which to search for the award IDs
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

This route sends a request to the backend to retrieve award IDs matching the specified search text.

### Request example

```
{
	"search_text": "561",
	"limit": 10
}
```

### Request Parameters Description

* `search_text` - **required** - a string that contains the search term(s) on which to search for the award IDs
* `limit` - **optional** - an integer representing the number of desired entries per budget title type. It can be an integer or a string representation of an integer. Defaults to 10.

### Response (JSON)

```
{
	"results": [
		{
			"product_or_service_code": "561110",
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

**Retrieve Award Spending Amounts for all Award Category with Respective Top Tier and Sub Tier Agencies**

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

**Retrieve Award Spending Amounts for all Recipients with Respective Top Tier and Sub Tier Agencies**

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

## [Federal Accounts Object Class](#usaspending-api-documentation)
**Route:** `/api/v2/federal_accounts/object_class/:federal_account_id`

**Method:** `GET`

This route sends a request to the backend to retrieve relevent Object Classes for the specified Federal Account

### Response (JSON)

```
{
  "results":
  [
    {
      "major_object_class_name": "Personnel compensation and benefits",
      "object_class_names": ["Full-time permanent", "Other than full-time permanent", ...]
    },
    ...
  ]
}
```

### Errors
Possible HTTP Status Codes:
* 400 : Missing parameters
* 500 : All other errors

```
{
  "message": "Sample error message"
}
```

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