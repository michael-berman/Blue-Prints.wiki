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

![](https://i.imgur.com/ENLtQZh.png)

***

## SessionForm Page
* Session login form (can login through 3rd party websites)
* Sign up button
* Forget username/ password

![](https://i.imgur.com/Z3HPV28.png)

***

## Project page view (project show container)
* pictures 
* likes and favorites
* comments at the bottom

![](https://i.imgur.com/SbYOryV.png)

***

## Project create view (project create container)
* Add pictures
* Add step button
* Submit button

![](https://i.imgur.com/ip5ViqV.png)

***

## Project Search view / featured View (project index container)
* list of results (with favorites and comments)
