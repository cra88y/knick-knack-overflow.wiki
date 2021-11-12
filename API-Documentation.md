API routes that return JSON and that will be used by the frontend routes for accessing the database from the backend


# Answers
  * A logged in user may create a new answer to an existing question without causing a refresh/redirect.
    * `POST /api/questions/:id/answers`

  * A logged in user may edit their existing answer.
    * `POST /api/answers/:id/edit`

  * A logged in or logged out user may see a specific answer.
     * `GET /api/answers/:id`

  * A logged in or logged out user may see all the answers to a specific question.
     * `GET /api/questions/:id/answers`

  * BONUS: A logged in user may delete their existing answer.
    * `DELETE /api/answers/:id`

# User 
### Log In
This route authenticates a user for further logged in requests.
* ```POST /api/users/login```

### Sign Up / Create User

This route creates a new user in the database and then authenticates the user.
* ```POST /api/users/signup```


### Edit User Information
This route allows a user to update their stored user account information.
* ```POST /api/users/:id/edit```


# Questions

- A user that is not logged OR logged in in may view questions on the site
    - ```GET /api/questions```

- A logged in user may search for specific questions containing matching content
    - ```GET /api/questions/:keywords```

- A logged in user may post his/her/their own questions available publicly
    - ```POST /api/questions```

- A logged in user may edit their own questions
    - ```POST /api/questions/:questionId/edit```

- A logged in user may delete his/her/their own questions
    - ```POST /api/questions/:questionId/edit```

# Voting

### Upvote Question
 ``` POST /api/questions/:id/upvote  ```
  * A logged in user will be able to upvote a question

### Downvote Question
 ``` POST /api/questions/:id/downvote ```
 * A logged in user will be able to downvote a question

### Upvote Answer
 ``` POST /api/answers/:id/upvote  ```
 * A logged in user will be able to upvote an answer

### Downvote Answer 
 ``` POST /api/answers/:id/downvote ```
 * A logged in user will be able to downvote an answer

### Delete Upvote on Question
 ``` DELETE /api/questions/:id/upvote  ```
 * A logged in user will be able to delete an upvote on a question

### Delete Downvote on Question
 ``` DELETE /api/questions/:id/downvote ```
 * A logged in user will be able to delete a downvote on a question

### Delete Upvote on Answer
 ``` DELETE /api/answers/:id/upvote  ```
 * A logged in user will be able to delete an upvote on an answer 

### Delete Downvote on Answer 
 ``` DELETE /api/answers/:id/downvote ```
 * A logged in user will be able to delete a downvote on an answer

