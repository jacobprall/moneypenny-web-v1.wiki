
## users
| column name     | data type | details |
| -----------     | ----------|---------| 
| id           | integer | not null, unique |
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
| id           | integer | not null, unique |
| debit           | boolean | not null |
| account_category | string |not null |
| institution | string | not null |
| label | string | not null |
| balance | float | not null |
| user_id | integer | not null, indexed, unique, foreign key |
| created_at | datetime | not null |
| updated_at | datetime | not null |




## transactions
| column name     | data type | details |
| -----------     | ----------|---------| 
| id           | integer | not null, unique |
| account_id           | string| not null, indexed, unique, foreign key |
| amount | string |not null |
| description | string | not null |
| transaction_category | string | not null |
| tags | string |  |
| date | string | not null  |
| created_at | datetime | not null |
| updated_at | datetime | not null |




## goals
| column name     | data type | details |
| -----------     | ----------|---------| 
| id           | integer | not null, unique |
| account_id      | integer| not null, indexed, foreign key|
| goal_category | string |not null |
| title | string | not null |
| notes | string | |
| amount | integer | not null |
| target_date | datetime | |
| created_at | datetime | not null |
| updated_at | datetime | not null |






## bills
| column name     | data type | details |
| -----------     | ----------|---------| 
| id           | integer | not null, unique |
| name          | string| not null |
| details | string |not null |
| amount | float | not null |
| recurring | boolean | not null |
| due_date | string | not null |
| paid | boolean | not null |
| user_id | integer | not null, indexed, foreign key|
| created_at | datetime | not null |
| updated_at | datetime | not null |

