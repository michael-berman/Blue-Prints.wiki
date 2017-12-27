```
## Users
* Username
* Email
* Password_digest
* Collection (association)
* Given likes or followed (association)
* Created projects (association)
* Written Comments (association)
* Timestamps

## Projects
* Title
* Body
* author_id
* category_id (have it validate within an array)
* Comments (association)
* Favorites/ likes (association)
* Timestamps

## Comments
* Body
* author_id
* project_id
* Time Stamps

## Categories
* Title
* Timestamps

## Likes/ favorites
* author_id
* project_id
* Timestamps
