Routes that return an HTML page that the user can interact with

# Navigation bar (on every page)
*  ### Log In
* ``` /users/login ```
*  * A user that is not logged in is sent to the log-in page and has access to the log-in form 

* ### Log Out
*  ``` /users/logout ```
*  * A logged in user is logged out of their session and redirected to the home-page("/")

* ### Sign Up
*  ``` /users/signup ```
*  * A user that is not logged in can see this button and be redirected to a sign up page

* ### Profile
*  ``` /users/:id ```
*  * A logged in user is sent to their profile, can see all their questions, comments, answers, and up/downvotes

* ### Questions
*  ``` /questions ```
*  * A logged in or guest user is sent to a page that has all the new questions on the website  



## `/questions/:id/`
  * `questions/:id`  
  * `questions/:id/answers`
