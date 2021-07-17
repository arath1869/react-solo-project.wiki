# `DATABASE SCHEMA`
***
## Users
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| username | string |  not null, unique|
| hashedPassword | string |  not null, unique|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

***
## Posts
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| content | string |  not null|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

*`userId `references `Users` table

***
## Likes
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| liked | boolean |  not null |
| postId | integer |  not null, FK|
| userId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

* `userId `references `Users` table
* `postId`references `Posts` table

***
## Comments
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| content | string|  not null |
| userId | integer |  not null, FK|
| postId | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

* `userId `references `Users` table
* `postId`references `Posts` table

***
## Follows
| Column | Datatype | Details |
| --- | ----------- | --------|
| id | integer |  not null, PK|
| followingUserID (belongs to) | integer |  not null, FK|
| followerUserID | integer |  not null, FK|
| createdAt| datetime| not null|
| updatedAt| datetime| not null|

* `followingUserID `references `Users` table
* `followerUserID ` references `Users` table
