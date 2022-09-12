# Datamodel:

*Notes*: While post and answer may look the same in this data model. I wanted to seperate them in the database as they are conceptually different things. This does cause some duplication for comments but I'm ok with that duplication for now as again while they do sound very similar they technically are different. 1 is commenting on a post and the other is commenting on a Answer. By consolidating them into a single object I'd have quite some confusion on null columns. I may change this later but for now this is what I'm gonna stick with.

## Post
| Name      | Type | Description |
| ----------- | ----------- | ----------- |
| Id      | PK identity guid | Id of the post |
| Title | nvarchar(255) | Title of the question |
| Question | nvarchar(max) | Question Text |
| Vote Count | int default(0) | Number of "upvotes" can be negative |
| Created date | Datetime(2) default(now) | Time the post was created in UTC |
| UserId | Guid FK user | Id of the user that created this post |

## Answer
| Name      | Type | Description |
| ----------- | ----------- | ----------- |
| Id      | PK identity guid | Id of the Answer |
| Post Id      |  guid FK Post | Id of post this is answering |
| Text | nvarchar(max) | Question Text |
| Vote Count | int default(0) | Number of "upvotes" can be negative |
| Created date | Datetime(2) default(now) | Time the post was created in UTC |
| UserId | Guid FK user | Id of the user that created this answer |

## Post Comment
| Name      | Type | Description |
| ----------- | ----------- | ----------- |
| Id | PK identity guid | Id of the Answer |
| Post Id |  guid FK Post | Id of post this is commenting on |
| Text | nvarchar(max) | Comment text |
| Created date | Datetime(2) default(now) | Time the post was created in UTC |
| UserId | Guid FK user | Id of the user that created this comment |

## Answer Comment
| Name      | Type | Description |
| ----------- | ----------- | ----------- |
| Id | PK identity guid | Id of the Answer |
| Answer Id |  guid FK Answer | Id of answer this is commenting on |
| Text | nvarchar(max) | Comment text |
| Created date | Datetime(2) default(now) | Time the post was created in UTC |
| UserId | Guid FK user | Id of the user that created this comment |



## User
| Name      | Type | Description |
| ----------- | ----------- | ----------- |
| Id | PK identity guid | Id of the User |
| Name | narchar(200) | username of the user |
| Created date | Datetime(2) default(now) | Time the user was created in UTC |

