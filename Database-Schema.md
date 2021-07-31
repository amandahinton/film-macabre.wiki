# Schema of the PostgresQL database, which consists of 7 tables storing information on users, movies, and the interactions between them.

## Tables in Database

### Users
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
| username  | varchar(50)  | not null, unique |   
| firstName  | varchar(50)   | not null   | 
| lastName | varchar(50)  |  not null  | 
| email  | varchar(100)  |  not null, unique  |   
| age  | integer  |  not null |   
| password  | varchar | not null   |   
| bio  | text |    |   
* index on email


### Movies
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
|  title | varchar(100)  | not null |
|  year | integer  | not null |
|  description | text  |  not null |
|  director | varchar(100)  | not null |
|  cover | varchar | not null |


### Shelves
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
|  name | varchar |  not null |
|  userId |  integer |  not null |
* foreignKey userId references Users.id


### Reviews
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
| body | text  |   |
| rating | integer  | not null |
| userId | integer |  not null |
| movieId | integer |  not null |
* foreignKey userId references Users.id
* foreignKey movieId references Movies.id

### Tags
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
|  name | varchar(50)  | not null |

### Movies_tags
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
| movieId | integer |  not null |
| tagId | integer |  not null |
* foreignKey movieId references Movies.id
* foreignKey tagId references Tags.id


### Movies_shelves
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
| shelfId | integer |  not null |
| movieId | integer |  not null |
* foreignKey shelfId references Shelves.id
* foreignKey movieId references Movies.id


## Schema Diagram
![](https://github.com/amandahinton/film-macabre/blob/main/design/database_schema.png)