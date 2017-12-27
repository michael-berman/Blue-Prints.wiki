```
## Users
* Username
* Email
* Password_digest
* Collection (association)
* Given likes or followed (association)
* Created projects (association)
* Written Comments (association)
* Time stamps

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
