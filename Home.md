# Agency Page Endpoints

## Background
To address issues that surfaced while building a website with API 1.0, we're rethinking the USAspending API endpoint design, using the in-progress agency page mockup as a starting point: https://projects.invisionapp.com/d/main#/console/8586929/226268057/preview

After much feedback, discussion, and thrashing, I realized that thinking of endpoints strictly in terms of the spending hierarchy (_i.e._, federal_account --> tas --> award --> txn) might be what's causing needless complexity with regard to summarized data.

Instead of starting with the hierarchy as our base resources (_e.g._, `/federal_accounts`, `/awards`), what if we start with the **money** and then use the hierarchy to express how we want to see the money.

To do this, we'd need two or three types of "money" objects: one or two for accounting data and one for award data. Below are some ideas of how that could look.

### Financial Balances Resource
A proposed `/financial_balances` endpoint would contain File A-like info. In website terms, that would be the money in/out items we see in the sankey.

Supporting endpoints could branch from this to break these balances down as needed (_e.g._, `financial_balances/agencies/{pk}` for the agency page, `financial_balances/federal_accounts/{pk}` for the federal account page).

All data returned would by default be listed by fiscal year. We could also choose to be more explicit
and call this `/financial_balances/fy` instead of `/financial_balances`, since we'd eventually need a `/financial_balances/qtr`.

Sample fields (needs a pass from UX/content, obvs)
* outlays
* obligated amount
* total budget authority
* balance brought forward
* other budgetary resources
* new appropriations
* unobligated balance
* etc.

**Optional!** we could nest these fields into the money in/out structure Kaitlin proposed a long time ago when we started the account page buildout

### Financial Spending Resource
A proposed `/financial_spending` endpoint would return spending-related data from agency financial systems (_i.e._, items you'd see in Files B, C)
Same idea as `/financial_balances` above, but would only return fields specific to the act of spending money.

All data returned would by default be listed by fiscal year. We could also choose to be more explicit
and call this `/financial_spending/fy` instead of `/financial_spending`, since we'd eventually need a `/financial_balances/qtr`.

Sample fields:
* obligated amount
* outlays
* ussgl stuff
* etc.

**Note:** When `financial_spending` fields have `financial_balances` counterparts, make sure the names are consistent.  

**Or!** Would it be easier/friendlier to have one uber financial data object that contains both balances and spending fields,
knowing that the balance-specific items like _new appropriations_ would be empty when we start doing object class/program activity breakdowns?

**Or!** Instead of File A and File B/C-like money endpoints, we could do something like `/money_in` and `/money_out`. Now I'm getting in over my head re: the accounting data (and this construct would also violate the Kevin principle of one API call per viz, because you'd need two calls for the sankey).

### Award Spending Resource
A proposed `/award_spending` endpoint would contain fields that relate to award-based spending, thus would
be much less verbose than its financial system-based counterparts.

Supporting endpoints could branch from this to break down award spending as needed (_e.g._, `award_spending/agencies/{pk}` for the agency page).

I propose following the pattern of `/financial_balances`
and `/financial_spending` and returning data summarized by fiscal year (explicitly, if we'd like: `/award_spending/fy`).
The difference here is that we'll eventually need to add other ways for grabbing time spans from this resource, to support
the search page functionality.

Sample fields:
* obligations
* loan subsidy
* a new field that reflects the sum of obligations & loan subsidy?


## Agency Endpoints
With the above "money" resources in mind, the agency page endpoints could look something like this. Note we've eliminated the `/total` construct.

| Endpoint | Purpose | Notes |
| -------- | ---------- | ----- |
| `/agencies` | list agencies |  |
| `/agencies/{pk}` | retrieve details about a specific agency | |
| `/financial_balances` | list financial balance data summarized by FY | all endpoints that branch from this (see below) will also return summarized info by FY) |
| `/financial_balances/agencies` | list financial balance data by agency | |
| `/financial_balances/agencies/{pk}` | retrieve financial balance data for a specific agency | filter by FY to get info for the mockup's sankey |
| `/financial_spending` | list financial spending data summarized by FY | all endpoints that branch from this (see below) will also return summarized info by FY) |
| `/financial_spending/object_class/` | list financial spending data by object class | filter by agency (or subagency/office as needed) and FY to get data for the mockup's object_class heatmap |
| `/award_spending` | list award spending data (_e.g._. obligations, loan subsidy, a new field that reflect them both) summarized by FY | all endpoints that branch from this (see below) will also return summarized info by FY |
| `/award_spending/agencies` | list award spending data by agency | |
| `/award_spending/agencies/{pk}` | retrieve award spending data for a specific agency | |
| `/award_spending/award_type` | list award spending data by award type | filter by agency and FY to create the mockup's award types heatmap |
| `/award_spending/recipient` | list award spending data by recipient | filter by agency and FY to create the mockup's recipients bar chart |
| `/award_spending/subrecipient`?? | list award spending data by subrecipient | filter by agency and FY to create the mockup's subrecipient's bar chart |
| `/award_spending/geography/state` | list award spending data by state | filter by agency and FY to create mockup's state map |
| `/award_spending/cfda` | list award spending data by cfda program | filter by agency and FY to create mockup's cfda chart |
| `/award_spending/naics` | list award financial data by naics | filter by agency and FY to create mockup's naics chart |
| `/awards/` | list awards (existing endpoint) | filter by agency and FY to populate the pages award list table |


## Next?

### Scope: Agency Page
If we like the overall idea of using "money" as an API base resource, there's a few things left to do before starting agecy page work:

1. Get UX/content help to finalize endpoint and field names
2. Apply these nice new names to our detailed records as applicable. For example, the obligated amount field in the existing `/awards/` and `/transactions`/ endpoints should match the name we use for the money objects.
3. Get UX/content help to create human-friendly descriptions of the "money" resources for our API docs
4. Decide if we want to be explicit re: FY in the endpoint names
5. Determine the implementation details of differing db column names and API field names
6. Probably lots more implementation details

### Scope: The Glorious Future
Issues we can likely punt while focusing on the agency page but that will eventually need solving:

1. Decide how to abstract the underlying db structure with regard to the existing `__` fk notation
2. Figure out how we'd break down the financial spending by a combination of object class and program activity (_e.g._, `/financial_spending/object_class/program_activity/etc`?)
2. Unsnarl how we'd handle the complex interplay of financial and award filters

