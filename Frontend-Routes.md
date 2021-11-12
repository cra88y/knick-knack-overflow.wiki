Routes that return an HTML page that the user can interact with

# Navigation bar (on every page)
*  ### Log In
* ``` /users/login ```
   * A user that is not logged in is sent to the log-in page and has access to the log-in form 

* ### Log Out
*  ``` /users/logout ```
   * A logged in user is logged out of their session and redirected to the home-page("/")

* ### Sign Up
*  ``` /users/signup ```
   * A user that is not logged in can see this button and be redirected to a sign up page

* ### Profile
*  ``` /users/:id ```
   * A logged in user is sent to their profile, can see all their questions, comments, answers, and up/downvotes

* ### Questions
*  ``` /questions ```
  * A logged in or guest user is sent to a page that has all the new questions on the website  

# User Pages
* ### Log In Page
  * This page displays a log in form that will make an API request to authenticate the user then redirect.
    * ```GET /users/login```
  * This route authenticates a user for further logged in requests.
    * ```POST /users/login```

* ### Sign Up Page
  * This page displays a signup form that will send a request to the API to create the user then redirect.
    * ```GET /users/signup```
  * This route creates a new user in the database and then authenticates the user.
    * ```POST /users/new```

* ### User profile Page
  * This page displays a users profile allowing them to update their information and view their own questions.
    * ```GET /users/:id```

### Edit User Information
* This route allows a user to update their stored user account information.
   * ```POST /users/:id```


# Questions pages
- A user that is not logged OR logged in may access a page that displays new questions
    - ```GET /questions```

- A user who is logged in OR not logged in may go to a page containing a question and it's answers
    - If the user is logged they may choose to answer that question
        - If the user is logged in AND owns the question, they may decide to edit / delete that question
            - ```GET /questions/:questionId```

- A logged in user may search for specific questions containing matching content
    - ```GET /questions/:keywords```

- A logged in user may visit a page that contains a form for asking a new question.
    - ```POST /api/questions/new```

- A logged in user may post his/her/their own questions available publicly
    - ```POST /api/questions/new```

- A logged in user may edit their own questions
    - ```POST /api/questions/:questionId/edit```

- A logged in user may delete his/her/their own questions
    - ```POST /api/questions/:questionId/edit```