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


## photos
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|photo|string|not null|
|restaurantId|integer|FK (restaurant.id), not null|


## menus
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|name|string|not null|
|restaurantId|integer|FK (restaurant.id)|


## menu_items
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|menuId|integer|FK (menu.id), not null|
|name|string|not null|
|description|text|not null|
|price|float|not null|


## reviews
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|restaurantId|integer|FK (restaurant.id), not null|
|userId| integer| FK (user.id), not null|
|body| text| |
|stars|integer|not null|
|title| string| not null|
|image| string| |


## favorites
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|restaurantId| integer| FK (restaurant.id), not null|
|userId| integer|FK (user.id), not null|


## bookings
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|restaurantId| integer| FK (restaurant.id), not null|
|userId| integer|FK (user.id), not null|
|bookedAt| timestamp| not null|


## tables
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|restaurantId| integer| FK (restaurant.id), not null|
|capacity|integer|not null|


## time_blocks
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|startTime|integer|not null|
|bookingId|integer|FK (booking.id), not null|
|dayOfTheWeek|integer|not null|
|restaurantOpen|boolean|not null|

## table_time_blocks
| Column Name | Data Type | Constraints|
|-----|----|------|
|id|integer|PK, not null|
|tableId| integer| FK (table.id), not null|
|timeblockId| integer| FK (timeblock.id), not null|


