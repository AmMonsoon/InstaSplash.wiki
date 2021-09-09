DB SCHEMA
![Image of database schema](https://imgur.com/a/3U4psbj)  
![InstaClone]



# Users
| column name | data type | details |
| ----------- | --------- | --------|  
| id | integer| not null, primary key |
|username| varchar| not null|
|password|varchar|not null|
|email| varchar| not null , unique|
|created_at | datetime | not null|
|updated-at | datetime | not null|


# Images
| column name | data type | details |
| ----------- | --------- | --------|  
| id | integer| not null, primary key |
| userId| int| not null |
| imageUrl | text| not null |
|caption|text| not null|
|profilePic| boolean| not null|
|created_at | datetime | not null|
|updated-at | datetime | not null|

- `user_id` *references* `Users`


# Followers
| column name | data type | details |
| ----------- | --------- | --------|  
| id | integer| not null, primary key |
|userId| integer| not null|
|follwingId|integer| not null|
|created_at | datetime | not null|
|updated-at | datetime | not null|


- `userId` *references* `Users` table

## Comments
| column name | data type | details |
| ----------- | --------- | --------|  
| id | integer| not null, primary key |
| userId | integer| not null |
|imageId|integer| not null|
|commentBody|textArea|not null|
|created_at | datetime | not null|
|updated-at | datetime | not null|

- `imageId` *references* `Images` table
- `userId` *references* `Users` table

# Likes
| column name | data type | details |
| ----------- | --------- | --------|  
| id | integer| not null, primary key |
| userId | integer| not null |
|imageId|integer| not null|
|created_at | datetime | not null|
|updated-at | datetime | not null|

- `imageId` *references* `Images` table
- `userId` *references* `Users` table

