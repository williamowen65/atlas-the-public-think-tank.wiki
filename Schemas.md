# 🗃️ Schema Overview

> ⚠️ **Note:** This schema is a work in progress and will evolve with incremental improvements.  
> ✅ This schema satisfies the "definition of done" for this student project phase.

---

## 👤 Users Table

| Column Name   | Data Type                             | Constraints                         |
|---------------|---------------------------------------|-------------------------------------|
| `UserID`      | `INT`                                 | Primary Key, Auto Increment         |
| `Username`    | `VARCHAR`                             | Unique                              |
| `Email`       | `VARCHAR`                             | Unique                              |
| `PasswordHash`| `VARCHAR`                             |                                     |
| `Role`        | `ENUM('Admin', 'Moderator', 'User')`  |                                     |
| `CreatedAt`   | `DATETIME`                            |                                     |
| `LastLogin`   | `DATETIME`                            |                                     |

---

## 📝 Posts Table

| Column Name    | Data Type                                 | Constraints                                    |
|----------------|-------------------------------------------|------------------------------------------------|
| `PostID`       | `INT`                                     | Primary Key, Auto Increment                    |
| `UserID`       | `INT`                                     | Foreign Key → Users                            |
| `Title`        | `VARCHAR`                                 | NOT NULL                                       |
| `Content`      | `TEXT`                                    | NOT NULL                                       |
| `Status`       | `ENUM('Draft', 'Published', 'Archived')` |                                                |
| `CreatedAt`    | `DATETIME`                                |                                                |
| `UpdatedAt`    | `DATETIME`                                |                                                |
| `CategoryID`   | `INT`                                     | Foreign Key → Categories                       |
| `ParentPostID` | `INT`                                     | Nullable (for threaded discussions)            |

---

## 🗂️ Categories Table

| Column Name   | Data Type     | Constraints                         |
|---------------|---------------|-------------------------------------|
| `CategoryID`  | `INT`         | Primary Key, Auto Increment         |
| `Name`        | `VARCHAR`     | Unique                              |
| `Description` | `TEXT`        |                                     |
| `CreatedAt`   | `DATETIME`    |                                     |

---

## 👍 PostVotes Table

| Column Name   | Data Type                         | Constraints                         |
|---------------|-----------------------------------|-------------------------------------|
| `VoteID`      | `INT`                             | Primary Key, Auto Increment         |
| `UserID`      | `INT`                             | Foreign Key → Users                 |
| `PostID`      | `INT`                             | Foreign Key → Posts                 |
| `VoteType`    | `ENUM('Upvote', 'Downvote')`      |                                     |
| `CreatedAt`   | `DATETIME`                        |                                     |

---

## 💬 Comments Table

| Column Name   | Data Type     | Constraints                         |
|---------------|---------------|-------------------------------------|
| `CommentID`   | `INT`         | Primary Key, Auto Increment         |
| `UserID`      | `INT`         | Foreign Key → Users                 |
| `PostID`      | `INT`         | Foreign Key → Posts                 |
| `Content`     | `TEXT`        |                                     |
| `CreatedAt`   | `DATETIME`    |                                     |
| `UpdatedAt`   | `DATETIME`    |                                     |

