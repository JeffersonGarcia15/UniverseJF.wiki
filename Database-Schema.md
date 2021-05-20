![Database Schema](https://live.staticflickr.com/65535/51190674126_888c2b4b52_k.jpg)

## Users
| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
| firstName | string | not null |
| lastName | string | not null |
| age | integer | not null|
| userName | string | not null |
| email | string | unique, not null, indexed |
| avatar | string | |
| hashedPassword | string.binary | not null |
| createdAt | timestamp | not null |
| updatedAt | timestamp | not null |

## Photos
| ColumnName | DataType | Details | 
|------------|----------|---------| 
| id | integer | not null, primary key |
