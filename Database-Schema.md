![Database Schema](https://i.imgur.com/y4bnV4f.png)
## Users 
| column name | data type | details |
| ----------- | --------- | ------- | 
| id          | integer   | not null, primary key | 
| username    | string    | not null, unique | 
| email       | string    | not null, unique | 
| icon   | string    | not null | 
| hashedPassword | string | not null | 

