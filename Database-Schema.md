# Schema of the PostgresQL database, which consists of 7 tables storing information on users, movies, and the interactions between them.

## Tables in Database

### Users
|  column name | data type  | details   | 
|---|---|---|
| id | integer  | not null, primary key  | 
| username  | varchar  | not null |   
| firstName  | varchar   | not null   | 
| lastName | varchar  |  not null  | 
| email  | varchar  |  not null, unique  |   
| age  | integer  |  not null |   
| password  | varchar  | not null   |   
* index on email


### Movies
|  column name | data type  | details   | 
|---|---|---|
|   |   |   |

### Shelves
|  column name | data type  | details   | 
|---|---|---|
|   |   |   |

### Reviews
|  column name | data type  | details   | 
|---|---|---|
|   |   |   |

### Tags
|  column name | data type  | details   | 
|---|---|---|
|   |   |   |

### Movies_tags
|  column name | data type  | details   | 
|---|---|---|
|   |   |   |

### Movies_shelves
|  column name | data type  | details   | 
|---|---|---|
|   |   |   |


## Schema Diagram
![](https://github.com/amandahinton/film-macabre/blob/main/design/database_schema.png)