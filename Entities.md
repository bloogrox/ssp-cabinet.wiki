### DSP

| field | type | not null |
|---|---|:---:|
| id | Int | * |
| name  | String | * |
| bid url  | String  | * |
| win url  | String  |   |
| active  | Boolean  |   |

##### Example

| id  | name  | bid url  | win url   | active  |
|---|---|---|---|---|
| 1  | adnow  | http://domain.com/bid  |   | true |


### Campaign

| field | type | not null |
|---|---|:---:|
| id | Int | * |
| name  | String | * |
| dsp_id | Int  | * |
| limit_total | Int  |   |
| limit_daily | Int  |   |


##### Example

| id  | name  | dsp_id  | limit_total | limit_daily  |
|---|---|---|---|---|
| 1  | кампания 2017-06-20  | 1 | 10000  | 1000 |

### Campaign Targeting

| field | type | not null |
|---|---|:---:|
| id | Int | * |
| campaign_id  | Int | * |
| field_id | Int | * |
| operator_id | Int | * |
| value | String | * |

##### Example

| id  | campaign_id  | field_id  | operator_id | value |
|---|---|---|---|---|
| 1 | 1 | 1 | = | RUS |


### Targeting Operator

| field | type | not null |
|---|---|:---:|
| id | Int | * |
| operator | String | * |


##### Example

| id | name |
|---|---|
| id | = |
| id | != |
| id | > |
| id | >= |
| id | < |
| id | <= |

### Targeting Field

| field | type | not null |
|---|---|:---:|
| id | Int | * |
| name | String | * |

##### Example

| id | name
|---|---|
| id | country |
| id | offer |
| id | device |
| id | os |
| ... | ... |