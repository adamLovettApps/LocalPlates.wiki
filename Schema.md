# Tables

## users
| Column Name | Data Type | Contraints|
|-------------|-----------|------------|
| id          | integer   |PK, not null|
|username     | string    | unique, not null |
|hashedPassword|string, binary|not null|
|email|string|unique, not null|
|profilePhoto| string| |
|accountType| boolean | |


## restaurants
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|name|string|not null|
|address| string| not null|
|city| string| not null|
|state|string|not null|
|zip|integer| not null|
|phoneNumber|integer| not null|
|owner|integer|FK (users.id), not null|
|hours|string|not null|


##