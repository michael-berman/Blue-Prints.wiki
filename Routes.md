## Frontend Routes

* / => Home page
* /login
* /users/:user_id => For member profile and own project collection
* /register (signup)
* /featured => This is for projects that have many follows
* /project/:project_id => Show page for specific project and comments will be fetched automatically
* /project/new => To create to project
* /project/:project_id/edit => Edit page for specific project
* /category/:category_id => Renders projects for that category (similar to featured page)

***

# Backend Routes

## Users
* GET /api/users => returns the user information for the User Search feature
* POST /api/users => sign up

## Session
* GET /api/session => returns the user information
* delete /api/session => deleting current user

## Projects
* GET /api/projects => returns projects that are recent
* GET /api/projects/featured => returns projects that have most follows
* GET /api/projects/:project_id => returns specific project depending on id along with comments and favorites
* POST /api/projects => creates a project
* PATCH /api/projects/:project_id => edit a project
* DELETE /api/projects/:project_id => remove a project

## Images 
* GET /api/projects/:project_id/images => returns images for a specific project
* POST /api/projects/:project_id/images => Upload an image for a specific project
* DELETE /api/images/:image_id=> remove an image on a project

## Comments
* POST /api/projects/:project_id/comments => create a comment for a specific project
* DELETE /api/comments/:comment_id => remove a comment on a project

## Favorites (Bonus, once rest of features are finished)
* POST /api/projects/:project_id/favorites => create a favorites for a specific project
* DELETE /api/projects/:project_id/favorites/:favorite_id=> remove a favorite on a project

## Categories (Bonus, once rest of features are finished)
* GET /api/categories/:categories_id => returns projects for certain category
