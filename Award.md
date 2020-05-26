The data from source systems are [transactions](Transaction), not awards.
It is possible to use transactions to create the award object by adhereing to nuanced logic when combining transactions (which transactions to combine, what values to use from different records, etc.) and how they are combined.

[Glossary Definition](https://www.usaspending.gov/#/?glossary=award)

## Types of Awards
USAspending identifies two broad categories of awards:
*  Contracts (aka Procurement), which come from [FPDS](FPDS) 
*  Assistance, which comes from [FABS](FABS)

## Award Identifiers
There are specific transaction fields used to determine award uniqueness and they are different between FPDS and FABS. It was decided to combine the fields into a string which can be used as a deterministic unique field.
The field is called `unique_award_key` in Broker and `generated_unique_award_id` is USAspending. A future technical improvement will have USAspending rename the field to match Broker.

When combining the fields, order is very important. To ensure that no collisions occur between awards from different systems, a prefix was included. The prefixes are partially used to help differentiate the different award types within procurement and assistance types.
Each system has two specific formats. Each format is determined by a single field.
If a value is not present in one of the fields used for the ID, "-NONE-" is subsituted in place to maintan structure as they are valid records.
Originally the award key format was different. Due to shortcomings work was performed to develop a new format which could be used by both systems. The work and information below was captured in [DEV-2216](https://federal-spending-transparency.atlassian.net/browse/DEV-2216)

### Procurement Award ID Formats (FPDS)
Fields:
* `piid`
* `agency_id`
* `parent_award_id` (conditional: Awards-only, not IDV. `atom_type` == 'award')
* `referenced_idv_agency_iden` (conditional: Awards-only, not IDV. `atom_type` == 'award')

Formats:

    upper('CONT_AWD' + '_' + Coalesce(<piid>,'-NONE-') + '_' +  Coalesce(<agency_id>,'-NONE-') + '_' + Coalesce(<parent_award_id>,'-NONE-') + '_' +  Coalesce(<referenced_idv_agency_iden>,'-NONE-'))
    upper('CONT_IDV' + '_' + Coalesce(<piid>,'-NONE-') + '_' +  Coalesce(<agency_id>,'-NONE-'))

Examples:
* `CONT_AWD_SPO50017F0039_1900_SGE50014D0009_1900`
* `CONT_IDV_12010919D0003_12C2`
* `CONT_AWD_SPO50017F0039_1200_SGE50014D0009_-NONE-`
* `CONT_IDV_39493_-NONE-`

### Assistance Award ID Formats (FABS)
Fields:
* `fain` (conditional: non-aggregated. `record_type` != 1)
* `uri` (conditional: aggregated. `record_type` == 1)
* `awarding_sub_tier_agency_c`

Formats:

    upper('ASST_AGG' + '_' +  Coalesce(<uri>,'-NONE-') + '_' +  Coalesce(<awarding_sub_tier_agency_c>,'-NONE-'))
    upper('ASST_NON' + '_' +  Coalesce(<fain>,'-NONE-') + '_' +  Coalesce(<awarding_sub_tier_agency_c>,'-NONE-'))

Examples:
* `ASST_AGG_1020FA_-NONE-`
* `ASST_NON_1805CA5MAP_-NONE-`
* `ASST_AGG_15CA35050692501_1251`
* `ASST_NON_1805CA5MAP_7530`


## Award Fields in USAspending
USAspending persists and updates award records as transactions enter the system. Many of the data associated with an award are simply pulled from the latest transaction under the award. This is true for both procurement and assistance.
A number of fields are derived. Below is a table describing the values stored in `awards` which makeup the derived fields stored. For completeness all table rows are included below even if there is no domain importance and fields which have no known purpose.

| Field Name | Description | Type | Source |
| ---------- | ----------- | ---- | ------ |
| id | Primary Key | Postgres field | Postgres |
| generated_unique_award_id | A string which contains the unique fields of the award | Broker-derived | Broker |
| is_fpds | True if IDV or Procurement Award | Info | USAspending ETL |
| transaction_unique_id | Unique string of the transaction unique fields | Broker-derived | Broker |
| data_source | "USA" or "DBR" | Info | USAspending ETL |
| type | The latest transaction's award type | Source | Broker |
| type_description | The latest transaction's award type description | Source | Broker |
| piid | The first transaction's piid (procurement) | Source | Broker |
| parent_award_piid | The first transaction's parent piid (procurement) | Source | Broker |
| fain | The first transaction's fain (assistance) | Source | Broker |
| uri | The first transaction's fain (assistance) | Source | Broker |
| total_obligation | Sum of `federal_action_obligation` from all underlying transactions | Derived | USAspending |
| base_and_all_options_value | Sum of `base_and_all_options_value` from all underlying procurement transactions | Derived | USAspending |
| total_subsidy_cost | Sum of `original_loan_subsidy_cost` from all underlying assistance transactions | Derived | USAspending |
| date_signed | Earliest transaction's `action_date` | Source | USAspending ETL |
| description | Earliest transaction's `description` | Source | USAspending ETL |
| period_of_performance_start_date | Earliest transaction's `period_of_performance_start_date` | Derived | USAspending ETL |
| period_of_performance_current_end_date | Latest transaction's `period_of_performance_current_end_date` | Derived | USAspending ETL |
| last_modified_date | Latest transaction's `last_modified_date` | Source | USAspending ETL |
| certified_date | Latest transaction's `action_date` | Source | USAspending ETL |
| create_date | Datetime field when the record was created in the awards table | Info | Django ORM |
| update_date | Datetime field when the record last modified in the awards table | Info | Django ORM |
| total_subaward_amount | Sum of `amount` of all [Sub-Awards](Sub-Award) listing this award as its Prime | Derived | USAspending ETL |
| subaward_count | Count of all [Sub-Awards](Sub-Award) listing this award as its Prime | Derived | USAspending ETL |
| awarding_agency_id | FK to the [agency](Agency) table, copied from latest transaction | Postgres field | USAspending ETL |
| funding_agency_id | FK to the [agency](Agency) table, copied from latest transaction | Postgres field | USAspending ETL |
| earliest_transaction_id | FK to the `transaction_normalized` table, copied from earliest transaction | Postgres field | USAspending ETL |
| latest_transaction_id | FK to the `transaction_normalized` table, copied from latest transaction | Postgres field | USAspending ETL |
| place_of_performance_id | FK to the `references_location` table, copied from latest transaction | Postgres field | USAspending ETL |
| recipient_id | FK to the `legal_entity` table, copied from latest transaction | Postgres field | USAspending ETL |
| category | A group containing several different award types | Derived | USAspending ETL |
| fiscal_year | The FY of the latest transaction's `action_date`| Derived | Legacy, not updating in current ETL! |
| total_loan_value | Sum of `face_value_loan_guarantee` from all underlying transactions | Derived | USAspending |
| total_funding_amount | Sum of `total_funding_amount` from all underlying assistance transactions | Derived | USAspending |
| non_federal_funding_amount | Sum of `non_federal_funding_amount` from all underlying assistance transactions | Derived | USAspending |
| base_exercised_options_val | Sum of `base_exercised_options_val` from all underlying transactions | Derived | USAspending |
| fpds_agency_id | Latest transactions' `agency_id` (Procurement) | Source | Broker |
| fpds_parent_agency_id | Latest transactions' `referenced_idv_agency_iden` (Procurement) | Source | Broker |
| officer_1_amount | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |
| officer_1_name | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |
| officer_2_amount | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |
| officer_2_name | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |
| officer_3_amount | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |
| officer_3_name | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |
| officer_4_amount | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |
| officer_4_name | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |
| officer_5_amount | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |
| officer_5_name | Executive Compensation data from the "most recent transaction with populated EC values" | Derived | USAspending |