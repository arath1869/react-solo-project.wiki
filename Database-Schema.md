# `DATABASE SCHEMA`
***
## Users
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| email | string |  not null, unique|
| username | string |  not null, unique|
| hashedPassword | string |  not null, unique|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

***
## Reviews
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| rating | integer |  not null|
| comment | string |  not null|
| userId | integer |  not null, FK|
| drinkId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table

*`drinkId `references `Drinks` table

***
## Drinks
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| title | string |  not null |
| imageURL | string |  not null |
| reviewId | integer |  not null, FK|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

* `userId `references `Users` table
* `reviewId`references `Reviews` table