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
| [/api/v2/federal_accounts/object_class/:federal_account_id](#federal-accounts-object-class) |
| [/api/v2/financial_balances/agencies/](#financial-balances) |
| [/api/v2/references/toptier_agencies/](#toptier-agencies) |

**Note:** All API endpoints will generally have the same error responses, unless otherwise documented under the endpoint in question. Please refer to [API Response Errors](#api-response-errors).

## Awarding Agency Autocomplete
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
## CFDA Autocomplete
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

## Financial Balances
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

## Funding Agency Autocomplete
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

## NAICS Autocomplete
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

## PSC Autocomplete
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
**Retrieve Parent and Recipient DUNS for the autocomplete text box**

**Route:** `/api/v2/autocomplete/recipient`

**Method:** `POST`

This route sends a request to the backend to retrieve Parent and Recipient DUNS matching the search text in order of similarity.

## Request Example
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
            [
                {
                    "legal_entity_id": 106024,
                    "recipient_name": "BOOZ ALLEN HAMILTON HOLDING CORPORATION",
                    "parent_recipient_unique_id": "964725688"
                }
            ]
        ],
        "recipient": [
            [
                {
                    "legal_entity_id": 64703,
                    "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                    "recipient_unique_id": "077368509",
                    "parent_recipient_unique_id": "964725688"
                },
                {
                    "legal_entity_id": 367781,
                    "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                    "recipient_unique_id": "004679015",
                    "parent_recipient_unique_id": null
                },
                {
                    "legal_entity_id": 91060,
                    "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                    "recipient_unique_id": "831527965",
                    "parent_recipient_unique_id": null
                },
                {
                    "legal_entity_id": 875,
                    "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                    "recipient_unique_id": "006928857",
                    "parent_recipient_unique_id": null
                },
                {
                    "legal_entity_id": 1386,
                    "recipient_name": "BOOZ ALLEN HAMILTON ENGINEERING SERVICES LLC",
                    "recipient_unique_id": "075916762",
                    "parent_recipient_unique_id": null
                },
                {
                    "legal_entity_id": 303117,
                    "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                    "recipient_unique_id": "085631448",
                    "parent_recipient_unique_id": null
                }
            ]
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
            []
        ],
        "recipient": [
            [
                {
                    "legal_entity_id": 367781,
                    "recipient_name": "BOOZ ALLEN HAMILTON INC.",
                    "recipient_unique_id": "004679015",
                    "parent_recipient_unique_id": null
                }
            ]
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
            [
                {
                    "legal_entity_id": 106024,
                    "recipient_name": "BOOZ ALLEN HAMILTON HOLDING CORPORATION",
                    "parent_recipient_unique_id": "964725688"
                }
            ]
        ],
        "recipient": [
            []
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

## Toptier Agencies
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
* `agency_name`: Agency name
* `active_fy`: most recent fiscal year data is provided for that agency 
* `active_fq`: most recent fiscal quarter data is provided for that agency 
* `outlay_amount`: Agency's outlay amount
* `obligated_amount`: Agency's obligated amount
* `budget_authority_amount`: Agency total budget authority
* `current_total_budget_authority_amount`: Govenment total budget authority for the respective fiscal year
* `percentage_of_total_budget_authority`: budget_authority_amount / currnet_total_budget_amount

## Toptier Agency Autocomplete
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

## Federal Accounts Object Class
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