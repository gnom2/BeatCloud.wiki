# Database Schema

## `Users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |  
| `age`             | string    | not null                  |
| `gender`          | string    | not null                  |
| `description`     | text      | optional                  |       
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true` 
+ user has many tracks, comments, and likes


## `Tracks`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `genre`           | string    | not null                       |
| `artist_id`       | integer   | not null, indexed, foreign key |  
| `description`     | text      | optional                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ index on `id`
+ index on `artist_id`
+ track belongs to a `user`
+ track has many comments, likes


## `Comments`
| column name       | data type | details                         |
|:------------------|:---------:|:--------------------------------|
| `id`              | integer   | not null, primary key           |
| `body`            | text      | not null                        |
| `author_id`       | integer   | not null, indexed, foreign key  |
| `track_id`        | integer   | not null, indexed, foreign key  |   
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

+ index on `id`
+ index on `author_id`
+ index on `track_id`
+ comment belongs to a `user`
+ comment belongs to a `track`

## `Likes`
| column name       | data type | details                         |
|:------------------|:---------:|:--------------------------------|
| `id`              | integer   | not null, primary key           |
| `user_id`         | integer   | not null, indexed, foreign key  |
| `track_id`        | integer   | not null, indexed, foreign key  |  
| `created_at`      | datetime  | not null                        |
| `updated_at`      | datetime  | not null                        |

+ index on `id`
+ index on `user_id`
+ index on `track_id`
+ like belongs to a `user`
+ like belongs to a `track`