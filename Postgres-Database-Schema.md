
## users
| column name     | data type | details |
| -----------     | ----------|---------| 
| email           | string| not null, indexed, unique |
| fname | string |not null |
| lname| string | not null |
| password_digest| string | not null |
| session_token| string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |


## accounts
| column name     | data type | details |
| -----------     | ----------|---------| 
| debit           | boolean | not null |
| category | string |not null |
| label | string | not null |
| balance | float | not null |
| user_id | integer | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |




## transactions
| column name     | data type | details |
| -----------     | ----------|---------| 
| account_id           | string| not null, indexed, unique |
| amount | string |not null |
| description | string | not null |
| category | string | not null |
| tags | string | not null, indexed, unique |
| date | string | not null, indexed, unique |
| created_at | datetime | not null |
| updated_at | datetime | not null |




## goals
| column name     | data type | details |
| -----------     | ----------|---------| 
| account_id      | integer| not null, indexed, unique |
| category | string |not null |
| title | string | not null |
| notes | string | |
| amount | integer | not null |
| target_date | datetime | |
| created_at | datetime | not null |
| updated_at | datetime | not null |














## bills
| column name     | data type | details |
| -----------     | ----------|---------| 
| name          | string| not null, indexed, unique |
| details | string |not null |
| amount | float | not null |
| recurring | boolean | not null |
| due_date | string | not null |
| paid | boolean | not null |
| user_id | integer | not null, indexed |
| created_at | datetime | not null |
| updated_at | datetime | not null |

