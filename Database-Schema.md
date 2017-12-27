```
## Users

| Column          | Data Type | Details  |
|-----------------|-----------|----------|
| username        | string    | not null |
| password_digest | string    | not null |
| session_token   | string    | not null |
| created_at      | dateTime  | not null |
| updated_at      | dateTime  | not null |

* Add index on username


## Projects
* Title
* Body
* author_id
* category_id (have it validate within an array)
* Comments (association)
* Pictures (assocation)
* Favorites/ likes (association)
* Timestamps

## Comments
* Body
* author_id
* project_id
* Time Stamps

## Pictures
* Url
* project_id
* Time Stamps

## Categories
* Title
* Time stamps

## Likes/ favorites
* author_id
* project_id
* Time stamps
