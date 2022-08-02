![Untitled (1)](https://user-images.githubusercontent.com/100966144/182422956-48b70178-a4d7-4ace-b94c-baf2ad44d066.png)

## Users
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| username       | varchar   | not null, unique      | 
| email          | varchar   | not null, unique      |  
| full_name      | varchar   | not null              |
| date_of_birth  | integer   | not null              | 
| city           | varchar   | not null              | 
| state          | varchar   | not null              |  
| profile_pic    | varchar   | not null              | 
| hashedPassword | varchar   | not null              | 
| createdAt      | timestamp | not null              | 
| updatedAt      | timestamp | not null              | 

## Posts
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| userId         | integer   | not null, Foreign key | 
| caption        | varchar   | not null              |  
| title          | varchar   | not null              |
| post_pic       | varchar   |                       | 
| likes          | varchar   |                       |  
| createdAt      | timestamp | not null              | 
| updatedAt      | timestamp | not null              | 

## Matches
| column name    | data type | details               | 
|----------------|-----------|-----------------------| 
| id             | integer   | not null, primary key | 
| firstUserId    | integer   | not null, Foreign key | 
| secondUserId   | integer   | Foreign key           |  
| matched        | boolean   |                       | 
| createdAt      | timestamp | not null              | 
| updatedAt      | timestamp | not null              | 
