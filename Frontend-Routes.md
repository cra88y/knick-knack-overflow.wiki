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

* ### Sign Up Page
* This page displays a signup form that will send a request to the API to create the user then redirect.
   * ```GET /users/signup```

* ### User profile Page
* This page displays a users profile allowing them to update their information and view their own questions.
   * ```GET /users/:id```

# Questions pages
- A user that is not logged OR logged in may access a page that displays new questions
    - ```GET /questions```

- A user who is logged in OR not logged in may go to a page containing a question and it's answers
    - If the user is logged they may choose to answer that question
        - If the user is logged in AND owns the question, they may decide to edit / delete that question
            - ```GET /questions/:questionId```

- A user that is logged in and on a page with one of their questions, may choose to edit that question
    - ```PUT /questions/:questionId```

# Answers
  * A logged in user may create a new answer to an existing question without causing a refresh/redirect.
    * `POST /api/questions/:id/answers`
  * A logged in user may delete their existing answer.
    * `DELETE /api/answers/:id`
  * A logged in user may edit their existing answer.
    * `PUT /api/answers/:id`
  * A logged in or logged out user may see a specific answer.
     * `GET /api/answers/:id`
  * A logged in or logged out user may see all the answers to a specific question.
     * `GET /api/questions/:id/answers`



## `/questions/:id/`
  * `questions/:id`  
  * `questions/:id/answers`



## API Routes

# Log In
This route authenticates a user for further logged in requests.
* ```POST /api/users/login```

# Sign Up / Create User

This route creates a new user in the database and then authenticates the user.
* ```POST /api/users/signup```


# Edit User Information
This route allows a user to update their stored user account information.
* ```PATCH /api/users/:id```


