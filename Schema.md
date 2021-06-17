## 'users'
| Column Name | Data Type | Contraints|
|-------------|-----------|------------|
| id          | integer   |PK, not null|
|username     | string    | unique, not null |
|hashedPassword|string, binary|not null|
|email|string|unique, not null|
|profilePhoto| string| |
|accountType| boolean | |


## "restaurants'
| Column Name | Data Type | Constraints|
|-----|----|------|