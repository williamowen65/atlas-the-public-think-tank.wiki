# Schema for various entities


## The ForumPost

| Variable           | Type                        | Description                                |
|--------------------|----------------------------|--------------------------------------------|
| Title             | `string?`                   | The title of the forum.                    |
| ForumId           | `int`                       | The unique identifier for the forum.       |
| Description       | `string?`                   | A description of the forum.                |
| CreatedAt        | `DateTime?`                  | The date and time when the forum was created. |
| ModifiedAt       | `DateTime?`                  | The date and time when the forum was last modified. |
| AuthorId         | `int`                        | The ID of the user who created the forum.  |
| ScopeId          | `int`                        | The scope ID associated with the forum.    |
| ParentForumId    | `int?`                       | The ID of the parent forum, if any.        |
| BlockedContentId | `int?`                       | The ID of the blocked content, if any.     |
| Author           | `User`                       | The user who authored the forum.           |
| BlockedContent   | `BlockedContent?`           | The blocked content related to the forum.  |
| Comments         | `ICollection<Comment>`       | A collection of comments associated with the forum. |
| InverseParentForum | `ICollection<Forum>`       | A collection of forums that are children of the current forum. |
| ParentForum      | `Forum?`                     | The parent forum, if any.                  |
| Scope            | `Scope`                      | The scope associated with the forum.       |
| Solutions        | `ICollection<Solution>`      | A collection of solutions related to the forum. |
| UserHistories    | `ICollection<UserHistory>`   | A collection of user history entries related to the forum. |
| UserVotes        | `ICollection<UserVote>`      | A collection of user votes related to the forum. |
| Categories       | `ICollection<Category>`      | A collection of categories the forum belongs to. |

