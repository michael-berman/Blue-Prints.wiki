# General
## App
* Navbar
* MainApp (all following pages will contain in this component)
* Footer

## Navbar
* Image link to homepage with BluePrints headline
* Project search text input
 * Project Search Component 
  * Will be also used to Project featured view
 * Project Search Container
  * (Give state of projects that were rendered using keywords to mapStatetoProps)
  * Dispatch will have fetch posts for specific keywords
* Feature button
  * Project Feature Component (for now)
  * mapStatetoProps for fetched projects 
  * mapDispatchtoProps for thunk action (fetchSearchedProjects)
* Create Project button
 * Project form component
 * mapStatetoProps for the state of the input fields
 * mapDispatchtoProps for dispatching createProject
* Login/Signup links
 * Session form component
 * mapStatetoProps for state of input fields
 * mapDispatchtoProps for dispatching fetchCurrentUser
 * Form will change according to which link was pressed

## Footer
* Footer component
 * LinkedIn link
 * Github repo link

***

## MainApp
* Sliding home page component
 * 3 pages of (Let's make a ...)
* Featured home page component
 * Could use general featured project component
 * Project item component
  * mapStatetoProps contains title, author, and category
  * mapDispatchtoProps contains fetchProject

![](https://i.imgur.com/ENLtQZh.png)

***

## SessionForm/Signup Page
* Login form component
 * Only difference between login and signup in the form is the email field for signup
 * Google button for login/signup with google login component (bonus)
 * mapStatetoProps give state to input fields
 * mapDispatchtoProps contains fetchCurrentUser
* Article html element for welcome to blue prints

![](https://i.imgur.com/Z3HPV28.png)

***

## Project page view (project show container)
* Project show component
 * mapStatetoProps contains project name, author, category and pictures
 * mapDispatchtoProps contains fetchProject
 * Project show item container for showing the content
 * Project sidebar component
* Comment show component
 * mapStatetoProps contains project id
* Comment form component

![](https://i.imgur.com/SbYOryV.png)

***

## Project create view 
* Project form container
 * add image input field 
 * Project step component (for each step of project)
  * each step has a picture and text
* Add step button to render a new project step component
* Publish blueprint that dispatches createProject 

![](https://i.imgur.com/ip5ViqV.png)
