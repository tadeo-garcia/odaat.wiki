[Link](https://drawsql.app/app-academy-1/diagrams/odaat) to visual representation

## User (Class Model)
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| username      | string      | not null                  |
| password      | string      | not null                  |
| zipcode       | integer     | nullable                  |
| sponsor       | boolean     | nullable                  |
| sponsee       | boolean     | nullable                  |
| picture       | string      | nullable                  |
| bio           | string      | nullable                  |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

User hasMany Meetings through (UserMeetingTable)

User hasMany Meetings (foreignKey host_id)



## FollowTable (Table not Class)
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| follower_id   | integer     | not null                  |
| followed_id   | integer     | not null                  |

follower_id hasMany user.id

followed_id belongsTo user.id



## SponsorTable (Table not Class)
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| sponsor_id    | integer     | not null                  |
| sponsee_id    | integer     | not null                  |

sponsor_id hasMany user.id

sponsee_id belongsTo user.id



## Meeting (Class Model)
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| host_id       | integer     | not null                  |
| title         | varchar     | not null                  |
| date          | datetime    | not null                  |
| time          | datetime    | not null                  |
| description   | varchar     | not null                  |
| virtual       | boolean     | not null                  |
| zoom_id       | integer     | nullable                  |
| location      | varchar     | not null                  |
| created_at    | datetime    | not null                  |
| updated_at    | datetime    | not null                  |

Meeting belongsTo User (foreignKey host_id)

Meeting hasMany Users through UserMeetingTable (foreignKey meeting_id)



## UserMeetingTable (Table not Class)
| Column Name   | Data Type   | Details                   |
|-----------    | ----------- | ------------------------- |  
| id            | integer     | not null, primary key     |
| user_id       | integer     | not null                  |
| meeting_id    | integer     | not null                  |
