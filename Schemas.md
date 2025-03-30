# Schema for various entities

> NOTE: The Schema is a work in progress with the intention incremental improvements.

## The Users Table Entity

| Column Name   | Data Type                             | Constraints                         |
|---------------|---------------------------------------|-------------------------------------|
| UserID        | INT                                   | Primary Key, Auto Increment         |
| Username      | VARCHAR                               | Unique                              |
| Email         | VARCHAR                               | Unique                              |
| PasswordHash  | VARCHAR                               |                                     |
| Role          | ENUM ('Admin', 'Moderator', 'User')   |                                     |
| CreatedAt     | DATETIME                              |                                     |
| LastLogin     | DATETIME                              |                                     |


## The Posts Table Entity

| Column Name    | Data Type                                 | Constraints                                    |
|----------------|-------------------------------------------|------------------------------------------------|
| PostID         | INT                                       | Primary Key, Auto Increment                    |
| UserID         | INT                                       | Foreign Key to Users                           |
| Title          | VARCHAR                                   | NOT NULL                                       |
| Content        | TEXT                                      | NOT NULL                                       |
| Status         | ENUM ('Draft', 'Published', 'Archived')   |                                                |
| CreatedAt      | DATETIME                                  |                                                |
| UpdatedAt      | DATETIME                                  |                                                |
| CategoryID     | INT                                       | Foreign Key to Categories                      |
| ParentPostID   | INT                                       | Nullable (for threaded discussions)            |



## The Categories Table Entity

| Column Name   | Data Type     | Constraints                        |
|---------------|---------------|------------------------------------|
| CategoryID    | INT           | Primary Key, Auto Increment        |
| Name          | VARCHAR       | Unique                             |
| Description   | TEXT          |                                    |
| CreatedAt     | DATETIME      |                                    |


