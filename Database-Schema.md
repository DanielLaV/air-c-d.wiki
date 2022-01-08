## Users
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| username | string | not null, unique |
| passwordHash | binary | not null |
| location | string | not null |
| created_at | timestamp | not null |

## Pet Owners
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| ownerId | integer | not null, foreign key |
| petId | integer | not null, foreign key |

ownerId references users.id  
petId references pets.id

## Pets
|column name| data type| detail |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| name | string | not null |
| type | string | not null |
| forKids | binary | not null |